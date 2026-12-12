---
title: ZoneMap
description: 用一段日志的两种写入顺序，观察 ZoneMap 怎样排除整个时间段、把候选行交给扫描器复查。对照实际索引文件和执行指标，区分候选行数、扫描行数与最终命中数。
weight: 12
---

本文基于 Lance `v15.0.0`。

一个服务每分钟上报一条日志。`ts` 是事件发生的时间，`event` 是日志编号，从 10:00 的 `L00` 一直到 10:11 的 `L11`。要排查从 10:06 开始、持续两分钟的故障，我们只查 `[10:06, 10:08)` 这个时间窗口。

```sql
SELECT event FROM logs
WHERE ts >= TIMESTAMP '2026-01-01 10:06:00'
  AND ts <  TIMESTAMP '2026-01-01 10:08:00'
```

结果显然是 `L06` 和 `L07`。在 `ts` 上建同样的 ZoneMap 索引，按时间顺序写入时，Lance 只扫描了 4 行。换个顺序写入，Lance 又要扫描全部 12 行。两次查询都用到了索引。

## 时间窗口 {#window}

ZoneMap 把物理位置相邻的一段行划成一个 **zone**，记录这段行里最小和最大的时间。只要整段都在查询窗口之外，读取时就可以跳过去。这个排除过程叫**剪枝**。

先把 12 行写到一起，每 4 行划一个 zone。下表省略了共同的日期和小时，`06` 表示 10:06。建索引时沿着原来的行顺序统计，日志在文件里的位置保持不变。

| 写入顺序 | zone 0，行偏移 0～3 | zone 1，行偏移 4～7 | zone 2，行偏移 8～11 |
|---|---|---|---|
| 按时间写入 | 00、01、02、03 | 04、05、06、07 | 08、09、10、11 |
| 交错写入 | 00、03、06、09 | 01、04、07、10 | 02、05、08、11 |

![每段线连接一个 zone 内最早和最晚的时间，按时间写入只有一段经过查询窗口，交错写入三段都经过。](window.excalidraw.svg)

看图中交错写入的最后一段。它的时间范围是 10:02 到 10:11，蓝线横穿绿色窗口，但没有一个圆点落在窗口里。**索引保留了两端的界限，丢掉了中间的空隙。** 仅凭这条线，无法排除这四行。上半图只用检查中间一组，因为另外两条线完全落在窗口外。

### 边界判断

对这列没有空值的时间戳，每个 zone 的统计范围是两端都包含的 `[min, max]`。查询窗口 `[10:06, 10:08)` 只包含左端。Lance 用[两次比较](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zonemap.rs#L689-L716)判断是否有交集。

| 按时间写入 | 统计范围 | 判断 | 操作 |
|---|---|---|---|
| zone 0 | `[10:00, 10:03]` | `max < 10:06` | 跳过 |
| zone 1 | `[10:04, 10:07]` | `max >= 10:06` 且 `min < 10:08` | 保留 4 行 |
| zone 2 | `[10:08, 10:11]` | `min >= 10:08` | 跳过 |

把查询末尾的 `<` 改成 `<=`，zone 2 的最小值恰好落在窗口内，4 行都要保留，最终多返回一条 `L08`。同样的界限也可以用于等值查询。查 `ts = 10:06` 时，只要目标落在两端之间就要保留。查 `IN` 时，列表里有一个目标落进去就够了。

## 候选行与复查 {#candidates}

按时间写入时，索引查完以后，扫描器拿到的是行偏移 `[4, 8)`。读出四行的 `ts`，逐一执行原来的时间条件，才能得到下面的结果。

| 行偏移 | `ts` | 符合时间窗口 | 返回的 `event` |
|---:|---|---|---|
| 4 | 10:04 | 否 | — |
| 5 | 10:05 | 否 | — |
| 6 | 10:06 | 是 | `L06` |
| 7 | 10:07 | 是 | `L07` |

Lance 在 [`search_zones`](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zoned.rs#L619-L647) 里逐个检查 zone，把每个保留区间加入一个行地址集合，结果标记为 `AtMost`。意思是，在索引覆盖的范围内，真正的命中最多就是这个集合里的行。对于这次范围查询，每个候选还要过一遍原条件。

### 执行指标

用 `scanner.analyze_plan()` 运行查询，可以在执行计划中看到 `ScalarIndexQuery` 和 `LanceRead` 两个节点。前者查询索引，后者读数据并应用过滤条件。以下是[文末实验](#example)在本地文件上的结果。

| 节点 | 指标 | 按时间写入 | 交错写入 |
|---|---|---:|---:|
| `ScalarIndexQuery` | `index_comparisons`，检查了多少个 zone | 3 | 3 |
| `ScalarIndexQuery` | `min_allowed`，索引能保证命中的行数 | 0 | 0 |
| `ScalarIndexQuery` | `max_allowed`，索引允许的候选行数 | 4 | 12 |
| `LanceRead` | `rows_scanned`，本次扫描的行数 | 4 | 12 |
| `LanceRead` | `output_rows`，过滤后的行数 | 2 | 2 |

这里有两个容易误读的地方。

- **`ScalarIndexQuery` 也显示 `output_rows=2`。** 这个节点把[命中集合的下界和上界](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/io/exec/scalar_index.rs#L410-L436)序列化为两行。恰好最后也有两条日志，两个 2 的含义不同。把窗口缩到一分钟，索引节点仍输出两行。
- **`LanceRead` 显示 `refine_filter=--`。** 查询的时间条件已经全部交给索引，没有额外的条件要处理。但运行时收到 `AtMost`，扫描器仍会[选用完整的 `full_filter`](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/io/exec/filtered_read.rs#L971-L1004)检查候选行。只看 `refine_filter` 会漏掉这一步。

### 统计粒度

每个 zone 的目标行数叫 `rows_per_zone`，默认是 [8,192](https://github.com/lance-format/lance/blob/v15.0.0/python/python/tests/test_scalar_index.py#L3218-L3241)。上面的例子特意调小到 4。保持输入和查询不变，再改变这个参数。

| `rows_per_zone` | 需要比较的 zone 数 | 按时间写入的扫描行数 | 交错写入的扫描行数 |
|---:|---:|---:|---:|
| 2 | 6 | 2 | 4 |
| 4 | 3 | 4 | 12 |
| 8 | 2 | 8 | 12 |
| 8,192 | 1 | 12 | 12 |

按时间写入时，把 4 调到 2，正好让 `L06`、`L07` 独占一个 zone。交错写入时，`06` 和 `09` 在一起，`04` 和 `07` 在一起，需要复查两组。减小 zone 可以把范围收窄，代价是生成更多统计记录。即便排好序，当前实现仍会逐个比较这些记录。

**少扫描 8 行，能少读多少字节？** 在 `rows_per_zone=4` 的两次实验里，首次查询时 `LanceRead` 的 `bytes_read` 都是 300。两份小表中，`ts` 和 `event` 各自只有一个数据页，每页的值又各自只占一个 MiniBlock（独立编码的一小块数据）。取其中几行，仍然要读到同一个块。zone 按物理行划分，[数据页](../../file/pages/#miniblock)按列编码，两者的边界可以完全不同。

判断一列是否适合 ZoneMap，可以先用常查的窗口和已有的 `min`、`max` 做交集，估算会留下多少行，再看实际扫描的字节数。即使日志偶有迟到，只要大部分 zone 的时间范围还很窄，就能排除大量无关记录。若每次都把全天的日志混在一批里写入，先改善排列往往比继续缩小 zone 更值得尝试。

## 索引文件 {#layout}

Lance 把一组共享行偏移的表数据称为 **fragment**。上面的日志只有一个 fragment，编号为 0。建好索引后，这张表有一个名为 `ts_idx` 的索引，包含一个索引段（segment）。段有自己的 UUID，用来定位文件。

```text
logs.lance/
├── data/<文件名>.lance               12 条日志
└── _indices/<UUID>/zonemap.lance   3 条 zone 统计
```

打开 `zonemap.lance`，每一行描述一个 zone。把按时间写入的三条统计记录并排展开，可以看到文件里的八个字段。`min`、`max` 都是和 `ts` 相同的微秒精度时间戳，下表只写时分。

| 字段 | zone 0 | zone 1 | zone 2 |
|---|---:|---:|---:|
| `fragment_id` | 0 | 0 | 0 |
| `zone_start` | 0 | 4 | 8 |
| `zone_length` | 4 | 4 | 4 |
| `min` | 10:00 | 10:04 | 10:08 |
| `max` | 10:03 | 10:07 | 10:11 |
| `null_count` | 0 | 0 | 0 |
| `nan_count` | 0 | 0 | 0 |
| `negative_nan_count` | 0 | 0 | 0 |

最后三个字段分别记录空值、浮点数 NaN 和其中带负号的 NaN 的个数。时间戳没有 NaN，最后两项都填 0。表头的 zone 0、1、2 是为方便讲解加的编号。查询时靠前三个字段定位，第二条记录就是 fragment 0 的 `[4, 4 + 4)`。

一个逻辑索引可以包含多个段，每段在自己的 UUID 目录里放一份 `zonemap.lance`。表的快照清单（manifest）通过段的 `fragment_bitmap` 记录覆盖哪些 fragment。查看已有表时，可以先用 `ds.describe_indices()` 找到当前版本引用的段，再按 UUID 打开文件，避免把旧版本遗留的文件也算进来。

### Fragment 边界

仍按时间写入，改成每 6 行写一个 fragment。`rows_per_zone` 仍为 4。按整表计数，12 除以 4 正好是 3。实际打开文件会看到 **4 条统计记录**。

![两个 fragment 各有六行，内部从偏移零开始分成四行与两行，时间窗口命中 fragment 1 的前两行。](fragments.excalidraw.svg)

图中 `L04` 和 `L05` 位于 fragment 0 的末尾。这一组即使只装了两行，也会在这里结束。[下一个 fragment 从偏移 0 重新划分](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zoned.rs#L387-L434)，所以每个 fragment 各有一个 4 行和一个 2 行的 zone。

绿色统计记录指向 fragment 1 的 `[0, 4)`，对应 `L06` 到 `L09`。复查后保留偏移 0 和 1。Lance 用高 32 位表示 fragment 编号，低 32 位表示行偏移，所以这两条日志的物理行地址分别为 `1 × 2³² + 0` 和 `1 × 2³² + 1`。日志编号始终是 `L06` 和 `L07`。即便表启用了稳定行号，ZoneMap 在这里[给出的仍是物理行地址](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zonemap.rs#L1149-L1197)。

### 空值位图

回到一个 fragment 的有序表。如果 `L05` 的时间解析失败，写成了 `NULL`，中间一组就成了 `[10:04, NULL, 10:06, 10:07]`。最早和最晚的时间没变，`null_count` 变成了 1。现在专门查询 `ts IS NULL`。

![只记个数时四行都可能为空，保留空值位图时能直接指出行偏移 5。](nulls.excalidraw.svg)

图的左边只知道这组有一个空值，四个位置都有可能。右边还保存了空值的确切位置。实测两种写法，`ScalarIndexQuery` 给出的候选数上界分别是 4 和 1，`LanceRead` 最终都返回 `L05`。

| `store_null_bitmap` | 索引文件的 schema 元数据 | `ts IS NULL` 的处理 |
|---|---|---|
| `True`（默认） | 本例为 `null_bitmap="1"` | 从位图取出空值地址，返回 `Exact`，这个条件无须再查 `ts` |
| `False` | `store_null_bitmap="false"` | 通过 `null_count` 排除没有空值的 zone，其余候选要复查 |

这里的 `"1"` 是文件内[全局缓冲区的编号](../../file/layout/#lookup)。Lance 把空值行地址集合序列化后[写进该缓冲区](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zonemap.rs#L1870-L1905)，它也能表示多个位置或空集合。统计表里每个 zone 的 `null_count` 才是空值个数。

## 统计的有效范围 {#coverage}

[索引中的统计](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/_dataset/stats.py#L93-L119)描述了建索引时收录的数据。`zone_length` 记录行偏移的跨度，后续删除一条日志不会让后面的行自动向前移动。再用最初的有序表做一次实验，仍然查询 `[10:06, 10:08)`。

| 表的变化 | `ts_idx` 里能看到什么 | 查询返回 |
|---|---|---|
| 索引刚建好 | zone 1 的 `max` 为 10:07，跨度 4 | `L06`、`L07` |
| 删除 `L07` | `max` 仍为 10:07，跨度仍为 4 | `L06` |
| 追加迟到的 `L99`，时间为 10:06:30 | 原有 3 条统计不变，新增 fragment 尚未覆盖 | `L06`、`L99` |
| 执行 `ds.optimize.optimize_indices()` | 新增一条覆盖 `L99` 的统计记录 | `L06`、`L99` |

删除后，索引仍圈出了四个地址。扫描器先排除已删除的位置，实际扫描三行，再按时间过滤出一行。追加后，查询还会用完整条件扫描[索引未覆盖的 fragment](../../table/read/#indices)。因此，直接把统计记录里的长度求和，既可能多算已删除的行，又可能漏算刚写入的行。

### 写入时的统计

对已经有 ZoneMap 的表，写入新数据文件时还可以顺手计算一份统计，叫 **write seed**。它保存在数据文件的全局缓冲区里。构建或更新索引时，如果这份统计满足目标 zone 的要求，就可以[复用能覆盖的部分，再扫描缺口](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/index/scalar/zonemap.rs#L336-L397)。

例如，两条相邻记录各覆盖 4 行，目标 zone 恰好覆盖这 8 行，可以取两组 `min` 的最小值和两组 `max` 的最大值，再把计数相加，就能合成一组统计。反过来，一组 8 行的统计通常不能拆出前 4 行的界限，因为没有记下极值出自哪一半。

是否启用这条路径由 `use_seeds` 控制。按[该版本的类型默认值](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zonemap.rs#L2091-L2108)，本例的时间戳默认关闭，字符串列则默认开启。文件里已有 seed 也不等于该 fragment 已经纳入 `ts_idx`，查询仍按当前索引段的覆盖范围执行。

### 索引版本

本例的 `zonemap.lance` 文件尾写着 `2.2`，索引段的 `index_version` 却是 `1`。前者规定怎样打开 [Lance 文件](../../file/layout/#versions)，后者规定如何解释里面的统计记录。write seed 还单独有自己的版本。

两版索引的差别在浮点列上最明显。假设一个 zone 有两个正常值 `2.0`、`7.0` 和一个带负号的 NaN。NaN 是浮点运算中表示非数值的特殊值。

| `index_version` | `min` | `max` | `nan_count` | `negative_nan_count` |
|---|---:|---|---:|---|
| 0 | 2.0 | 可能用 `+NaN` 作标记 | 1 | 文件没有这一列 |
| 1 | 2.0 | 7.0 | 1 | 1 |

旧标记只说明这一组包含 NaN，连正常值的上界也可能被标记覆盖。读取老文件时，不能把缺少的负号计数当成 0。`v15.0.0` [新建索引段使用版本 1，也能读取版本 0](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zonemap.rs#L101-L131)。如果表里有更高、当前读者不认识的索引版本，Lance 会[保留记录，查询时排除这份索引](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/tests/dataset_zone_map_versions.rs#L456-L529)。

## 本地复现 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。下面直接用两份本地表检验同一个时间窗口。`analyze_plan()` 会实际执行查询，第一次看指标时先运行它，随后再取结果做比较。

```python
import tempfile
from datetime import datetime, timedelta
from pathlib import Path

import lance
import pyarrow as pa
from lance.file import LanceFileReader
from lance.indices import IndexConfig

root = tempfile.TemporaryDirectory()
t0 = datetime(2026, 1, 1, 10)
logs = pa.table({
    "event": [f"L{i:02}" for i in range(12)],
    "ts": [t0 + timedelta(minutes=i) for i in range(12)],
})
window = (
    "ts >= TIMESTAMP '2026-01-01 10:06:00' AND "
    "ts < TIMESTAMP '2026-01-01 10:08:00'"
)

def build(name, table, size=4, per_file=12, bitmap=True):
    path = Path(root.name) / f"{name}.lance"
    ds = lance.write_dataset(table, path, max_rows_per_file=per_file)
    ds.create_scalar_index("ts", IndexConfig(
        index_type="zonemap",
        parameters={"rows_per_zone": size, "store_null_bitmap": bitmap},
    ))
    return ds

def check(ds, predicate, expected):
    scan = ds.scanner(columns=["event"], filter=predicate)
    assert "ScalarIndexQuery" in scan.explain_plan()
    print(scan.analyze_plan())
    plain = ds.scanner(columns=["event"], filter=predicate,
                       use_scalar_index=False)
    assert "ScalarIndexQuery" not in plain.explain_plan()
    for reader in (scan, plain):
        assert sorted(reader.to_table()["event"].to_pylist()) == expected

order = [0, 3, 6, 9, 1, 4, 7, 10, 2, 5, 8, 11]
ordered = build("ordered", logs)
mixed = build("mixed", logs.take(order))
for ds in (ordered, mixed):
    check(ds, window, ["L06", "L07"])
    print(ds.stats.zone_statistics("ts_idx").to_pylist())
```

`zone_statistics` 读取已保存的统计。要核对原始文件和段版本，可以直接读本例的唯一索引段。两者的统计值一致，文件的 schema 元数据还多了 `null_bitmap`。

```python
index, = ordered.describe_indices()
segment, = index.segments
path = Path(root.name) / "ordered.lance" / "_indices" / segment.uuid
reader = LanceFileReader(path / "zonemap.lance")
raw = reader.read_all().to_table()
print(segment.index_version, raw.schema.metadata)
print(reader.metadata().major_version, reader.metadata().minor_version)
assert raw.to_pylist() == ordered.stats.zone_statistics(index.name).to_pylist()
```

接下来分别改动 fragment 边界和空值位图，使用独立的临时表，不影响上面的有序表。

```python
split = build("split", logs, per_file=6)
assert split.stats.zone_statistics("ts_idx")["zone_length"].to_pylist() == [4, 2, 4, 2]
check(split, window, ["L06", "L07"])

times = logs["ts"].to_pylist()
times[5] = None
missing = logs.set_column(1, "ts", pa.array(times))
for bitmap in (False, True):
    ds = build(f"missing-{bitmap}", missing, bitmap=bitmap)
    check(ds, "ts IS NULL", ["L05"])
```

最后对有序表作一次删除、一次追加。更新索引前后，索引文件里的统计从三条变成四条，查询结果保持一致。

```python
ordered.delete("event = 'L07'")
check(ordered, window, ["L06"])
late = pa.table({"event": ["L99"], "ts": [t0 + timedelta(minutes=6, seconds=30)]})
ds = lance.write_dataset(late, Path(root.name) / "ordered.lance", mode="append")
check(ds, window, ["L06", "L99"])
assert ds.stats.zone_statistics("ts_idx").num_rows == 3
ds.optimize.optimize_indices()
assert ds.stats.zone_statistics("ts_idx").num_rows == 4
check(ds, window, ["L06", "L99"])
```
