---
title: 随机读取
description: 从一组行号算出单个 Lance 文件里的字节范围，实测列投影、范围合并和缓存对读取次数与字节数的影响，解释同样返回三行，开销为什么不同。
weight: 25
---

本文基于 Lance `v15.0.0`，使用文件格式 `2.2`。

假设一次向量检索返回了三条记录的位置，要从原文件取回向量。每条向量 256 字节，三条共 768 字节。取行号 `4, 5, 6` 时，Lance 读了 768 字节。把行号换成 `4, 6, 8`，仍然只读一次，却读了 1,280 字节。再把它们分散到文件的头、中、尾，读取量又回到了 768 字节，这次需要读三次。

要解释这个结果，得看行号经过了哪两次合并。解码器先把相邻行归成区间，I/O 调度器还会把距离足够近的字节区间放进同一次请求。两次合并之间，数据页的布局决定了读一行最少需要取回哪些字节。

## 向量文件 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。只需先运行下面的准备代码，随后可以直接挑一节实验。使用本地临时目录，保留默认 I/O 配置。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.file import LanceFileReader, LanceFileWriter

root = tempfile.TemporaryDirectory()
path = Path(root.name) / "vectors.lance"
vector = pa.FixedSizeListArray.from_arrays(
    pa.array(range(4096 * 64), type=pa.float32()), 64
)
data = pa.table({
    "key": pa.array(range(1000, 5096), type=pa.int32()),
    "vector": vector,
})
with LanceFileWriter(path, version="2.2") as writer:
    writer.write_batch(data)

def measure(call):
    start_ops = lance.iops_counter()
    start_bytes = lance.bytes_read_counter()
    result = call()
    ops = lance.iops_counter() - start_ops
    size = lance.bytes_read_counter() - start_bytes
    return result, ops, size
```

文件有 4,096 行。文件行号从 0 开始，`key` 从 1,000 开始。行号 4 对应 `key = 1004`，向量从 `4 × 64 = 256` 开始，到 319 结束。这样可以同时检查行的位置、顺序和列值。

`measure` 取的是同一进程里 Lance I/O 调度器两个累计计数器的差值。`ops` 表示这段时间的读取次数，`size` 表示读取的字节数。尽管名字里有 `iops`，这个差值没有除以秒数。运行实验时让进程里只有这一项读取工作，并把消费完结果的 `to_table()` 也算进去。

这两个数能回答 Lance 向底层请求了多少数据。操作系统可能从页缓存满足读取，对象存储客户端也可能重试。磁盘实际读了几个扇区、网络发了几次请求、进程峰值占用多少内存，都需要另外测量。

## 打开文件与列投影 {#open}

只想取 `key` 时，可以在打开文件时做**列投影**，也就是指定结果需要哪些列。把打开文件和真正取行分开测量。

```python
reader, ops, size = measure(lambda: LanceFileReader(path, columns=["key"]))
print(path.stat().st_size, ops, size)
for column in reader.metadata().columns:
    page = column.pages[0]
    print(len(column.pages), [(b.position, b.size) for b in page.buffers])

result, ops, size = measure(lambda: reader.take_rows([4, 5, 6]).to_table())
assert result.column_names == ["key"]
assert result["key"].to_pylist() == [1004, 1005, 1006]
print(ops, size, result.nbytes)
```

这份文件长 1,055,259 字节。打开时读了 1 次、4,096 字节。`metadata()` 能看到两列的页描述，下面是各缓冲区的 `(文件起点, 长度)`，单位均为字节。

| 列 | 页数 | 页内布局 | 缓冲区 |
|---|---:|---|---|
| `key` | 1 | MiniBlock，按小块编码一组整数 | `(0, 16)` 和 `(64, 6208)` |
| `vector` | 1 | FullZip，本例每行向量连续存放 | `(6272, 1048576)` |

Python 的 `LanceFileReader` 在这个版本先调用 `read_all_metadata`，再根据列名创建投影。读取文件尾时，它先尝试一次把尾部附近需要的信息带回来。这份小文件的描述符、列元数据和偏移表都能放进这 4,096 字节里。元数据更大时还需要补读。Rust 另有按投影加载元数据的 `ProjectedFileReader`，两条打开路径要分开看。

这里甚至可以算出打开文件时顺带读到了什么。最后 4,096 字节从 `1055259 - 4096 = 1051163` 开始，而向量缓冲区到 `6272 + 1048576 = 1054848` 才结束。两段重叠了 **3,685 字节**。即使只投影 `key`，这次尾读也覆盖了一小段向量数据。

真正取三行时又读了 2 次、1,440 字节，返回 12 字节的整数。它们来自 `key` 的目录和第一个块。所以要区分三件事。返回的结果只有 `key`，取行时解码器也只请求了 `key` 的页，但打开文件时已经顺带读到了 `vector` 的部分字节。要验证读取有没有触及其他列，还得把每次请求的范围与文件布局对照。

## 行号和返回顺序 {#rows}

### 连续行

`LanceFileReader` 有三个按行读取的入口。它们都沿用打开时的列投影。

| 入口 | 请求的行 |
|---|---|
| `read_all()` | 文件全部行 |
| `read_range(10, 7)` | 从行号 10 开始取 7 行，即 `[10, 17)` |
| `take_rows([4, 6, 8])` | 三个指定位置 |

```python
reader = LanceFileReader(path, columns=["key"])
batches = list(reader.read_range(10, 7, batch_size=3).to_batches())
assert [batch.num_rows for batch in batches] == [3, 3, 1]
assert pa.Table.from_batches(batches)["key"].to_pylist() == list(range(1010, 1017))
```

`batch_size` 决定每个输出批次放多少行。这里的三批来自同一页。`to_batches()` 可以逐批消费，`to_table()` 则收齐结果再交给调用者。后者适合下面的小样本，扫描整份宽表时要把保留全部结果的内存也算上。

### 乱序与重复

设调用方要求按相关性返回 `[8, 4, 8, 6]`，两次出现的行号 8 都要保留。这个文件的 `take_rows` 要求**严格递增**。Python 会检查降序，相邻重复值还会被结构解码器拒绝。可以先把物理读取顺序和展示顺序分开。

![请求的四个位置先归并为三个严格递增的行号，取回后用下标恢复重复项和原始顺序。](requests.excalidraw.svg)

图中的绿色结果只有三行，行号 8 在这个结果里的下标是 2。紫色一行把下标 2 取两次，恢复了原来的四个位置。

```python
reader = LanceFileReader(path, columns=["key"])
requested = [8, 4, 8, 6]
assert all(0 <= i < min(reader.num_rows(), 2**32) for i in requested)
physical = sorted(set(requested))
position = {row: index for index, row in enumerate(physical)}
restore = [position[row] for row in requested]
assert restore == [2, 0, 2, 1]

selected = reader.take_rows(physical).to_table()
result = selected.take(restore)
assert result["key"].to_pylist() == [1008, 1004, 1008, 1006]
```

第一步 `take_rows` 到文件里找数据，第二步 `take` 只操作已取回的 Arrow 表。这个版本的 Python 绑定在传给文件读取器前把行号转成 `u32`，因此示例同时检查文件边界和 32 位范围。

这里的行号只在这一个文件内有效。如果上游给的是业务键、表里的稳定行 ID，或删除部分记录之后的可见位置，还要在表层找到对应的文件和物理位置。

## 字节范围合并 {#ranges}

### 从一行到一段字节

这组向量每行有 64 个 `float32`，长度固定，既没有空向量，也没有空元素。打印页编码，可以看到写入器选用了 FullZip 布局。在这条定宽路径里，一行的结构信息和数据放在一起。这里的结构信息不需要额外字节，也没有变长值的偏移表，读者可以直接按行宽定位。

```python
reader = LanceFileReader(path, columns=["vector"])
page = reader.metadata().columns[1].pages[0]
print(page.encoding)
buf, = page.buffers
assert (buf.position, buf.size) == (6272, 4096 * 256)

for rows in ([4, 5, 6], [4, 6, 8], [4, 2048, 4094], [4, 21], [4, 22]):
    result, ops, size = measure(lambda: reader.take_rows(rows).to_table())
    assert result.equals(data.select(["vector"]).take(rows))
    print(rows, ops, size, result.nbytes)
```

设页内行号为 `i`，本例每行正好占 `64 × 4 = 256` 字节。向量只有一页，页内行号等于文件行号。它在文件中占据的范围是 `[6272 + i × 256, 6272 + (i + 1) × 256)`。如果另一页从文件行号 1,024 开始，就要先减去 1,024，再使用那一页的缓冲区起点。

拿 `[4, 6, 8]` 来算。解码器把它转换成三个不相邻的行区间，再逐个换成字节区间。

| 行区间 | 需要的文件字节 | 到下一段的空隙 |
|---|---|---:|
| `[4, 5)` | `[7296, 7552)` | 256 B |
| `[6, 7)` | `[7808, 8064)` | 256 B |
| `[8, 9)` | `[8320, 8576)` | — |

如果遇到有空值的 FullZip 页，行宽可能还包含控制字。变长数据要先找边界，按块压缩的数据要先找到覆盖目标行的块。直接把 Arrow 类型的宽度代入上面的公式，只适用于像本例这样能确认存储步长的页。

### 请求次数与读取量

![连续三条向量读取 768 字节，取第 4、6、8 行时两个空隙随数据一起读回，一共 1280 字节。](ranges.excalidraw.svg)

图的第一排中，行号相邻，解码器直接生成行区间 `[4, 7)`。第二排中，解码器把三个字节区间一起交给调度器。调度器从 7,296 读到 8,576，橙色的 5 和 7 也随请求回来。随后只把原来需要的三段交还上层，结果里没有插入多余的行。

| 行号 | 调度器读取次数 | 调度器读取量 | 返回的向量字节数 |
|---|---:|---:|---:|
| `4, 5, 6` | 1 | 768 B | 768 B |
| `4, 6, 8` | 1 | 1,280 B | 768 B |
| `4, 2048, 4094` | 3 | 768 B | 768 B |
| `4, 21` | 1 | 4,608 B | 512 B |
| `4, 22` | 2 | 512 B | 512 B |

最后两行只移动了一条向量的位置，读取量相差 9 倍。原因在于本地文件默认的 `block_size` 为 4,096 字节。对**同一次提交中按起点排序**的区间，`FileScheduler` 比较下一个起点和当前终点之间的空隙。

- 行号 4 和 21 之间跳过 16 行，空隙是 `16 × 256 = 4096` 字节。恰好等于阈值，仍然合并。两端各 256 字节，加上空隙，一共 4,608 字节。
- 行号 4 和 22 之间跳过 17 行，空隙是 4,352 字节。此时发起两次读取，合计只有 512 字节。

这里的 4 KiB 是允许跨过的空隙大小。小请求可以只读 256 字节，合并后的范围也能超过 4 KiB。如果范围特别长，调度器还会按 `max_iop_size` 再拆开。分成多次 `take_rows` 调用时，不能期待调度器把几次独立提交的范围重新组合。

减少一次请求值得多读多少字节，取决于设备延迟、带宽和并发度。这个版本给多种云存储后端设置的默认 `block_size` 是 64 KiB。换到对象存储后，应该用实际配置和行号分布重新计算，上表的次数也不代表耗时排名。

## 页初始化与缓存 {#cache}

换回只有 4 字节宽的整数列。为什么定位三个整数，读的字节反而比三条连续向量更多？

`key` 使用 MiniBlock 布局。写入器把整数分组，每个块可以有不同的编码长度。要找行号 4，读取器先解析块目录，再读取覆盖该行的块。行号 5 和 6 也在这个块里。块目录占 16 字节，四个块一共 6,208 字节，本次只需其中的第一个块。

```python
session = lance.Session()
for name, cache in [("A", None), ("B", session), ("C", session)]:
    reader = LanceFileReader(path, columns=["key"], session=cache)
    for trial in (1, 2):
        result, ops, size = measure(lambda: reader.take_rows([4, 5, 6]).to_table())
        assert result["key"].to_pylist() == [1004, 1005, 1006]
        print(name, trial, ops, size, result.nbytes)
```

这里每次都在打开文件之后才开始计数。A 没有传入缓存会话 `Session`。B 和 C 共用同一个 Session，分别打开一次文件。

| 读取器 | 第一次取行 | 第二次取同样的行 |
|---|---|---|
| A | 2 次，1,440 B | 2 次，1,440 B |
| B | 2 次，1,440 B | 1 次，1,424 B |
| C | 2 次，1,440 B | 1 次，1,424 B |

![同一个读取器传入 Session 后，第二次命中块目录缓存，仍需读取 1424 字节的数据块。](cache.excalidraw.svg)

图中橙色的 16 字节在 B 的第二次读取中消失了。蓝色的 1,424 字节仍然存在。这里复用的是页初始化时得到的信息。把 `Session` 留着、换成读取器 C，第一次取行又需要读目录。在这个 API 里，这份缓存的复用范围限于同一个读取器。

页初始化具体需要哪些内容由布局决定。有的 MiniBlock 页还要加载字典或标记列表跨块边界的索引。比较两次请求时，应先分清打开文件的开销、初始化页的开销和持续取数据的开销。这个样本即使目录已经命中，读取 12 字节的结果仍需取回一个块。

## 按需读取宽列 {#late}

如果输入是一组 `key` 值，可以先读窄列找出文件行号，最后才取很宽的向量。这种把部分列的读取推迟到筛选之后的做法叫**延迟物化**。下面用两个文件读取器把过程拆开，方便分别观察。真实查询还可以用索引直接产生候选位置。

```python
keys = LanceFileReader(path, columns=["key"])
vectors = LanceFileReader(path, columns=["vector"])
wanted = {1004, 1006, 1008}

rows = []
start = 0
for batch in keys.read_all(batch_size=512, batch_readahead=2).to_batches():
    rows.extend(start + i for i, key in enumerate(batch.column(0).to_pylist())
                if key in wanted)
    start += batch.num_rows

assert rows == [4, 6, 8]
out, ops, size = measure(lambda: vectors.take_rows(rows).to_table())
assert out.equals(data.select(["vector"]).take(rows))
print(ops, size, out.nbytes)
```

扫描时的 `start` 记录当前批次第一行在文件里的位置。拿到的三个位置按文件顺序递增，可以一次交给 `take_rows`。向量取行阶段只读 1,280 字节。若计算端到端成本，还要加两次打开文件和扫描 `key` 的成本。两次打开是为了把实验分成两个可测量的步骤。

**输出批次和 I/O 请求各有自己的调度。** 读取器根据列和行区间定位页，页调度器准备读取任务，字节到达后由解码任务组装 Arrow 批次。`batch_readahead=2` 允许输出流同时推进最多两个批次任务，并按原顺序交付。底层 I/O 队列另有并发数和未消费字节的预算。下游处理得慢时，队列可以放慢继续读取的速度，这就是背压。

这也解释了什么时候先筛行有用。假设每隔一行就需要一条向量，虽然只命中约一半行，相邻命中之间的空隙都只有 256 字节。在一次覆盖整页的提交里，它们会合成几乎整页的读取。反过来，若只命中靠近开头的三行，就能跳过剩余的大部分向量。评估收益时，除了命中比例，还要看命中的行落在哪些块里、彼此相距多远。

## 源码与延伸阅读

- [Python 文件 API](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/file.py#L100-L188)和 [Rust 绑定](https://github.com/lance-format/lance/blob/v15.0.0/python/src/file.rs#L916-L969)展示了会话、列投影和打开顺序。[行号转换](https://github.com/lance-format/lance/blob/v15.0.0/python/src/file.rs#L1090-L1118)在绑定层完成。
- [尾读范围](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader.rs#L796-L812)和[元数据补读](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader.rs#L1168-L1210)解释了打开文件的开销。另可对照 Rust 的 [ProjectedFileReader](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader.rs#L2498-L2519)。
- [行号转区间](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/decoder.rs#L2531-L2560)、[定宽 FullZip 的范围计算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/fullzip_decode.rs#L542-L589)和 [MiniBlock 的页初始化](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode.rs#L2224-L2260)对应两列不同的处理路径。
- [范围合并与拆分](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-io/src/scheduler.rs#L1537-L1646)、[默认 I/O 参数](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-io/src/object_store.rs#L93-L110)和[调度器计数测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-io/tests/scheduler_io_counters.rs)可用于核对实验口径。
- [批次预读](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader.rs#L466-L477)与 [I/O 队列](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-io/src/scheduler.rs#L143-L170)各自控制在途工作量。Lance 官方的[列式读取器背压设计](https://www.lancedb.com/blog/columnar-file-readers-in-depth-backpressure)解释了两者如何配合。
- [数据页布局](../pages/)展示了两种布局的原始字节。表层的[数据读取路径](../../table/read/)解释了查询如何先找到要读的文件和行。
