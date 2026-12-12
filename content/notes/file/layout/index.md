---
title: 文件的物理布局
description: 拆开一份 719 字节的 Lance 文件，从最后 40 字节找到列和页，再从页内取出一个字符串。对照各段长度，解释文件大小和版本号。
weight: 10
---

本文基于 Lance `v15.0.0`，主例使用文件格式 `2.2`。

有一份图片标签文件，只有 `id` 和 `label` 两列。想取第三张图片的标签，先读哪里？

文件起点的九个字节是 `labels:v1`。这是我们自己放进文件的备注。即使把备注去掉，文件开头也不保证能读到列名。Lance 把查找数据所需的入口放在**文件尾**，写入端可以一边生成数据一边记录位置，等全部写完，才需要知道每段有多长。

下面从两头看同一份文件。先从后往前查出 `label` 在哪里，再从前往后核算 719 个字节都用在了什么地方。

## 实验文件 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。下面直接写一个文件，整个实验不需要表目录、版本清单或数据集服务。在同一 Python 会话中保留临时目录 `root`。

```python
import struct
import tempfile
from pathlib import Path

import pyarrow as pa
from lance.file import LanceFileReader, LanceFileWriter

root = tempfile.TemporaryDirectory()
path = Path(root.name) / "labels.lance"
table = pa.table({
    "id": pa.array([10, 20, 30, 40], type=pa.int32()),
    "label": ["cat", "dog", "owl", "ant"],
})
with LanceFileWriter(path, schema=table.schema, version="2.2") as writer:
    note = writer.add_global_buffer(b"labels:v1")
    writer.write_batch(table)

reader = LanceFileReader(path)
meta = reader.metadata()
raw = path.read_bytes()
assert note == 1 and reader.read_global_buffer(note) == b"labels:v1"
assert meta.num_rows == 4 and meta.schema.names == ["id", "label"]
print(len(raw), raw[:9], raw[-4:])
```

本次输出为 `719 b'labels:v1' b'LANC'`。读取整个小文件是为了随时切片核对。真正打开大文件时可以只取尾部和所需的数据区间。

先认清图中的三个单位。

- **物理列（column）** 有一个从 0 开始的编号。这个例子里的 `id` 和 `label` 分别占物理列 0、1。
- **页（page）** 记录某个物理列中一段数据的编码方式和位置。本例每列各一页。不同列不必在相同行号处分界。
- **缓冲区（buffer）** 是由文件内绝对位置和字节长度确定的一段内容。一页可以有好几个缓冲区，例如一段放块目录，另一段放编码后的值。

![719 字节文件依次包含应用备注、两个数据页的缓冲区、文件描述符、列元数据、两张偏移表和文件尾。](file.excalidraw.svg)

顺着上排读完再看下排。箭头两端表示起始位置和结束位置，右端不包含在内。`64 · 128` 则表示 `id` 页两个缓冲区各自的起点。图中各块的宽度不代表字节数。

## 文件尾 {#footer}

### 固定入口

最后 4 字节 `LANC` 是文件标识。再往前有两个 16 位的版本号。它们让读者知道能不能用手头的解析规则解释其余内容。对本例的普通 V2 文件，最后 **40 字节**组成 Footer。它本身没有列名、类型和行数。

| Footer 内偏移 | 长度 | 字段 | 本例 |
|---:|---:|---|---:|
| 0 | 8 | A，第一份列元数据的起点 | 386 |
| 8 | 8 | B，列元数据偏移表 CMO 的起点 | 615 |
| 16 | 8 | C，全局缓冲区偏移表 GBO 的起点 | 647 |
| 24 | 4 | 全局缓冲区数 | 2 |
| 28 | 4 | 物理列数 | 2 |
| 32 | 2 | 主版本号 | 2 |
| 34 | 2 | 次版本号 | 2 |
| 36 | 4 | 文件标识 | `LANC` |

各整数按小端序保存。Python `struct` 中的 `<` 指定小端序，`Q`、`I`、`H` 分别读取 8、4、2 字节的无符号整数。

```python
footer = struct.Struct("<QQQIIHH4s")
start = len(raw) - footer.size
a, b, c, ng, nc, major, minor, magic = footer.unpack_from(raw, start)
assert footer.size == 40 and magic == b"LANC"
assert (major, minor) == (2, 2)
assert 0 <= a <= b <= c <= start
assert b + nc * 16 == c and c + ng * 16 == start
print(start, a, b, c, ng, nc)
```

这里 `start = 679`。即使只拿到文件尾这 40 字节，也能算出列元数据总共占 `615 - 386 = 229` 字节。两个偏移表的表项都是 16 字节，本例中各有两项，两张表共占 64 字节。两个等式检查的是本次写入器紧密排列的偏移表。

### 两张偏移表

**CMO**（Column Metadata Offset Table）按物理列编号查列元数据。**GBO**（Global Buffer Offset Table）按全局缓冲区编号查整份文件共用的内容。每项都有两个小端序 `u64`，依次代表位置和长度。要直接取第 `i` 项，只需从表起点前进 `16 × i` 字节。

```python
def entries(base, count):
    return [struct.unpack_from("<QQ", raw, base + 16 * i)
            for i in range(count)]

columns = entries(b, nc)
globals_ = entries(c, ng)
print(columns, globals_)
assert globals_ == [(g.position, g.size) for g in meta.global_buffers]
for pos, size in columns:
    assert a <= pos <= pos + size <= b
for i, (pos, size) in enumerate(globals_):
    assert pos + size <= a
    assert raw[pos:pos + size] == reader.read_global_buffer(i)
```

| 要找的内容 | 去哪里读表项 | 表项 `(位置, 长度)` | 实际范围 |
|---|---:|---|---|
| `id` 列元数据 | 615 | `(386, 112)` | `[386, 498)` |
| `label` 列元数据 | 631 | `(498, 117)` | `[498, 615)` |
| 文件描述符 | 647 | `(320, 66)` | `[320, 386)` |
| 备注 | 663 | `(0, 9)` | `[0, 9)` |

最下面两行解释了开头的九个字节。`add_global_buffer` 调用时就写下备注。关闭文件时，写入器才确定最终行数，再把它与 schema 一起写成 **FileDescriptor**（文件描述符）。构造 GBO 时，写入器把描述符插在编号 0，再依次排列用户缓冲区。**编号决定查哪一个表项，表项里的位置决定去哪里读。**

## 列定位 {#lookup}

### 列名与列号

只看 CMO 的第二项，只能得知文件中有一份 117 字节的列元数据。要确定它就是 `label`，还得知道 schema。普通 Lance 文件把 schema 放在 `GBO[0]` 指向的文件描述符里，读者根据字段类型和文件版本推导物理列映射。

这里的两个字段都很简单。假如换成一个有两项子字段的普通 Struct，在 2.2 中它可以对应两个物理列。顶层字段顺序、字段编号和物理列编号有各自的用途，不能通用。

![文件尾沿 GBO 找到四行两列的描述符，沿 CMO 找到列 1 的元数据，再取出 label 页的两个缓冲区。](lookup.excalidraw.svg)

图中 `@ 631` 表示去位置 631 读一个表项。它给出真正的元数据起点 498。右边路径回答列名对应哪个编号，左边路径回答这个编号的数据在哪里。两条路径表达的是信息依赖，实际 I/O 可以一次把两张表都取回来。

### 页描述

列元数据用 Protobuf 编码。它是一种按字段编号保存结构化消息的二进制格式。`ColumnMetadata` 里有整列共用的编码信息和缓冲区，还包含一个 `pages` 列表。每个页描述有几组关键字段。

| 字段 | 读取时的用途 |
|---|---|
| `length`、`priority` | 记录页的逻辑长度和调度优先位置。本例中 `length` 是行数，`priority` 是页起始行号 |
| `buffer_offsets`、`buffer_sizes` | 两个列表按下标配对。位置相对文件开头计算 |
| `encoding` | 说明各段的含义以及如何还原值 |

列级和页级都有缓冲区编号 0，查找时还得带上所属范围。比如字典可以跟某一页一起存放，应用备注则挂在全局表里。文件容器只负责指出位置，具体编号对应何种内容由编码决定。

标准 2.2 写入器把页的编码描述直接嵌在元数据中。容器协议也有 `indirect` 和 `none` 的定义。能解析出位置只解决了寻址问题，读者还必须支持相应的布局和压缩算法。

```python
for name, column in zip(meta.schema.names, meta.columns):
    for i, page in enumerate(column.pages):
        print(name, i, [(buf.position, buf.size) for buf in page.buffers])
page = meta.columns[1].pages[0]
assert "MiniBlockLayout" in page.encoding
assert "Variable" in page.encoding
```

| 列 | 缓冲区 0 | 缓冲区 1 |
|---|---|---|
| `id` | `(64, 4)` | `(128, 24)` |
| `label` | `(192, 4)` | `(256, 40)` |

写入器会对齐数据缓冲区的起点，本例按 64 字节对齐。`label` 的第一段只有 4 字节，到第二段之间还留了 60 字节填充。用相邻起点相减会把填充也读进来。列元数据本身起于 386，显然不满足这种对齐规则。

### 字符串的实际位置

继续把第三个标签 `owl` 从原始字节里取出来。下面的计算**只针对当前样本**。四个值都有效，全在同一个 MiniBlock 中，字符串使用 32 位未压缩偏移。换一组数据，页描述也可能变。

数据缓冲区从 256 开始。这里的块头连同对齐占 8 字节，后面是五个 32 位偏移和四段连续的字符串字节。五个偏移以 264 为基准，首个数为 20，刚好跨过偏移数组本身。

![label 页里五个偏移量指向四个字符串，第三个标签位于文件的 290 到 293 字节区间。](offsets.excalidraw.svg)

图中五个偏移量都相对 264 计算。第三行的行号是 2，取 `offsets[2]` 和 `offsets[3]`，分别为 26 和 29，得到 `[264 + 26, 264 + 29) = [290, 293)`。文件偏移、块内偏移和行号在这里各用了一次。

```python
page = meta.columns[1].pages[0]
data = page.buffers[1]
base = data.position + 8
offsets = struct.unpack_from("<5I", raw, base)
assert offsets == (20, 23, 26, 29, 32)
lo, hi = base + offsets[2], base + offsets[3]
assert hi <= data.position + data.size
value = raw[lo:hi].decode("utf-8")
assert value == reader.read_range(2, 1).to_table()["label"][0].as_py() == "owl"
print(lo, hi, value)
```

实际读文件时，应先依据页布局解析块目录，确定目标块，检查空值和压缩信息后再解释字符串偏移。把上面 `+ 8` 写死在通用读者里，即使换一页也可能读错。

## 文件大小 {#size}

`id` 的两个缓冲区一共 28 字节，`label` 一共 44 字节。加起来才 72 字节，距离 719 还差很多。可以用文件元数据逐项对账。

```python
payload = sum(buf.size for col in meta.columns
              for page in col.pages for buf in page.buffers)
print(payload, meta.num_data_bytes, meta.num_global_buffer_bytes,
      meta.num_column_metadata_bytes)
total = (meta.num_data_bytes + meta.num_global_buffer_bytes
         + meta.num_column_metadata_bytes + 16 * len(meta.global_buffers) + 40)
assert total == writer.size_bytes == path.stat().st_size
```

| 统计项 | 本例的计算 | 字节数 |
|---|---|---:|
| `num_data_bytes` | 386 减去两个全局缓冲区的长度，含 72 字节页内容和 239 字节填充 | 311 |
| `num_global_buffer_bytes` | 描述符 66 加备注 9 | 75 |
| `num_column_metadata_bytes` | 两份列元数据 229 加 CMO 32 | 261 |
| GBO | 两个表项 | 32 |
| Footer | 固定长度 | 40 |
| 合计 | | **719** |

注意统计口径的差别。`num_column_metadata_bytes` 已经包括 CMO，`num_global_buffer_bytes` 却没有包括 GBO。把元数据的三个计数相加，只会得到 647。小样本里对齐和元数据占比很高，用它推算大文件压缩率没有代表性。

## 文件版本 {#versions}

同一版 SDK 可以写出多种文件格式。以下代码用同一张 Arrow 表分别写三个版本，直接打印尾部的两个数字。

```python
for fmt in ("2.0", "2.1", "2.2", "stable"):
    dest = Path(root.name) / f"labels-{fmt}.lance"
    with LanceFileWriter(dest, schema=table.schema, version=fmt) as out:
        out.write_batch(table)
    print(fmt, struct.unpack("<HH4s", dest.read_bytes()[-8:]))
    assert LanceFileReader(dest).read_all().to_table().equals(table)
```

| 本版写入参数 | 标准文件尾 | 影响 |
|---|---|---|
| `2.0` | `(0, 3)` | V2 容器配早期数组编码。另一些嵌入式写入路径会保存 `(2, 0)`，读取时都映射到 2.0 |
| `2.1` | `(2, 1)` | 使用结构编码，嵌套列的映射和解码规则发生变化 |
| `2.2`、`stable` | `(2, 2)` | 本版默认，支持 Map 等更丰富的嵌套类型 |
| `2.3`、`next` | `(2, 3)` | 本版仍属实验格式，不能假定不同构建之间兼容 |

`0.3` 是历史编码约定。若只检查主版本是否等于 2，就会拒绝本来能读的 2.0 文件。反过来，看到 `LANC` 也不足以证明自己能解码旧版文件。早期 V1 的尾部数字有单独的分派逻辑，不能套用这里的 V2 偏移表。

混合部署还要看数据形态。举例说，`FixedSizeList` 每一行都有列表，但所有子元素都为空，这种输入曾触发一项编码修复。官方兼容性说明指出，从 Lance `11.1.0` 开始，新写的这种文件要求读者也至少达到 `11.1.0`。只比较两个文件的次版本号，会漏掉这种差异。

## 源码与延伸阅读

- [容器和页描述定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/file2.proto)、[文件描述符](https://github.com/lance-format/lance/blob/v15.0.0/protos/file.proto#L9-L24)分别给出了如何找字节和解释 schema 的约定。
- [全局缓冲区顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/writer/structural.rs#L291-L312)、[2.2 写入收尾](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/versions/v2_2/writer.rs#L157-L191)和[读取时的字节统计](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader.rs#L1251-L1261)可以逐项对照上面的数字。
- [版本选择](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/version.rs#L44-L51)、[尾部数字与实际版本的映射](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/version.rs#L254-L286)和[兼容性说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/file/versioning.md)记录了版本差异。
- 继续拆页内字节，可以看[数据页布局](../pages/)。一个表版本怎样引用多个这样的文件，见[表快照的存储结构](../../table/layout/)。
