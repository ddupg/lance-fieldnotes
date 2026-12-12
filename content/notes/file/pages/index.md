---
title: 数据页布局
description: 从文件中取出一页的原始字节，算出一个浮点数、一行跨块列表和一段变长字符串的位置，理解 Lance 选择 MiniBlock 或 FullZip 的依据。
weight: 40
---

本文基于 Lance `v15.0.0`，实验使用文件格式 `2.2`，另有一组 `2.1` 的对照。

给定页内行号 1025，想读出一个 `float32`。每个数占 4 字节，跳过 `1025 × 4` 字节就能找到吗？下面写出的文件里，这个数的位置比预期晚了 **16 字节**。换成一列 64 维向量，反倒可以直接用行号乘以每行字节数。

两种数据都能按固定宽度排列，差别出在页内用什么单位组织它们。Lance 官方的[结构编码设计](https://www.lancedb.com/blog/columnar-file-readers-in-depth-structural-encoding)介绍了这两种布局的取舍。

| 布局 | 一次定位到什么 | 适用情形 |
|---|---|---|
| [MiniBlock](#miniblock) | 一块相邻的值 | 小整数、短字符串等，许多值可以放在一起压缩 |
| [FullZip](#fullzip) | 一行的字节范围 | 较宽的向量、长文本等，读一行时想少带上相邻值 |

[一行列表跨过两个块](#lists)时，还要把行号换成块的范围。想知道自己的列走了哪条路径，可以直接看[布局选择](#choice)的对照实验。

## 单页实验 {#example}

数据页（page）描述一个物理列中的一段行。页元数据给出布局和一组 buffer 的位置。每个 **buffer** 都是文件里一段连续的字节，编号从 0 开始。Buffer 0 装什么由这页的布局决定。

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。先运行下面这段初始化代码，保留 `root`，然后任选一节实验。每次写入一列 `v`，只生成一页，文件内行号和页内行号都从 0 开始。实验使用默认的分块参数。

```python
import struct
import tempfile
from pathlib import Path

import pyarrow as pa
from lance.file import LanceFileReader, LanceFileWriter

root = tempfile.TemporaryDirectory()

def write_page(name, array, *, version="2.2", layout=None, plain=False):
    path = Path(root.name) / f"{name}.lance"
    options = {}
    if layout:
        options["lance-encoding:structural-encoding"] = layout
    if plain:
        options["lance-encoding:compression"] = "none"
    schema = pa.schema([pa.field("v", array.type, metadata=options)])
    with LanceFileWriter(path, schema=schema, version=version) as writer:
        writer.write_batch(pa.RecordBatch.from_arrays([array], schema=schema))

    reader = LanceFileReader(path)
    pages = reader.metadata().columns[0].pages
    assert len(pages) == 1
    page = pages[0]
    raw = path.read_bytes()
    buffers = [raw[b.position:b.position + b.size] for b in page.buffers]
    return reader, page, buffers
```

`page.encoding` 可以打印出布局的调试信息。`page.buffers` 里的 `position` 是相对**文件开头**的字节偏移。示例把小文件整个读进来，按这个偏移和 `size` 切片，后面的手算全部相对**各自 buffer 的开头**。实际做点查时直接用 `reader.take_rows(...)` 即可。

## MiniBlock {#miniblock}

### 块目录

写入 1028 个数，值都等于自己的行号。把这个定长列的 `compression` 显式设成 `none`，让写入器按原始 32 位浮点数存值，方便手算。先看存放这些数还需要哪些字节。

```python
values = pa.array(range(1028), type=pa.float32())
reader, page, buffers = write_page("scores", values, plain=True)
print(page.encoding)
assert "MiniBlockLayout" in page.encoding
assert "has_large_chunk: true" in page.encoding
directory, data = buffers
print([(b.position, b.size) for b in page.buffers])
print(directory.hex(" "))
```

本次输出中，Buffer 0 从文件偏移 0 开始，长 8 字节。Buffer 1 从文件偏移 64 开始，长 4128 字节。前者是块目录，后者存放首尾相接的块（chunk）。两个 buffer 之间的空隙来自外层对齐，不算进任何一个块。

![Buffer 0 的两个目录项指向 Buffer 1 中的两个块，行号 1025 在第二个块内的第二个值。](mini.excalidraw.svg)

图里的 `0x200A` 和 `0x0020` 来自目录的 8 个字节 `0a 20 00 00 20 00 00 00`。这页的 `has_large_chunk` 为真，按小端序每 4 字节读一个无符号整数。每个目录项同时记录两个量。

- 高位存放块长，以 8 字节为单位，写入时减过 1。读出来的块长为 `((word >> 4) + 1) × 8`，包含块头和填充。
- 低 4 位是值个数的以 2 为底的对数。对于非末块，`0xA` 表示 `2¹⁰ = 1024` 个值。末块允许填 0，用页里的 `num_items` 减去前面所有块的值个数。恰好写满的末块也可以保留实际对数。

| 目录项 | 块长计算 | 值个数 | 在 Buffer 1 里的区间 |
|---|---|---:|---|
| `0x200A` | `(512 + 1) × 8 = 4104` | 1024 | `[0, 4104)` |
| `0x0020` | `(2 + 1) × 8 = 24` | 4 | `[4104, 4128)` |

这样已经能把 1025 定位到块 1。读者可以在初始化时把块长累加成每块的起始位置，之后跳过整个块 0。这里能按值个数统计行数，是因为这个浮点数列的每一行恰好对应一个值。

### 块头与对齐

每个块的开头先存一份长度表。下面两个小字母常出现在源码里。`rep` 是 repetition level，记录列表的分界。`def` 是 definition level，用来区分正常值、空值等状态。这一列没有列表，也没有空值，两种层级数据都省掉了。

```python
word0, word1 = struct.unpack("<II", directory)
start = ((word0 >> 4) + 1) * 8
assert start == 4104
assert start + ((word1 >> 4) + 1) * 8 == len(data)
print(data[start:start + 8].hex(" "))
num_levels, value_bytes = struct.unpack_from("<HI", data, start)
assert (num_levels, value_bytes) == (0, 16)

offset = start + 8 + (1025 - 1024) * 4
assert offset == 4116
assert struct.unpack_from("<f", data, offset)[0] == 1025.0
assert reader.take_rows([1025]).to_table()["v"].to_pylist() == [1025.0]
```

这 8 个字节是 `00 00 10 00 00 00 fe fe`。开头的 `00 00` 记录层级条目数 0，后面 4 字节记录值区长度 16，末尾两个字节补齐块头。`16 ÷ 4 = 4`，刚好放得下最后四个浮点数。

**相对 Buffer 1 的偏移是 4116，文件内偏移是 64 + 4116 = 4180。** 开头估算的 `1025 × 4 = 4100` 只算了数值本身，少算了块 0 和块 1 各 8 字节的块头。若改用按块压缩的整数，找到了块也未必能乘出其中一个值的位置，还要按该块的压缩方式解码。

更一般的块头按下表排列，读长度前要先看页元数据。

| 依次出现的字段 | 何时出现 | 2.2 这条写入路径的宽度 |
|---|---|---:|
| `num_levels` | 总是出现，无层级数据时写 0 | 2 字节 |
| rep 数据长度 | 页描述含 `rep_compression` | 2 字节 |
| def 数据长度 | 页描述含 `def_compression` | 2 字节 |
| 每个值缓冲区的长度 | 共 `num_buffers` 个，只数值数据 | 每个 4 字节 |
| 块头填充 | 把下一段起点补齐到 8 字节边界 | 0 到 7 字节 |

后面按 rep、def、值缓冲区的顺序存放实际内容，省掉不存在的段，每段末尾再补齐到 8 字节边界。长度表里各段的长度都不含填充。`num_buffers` 来自 `MiniBlockLayout`，无须从块头第一个字节推断。这个细节在[格式说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/file/encoding.md#buffer-1-mini-blocks)中仍沿用旧描述，解析此版本时可对照[实际写入顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L512-L590)和[读端拆块逻辑](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode.rs#L799-L879)。

### 块大小与版本

本例中完整的一块只有 1024 个值。虽然 `LANCE_MINIBLOCK_MAX_VALUES` 默认上限是 4096 个值，[Flat 编码的分块算法](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/physical/value.rs#L30-L105)还会按 2 的幂尝试增大块，要求值区小于 `8 × 1024 - 6` 字节。1024 个浮点数占 4096 字节，再翻倍就要 8192 字节，已经超过这个预算。其他压缩器可以有自己的分块规则。

把同一列再写成 2.1，比较块目录和块头。

```python
_, old, (old_directory, old_data) = write_page(
    "scores21", values, version="2.1", plain=True
)
assert "has_large_chunk: false" in old.encoding
assert struct.unpack("<HH", old_directory) == (word0, word1)
assert struct.unpack_from("<HH", old_data, start) == (0, 16)
```

| 项目 | 2.1 写入器 | 2.2 写入器 |
|---|---:|---:|
| 每块一个目录项 | 2 字节 | 4 字节 |
| 块头中的每个值缓冲区长度 | 2 字节 | 4 字节 |
| 块头中的 `num_levels` 和 rep、def 长度 | 各 2 字节 | 各 2 字节 |
| 这个例子的块目录大小 | 4 字节 | 8 字节 |

两页的块 1 同样从 4104 开始，因为两种块头都补齐成了 8 字节。`has_large_chunk` 说明用哪一种宽度解析，哪怕这页只有两个小块也能为真。根据块的实际大小猜目录宽度，会把 2.2 的第一个目录项错读成两个 2.1 的目录项。

源码可对照 [2.1 的 `dense_u16`](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/versions/v2_1/mod.rs#L125-L133)、[2.2 的 `dense_u32`](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/versions/v2_2/mod.rs#L121-L131)、[写入块目录](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L591-L625)和[末块计数与块长校验](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode.rs#L2037-L2182)。

## 跨块列表 {#lists}

把一列换成三行 `List<UInt16>`。第一行有 1020 项，第二行有 8 项，第三行有 3 项。页描述里的 `num_items` 能告诉读者这一页总共有 1031 个整数，块目录能确定每块有多少个整数。两者加起来仍然无法确定这些整数各自属于哪一行。

```python
lists = pa.array(
    [list(range(1020)), list(range(8)), [8, 9, 10]],
    type=pa.list_(pa.uint16()),
)
reader, page, buffers = write_page("lists", lists)
assert "repetition_index_depth: 1" in page.encoding
assert "num_items: 1031" in page.encoding
directory, data, rep_index = buffers
first, last = struct.unpack("<II", directory)
assert 1 << (first & 15) == 1024
assert list(struct.iter_unpack("<QQ", rep_index)) == [(1, 4), (2, 0)]
assert reader.take_rows([1]).to_table()["v"].to_pylist() == [list(range(8))]
```

这里有个额外的 buffer，叫 **repetition index**，记录每个块和顶层行的对应关系。本例没有字典，所以索引放在 Buffer 2。若页使用共享字典，字典占用 Buffer 2，索引就移到 Buffer 3。

![块 0 容纳完整的行 0 和行 1 的前四项，块 1 容纳行 1 的后四项和行 2。](list-blocks.excalidraw.svg)

图中行 1 被切成两半。索引深度为 1，每块有两个 `u64`，第一个记有多少顶层行**在这个块内结束**，第二个记最后一行结束后还剩下多少个未完成行的层级条目。本例恰好每个整数对应一个条目。

| 块 | 索引 | 解释 |
|---|---|---|
| 0 | `(1, 4)` | 行 0 结束，行 1 开始，留下 `[0, 1, 2, 3]` |
| 1 | `(2, 0)` | 行 1 和行 2 在这里结束，没有跨到下一块的内容 |

按第一项累计，读者知道行 1 在块 1 里结束。再看块 0 的第二项为 4，就知道还要向前取一段。读出两个块后，用块里的 rep 数据找行边界，取出 `[0, 1, 2, 3]` 和 `[4, 5, 6, 7]` 并拼起来。若只读行 2，它在块 1 内就已完整。

这里的分工很重要。先通过 repetition index 判断**去读哪些块**，拿到块以后才能用 rep 数据确定**块内的具体分界**。如果只有 rep 数据，读者要想定位一行，就得先读很多还不知道是否需要的块。

源码可对照[索引计数和边界修正](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L686-L730)以及[字典和索引的存放顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L1200-L1266)。

## FullZip {#fullzip}

### 定长向量

每行换成 64 个 `float32` 组成的向量。一个向量就占 256 字节，4 KiB 只能容纳 16 行。若按块取一个向量，可能会顺带读进另外 15 个。FullZip 把一个值和解释它所需的结构信息排在一起，允许读者按行确定字节范围。

```python
vectors = pa.array(
    [list(range(i, i + 64)) for i in (0, 64, 128)],
    type=pa.list_(pa.float32(), 64),
)
reader, page, (data,) = write_page("vectors", vectors)
assert "FullZipLayout" in page.encoding
assert len(data) == 3 * 256
row = struct.unpack_from("<64f", data, 2 * 256)
assert row[0] == 128.0 and row[-1] == 191.0
assert reader.take_rows([2]).to_table()["v"][0].as_py() == list(row)
```

这三行都是定长的，没有空值，也没有可变长度的列表。页描述中 `bits_rep` 和 `bits_def` 都为 0，`BitsPerValue` 为 2048。Buffer 0 里只存向量本身，没有额外的块头。直接计算 `[2 × 256, 3 × 256)` 就得到行 2 的区间。

### 控制字

可空列还需要告诉读者哪些值为空。FullZip 把列表边界（rep）和空值状态（def）合成一个**控制字**，紧挨着对应的数据写入。两者都有时，低位放 def，高位放 rep。页描述给出各占多少位，控制字占用 0、1、2 或 4 字节。

用三行短整数就能看清这个结构。这里指定 `layout="fullzip"`，让它和向量用同一种页布局。

```python
numbers = pa.array([3, None, 5], type=pa.int32())
reader, page, (data,) = write_page("numbers", numbers, layout="fullzip")
assert len(data) == 15
assert data[0::5] == bytes([0, 1, 0])
assert struct.unpack_from("<i", data, 11)[0] == 5
assert reader.read_all().to_table()["v"].to_pylist() == [3, None, 5]
```

本例每行一个控制字节和一个 4 字节槽位，步长固定为 5。即使行 1 的控制字是 1，表示这一行是 `NULL`，它仍然占着槽位。读者忽略这 4 个字节的内容，下一行仍从 `2 × 5 = 10` 开始。若按“空值只占控制字”去解析这里的定长整数，就会从错误的位置读出行 2。

### 变长字符串

写入 `["ab", NULL, "", "cde"]`，同样显式选择 FullZip。字符串长度各不相同。即使知道行号和控制字的宽度，也不能再用固定步长算出起点。

```python
strings = pa.array(["ab", None, "", "cde"])
reader, page, (data, index) = write_page("text", strings, layout="fullzip")
print(data.hex(" "))
assert list(index) == [0, 7, 8, 13, 21]
assert data[index[1]:index[2]] == b"\x01"
assert data[index[2]:index[3]] == b"\x00" * 5
assert reader.take_rows([1, 2]).to_table()["v"].to_pylist() == [None, ""]
```

![FullZip 用五个偏移划出四行，NULL 占一个字节，空串占五个字节。](fullzip.excalidraw.svg)

图里的 8 和 13 是空串的两个端点。Buffer 1 也叫 repetition index，在 FullZip 中它记录的是 **Buffer 0 里的行起始偏移**，最后还多写一个结束偏移。四行对应五个数，最后的 21 等于整个数据区的长度。

| 行号 | 字节区间 | 控制字 | 长度字段 | 字符串内容 |
|---|---|---|---|---|
| 0 | `[0, 7)` | 0 | 4 字节，值为 2 | `ab` |
| 1 | `[7, 8)` | 1 | 无 | `NULL` |
| 2 | `[8, 13)` | 0 | 4 字节，值为 0 | 空串 |
| 3 | `[13, 21)` | 0 | 4 字节，值为 3 | `cde` |

在这条变长路径上，`NULL` 只留下一个控制字。空串仍是有效值，必须写出长度 0。字符串的长度字段宽度由 `bits_per_offset` 决定，这里是 32 位。Buffer 1 里的偏移另行选择 1、2、4 或 8 字节宽度。这个例子偏移最大只有 21，一个字节就够。读端用偏移表的字节数除以行数加一，得到 `5 ÷ (4 + 1) = 1`。

有重复层级的列表即使元素定长，每行的元素个数也可能不同。FullZip 同样可以用偏移对找出整行的字节，再解析行内的控制字。

### 随机读取与扫描

要随机取区间 `[i, j)`，读者用 `index[i]` 和 `index[j]` 定位数据区的两个端点。没有缓存时要先取偏移，再发出依赖这些偏移的数据请求。若已缓存偏移表，可以直接请求数据。若读取范围覆盖整页，读者已知整个数据区的位置和长度，调度读取时也可以跳过端点查找。

这两步描述了数据依赖。底层对象存储实际发出了多少次请求，还要看预读、缓存和相邻范围的合并情况。

源码可对照[控制字组合](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/repdef.rs#L2520-L2534)、[定长值写入](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L1269-L1338)、[变长值写入](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L1344-L1438)、[偏移宽度计算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/fullzip_decode.rs#L179-L215)和[读取调度](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/fullzip_decode.rs#L447-L584)。

## 布局选择 {#choice}

### 256 字节分界

给定一个字符串列，怎样判断写入器给它选了什么布局？准备两组各三行的数据，前两行都很短，只给第三行多加一个字符。所有字符都用 ASCII，使字符数等于 UTF-8 字节数。

```python
for n, expected in [(255, "MiniBlockLayout"), (256, "FullZipLayout")]:
    text = pa.array(["a", "b", "c" * n])
    reader, page, buffers = write_page(f"width-{n}", text)
    assert expected in page.encoding
    print(n, expected, [len(buf) for buf in buffers])
    assert reader.read_all().to_table()["v"].to_pylist() == text.to_pylist()
```

| 最长值 | 平均长度 | 布局 | Buffer 0 | Buffer 1 |
|---|---:|---|---|---|
| 255 字节 | 约 85.7 字节 | MiniBlock | 4 字节块目录 | 288 字节块数据 |
| 256 字节 | 86 字节 | FullZip | 270 字节数据 | 8 字节偏移表 |

平均长度都不到 100 字节，第二页仍然选了 FullZip。在常规选择路径里，写入器检查当前数据块的 `Stat::MaxLength`。最大值长度**小于 256 字节**才算窄，达到 256 就转向 FullZip。只要出现一个特别长的值，这页就可能和相邻的同类型页使用不同布局。

再核对第二页的大小。三个值合计 `1 + 1 + 256 = 258` 字节，每个值加 4 字节长度，没有控制字，合计 270 字节。偏移是 `[0, 5, 10, 270]`，最后一个数超过了单字节的上限 255，所以 4 个偏移占用 8 字节。

### 选择顺序

`256` 是这一版写入器的经验分界。其他合法的布局也能存下相同的数据。判断选择结果时还得看更早的分支。

| 条件 | 2.2 写入器的处理 |
|---|---|
| 符合常量编码条件，或整页只有空值 | 尝试 `ConstantLayout`，数据区可能为空 |
| 打包到同一物理列的 struct 含变长子字段 | 走 FullZip |
| 已有字典或成功构建了页字典 | 以 MiniBlock 存字典下标，另存字典值 |
| 进入普通路径，字段指定了 `lance-encoding:structural-encoding` | 按 `miniblock` 或 `fullzip` 选择，还需编码器支持 |
| 进入普通路径且未指定布局 | 按最大值长度作选择 |

这张表列的是常见分支。若一行包含大量嵌套结构，写入器还要检查层级信息能否放入块头表达的范围。结构信息过多时可以先拆页。单行就超出预算时，某些类型可以改用 FullZip，显式要求 MiniBlock 则可能报错。

源码可对照[宽度判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L386-L429)、[单行超出层级预算的处理](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L2330-L2414)以及[打包、字典与常规路径的先后顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L2416-L2523)。

### 同一列的读取范围

把同样的 1028 个浮点数分别写成两种布局，保持值本身都占 4 字节。分别点查行号 512 和 1025，前者在完整块中间，后者落在只有四个值的末块。

```python
values = pa.array(range(1028), type=pa.float32())
for layout in ("miniblock", "fullzip"):
    reader, page, buffers = write_page(layout, values, layout=layout, plain=True)
    print(layout, [len(buf) for buf in buffers])
    for row in (512, 1025):
        assert reader.take_rows([row]).to_table()["v"][0].as_py() == row
```

MiniBlock 两个 buffer 的大小分别是 8 和 4128 字节，FullZip 只有一段 4112 字节的数据。两份文件的页数据合计只差 24 字节。根据[按块调度](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/miniblock_decode.rs#L2320-L2367)和[定长行调度](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/fullzip_decode.rs#L542-L578)的规则，假设块目录已就绪，只计算这次要取的值所在的数据范围，就会看到更大的差别。

| 单次请求 | MiniBlock 需要的块 | FullZip 需要的字节 |
|---|---|---|
| 行 512 | 块 0，4104 字节 | `[2048, 2052)`，4 字节 |
| 行 1025 | 块 1，24 字节 | `[4100, 4104)`，4 字节 |
| 连续读取行 0 到 1023 | 块 0，4104 字节 | `[0, 4096)`，4096 字节 |

前两次都只取一个数，MiniBlock 读到多少额外字节却取决于它落在哪个块。换成连续读取，块 0 的 1024 个值刚好全用上，只多出 8 字节块头。如果数据适合跨值压缩，实际要取的块还可能更小。比较两种布局时，可以先用上面的办法估算逻辑读取范围，再测真实负载下的请求次数、传输字节数和解码时间。

## 其他布局与版本边界 {#special}

### 常量页

如果整页只有数字 7，保存一次 7 和这页有多少行就够了。再把这个例子换成全空的整数列，连这一个数字都可以省掉。换成列表时，没有任何非空整数仍可能需要两个 buffer。

```python
tests = {
    "seven": pa.array([7, 7, 7], type=pa.int32()),
    "nulls": pa.array([None] * 3, type=pa.int32()),
    "nested": pa.array([[None], [], None], type=pa.list_(pa.int32())),
}
for name, array in tests.items():
    reader, page, buffers = write_page(name, array)
    assert "ConstantLayout" in page.encoding
    print(name, [len(buf) for buf in buffers])
    assert reader.read_all().to_table()["v"].to_pylist() == array.to_pylist()
```

| 输入 | 页内 buffer 大小 | 还原三行的依据 |
|---|---|---|
| `[7, 7, 7]` | `[]` | `inline_value` 存一次 7 的四字节表示 |
| `[NULL, NULL, NULL]` | `[]` | 全空页不带标量，按行数生成三个空值 |
| `[[NULL], [], NULL]` | `[6, 6]` | rep 记录行边界，def 区分含一个空元素的列表、空列表和缺失的列表 |

这里的空数组 `[]` 表示没有页数据 buffer，页元数据仍在文件里。不能内联的常量还可以放在独立的值缓冲区。2.1 已有表示全空页的 AllNull 语义，2.2 把这个位置推广成 `ConstantLayout`，能表示符合条件的非空常量。用当前版本读 2.1 的全空页，也可能看到调试信息中的 `ConstantLayout` 名称。

### Blob 描述符

一个几兆字节的视频片段可以只在当前列里留下定位信息，按需再读视频本身。旧版 `BlobLayout` 用内层布局编码 `position` 和 `size`。[Blob v2](../../table/blob/) 则把 `kind`、`position`、`size`、`blob_id` 和 `blob_uri` 五个字段打包到一个物理列。检查页大小时，需要区分描述符和它指向的内容。外部视频的几兆字节不会出现在描述符页的大小里。

### PlanarLayout（实验性）

文件格式 2.3 在 Lance `v15.0.0` 中仍是实验版本。它用 `PlanarLayout` 描述一页，把定位分成两步。`StructuralPlane` 将行映射到叶子值的位置，`ValuePlane` 再把这些位置映射成字节。因此同一种按块存值的方式可以配合不同的结构表示。实验版本之间也可能不兼容。解析 2.2 文件时，应继续按前面展示的 `PageLayout` 和各自的 buffer 规则读。

格式定义可对照 [2.1 和 2.2 的页描述](https://github.com/lance-format/lance/blob/v15.0.0/protos/encodings_v2_1.proto#L79-L225)、[常量页的缓冲区顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/constant.rs#L29-L74)、[Blob v2 的物理字段](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/blob.md#data-file-schema)和 [2.3 的双层描述](https://github.com/lance-format/lance/blob/v15.0.0/protos/encodings_v2_3.proto#L7-L44)。
