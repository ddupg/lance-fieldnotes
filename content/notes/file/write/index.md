---
title: 列式写入
description: 用四批向量观察不同列怎样独立成页，定位页边界和文件内的写出顺序。比较缓存预算、批次大小和文件版本，解释为什么缩小页面参数未必能降低内存峰值。
weight: 20
---

本文基于 Lance `v15.0.0`，主例使用文件格式 `2.2`。

一批图像特征有两列。`id` 是一个 32 位整数，`vector` 是 8 个 32 位浮点数。每次传给写入器 1,024 行，连续写四次。文件关闭后，`id` 只有两页，`vector` 却有四页。再按每批 1,500 行读出来，得到的又是三批。

这里有三个分界。上游决定每次交多少行，写入器决定每一列攒多少数据再编码，读取方决定一次接收多少行。它们可以彼此独立。本例会实际量出这三组边界，并从文件反推出各页写出的顺序。

## 实验数据 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。先运行这一段，后面几个实验都在 `root` 的临时目录下创建独立文件。

Arrow 的 **RecordBatch** 把行数相同的一组列数组放在一起。这里让 `id` 恰好等于从 0 开始的输入行号。第 0 行的向量是 `[0, 1, …, 7]`，第 1 行是 `[8, 9, …, 15]`。这样取到任意一行，都能检查两列有没有对齐。

```python
import tempfile
from pathlib import Path

import pyarrow as pa
from lance.file import LanceFileReader, LanceFileWriter

root = tempfile.TemporaryDirectory()
folder = Path(root.name)

def make_batch(start, count):
    ids = pa.array(range(start, start + count), type=pa.int32())
    values = pa.array(range(start * 8, (start + count) * 8),
                      type=pa.float32())
    vectors = pa.FixedSizeListArray.from_arrays(values, 8)
    return pa.record_batch({"id": ids, "vector": vectors})

def write_file(name, *, step=1024, budget=20000, version="2.2", limit=None):
    path = folder / f"{name}.lance"
    with LanceFileWriter(path, version=version, data_cache_bytes=budget,
                         max_page_bytes=limit) as writer:
        for start in range(0, 4096, step):
            writer.write_batch(make_batch(start, min(step, 4096 - start)))
    assert writer.size_bytes == path.stat().st_size
    return LanceFileReader(path)

def page_counts(reader):
    return [len(col.pages) for col in reader.metadata().columns]
```

这里特意把 `data_cache_bytes` 调小，让几千行数据就能触发多次写出。20,000 是字节数，便于手算。实际应用中，这么小的缓存容易产生大量小页。

## 独立分页 {#pages}

### 输入和输出

```python
reader = write_file("features")
assert reader.num_rows() == 4096
assert page_counts(reader) == [2, 4]
for name, col in zip(["id", "vector"], reader.metadata().columns):
    for no, page in enumerate(col.pages):
        print(name, no, [(b.position, b.size) for b in page.buffers])

batches = list(reader.read_all(batch_size=1500).to_batches())
assert [b.num_rows for b in batches] == [1500, 1500, 1096]
assert pa.Table.from_batches(batches).equals(
    pa.Table.from_batches([make_batch(0, 4096)])
)
```

![同一行轴上，四个输入批次对应两页 id 和四页 vector，读取时又切为 1500、1500、1096 行。](boundaries.excalidraw.svg)

沿图中 1,500 的分界看，输出第一批到行号 1,499 为止。此时 `id` 的第一页还没读完，`vector` 却已经进入第二页。即便两列的页数不同，只要知道各页覆盖的行区间，就能对齐同一批行。

**数据页（page）** 是某个物理列单独编码的一段数据，通常由多个连续字节区间组成，每个区间叫缓冲区（buffer）。页描述记录缓冲区的位置、长度、编码和行信息。对本例的两个普通列，`priority` 给出该页第一行在文件里的行号，`length` 给出行数。下表按 `[起点, 终点)` 写，右端不含在内。

| 页 | 覆盖的行 | 第一个缓冲区的位置 | 两个缓冲区的长度之和 |
|---|---|---:|---:|
| `id` 第 0 页 | `[0, 2048)` | 65,792 | 2,728 B |
| `id` 第 1 页 | `[2048, 4096)` | 134,400 | 3,112 B |
| `vector` 第 0 页 | `[0, 1024)` | 0 | 32,864 B |
| `vector` 第 1 页 | `[1024, 2048)` | 32,896 | 32,864 B |
| `vector` 第 2 页 | `[2048, 3072)` | 68,608 | 32,864 B |
| `vector` 第 3 页 | `[3072, 4096)` | 101,504 | 32,864 B |

Python 的 `page.buffers` 可以核对最后两列。表中行区间另外对照了文件里 Protobuf 编码的 `ColumnMetadata.pages`。对于这组没有空值和变长列表的输入，打印 `page.encoding` 还会看到 MiniBlock 的 `num_items` 分别为 2,048 和 1,024。遇到一行有多个元素的列表时，要区分元素数和顶层行数。

### 写出顺序

把表格按文件位置重新排序，起点 0 对应的竟然是第二列。原因在于写入器会给各列分别维护等待编码的数组。哪一列已经能交出一页，就可以先把它的字节写进文件。

![前两批先写 vector 的两页，第三批带来第一个 id 页，关闭文件时才写出第二个 id 页和文件尾。](flush.excalidraw.svg)

图中的箭头表示提交给文件写入器的顺序，矩形宽度不代表字节数。位于文件开头的两页都属于 `vector`。第一份 `id` 数据在它们后面。页起点之间可能有对齐填充，下一页的起点减去当前页的起点不能直接当作净数据长度。

原来四个输入批次的边界到哪里去了？单个文件无需再记下调用 `write_batch` 的次数。读者从每一列自己的页描述恢复行区间。若使用统一的行组（row group）边界，所有列都要在同一行切分。面对宽度相差很大的列，按宽列选边界会把窄列切成很多小段，按窄列选边界又会让宽列积压很多数据。V2 的独立分页允许两列各自选择写出时机。

## 列缓存 {#buffer}

### 预算的分配

真正进入页编码之前，写入器持有的是 Arrow 数组。这时还不知道编码后的大小。`data_cache_bytes` 控制的是等待编码的输入所占的预算。在本例的 2.2 写入器中，显式传入的 20,000 字节由两列平分，每列 10,000 字节。

| 每批 1,024 行 | 单行原始值宽 | 每批原始值 | 10,000 字节能装几批 |
|---|---:|---:|---|
| `id` | 4 B | 4,096 B | 两批能装下，三批装不下 |
| `vector` | 8 × 4 B | 32,768 B | 一个完整数组就已超过预算 |

这里只数原始值，足以解释这个例子。实际判断还会考虑数组本身的开销、分配容量、空值位图和复制时的对齐。恰好把预算设成两倍原始值大小，未必能装下两批。

对不传预算的情形，默认给每个持有缓存的编码器 8 MiB。对显式预算，`encoding_options` 用 [`physical_column_count`](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader/structural.rs#L182-L188) 递归计算分母。普通 Struct 的两个子列可以各占一份，打包的 Struct 或 Blob 计一份。一个 8 维向量使用固定长度列表（FixedSizeList）表示，这里只有一条叶子列路径，因此占一份。只数顶层字段，在复杂 schema 上会算错。

### 第三批到来时

以 `id` 为例，若把第三批先并入旧页再判断预算，第一页就应当有 3,072 行。实际第一页只有 2,048 行。关键在 `AccumulationQueue::insert_with_pages` 判断的先后次序。

| 输入到达 | `id` 队列 | `vector` 队列 |
|---|---|---|
| 第 1 批 | 暂存第 1 批 | 整批单独交给编码器 |
| 第 2 批 | 暂存第 1、2 批 | 整批单独交给编码器 |
| 第 3 批 | 先交出第 1、2 批，再暂存第 3 批 | 整批单独交给编码器 |
| 第 4 批 | 暂存第 3、4 批 | 整批单独交给编码器 |
| 关闭 | 交出第 3、4 批 | 已空 |

默认情况下，写入器可以把等候中的数组复制出来。这样做是为了及时释放原始输入。比如上游切出一小段字符串数组，切片可能仍引用一大块内存。把需要的部分复制出来，队列便不必为了很小的切片一直持有整块来源数据。

队列已有一批复制好的数组，再来一批放不下的数据时，它先交出旧页。旧页的编码任务只持有已复制的数组，不会延长新输入所引用的原始内存的寿命。接着单独处理新数组。如果它自己也超出预算，这次调用就可能同时交出两页。本例的 `vector` 总是遇到空队列，当批就能交出。

### 不同预算下的实测

```python
for budget in (16384, 20000, 30000, 65536, None):
    r = write_file(f"budget-{budget}", budget=budget)
    print(budget, page_counts(r))
    assert r.num_rows() == 4096
```

| 总预算 | 每列预算 | `id` 页数 | `vector` 页数 |
|---:|---:|---:|---:|
| 16,384 B | 8,192 B | 4 | 4 |
| 20,000 B | 10,000 B | 2 | 4 |
| 30,000 B | 15,000 B | 2 | 4 |
| 65,536 B | 32,768 B | 1 | 4 |
| 未设置 | 8 MiB | 1 | 1 |

第一行和第四行都落在容易误判的边界。原始值恰好填满预算，数组还有额外开销。第四行的 `vector` 收到一批就交出一页，这个时机要看队列的判断逻辑。单看最后的四页，无法分辨它是当批交出，还是等下一批到来才交出。第二行和第三行的页数相同，`id` 的第一段却分别覆盖两批和三批。要知道一次随机读取会落到哪一页，光看页数也不够。

## 大批次与页大小 {#limits}

### 单个数组的下限

现在保持数据完全不变，把四批一次性交给写入器。两个数组自己都超过了各自的 10,000 字节预算。如果这个参数能强制切割任意大数组，宽列仍然应该有很多页。

```python
four = write_file("four", step=1024)
one = write_file("one", step=4096)
assert page_counts(four) == [2, 4]
assert page_counts(one) == [1, 1]
assert four.read_all().to_table().equals(one.read_all().to_table())

page = one.metadata().columns[1].pages[0]
print(sum(b.size for b in page.buffers))
```

这次整列 `vector` 只有一页，两个缓冲区一共 131,456 字节。队列可以不再等待下一批就发起编码，仍需要处理手头这个大数组。对上游来说，**控制单次交付给写入器的数组大小，与控制写入器内部缓存大小是两个独立的操作。**

在 Python 里，`write_batch` 还接受 `pa.Table`。它会遍历 `table.to_batches()` 产生的 RecordBatch。已经切成多个 chunk 的 Table 即使只传给 Python 一次，也可能让底层收到多批。要明确控制这个变量，可以先查看 `[b.num_rows for b in table.to_batches()]`，再决定是否用 `max_chunksize` 限制各批的行数。

### 文件版本的影响

另一个参数 `max_page_bytes` 容易被当成所有写入路径共用的硬上限。把它设为 16 KiB，仍然只传一个 4,096 行的批次。测试时把默认缓存预算保留下来，只改变文件格式。

```python
for fmt in ("2.0", "2.1", "2.2"):
    r = write_file(f"limit-{fmt}", step=4096, budget=None,
                   version=fmt, limit=16 * 1024)
    print(fmt, page_counts(r))
    assert r.read_all().to_table().equals(
        pa.Table.from_batches([make_batch(0, 4096)])
    )
```

| 文件格式 | `id` 页数 | `vector` 页数 |
|---|---:|---:|
| 2.0 | 1 | 8 |
| 2.1 | 1 | 1 |
| 2.2 | 1 | 1 |

2.0 的原始类型编码器只在出队的数组恰好有一个时尝试拆分。它把 `array.get_buffer_memory_size()` 除以上限，向上取整估算份数，最多每行一份，再按行切片。向量原始值共 `4096 × 8 × 4 = 131072` 字节，除以 16,384 正好是 8。变长数据按行均分后，每份字节数仍可能不均。若多个数组一起出队，它们会进入同一个编码任务。

2.1、2.2 使用结构编码，这个样本经过的 `PrimitiveStructuralEncoder` 用缓存预算组页，没有沿用 2.0 按这个上限拆单个数组的步骤。

写入参数依然可以被正常接收。这里的结果限于 `v15.0.0`、本例类型和这条路径。遇到宽列超出预期时，可以先固定输入批次和文件版本，查看实际页数与各缓冲区长度，再判断哪个参数起了作用。

### 内存峰值

同一个队列的输入交给编码任务后，队列可以继续使用。此时编码任务可能还持有原数组，同时已经分配了输出缓冲区。再考虑上游尚未释放的批次、不同列的编码工作空间、下游等待上传的数据，就能解释为什么进程内存可能高于 `data_cache_bytes`。

| 现象 | 第一项对照实验 | 能分辨的原因 |
|---|---|---|
| 单个向量页特别大 | 固定预算，把输入批次行数减小 | 一个输入数组是否就已经很大 |
| 大量小页 | 固定批次，逐步增加预算，分列看页数 | 窄列是否过早写出 |
| 页数正常，内存仍高 | 检查切片引用的原始数组、并行写入器数、编码和上传中持有的数据 | 等待组页以外的内存占用 |

这里讨论的都是**同一个文件内部**。切到下一个数据文件需要由更上层的写入逻辑决定。调整此处的缓存不会把两个已关闭文件重新拼起来。

## 文件的完成条件 {#finish}

### 字段与行位置

第一批到来时，写入器要知道每列的类型和编码选项。可以预先传入 schema，也可以让它从首批推断。下面显式给出 schema，把输入批次两列的顺序调换，再追加一项文件级说明。

```python
batch = make_batch(0, 1024)
path = folder / "order.lance"
writer = LanceFileWriter(path, schema=batch.schema, version="2.2")
writer.write_batch(batch.select(["vector", "id"]))
writer.add_schema_metadata("run", "42")
assert writer.size_bytes is None
assert writer.close() == 1024
assert writer.size_bytes == path.stat().st_size

result = LanceFileReader(path).read_all().to_table()
assert result.column_names == ["id", "vector"]
assert result.schema.metadata[b"run"] == b"42"
assert result.equals(pa.Table.from_batches([batch]))
```

2.2 写入器按文件 schema 的字段名从批次中取数组，所以文件仍然是 `id` 在前。它检查类型、必需字段和空值约束。字段缺失会报错，不能只把向量传进去，期待写入器猜出上一批的哪些行是对应的 `id`。

对每个顶层字段，写入器在交付数组时传入这批的起始行和行数。攒了两批才写出的 `id` 页使用第一批的起始行，页长度则包含两批。这样即使不同列写出的先后次序交错，读者仍能用行号拼回记录。

### 编码和收尾

![写入阶段按列组页并输出缓冲区，关闭时交出剩余页，写入描述符、列元数据、偏移表和 Footer。](finish.excalidraw.svg)

图中两条支路来自同一批。同一批触发的编码任务可以并行计算，文件写入端按任务顺序接收结果，给每段记下实际位置。本例顺序调用 `write_batch`，每次都会等这批触发的页写入完成，才交付下一批。编码器决定数据用几个缓冲区，文件写入端负责把它们写到确定的字节范围。两种工作分开后，换一种压缩方式不需要改变文件尾的查找方法。

`close()` 收尾时依次完成几件事。

1. 把各列暂存的输入交给编码器，收齐最后的页和列级缓冲区。
2. 根据最终 schema 和总行数生成文件描述符。用户添加的 `run` 也在这个阶段进入描述符。
3. 写列元数据，再写列元数据和全局缓冲区的两张偏移表。
4. 写出固定长度的 Footer，完成底层输出。首次成功的 `close()` 返回行数，`size_bytes` 此时可以取得最终文件长度。

写完最后一次 `write_batch` 后，最后几页或定位它们的元数据可能仍未写完。独立文件可读要等收尾成功。若这个文件还要成为一张 Lance 表的一部分，仍需表层把文件引用提交到快照中。

## 源码与延伸阅读

- [Python 写入入口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/file.py#L562-L693)展示了批次展开、`close` 和 `size_bytes` 行为。
- [缓存预算的分配](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/writer/structural.rs#L426-L456)、[数组的复制与出队](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/utils/accumulation.rs#L164-L218)和[结构编码器的组页入口](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L2894-L2974)解释了预算实验。[2.0 的拆分路径](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/array_encoding/logical/primitive.rs#L540-L598)可作对照。
- [字段检查和任务生成](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/writer/structural.rs#L572-L692)、[页缓冲区写出](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/writer/structural.rs#L205-L271)和[2.2 文件收尾](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/versions/v2_2/writer.rs#L157-L191)可以按调用顺序阅读。
- [Lance V2 的设计背景](https://www.lancedb.com/blog/lance-v2)讨论了独立分页的取舍。多份文件何时一起可见，见[事务提交机制](../../table/transactions/#commit)。
