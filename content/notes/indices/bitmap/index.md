---
title: Bitmap
description: 用夜间雨雪照片的筛选条件，拆解 Bitmap 如何按值查找行、组合多个索引和处理 NULL。再把一条位图拆成两个 fragment 的行偏移，算清列里不同值的个数怎样影响索引大小。
weight: 13
---

本文基于 Lance `v15.0.0`。

准备一组夜间驾驶的测试图片，想挑出**晚上拍摄、天气为雨或雪**的照片。图片本身很大，先取照片编号就够了。把标注表缩小到八行，最后一张照片的业务编号是 108。

| 照片 `id` | 天气 `weather` | 光照 `light` |
|---:|---|---|
| 101 | rain | day |
| 102 | sun | day |
| 103 | snow | night |
| 104 | rain | night |
| 105 | NULL | night |
| 106 | snow | day |
| 107 | sun | night |
| 108 | rain | night |

```sql
SELECT id FROM frames
WHERE weather IN ('rain', 'snow') AND light = 'night'
```

先看 105 和 107。它们都是夜景，也都不在结果里。107 有明确的晴天标注，105 没标天气。等查询改成“排除雨天”，两张照片的处理就不一样了。

## 位图上的集合运算 {#sets}

表里每多一张照片，天气和光照往往还是那几个值。可以给每种天气各画一行格子，每格对应一张照片。`rain` 这一行里，属于雨天的照片填 1，其余填 0。这样用一串位记录一个集合，就是**位图**（bitmap）。

给 `weather` 和 `light` 各建一个 Bitmap 索引。现在可以直接取出 `rain`、`snow` 和 `night` 对应的三个集合，先不读照片表的标注列。

![八张照片的位图，雨和雪先取并集，再和夜间取交集，得到 103、104、108。](sets.excalidraw.svg)

沿图中照片 103 的那一列看。它在 `rain` 中为 0，在 `snow` 中为 1。做 **OR** 时，有一个为 1 就进入紫色集合。它在橙色的 `night` 中也为 1，做 **AND** 后仍然保留。106 同样是雪天，却在第二步被排除了。

| 步骤 | 集合中照片的业务编号 |
|---|---|
| `rain` | 101、104、108 |
| `snow` | 103、106 |
| `rain OR snow` | 101、103、104、106、108 |
| `night` | 103、104、105、107、108 |
| 两个条件都成立 | **103、104、108** |

图上每一个 1 都可以还原到具体的行。这一点对组合条件很重要。即使同一批照片里既有下雨的，也有夜间的，两者也未必是同一张照片。位图按位置取交集，只有同时符合两项条件的行才会留下。

### 实际查询计划

这张表的两个索引都覆盖全部八行。`explain_plan()` 的关键部分如下，省略了文件路径和其他参数。

```text
LanceRead: projection=[id], refine_filter=--
  ScalarIndexQuery: query=AND(
    OR([weather = rain]@weather_idx(Bitmap),
       [weather = snow]@weather_idx(Bitmap)),
    [light = night]@light_idx(Bitmap))
```

本例中含两个值的 `IN` 被改写成了两个等值条件的并集。`ScalarIndexQuery` 把两个字段的结果按行地址组合。`LanceRead` 按命中位置取回 `id`。运行时，允许返回的行数上下界 `min_allowed` 和 `max_allowed` 都是 3，`rows_scanned` 也是 3。

这里的精确性是针对这两个索引能回答的条件。假如再加一个没有建索引的 `exposure > 10`，三个行地址仍能缩小范围，但必须再读取这些行的曝光时间。若表后来追加了还没有建索引的照片，还要[扫描未覆盖的部分](../../table/read/#indices)。

## 空值与取反 {#nulls}

把问题改成 `weather <> 'rain'`。直觉上，把第一张图中 `rain` 的 0 和 1 互换就能得到答案。这样算出来有五行，实际查询却只返回四行。

![对等于 rain 取反，三张雨天照片被排除，晴天或雪天的四张照片保留，缺失天气的 105 依然是未知。](nulls.excalidraw.svg)

**位图里的 0 只表示不在这个集合里。** 105 不在雨天集合里，也不在晴天或雪天集合里。它有自己所属的 `NULL` 集合。SQL 将“未知天气是否等于雨天”算为未知，对未知取反仍是未知。`WHERE` 只接收结果为真的行。

Lance 用 `NullableRowAddrSet` 区分条件成立的行和结果为未知的行。这里的等值查询能给出雨天集合和空值集合。在这八行里，`<> 'rain'` 等价于从全部行里同时扣掉这两个集合。

| 条件 | 返回的照片 `id` |
|---|---|
| `weather IS NULL` | 105 |
| `weather <> 'rain'` | 102、103、106、107 |
| `weather NOT IN ('rain', 'snow')` | 102、107 |
| `weather <> 'rain' OR weather IS NULL` | 102、103、105、106、107 |

最后一行明确要求把没有标天气的照片也留下来。这是业务上“排除已知的雨天”与“只要明确的非雨天”之间的区别。

## 一条位图的存储 {#storage}

### 从索引键到照片

例子把照片分在两个 **fragment**（表里的一组行）里，前四张在 fragment 0，后四张在 fragment 1。每个 fragment 的行偏移都从 0 开始。两个字段独立建索引，各自得到一个目录。

```text
frames.lance/_indices/
├── <weather_idx 的 UUID>/bitmap_page_lookup.lance
└── <light_idx 的 UUID>/bitmap_page_lookup.lance
```

建索引时，Lance 按字段值对输入排序。同一个值的行地址接连到来，可以把它们汇入同一个集合，换到下一个值时就交出上一份集合。这次排序作用在建索引的输入上，照片在原表里的位置保持不变。

打开天气索引，文件只有两列。`keys` 保存不同的天气值，`bitmaps` 是二进制列，每个单元格保存该值对应的行集合。把本例实际写出的文件解码，就得到下面四行。

| 索引文件行号 | `keys` | fragment 0 的偏移 | fragment 1 的偏移 | `bitmaps` 字节数 |
|---:|---|---|---|---:|
| 0 | NULL | — | 0 | 30 |
| 1 | rain | 0、3 | 3 | 58 |
| 2 | snow | 2 | 1 | 56 |
| 3 | sun | 1 | 2 | 56 |

这里有两个不同的“行号”。查 `rain` 先得到 **索引文件行号 1**。读这一行的 `bitmaps` 之后，才拿到原表里三个位置。特别是偏移 3 出现了两次，它们分别指向 104 和 108。

### 58 字节的 rain

本例开启了稳定行 ID，写出的 Bitmap 索引段为 `index_version = 1`，集合中存的是物理行地址。地址的高 32 位是 fragment 编号，低 32 位是行偏移。照片 108 的地址是 `1 × 2³² + 3 = 4294967299`。如果直接用这个地址给连续的位数组编号，光是跳到 fragment 1 就要跨过 2³² 个位置。

![rain 的 58 字节先记组数，再记录两个 fragment 的编号、位图长度和位图。偏移 3 在两组中分别对应 104 和 108。](rain.excalidraw.svg)

图中上方的 0、4、32、58 是这一个二进制单元格内的字节偏移。Lance 用 `RowAddrTreeMap` 按 fragment 分组，组内的偏移用 **RoaringBitmap** 保存。这是一种能根据位置的稀疏程度选择表示方式的压缩位图。这里两个组的偏移都很少，可以直接存短整数。

| 字节范围 | 内容 | 本例解码结果 |
|---|---|---|
| `[0, 4)` | 小端序的组数 | 2 |
| `[4, 12)` | fragment 编号、位图字节数，各 4 字节 | 0、20 |
| `[12, 32)` | 第一份 RoaringBitmap | 偏移 0、3 |
| `[32, 40)` | 第二组的编号和长度 | 1、18 |
| `[40, 58)` | 第二份 RoaringBitmap | 偏移 3 |

第一份 RoaringBitmap 的最后四字节是 `00 00 03 00`，第二份的最后两字节是 `03 00`。每个偏移都用两个字节记下，因为这两份位图各自只用到了一个小的数组容器。一般的解码器还要读容器头，不能把任意位图末尾都当作这样的偏移列表。`RowAddrTreeMap` 还约定长度为 0 代表选中整个 fragment，空集合则可以不记这一组。

### 稳定行 ID 与索引版本

照片 108 同时有三个编号。`id = 108` 是用户写的值，`_rowid = 7` 是表给它的稳定行 ID，`_rowaddr = 4294967299` 是当前物理地址。它们刚好能从同一条记录读出来。

| Bitmap 的 `index_version` | 位图所记的编号 | 在本例中的含义 |
|---|---|---|
| 0 | `_rowid` | 如果历史索引存的是稳定行 ID，7 就指向最后一张照片 |
| 1 | `_rowaddr` | 这里明确记录 fragment 1、偏移 3 |

关闭稳定行 ID 再建一次，`_rowid` 就和物理地址相同了。此时 `v15.0.0` 仍将新建的 Bitmap 标作版本 0，以便旧读取器识别。索引版本要看 `describe_indices()` 返回的索引段属性 `index_version`。表的快照版本、索引文件自身的文件格式版本各有用途。

如果后续合并数据文件，照片的稳定行 ID 可以保持不变，物理地址却会改变。按地址存储的位图也要跟着处理。相关的地址转换见[索引 Remap](../remap/)。

## 按需加载 {#lookup}

查三种标注，是否要把两个文件的六份位图全部读进内存？可以从索引打开和查询两个时刻分别看。

1. **打开索引。** 批量读取 `keys`，在内存里建立从非空键到索引文件行号的有序映射 `index_map`。如果有空键，提前取回对应的 `null_map`，以便处理空值和取反。
2. **查值。** 在 `index_map` 中找到 `rain → 1`，用这个行号查缓存。未命中时向文件读取器请求这一行的 `bitmaps` 并反序列化。查一个根本不存在的 `fog`，在键映射这里就能返回空集合。
3. **组合。** 等值条件用一份位图。对于范围条件，先在有序映射里找出落入范围的键，再把这些键的位图取并集。查多个明确的值也可以把各自的集合合并。

在新的 `Session`（管理缓存的会话）里，用同一个表对象连续执行以下查询。下面只摘录 `ScalarIndexQuery` 节点的指标。

| 查询顺序 | 新加载的位图 `parts_loaded` | `index_cache_hits` | 结果行数 |
|---|---:|---:|---:|
| 第一次查夜间雨雪 | 3 | 0 | 3 |
| 第二次查夜间雨雪 | 0 | 3 | 3 |
| 再查 `weather = 'fog'` | 0 | 0 | 0 |

第一行的 3 对应 `rain`、`snow`、`night`。它没有把打开时准备好的空值位图也算成一次按键加载。最后一行没有命中键，因而连位图缓存都不必查。这些是逻辑加载次数，单个索引文件也会按页组织数据，底层读了几次、读了多少字节还取决于[文件读取方式](../../file/read/)。

## 不同值的个数 {#cardinality}

一列有多少个不同取值，通常称作它的**基数**。把八张照片扩大到 8,192 张，考察一列 `int32` 标注。若记录天气，照片反复使用少量编号。若记录照片自身的编号，每个值只出现一次。两种情况下，位图中所有命中位置加起来都是 8,192 个，索引空间却差很多。

为排除字符串长度和 fragment 数的影响，这组实验只写一个 fragment，用 `i % k` 生成标注，改变不同编号的个数 `k`。以下只加总 `bitmaps` 各单元格的长度，不计键、文件尾、对齐和文件层压缩。

| 不同编号数 | 每个编号对应的照片 | 位图合计 |
|---:|---:|---:|
| 1 | 8,192 | 8,220 B |
| 4 | 2,048 | 16,496 B |
| 64 | 128 | 18,176 B |
| 1,024 | 8 | 45,056 B |
| 8,192 | 1 | 245,760 B |

可以手算最后一行。每份集合只有一个 fragment，外层占 `4 + 8 = 12` 字节，里面有一份 18 字节的 RoaringBitmap，和 `rain` 的第二组一样。每张照片都重复这套开销，得到 `8192 × 30 = 245760` 字节。

第一行却只用一份集合。这里 Roaring 的一个容器覆盖 65,536 个可能的偏移，存 8,192 个位置时用了 8,192 字节的稠密位集，再加 16 字节的内部头和 12 字节的外层信息。第二行的每个容器有 2,048 个位置，改用每位置两字节的数组，因此总长为 `4 × (12 + 16 + 2048 × 2) = 16496` 字节。

这就是为什么给天气和光照建 Bitmap 很自然，给每张图片的唯一编号建 Bitmap 却要多算一笔账。基数高时，索引文件里的小集合多，内存里的键映射也大。若经常查询连续的编号范围，Bitmap 还要合并很多集合，可以对照 [BTree](../btree/) 的按页查找。反过来，即使天气只有几类，若几乎每张都是晴天，取回所有晴天照片的主要开销仍可能在图片本身。

## 本地复现 {#example}

安装 `python -m pip install pylance==15.0.0 pyarrow==20.0.0`，按顺序执行下面的代码。只有解析 RoaringBitmap 的小节额外需要 `python -m pip install pyroaring==1.0.3`。数据和索引都写入临时目录。

### 标注表和查询

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.file import LanceFileReader

root = tempfile.TemporaryDirectory()
path = Path(root.name) / "frames.lance"
frames = pa.table({
    "id": range(101, 109),
    "weather": ["rain", "sun", "snow", "rain", None, "snow", "sun", "rain"],
    "light": ["day", "day", "night", "night", "night", "day", "night", "night"],
})
ds = lance.write_dataset(frames, path, max_rows_per_file=4,
                         max_rows_per_group=4, enable_stable_row_ids=True)
for column in ("weather", "light"):
    ds.create_scalar_index(column, "BITMAP")

ds = lance.dataset(path, session=lance.Session())
q = "weather IN ('rain', 'snow') AND light = 'night'"
for pred in (q, q, "weather = 'fog'"):
    print(ds.scanner(columns=["id"], filter=pred).analyze_plan())

for pred, expected in [
    (q, [103, 104, 108]),
    ("weather IS NULL", [105]),
    ("weather <> 'rain'", [102, 103, 106, 107]),
    ("weather NOT IN ('rain','snow')", [102, 107]),
    ("weather <> 'rain' OR weather IS NULL", [102, 103, 105, 106, 107]),
]:
    for indexed in (True, False):
        result = ds.to_table(columns=["id"], filter=pred, use_scalar_index=indexed)
        assert sorted(result["id"].to_pylist()) == expected

print(ds.to_table(columns=["id"], with_row_address=True, with_row_id=True))
```

### 索引文件

这张表每个索引只有一个段。用段的 `uuid` 找文件，避免把两个目录里的同名文件读混。

```python
def lookup(dataset, folder, name):
    index = next(idx for idx in dataset.describe_indices() if idx.name == name)
    segment, = index.segments
    print(name, segment.index_version)
    file = folder / "_indices" / segment.uuid / "bitmap_page_lookup.lance"
    return LanceFileReader(file).read_all().to_table()

weather = lookup(ds, path, "weather_idx")
entries = dict(zip(weather["keys"].to_pylist(), weather["bitmaps"].to_pylist()))
print({k: len(b) for k, b in entries.items()})
assert len(entries["rain"]) == 58
```

### RoaringBitmap 解码

```python
import struct
from pyroaring import BitMap

buf = entries["rain"]
groups, = struct.unpack_from("<I", buf)
pos = 4
offsets = {}
for _ in range(groups):
    fragment, size = struct.unpack_from("<II", buf, pos)
    pos += 8
    assert size > 0  # 此样本两个 fragment 都是部分选中
    offsets[fragment] = list(BitMap.deserialize(buf[pos:pos + size]))
    pos += size
assert offsets == {0: [0, 3], 1: [3]}
assert pos == len(buf)
```

### 基数实验

```python
for k in (1, 4, 64, 1024, 8192):
    folder = Path(root.name) / f"tags-{k}.lance"
    tags = pa.array([i % k for i in range(8192)], type=pa.int32())
    sample = lance.write_dataset(pa.table({"tag": tags}), folder)
    sample.create_scalar_index("tag", "BITMAP")
    table = lookup(sample, folder, "tag_idx")
    print(k, sum(len(b) for b in table["bitmaps"].to_pylist()))
```

## 源码与格式

- [按值排序的训练输入](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bitmap.rs#L922-L933)与[逐键聚合和写入](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bitmap.rs#L1997-L2057)决定了文件里每个值各占一行。
- [键映射与按需加载](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bitmap.rs#L657-L761)、[条件查询](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bitmap.rs#L1082-L1228)和[三值逻辑的取反](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-select/src/mask/nullable.rs#L255-L286)分别对应查键、组合和空值处理。
- [索引版本](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bitmap.rs#L109-L137)、[RowAddrTreeMap 序列化](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-select/src/mask.rs#L982-L1028)和 [Roaring 格式规范](https://github.com/RoaringBitmap/RoaringFormatSpec)分别解释位图中的编号、外层分组和组内偏移的编码。
