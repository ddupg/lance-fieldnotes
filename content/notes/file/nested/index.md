---
title: 嵌套数据的结构编码
description: 拆开一个只有五行的 List 页面，直接读出列表边界和空值的编码，从四个元素槽还原五行数据，再看这套规则怎样用于结构体、向量和 Map。
weight: 30
---

本文基于 Lance `v15.0.0`，主体实验使用文件格式 `2.2`。

一列 `scores` 记录每次测验的各项得分。`[]` 表示没有评分项，`NULL` 表示整次测验的数据缺失，`[NULL]` 表示有一个评分项但不知道分数。只看有效分数，这三行都找不到数字。按行取数据时，却必须把它们原样区分开。

一行从哪里开始、数组在哪一层为空，都属于数据的结构。Lance 的**结构编码**（structural encoding）让读者在读取最内层的数值时，也能找回包住这些值的列表和结构体。本篇从[一层列表](#levels)开始，实际读出文件里的编码，再看[多层列表](#boundaries)、[结构体](#struct)、[固定长度列表](#fixed)和 [Map](#map)。

## 示例准备 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。每个实验都写一个独立的 `.lance` 文件。先运行这一段，保留临时目录 `root`，再从感兴趣的二级标题开始。

```python
import struct
import tempfile
from pathlib import Path

import pyarrow as pa
from lance.file import LanceFileReader, LanceFileWriter

root = tempfile.TemporaryDirectory()

def save(table, version="2.2"):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "sample.lance"
    with LanceFileWriter(path, schema=table.schema, version=version) as writer:
        writer.write_batch(table)
    return path, LanceFileReader(path)

def mini_block(path, reader, column=0):
    page = reader.metadata().columns[column].pages[0]
    assert "MiniBlockLayout" in page.encoding
    assert "has_large_chunk: true" in page.encoding
    buf = page.buffers[1]
    with path.open("rb") as f:
        f.seek(buf.position)
        return f.read(buf.size)
```

`save()` 返回文件路径和读者。`reader.metadata().columns` 列出文件里实际写出的**物理列**。一个 Arrow 字段可能对应多个物理列，每列又可以分成多页。页的编码说明在 `page.encoding` 里，`page.buffers` 给出每段字节在文件中的位置和长度。

这里需要直接看字节的例子都很小，第一页只有一个 mini-block（可单独解码的小块）。`mini_block()` 取的是这页存块数据的整段缓冲区。下面的字节位置只适用于各自的例子。多个块、其他压缩方式或其他文件版本都可能改变位置。

## 列表的结构信息 {#levels}

### Arrow 的偏移和有效性

```python
scores = pa.array([[7, 8], [], None, [None], [9]], type=pa.list_(pa.int32()))
assert scores.offsets.to_pylist() == [0, 2, 2, 2, 3, 4]
assert scores.is_valid().to_pylist() == [True, True, False, True, True]
assert scores.values.to_pylist() == [7, 8, None, 9]
```

Arrow 把五行的元素连起来，得到四个**元素槽**，也就是子数组里的四个位置。列表的 `offsets`（偏移数组）指出每行在子数组中占用的区间。第 `i` 行从 `offsets[i]` 开始，到 `offsets[i+1]` 之前结束。每层还有自己的有效性位图（validity），记录该层的哪些位置为 NULL。下表中的行号和偏移都从 0 开始。

| 行号 | 列表有效 | 元素区间 | 元素槽数 | 结果 |
|---:|---|---|---:|---|
| 0 | 是 | `[0, 2)` | 2 | `[7, 8]` |
| 1 | 是 | `[2, 2)` | 0 | `[]` |
| 2 | 否 | `[2, 2)` | 0 | `NULL` |
| 3 | 是 | `[2, 3)` | 1 | `[NULL]` |
| 4 | 是 | `[3, 4)` | 1 | `[9]` |

行 1 和行 2 的偏移完全相同，只有列表的有效性不同。行 3 的列表有效，里面那个元素的有效性却为假。如果只把列表长度和有效分数存下来，已经无法还原原始记录。

Arrow 还允许无效列表的起止偏移不同，里面可能留着被遮住的元素。Lance 写入时会[把这类列表的长度归零](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/repdef.rs#L1632-L1693)，并[去掉被遮住的元素](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/list.rs#L45-L82)。因此读回的逻辑值相同，底层缓冲区也可能与原输入不同。

### 物理列

把这五行分别写成三种文件格式。版本号由 `save()` 传给文件写入器，三个实验用同一个 Python 包。

```python
table = pa.table({"scores": scores})
for version in ("2.0", "2.1", "2.2"):
    path, reader = save(table, version)
    print(version, len(reader.metadata().columns))
    assert reader.read_all().to_table().equals(table)
    assert reader.take_rows([1, 2, 3]).to_table()["scores"].to_pylist() == [
        [], None, [None]
    ]
```

2.0 写出两个物理列，一个记录列表结构，一个存元素。2.1 和 2.2 都只有一个物理列。它们把列表边界、列表有效性和元素有效性转成两组层级数字，一起交给存 Int32 的列。沿着字段树往下走，最内层实际保存数据的字段叫作**叶子字段**，本例的叶子就是 `scores.item`。

这样组织的直接好处是，取出一段元素时可以同时拿到还原列表所需的结构信息。读取端还要定位页面和块，必要时也要读索引。一个物理列并不保证一次存储请求就能取完一行。

### 重复层级与定义层级

**重复层级（repetition level，记作 `rep`）** 标记哪些位置开始了新的列表。这里仅有一层列表，开头写 1，后续元素写 0。即使整行没有元素，也要留下一个标记作为这一行的开头。

**定义层级（definition level，记作 `def`）** 说明这一步拿到了一个有效值，还是在哪一层遇到了 NULL 或空列表。Lance 从里向外分配这些数字，0 表示值有效。在本例中，元素层需要一个编号表示元素为 NULL，列表层还需要两个编号分别表示列表为 NULL 和列表为空。

![五行分数对应六组 rep 和 def。空列表和 NULL 列表各有标记，只有四个位置对应元素槽。](levels.excalidraw.svg)

图中的 `—` 表示这里没有元素槽。行 1 的 `def = 3` 和行 2 的 `def = 2` 都只留一个结构标记。行 3 的 `def = 1` 要消耗一个槽，把它还原为 NULL。最后的 9 才能落在正确的位置。

| 这个页面的 `def` | 含义 | 消耗的元素槽 |
|---:|---|---:|
| 0 | 有效分数 | 1 |
| 1 | 元素为 NULL | 1 |
| 2 | 列表为 NULL | 0 |
| 3 | 列表为 `[]` | 0 |

**读另一页时要先看那一页的 `layers`。** 它按从内向外的顺序说明每层占多少个编号。如果本页所有元素都有效，元素层可以不占编号。若同时还有 NULL 列表和空列表，两者就会分别使用 1 和 2。只凭 Arrow schema 中一个字段允许为空，推不出它在某页占了几个编号。

[层级类型定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/encodings_v2_1.proto#L49-L104)中，`RepdefNullableItem` 对应有 NULL 的元素层，`RepdefNullAndEmptyList` 对应两种特殊状态都有的列表层。写入器先统计所需的总层级数，再[从外层向内分配](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/repdef.rs#L1039-L1141)。本页最大值为 3，外层拿走 2、3，内层剩下 1。读过 Parquet 的话，要注意两者的编号方向不同。

### 块内的层级缓冲区

上面循环的最后一次写入使用 2.2。检查实际选中的编码，读出这一小块的头部和数据。

```python
page = reader.metadata().columns[0].pages[0]
print(page.encoding)
block = mini_block(path, reader)
assert struct.unpack_from("<HHHI", block) == (6, 12, 12, 16)
rep = struct.unpack_from("<6H", block, 16)
definition = struct.unpack_from("<6H", block, 32)
slots = struct.unpack_from("<4i", block, 48)
assert rep == (1, 0, 1, 1, 1, 1)
assert definition == (0, 0, 3, 2, 1, 0)
assert (slots[0], slots[1], slots[3]) == (7, 8, 9)
```

页描述里可以看到 `num_items: 4`，对应四个元素槽。`rep` 和 `def` 在这个块里都用 16 位的 `Flat` 编码，即按固定宽度直接存。元素用 32 位的 `Flat`。`<` 指定小端字节序，`H`、`I`、`i` 分别读取 16 位无符号数、32 位无符号数和 32 位有符号数。

| 相对块起点的字节区间 | 内容 | 计算依据 |
|---|---|---|
| `[0, 10)` | 头部 `6, 12, 12, 16` | 6 组标记，后面三段长度分别是 12、12、16 字节 |
| `[16, 28)` | `rep` | 6 × 2 字节 |
| `[32, 44)` | `def` | 6 × 2 字节 |
| `[48, 64)` | 元素槽 | 4 × 4 字节 |

头部的三个 `H` 和一个 `I` 合计 10 字节。这里的 `has_large_chunk: true` 使**值缓冲区长度**占 4 字节，两个层级缓冲区的长度仍各占 2 字节。后面每段都从 8 字节边界开始，所以第一个位置是 16。[块写入代码](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L510-L590)可以逐段对照。空值槽的字节没有业务含义，断言刻意跳过了 `slots[2]`。

### 列表还原

用一个游标指向下一个元素槽。遇到 `rep = 1` 开始一行，遇到 `def = 0` 或 `1` 才移动游标。以下代码只处理上表的四种状态，展示解码的核心步骤。

```python
rows = []
cursor = 0
for r, d in zip(rep, definition):
    if r == 1:
        rows.append(None if d == 2 else [])
    if d in (0, 1):
        rows[-1].append(slots[cursor] if d == 0 else None)
        cursor += 1

assert rows == scores.to_pylist()
assert cursor == 4
assert len(rows) == 5 and len(rep) == 6
```

如果把每一组标记都当成一个元素槽，在行 1 就会误取后面的元素。如果按每个元素槽返回一行，开头的 7 和 8 又会被拆散。**行数、元素槽数、标记组数分别是 5、4、6。** Rust 读者通过 [`unravel_offsets`](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/repdef.rs#L2041-L2168) 直接组装 Arrow 的偏移和有效性。这里得到的偏移仍是 `[0, 2, 2, 2, 3, 4]`。

一个很长的列表可能横跨几个块。按行号取数据时，不能直接拿行号作为块里的元素编号。Mini-block 页的 [repetition index](https://github.com/lance-format/lance/blob/v15.0.0/protos/encodings_v2_1.proto#L106-L121) 记录块与行的对应关系，包括块末跨向下一块的部分。找到相关块后，仍要结合 `rep`、`def` 还原边界。

## 多层列表的边界 {#boundaries}

两次外出测量，每次在不同站点记录若干读数。一行是一趟行程，外层列表里的每一项是一站的读数。光看 `[7, 8, 9, 10, 11, 12]`，不知道哪些读数属于同一站，更不知道在哪儿换了行程。

```python
visits = pa.array(
    [[[7, 8], [9]], [[10], [11, 12]]],
    type=pa.list_(pa.list_(pa.int32())),
)
assert visits.offsets.to_pylist() == [0, 2, 4]
assert visits.values.offsets.to_pylist() == [0, 2, 3, 4, 6]

path, reader = save(pa.table({"visits": visits}))
page = reader.metadata().columns[0].pages[0]
assert "def_compression: None" in page.encoding
block = mini_block(path, reader)
assert struct.unpack_from("<HHI", block) == (6, 12, 24)
assert struct.unpack_from("<6H", block, 8) == (2, 0, 1, 2, 1, 0)
assert reader.read_range(1, 1).to_table()["visits"].to_pylist() == [
    [[10], [11, 12]]
]
```

这里没有空列表或 NULL，`def` 可以整个省掉。头部也随之少了两个字节，`rep` 从偏移 8 开始。`rep` 自己还要区分三个动作。

![两行测量数据分四站，读数 7 和 10 开始新行程，9 和 11 只开始新站点。](boundaries.excalidraw.svg)

图中每遇到 2 就开始新行程，第一站随之开始。遇到 1 就只换站，遇到 0 则往当前站再放一个读数。读到 10 时两层列表同时开始，用较大的 2 便能表示两层边界。

反过来，在六个读数中按 `rep >= 1` 找站点起点，得到 `[0, 2, 3, 4]`，加上读数总数 6，就是内层偏移数组。再看站点序号，`rep = 2` 出现在第 0、2 站，加上站点总数 4，就是外层偏移数组 `[0, 2, 4]`。这里能直接数读数，是因为每个标记都对应一个有效读数。有空列表时，还要结合 `def` 判断这一层是否真的消耗了子元素。

## 结构体的物理列 {#struct}

### 父字段的有效性

`point` 有两个坐标 `x` 和 `y`。行 1 缺失整个坐标点，行 2 只缺失 `x`。假设查询只取 `point.x`，还能分清这两种情况吗？

```python
point_type = pa.struct([("x", pa.int32()), ("y", pa.int32())])
points = pa.array([
    {"x": 1, "y": 4},
    None,
    {"x": None, "y": 6},
    {"x": 2, "y": 7},
], type=point_type)
path, reader = save(pa.table({"point": points}))
assert len(reader.metadata().columns) == 2
projected = LanceFileReader(path, columns=["point.x"]).read_all().to_table()
assert projected["point"].to_pylist() == [{"x": 1}, None, {"x": None}, {"x": 2}]
```

对于含有子字段的普通 Struct，Lance 2.2 分别编码各个子字段。父字段 `point` 自己不占物理列。写入器把父字段的有效性[传给每个子字段](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/struct.rs#L538-L588)。子字段再结合自己的有效性，决定每个位置的 `def`。这里每行固定有一个点的位置，不需要靠 `rep` 区分相邻的点。

| 行号 | `point` | `point.x` 这一页的 `def` | 只取 `point.x` 得到的 `point` |
|---:|---|---:|---|
| 0 | `{x: 1, y: 4}` | 0 | `{x: 1}` |
| 1 | `NULL` | 2 | `NULL` |
| 2 | `{x: NULL, y: 6}` | 1 | `{x: NULL}` |
| 3 | `{x: 2, y: 7}` | 0 | `{x: 2}` |

上表的 `def` 由元素层和父层都占一个编号推得。行 1 到父层已经判定无效，里面的 `x` 即使有一份底层数值也不能再参与判断。这样只读 `x` 所在的物理列，就有足够的信息构造 `point` 的有效性。

### Struct Packing

另一种场景是每次都要取出站名 `name` 和站号 `code`。可以在父字段 `station` 的元数据里设置 `lance-encoding:packed`，把同一行的各个字段打包在一起。下面用两行不含 NULL 的输入，对照物理列数。

```python
station_type = pa.struct([
    pa.field("name", pa.string(), nullable=False),
    pa.field("code", pa.int32(), nullable=False),
])
stations = pa.array([
    {"name": "lake", "code": 11},
    {"name": "hill", "code": 22},
], type=station_type)

for version, packed in [("2.0", False), ("2.1", False),
                        ("2.2", False), ("2.2", True)]:
    meta = {"lance-encoding:packed": "true"} if packed else None
    field = pa.field("station", station_type, metadata=meta)
    table = pa.Table.from_arrays([stations], schema=pa.schema([field]))
    path, reader = save(table, version)
    columns = reader.metadata().columns
    print(version, packed, len(columns))
    assert reader.read_all().to_table().to_pylist() == table.to_pylist()
    if packed:
        assert "VariablePackedStruct" in columns[0].pages[0].encoding
```

![普通 station 结构体把 name 和 code 放到两列，打包后由一个物理列保存每行的站名和站号。](packing.excalidraw.svg)

图中两边都是文件格式 2.2，省略了字符串长度等编码细节。要随机取一整条站点记录，右边只需定位一个物理列。要扫出所有站号，左边可以只读 `code`，右边则无法在列一级绕过站名。选择时看两个字段是否经常一起读。

实验中 2.0 的普通 Struct 占 3 列，父字段和两个子字段各占一列。2.1 和 2.2 的普通 Struct 都占 2 列。最后一次打包只占 1 列，其中 `name` 是变长字段，需要 2.2 的 `VariablePackedStruct`。2.1 的打包只支持定宽子字段。即使在 2.2 中，也不能把任意嵌套结构打包，例如包含可变长度 List 或 Map 的结构体会在[检查子字段时被拒绝](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/compression.rs#L969-L1023)。

## 固定长度列表 {#fixed}

假设每个坐标点固定存两个整数。第 `i` 行占用子数组的 `[2i, 2i + 2)`，即使一整行是 NULL，后续行的起点仍可直接计算。Arrow 把这种类型叫作 `FixedSizeList`。

```python
vectors = pa.array([[1, 2], None, [None, 3]], type=pa.list_(pa.int32(), 2))
path, reader = save(pa.table({"vec": vectors}))
page = reader.metadata().columns[0].pages[0]
assert "FixedSizeList" in page.encoding and "has_validity: true" in page.encoding
assert "rep_compression: None" in page.encoding
assert reader.take_rows([1, 2]).to_table()["vec"].to_pylist() == [None, [None, 3]]
```

这个页面有三行，外层有效性对应 `[1, 0, 1]`。最内层仍有六个整数位置。若把整行 NULL 和两个坐标分别为 NULL 都只表示成两个空的整数，就会丢失第二行是整个向量缺失这一信息。

| 行号 | 外层 `def` | 占用的元素位置 | 内层有效性 | 读出的向量 |
|---:|---:|---|---|---|
| 0 | 0 | 0、1 | 1、1 | `[1, 2]` |
| 1 | 1 | 2、3 | 父层已无效，忽略 | `NULL` |
| 2 | 0 | 4、5 | 0、1 | `[NULL, 3]` |

对于这种基本类型组成的向量，Lance 可以把每个向量当作一项，交给值编码器时展开坐标。`def` 处理外层的缺失，内层元素是否有效另有位图，由 [`FixedSizeList.has_validity`](https://github.com/lance-format/lance/blob/v15.0.0/protos/encodings_v2_1.proto#L429-L434) 标明。这里只有固定长度的一层列表，`rep` 可以省掉。

如果每一行放的是两个带 `x` 和 `y` 字段的点，内部还有一层 Struct。2.2 会[把结构信息传给子编码器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/fixed_size_list.rs#L48-L99)，分别存 `x` 和 `y`，每列每行都要按两个点展开。读取时再按固定维数重组。这种组合在 2.1 尚未启用。

## Map 的键值对 {#map}

Map 的一行可以有任意多个键值对。Arrow 将它组织成一层列表，列表内的每一项是带 `key` 和 `value` 的 Struct。给一条记录写入两个属性，另外三条分别是空属性表、缺失的属性表和属性值为 NULL 的记录。

```python
attrs = pa.array(
    [[("x", 1), ("y", 2)], [], None, [("x", None)]],
    type=pa.map_(pa.string(), pa.int32()),
)
path, reader = save(pa.table({"attrs": attrs}))
assert reader.read_all().to_table()["attrs"].to_pylist() == attrs.to_pylist()
assert len(reader.metadata().columns) == 2

for col in (0, 1):
    block = mini_block(path, reader, col)
    assert struct.unpack_from("<3H", block) == (5, 10, 10)
    print(col, struct.unpack_from("<5H", block, 16),
          struct.unpack_from("<5H", block, 32))
```

这两个小块各有 5 组标记，`rep` 和 `def` 各占 10 字节，按 8 字节对齐后，起点仍分别是 16 和 32。键列和数值列有相同的行边界。把两边实际读到的数字放到一起，就能看出它们的空值编码为什么不同。

| 对应内容 | `("x", 1)` | `("y", 2)` | `[]` | `NULL` | `("x", NULL)` |
|---|---:|---:|---:|---:|---:|
| 两列的 `rep` | 1 | 0 | 1 | 1 | 1 |
| `key` 列的 `def` | 0 | 0 | 2 | 1 | 0 |
| `value` 列的 `def` | 0 | 0 | 3 | 2 | 1 |

键必须非空，键值对本身也都有效，键列直接把 1 分给 NULL 列表，2 分给空列表。数值列需要把 1 留给最后那个 NULL 元素，列表层只能从 2 开始。**即使在同一个 Map 里，也要按各自页面的 `layers` 解释 `def`。** 直接拿两列的 `def` 逐项比较，会错误地把同一行判断成两种状态。

Lance 2.2 的 [Map 编码器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/map.rs#L23-L81) 收集偏移和有效性，把键值对交给 Struct 编码器。读取时[重新构造偏移和 Map 数组](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/map.rs#L192-L224)。当前写入器要求键字段声明为不可空，也[不接受 `keys_sorted=True`](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encoder/structural.rs#L219-L265)。

## 文件版本与兼容性 {#versions}

Lance 官方的 [2.2 设计介绍](https://www.lancedb.com/blog/lance-file-format-2-2-taming-complex-data)用用户标签展示了 Map 的使用场景。为嵌套列选择文件版本时，先看需要保存的结构，再核对所有读取端的能力。下面的 2.0、2.1、2.2 都是文件版本。

| 数据特征 | 本文涉及的版本边界 |
|---|---|
| List 有空列表、NULL 列表或 NULL 元素 | 三个版本都能保存示例。2.0 的列表结构单独占列，2.1 起随叶子列保存 |
| 普通 Struct 整行可以为 NULL | 2.0 无法表示父字段本身的 NULL。`v15.0.0` 写入 2.0 时[遇到这类值会报错](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/array_encoding/strategy.rs#L319-L333)。需要 2.1 或更新版本 |
| 打包的 Struct 包含字符串 | 2.2 支持本文的变长字段示例，仍要满足打包对子类型的限制 |
| Map 或 `FixedSizeList<Struct>` | [2.1 写入器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/versions/v2_1/mod.rs#L94-L114)明确拒绝，[2.2 写入器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/versions/v2_2/mod.rs#L94-L112)启用了相应的编码器 |

还要留意一种只在特定数据上出现的兼容问题。如果固定长度向量的**内层元素全部为 NULL**，Lance `11.1.0` 修复了 FullZip 布局的一处编码问题。新读者可以读取原来有问题的页面，旧读者却无法解码修复后写出的这种页面。混用客户端时，请对照[文件版本说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/file/versioning.md#compatibility-caveats)检查最低读取版本。
