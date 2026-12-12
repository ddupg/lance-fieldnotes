---
title: RTree
description: 用一张园区路线图观察 RTree 如何排除整片区域。沿着真实索引页找到候选路线，再从执行计划区分包围盒相交、折线穿过和边界接触。
weight: 15
---

本文基于 Lance `v15.0.0`。

园区里有一块临时施工区，左下角在 `(3, 3)`，右上角在 `(5, 5)`。要通知所有受影响的巡检人员，路线哪怕只碰到围栏也算。把路线画在同一张平面图上，答案是 A 和 C。

![蓝色路线 A 穿过红色施工区，绿色路线 C 的终点碰到边界，灰色路线 D 在远处。橙色路线 B 绕开了施工区，它的包围盒却把施工区整个罩住。](routes.excalidraw.svg)

左图里，B 沿着西侧往北走，再向东拐。右图里，把 B 的最小和最大坐标取出来，画成一个与坐标轴平行的矩形。这个矩形叫**包围盒**（bounding box，简写为 `bbox`）。B 的包围盒覆盖了整个施工区，实际路线却连围栏都没碰到。

Lance 的 **RTree** 用一层层包围盒筛选空间对象。它可以很快地排除 D，留下 A、B、C 三条候选路线。要把 B 也排除，得回到原表，拿出具体的折线。

## 路线与包围盒 {#bbox}

表中 `route` 是路线编号，`path` 是一条由一串顶点连成的折线（LineString）。用 `[xmin, ymin, xmax, ymax]` 记录包围盒，施工区的包围盒就是 `[3, 3, 5, 5]`。另外放进两条还画不出来的路线 E 和 F。

| route | path 的顶点，按巡检顺序排列 | 路线的包围盒 | 与施工区包围盒相交 |
|---|---|---|---|
| A | `(1, 2) → (7, 5)` | `[1, 2, 7, 5]` | 是 |
| B | `(0, 0) → (0, 6) → (6, 6)` | `[0, 0, 6, 6]` | 是 |
| C | `(4, 8) → (4, 5)` | `[4, 5, 4, 8]` | 是 |
| D | `(8, 1) → (10, 3)` | `[8, 1, 10, 3]` | 否 |
| E | `NULL`，路线数据缺失 | 无 | — |
| F | `[]`，有一条空折线 | 无 | — |

两个矩形是否相交，只要分别检查它们在 x 轴和 y 轴上的范围。只要有一个方向完全错开，就可以排除。D 的最小 x 是 8，已经超过施工区最右侧的 5。C 在 x 轴上只有一个点 4，在 y 轴上与施工区只共用端点 5。Lance 的[相交判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/bbox.rs#L202-L220)保留了这种接触边界的情形。

这里有一个容易漏检的细节。A 的两个顶点都在施工区外，连接它们的线段却从 `(3, 3)` 进入，在 `(5, 4)` 离开。只检查顶点会漏掉 A，只检查包围盒会多报 B。

## 空间关系的复查 {#predicates}

把施工区的四个角依次连起来，再回到起点，得到一个闭合的多边形。下面用 WKT（几何对象的文本表示）写出这个多边形。`ST_Intersects` 判断两个几何对象有没有公共点。

```sql
SELECT route FROM dataset
WHERE ST_Intersects(path, ST_GeomFromText(
    'POLYGON ((3 3, 5 3, 5 5, 3 5, 3 3))'))
```

如果施工方后来只关心像 A 这样从外面穿过内部的路线，可以把 `ST_Intersects` 换成 `ST_Crosses`。反过来，只想知道哪些路线碰到围栏却不进入施工区，就换成 `ST_Touches`。把这几个条件分别跑一遍，计划里的 RTree 查询都写着 `Intersect`。

| 判断条件 | 要找的路线 | 包围盒筛出的候选 | 精确结果 |
|---|---|---|---|
| `ST_Intersects` | 有公共点 | A、B、C | A、C |
| `ST_Crosses` | 一部分在内部，另一部分在外部 | A、B、C | A |
| `ST_Touches` | 有接触，双方内部不相交 | A、B、C | C |
| `ST_Within` | 路线在施工区内 | A、B、C | 无 |

这几种关系都有一个必要条件，两个对象的包围盒必须相交。Lance 在 SQL 计划中提取这个条件，交给索引。索引返回 `AtMost`，表示最终命中行至多是这批候选。读取器接着用原来的空间函数核对候选行。B 在四次查询中都被排除，A 和 C 的去留则取决于具体的函数。

在这个版本里，[查询解析器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/query.rs#L110-L168)还识别 `ST_Contains`、`ST_Overlaps`、`ST_Covers` 和 `ST_CoveredBy`。这八个函数在索引侧都走同一种矩形相交判断。一个参数是索引列，另一个是能在规划时确定的几何常量。比较两列，或者写成 `ST_Distance(...) < 10`，都不能直接走这条路径。

## 索引文件 {#files}

建索引时，原来的路线和顶点仍然保存在表的数据文件里。下面这份 RTree 只有一个索引段，段目录中有两份文件。

```text
routes.lance/_indices/<UUID>/
├── page_data.lance   包围盒和对应的 id
└── nulls.lance       缺失路线的行集合
```

物理行地址的高 32 位是行分组（fragment）的编号，低 32 位是组内行偏移。这六行都在 fragment 0 里，地址恰好等于从 0 开始的行偏移。`page_data.lance` 里只有四行。每一行的 `bbox` 是四个双精度浮点数构成的矩形，`id` 是一个 64 位无符号整数。下面前两列是实际存储的字段，最后一列是按地址回表找到的路线。

| bbox | id | 对应路线 |
|---|---:|---|
| `[0, 0, 6, 6]` | 1 | B |
| `[1, 2, 7, 5]` | 0 | A |
| `[4, 5, 4, 8]` | 2 | C |
| `[8, 1, 10, 3]` | 3 | D |

### 缺失值和空折线

E 和 F 都没有进入这四行，原因各不相同。

- E 是 `NULL`。它的行地址 4 进入 `nulls.lance`。这个文件只有一行，`nulls` 列存着序列化的行集合 `RowAddrTreeMap`。查 `path IS NULL` 能直接从集合中得到 E，索引返回 `Exact`。
- F 是一条顶点数为 0 的折线。它没有可索引的包围盒，也没有进入缺失值集合。查 `path IS NOT NULL` 仍然能找到 F。
- C 的矩形虽然宽度为 0，仍有有效的上下界。它和空折线不同，行地址 2 出现在 `page_data.lance` 里。

这也解释了为什么本例的索引统计里 `num_indexed_rows = 6`，而页文件里的 `num_items = 4`。前者统计索引覆盖的表行，后者只数进入叶页的矩形。源码可以对照[建索引时的分流](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/rtree.rs#L1127-L1180)和[查询返回的两种结果](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/rtree.rs#L951-L979)。

### 行地址和索引版本

如果发现 `id = 1`，先要分清它出现在哪一层。直接存路线矩形的页叫**叶页**，其中的 `id` 用来定位表行。上层的**分支页**也用相同的字段，这时 `id` 指向下一级的页。小表中四个矩形都装得进一页，根页本身就是叶页。

叶页和 `nulls.lance` 中行标识的含义由索引段的 `index_version` 决定。版本 0 存行 ID（`_rowid`），版本 1 存物理行地址（`_rowaddr`）。这份示例没有启用稳定行 ID，两者相同。`v15.0.0` [按地址建索引，在普通表上保留版本 0](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/index/scalar.rs#L652-L672)，让原来的读取端仍能理解。启用稳定行 ID 后，新建的 RTree 标为版本 1。如果后续合并文件改变了物理位置，还要留意[旧地址和新地址的映射](../remap/)。

## Hilbert 排序 {#hilbert}

前面那份文件里，为什么 B 排在 A 前面？考虑园区有几千条路线时的情况。如果按路线编号装页，把靠西的短路线和很远的东侧路线混在同一页，整页的包围盒就会横跨园区。查询园区中间的一小块地方，也得打开这一页看看。

Lance 希望把空间上接近的矩形放进同一页。它先找出所有矩形的总范围，本例是 `[0, 0, 10, 8]`。再把每个矩形的中心映射到一个二维网格，每个方向都有 65,536 个位置。**Hilbert 曲线**给出一条走遍这些格子的路径，沿途为每个格子编号。索引按这个编号由小到大装页。

![Hilbert 曲线的前四位将平面分成十六格。B 和 A 同属第 2 格，继续比较完整的数值后 B 排在 A 前面。](hilbert.excalidraw.svg)

左图只画出了 32 位 Hilbert 值的高 4 位。沿箭头从 0 走到 15，相邻编号落在相邻的格子里。右图中，B 和 A 的中心都落进第 2 格。再看低 28 位就能分出先后。

拿 B 来算，它的包围盒中心是 `(3, 3)`。横向把 0 到 10 映射到 0 到 65,535，纵向把 0 到 8 映射到同样的范围。按[这个版本的实现](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/rtree/sort/hilbert_sort.rs#L174-L251)向下取整，得到 `(19660, 24575)`。将这两个整数交给 `hilbert_curve`，得到 `564503973`，小于 A 的 `677996905`。

排序用的中心甚至不在 B 的折线上。这个中心只用来安排位置。最终写进文件的仍然是完整的矩形和 `id`，查询也用完整矩形剪枝。两条路线即使中心接近，仍可能向不同方向延伸。遇到横跨整个园区的长路线，排序也无法把它的包围盒缩小。

## 多层树的剪枝 {#pages}

在同一张园区图的西南方，再加一个很远的园区，4,096 条短路线都落在 `[-44, -41, -40, -40]` 里。原来的六行保持不变。现在表中有 4,102 行，其中 4,100 条路线有包围盒。

RTree 的 `page_size` 默认是 4,096，单位是**一页能容纳的条目数**。按 Hilbert 值排好后，远处的 4,096 条路线刚好装满叶页 0。原来的 B、A、C、D 装进叶页 1。对每个叶页再求一个能包住整页的矩形，和页号一起写入上层。两条记录已经装得进一页，这一页就是根页 2。

![根页的两个包围盒分别指向远处园区和原园区。查询施工区只需沿第二条分支查看四个叶条目，得到三个候选行。](pages.excalidraw.svg)

从上往下读图，先比较根页的两个矩形。第一个矩形最右边也只有 `x = -40`，到不了施工区的最左边 `x = 3`，可以跳过叶页 0。第二个矩形相交，读取叶页 1 的四个条目，再排除 D。**一次分支判断跳过了 4,096 个矩形，一次叶页检查又排除了一条路线。** 最后回表核对 A、B、C 三条折线。

### 页号与文件行号

图里的三页都在同一份 `page_data.lance` 中。[写入器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/rtree.rs#L1252-L1303)从叶子往上写，每写完一层就把这一层的页数作为下一层的条目数。每层最后一页没装满也不用补齐。

| RTree 页号 | `page_data.lance` 的行区间 | 条目数 | `id` 的含义 |
|---:|---|---:|---|
| 0 | `[0, 4096)` | 4,096 | 远处园区的表行地址 |
| 1 | `[4096, 4100)` | 4 | 表行地址 `1, 0, 2, 3` |
| 2 | `[4100, 4102)` | 2 | 叶页号 `0, 1` |

根页从文件行号 4,100 开始。用 `页号 × page_size` 会得到 8,192，早已越过文件末尾。读取器根据 `num_items` 和 `page_size` [逐层推导页起点](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/rtree.rs#L209-L240)，本例为 `[0, 4096, 4100]`。下一页的起点就是当前页的结束位置，最后一页取到文件末尾。

原表和索引文件碰巧都是 4,102 行。原表多出的两行是 E 和 F，索引文件多出的两行是根页的分支条目。假设一开始就没有 E，原表会少一行，树里的矩形数量却不会变。

### 实际读取范围

[查询](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-geo/src/rtree.rs#L479-L580)先比较总包围盒。连总范围都碰不到时，可以省掉整棵树的遍历。如果两片园区都在查询范围里，两个叶页都要访问，多个子页的读取可以并发进行。

这次在新建索引上首次执行 `EXPLAIN ANALYZE`，`ScalarIndexQuery` 的 `parts_loaded` 是 3。图中明明只访问了根页和叶页 1，第三份来自哪里？空间查询还要单独取得缺失值集合，保留 SQL 对 `NULL` 的处理语义。两页加上 `nulls.lance` 的集合，恰好是三份。再查一次，实测 `index_cache_hits=3`，`parts_loaded=0`。

RTree 的页是索引文件中的一段**行范围**，文件层还要按[数据页布局](../../file/pages/)把它换成字节范围。跳过叶页 0 表示树遍历没有请求这段行。它能省掉多大一段底层读取，还要看文件的物理编码和相邻请求能否合并。

## 本地实验 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。下面三段在同一个 Python 会话中依次运行。第一段就可以对比建索引前后的结果。

### 路线表

GeoArrow 约定了如何把几何对象放进 Arrow 数组。这里每个顶点是一对 `float64`，一条路线是一个顶点列表。在 `path` 字段上标注 `geoarrow.linestring`，Lance 就能把它作为折线来处理。原表按普通的嵌套列存储，单独调用 `create_scalar_index` 才会生成那两份索引文件。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.file import LanceFileReader

root = tempfile.TemporaryDirectory()
uri = Path(root.name) / "routes.lance"
xy = pa.struct([pa.field("x", pa.float64(), nullable=False),
                pa.field("y", pa.float64(), nullable=False)])
line = pa.field("path", pa.list_(pa.field("vertices", xy, nullable=False)),
                metadata={"ARROW:extension:name": "geoarrow.linestring",
                          "ARROW:extension:metadata": "{}"})
schema = pa.schema([pa.field("route", pa.string()), line])
routes = [
    [(1, 2), (7, 5)],
    [(0, 0), (0, 6), (6, 6)],
    [(4, 8), (4, 5)],
    [(8, 1), (10, 3)],
    None,
    [],
]

def make_table(lines, names):
    arrays = [pa.array(names), pa.array(lines, type=line.type)]
    return pa.Table.from_arrays(arrays, schema=schema)

table = make_table(routes, list("ABCDEF"))
ds = lance.write_dataset(table, uri)
sql = """SELECT route FROM dataset
         WHERE ST_Intersects(path, ST_GeomFromText(
             'POLYGON ((3 3, 5 3, 5 5, 3 5, 3 3))'))"""

def explain(dataset, query):
    batches = dataset.sql("EXPLAIN ANALYZE " + query).build().to_batch_records()
    return batches[0].column("plan")[0].as_py()

def results(dataset, query):
    batches = dataset.sql(query).build().to_batch_records()
    return sorted(s for b in batches for s in b.column("route").to_pylist())

def read_pages(dataset, directory):
    segment = dataset.describe_indices()[0].segments[0]
    file = directory / "_indices" / str(segment.uuid) / "page_data.lance"
    return LanceFileReader(file).read_all().to_table()

assert "ScalarIndexQuery" not in explain(ds, sql)
assert results(ds, sql) == ["A", "C"]
ds.create_scalar_index("path", "RTREE")
plan = explain(ds, sql)
print(plan)
assert "RTree" in plan
assert results(ds, sql) == ["A", "C"]
```

把索引建好后的计划缩成两行，只保留和筛选有关的字段。

```text
LanceRead          rows_scanned=3   output_rows=2
  ScalarIndexQuery min_allowed=0    max_allowed=3    output_rows=2
```

读计划时从下往上看。`min_allowed=0` 表示没有一行已经确定命中，`max_allowed=3` 表示最多三行需要核对。`LanceRead` 扫描了这三行，最后输出了两行。作为对照，建索引前负责检查 `path` 的 `LanceRead` 扫描了全部六行。

两个 `output_rows=2` 看起来一样，含义却不同。`ScalarIndexQuery` [用两行传递匹配集合的上下界](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/io/exec/scalar_index.rs#L410-L435)。把函数换成 `ST_Touches` 后，这个节点仍输出两行，上面的 `LanceRead` 才变成一行。

### 空间谓词与叶页

```python
for relation, expected in [("Touches", ["C"]), ("Crosses", ["A"]), ("Within", [])]:
    query = sql.replace("Intersects", relation)
    plan = explain(ds, query)
    assert "RTree" in plan and "max_allowed=3" in plan
    assert results(ds, query) == expected

assert results(ds, "SELECT route FROM dataset WHERE path IS NULL") == ["E"]
assert results(ds, "SELECT route FROM dataset WHERE path IS NOT NULL") == list("ABCDF")
pages = read_pages(ds, uri)
print(pages.to_pylist())
assert pages["id"].to_pylist() == [1, 0, 2, 3]
assert ds.describe_indices()[0].segments[0].index_version == 0
```

打印出来的四条 `bbox` 和 `id` 可以和[索引文件](#files)逐行核对。要看版本差异，可以在第一段的 `write_dataset` 里加上 `enable_stable_row_ids=True`，重新运行时把最后一条断言的期望值改为 1。对这批刚写入且只有一个 fragment 的行，两种模式的 `id` 数字恰好相同，索引段记录的版本不同。

### 远处的园区

```python
remote = [[(-44 + i / 1024, -41), (-44 + (i + 1) / 1024, -40)]
          for i in range(4096)]
names = list("ABCDEF") + [f"R{i}" for i in range(4096)]
big_uri = Path(root.name) / "large.lance"
large = lance.write_dataset(make_table(routes + remote, names), big_uri)
large.create_scalar_index("path", "RTREE")
print(explain(large, sql))
assert results(large, sql) == ["A", "C"]

big_pages = read_pages(large, big_uri)
stats = large.stats.index_stats("path_idx")["indices"][0]
assert stats["page_offsets"] == [0, 4096, 4100]
assert big_pages.num_rows == 4102
print(big_pages.slice(4100, 2).to_pylist())
```

最后打印出的两个矩形正好对应根页的两条记录。实验里的 `read_pages` 为了检查文件内容，主动把整份索引读进来。查询时只需要按树的分支取相应的页，计划里的 `rows_scanned=3` 指向原表中需要复查的三行。

Lance 官方的[地理空间支持介绍](https://www.lancedb.com/blog/geo-support)解释了 GeoArrow、SQL 函数和空间索引怎样配合。实现上还可以对照 [RTree 文件格式](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/scalar/rtree.md)。其中有两处要和本版源码对照。网格坐标按 `floor` 向下取整，八个空间函数都以包围盒相交做初筛。
