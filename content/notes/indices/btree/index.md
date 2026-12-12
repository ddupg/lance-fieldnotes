---
title: BTree
description: 从三笔同为 50 元的订单看 Lance BTree 怎样处理跨页的重复值。拆开两份索引文件，跟踪范围查询的页内比较和回表过程，再看新订单如何并入已有索引。
weight: 11
---

本文基于 Lance `v15.0.0`。

一家商店要核对金额在 50 到 70 元之间的订单，两端都算。下面是按下单顺序写入的 11 笔订单，`order_id` 是订单号，`amount` 以元为单位。

| 行地址 | `order_id` | `amount` |
|---:|---:|---:|
| 0 | 51 | 79 |
| 1 | 52 | 120 |
| 2 | **53** | **50** |
| 3 | 54 | 39 |
| 4 | **55** | **50** |
| 5 | 56 | 99 |
| 6 | 57 | 19 |
| 7 | **58** | **65** |
| 8 | **59** | **50** |
| 9 | 60 | 159 |
| 10 | 61 | 29 |

查 `amount BETWEEN 50 AND 70`，命中 4 笔。把上限从 70 放宽到 79，第一行也算进来了。**多找到一笔，BTree 在页内需要比较的记录却从 8 条降到了 4 条。**

要看懂这个变化，先看三笔 50 元的订单。按金额排序后，这三笔紧挨着，却正好被一道页边界分开了。查询范围碰到页边界时，有的页需要检查每条记录，有的页只看首尾金额就够了。

## 按金额分页 {#pages}

原表的行保持下单顺序。建 BTree 时，Lance 另外取出每笔订单的金额和**行地址**（`_rowaddr`），把两者配成一对，按金额升序排列。表里这批行放在同一个行分组（fragment 0）内，行地址恰好等于从 0 开始的行偏移。

排好序的记录每隔一定行数切成一页。为了看到页边界，本例把每页容量从默认的 4,096 条调到 4 条。按金额建的这份索引叫 `by_amount`，它只有一个索引段（segment），在 `_indices/<UUID>/` 下写出两份文件。

- `page_data.lance` 存有序记录。`values` 列存金额，`ids` 列存对应的行地址。每笔订单占一条记录，金额重复也保留。
- `page_lookup.lance` 存页目录。每页占一行，记录页号 `page_idx`、首尾值 `min` 和 `max`，以及空值个数 `null_count`。本例三页的空值个数都是 0。

![页目录指向三页金额和行地址。50 元出现在页 0 的末尾和页 1 的开头，65 元也在页 1。](pages.excalidraw.svg)

图中左边是页目录，右边把 `page_data.lance` 按页分组，每个金额下方就是对应的行地址。沿着橙色的三个 50 往下看，读到的地址分别是 2、4 和 8。沿着 65 往下看，读到的是 7。这里展示一次实际写出的顺序，同一金额下各个地址的先后没有保证。

### 页号与文件位置

页目录的 schema 元数据里存着 `batch_size = 4`。在本例的单个 `page_data.lance` 文件里，页号乘以 `batch_size` 就得到该页的起始行。

| `page_idx` | `min` | `max` | 在 `page_data.lance` 里的行区间 |
|---:|---:|---:|---|
| 0 | 19 | 50 | `[0, 4)` |
| 1 | 50 | 79 | `[4, 8)` |
| 2 | 99 | 159 | `[8, 11)` |

比如页 1 的第三条记录，在索引文件里的行号是 `1 × 4 + 2 = 6`。读这行得到 `(values=65, ids=7)`。去原表的地址 7 取 `order_id`，才拿到订单号 58。这里有三个不同的数字，**6 用来读索引，7 用来读原表，58 是业务结果**。

这里说的页是 BTree 组织和查找记录的单位。用文件读取器检查这份小文件，`values` 和 `ids` 两列各自只有一个[文件数据页](../../file/pages/)。三个 BTree 页完全可以放进同一个文件数据页。查询时先算出[索引文件里的行区间](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/lance_format.rs#L340-L374)，文件读取器再按编码把行区间换成字节范围。

### 两层查找

常见的树形索引会从根沿着子节点逐层找到叶子。Lance 的这份 BTree 在文件里只需保存两层信息。打开索引时，[读入整份页目录](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L2644-L2659)，在内存里对有序的 `min` 列做二分查找。选出页号后，再按需加载下面的有序记录。

按默认大小算，单个索引段有 100 万条金额记录，目录只要 `⌈1000000 ÷ 4096⌉ = 245` 行。上层可以很小，下层仍然要存 100 万对金额和行地址。页越大，目录越短，但查一笔金额时，落到页内要检查的记录也可能越多。

这种取舍适合原表写入顺序和金额无关、金额种类又很多的情况。精确核对一笔付款或查询一个窄区间时，只要检查少量索引页。若每次对账都要返回绝大多数订单，读出大量地址再回表取订单号，收益就会缩小。

## 跨页的重复值 {#boundaries}

先找全部 50 元的订单。对 `min = [19, 50, 99]` 做二分查找，第一个起点不小于 50 的是页 1。若从这里直接开始取数据，就会漏掉页 0 最后一笔 50 元的订单。

Lance 的[等值查询](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L1118-L1183)会向左多看一组。先找到严格小于 50 的最大页起点，这里是 19。若有多页的起点都是 19，就退到这组的第一项，再用各页的 `max` 筛选。这样，起点较小但末尾已经包含 50 的页也能进入候选。

| 条件 | 页目录的判断 | 页内核对后的订单号 |
|---|---|---|
| `amount = 50` | 页 0 的末尾和页 1 的开头都等于 50 | 53、55、59 |
| `amount = 68` | 68 落在页 1 的范围 `[50, 79]` | 空。页内只有 50、50、65、79 |
| `amount = 85` | 页 1 到 79 结束，页 2 从 99 开始 | 空。查完目录就能确定 |

后两次查询结果一样，但查询 68 需要检查页 1，查询 85 连页内记录都不必看。页目录只能说明某个值**可能**存在。BTree 还能继续在索引内部核对金额，给出精确的行地址。需要订单号时再用这些地址去读原表，这一步常叫**回表**。

## 范围查询的代价 {#ranges}

查 `[50, 70]` 也要回看页 0。它的 `max = 50` 刚刚够到下限。页 1 的起点是 50，终点 79 超过了上限，只有部分记录符合条件。页 2 的起点是 99，直接跳过。

对需要检查的页，Lance 把这一页的 `values` 和 `ids` 组成一个 `FlatIndex`。它对页内的金额列计算条件，得到一组真假值，再按真假值筛选地址。页 0 的结果是 `[假, 假, 假, 真]`，页 1 的结果是 `[真, 真, 真, 假]`。

![相同的页在三种区间下分别需要检查 8、4、4 条记录。扩大上限后页 1 整页命中，排除下限后页 0 整页跳过。](bounds.excalidraw.svg)

图中绿色是命中的金额。第二排和第三排都只比较了 4 条记录，省下的工作却不同。

- **上限放宽到 79。** 页 1 从 50 到 79，整个区间都在查询范围内。Lance 仍要拿到页 1 里的行地址，但能直接接收全部四条。只剩页 0 需要逐项判断。
- **下限改成严格大于 50。** 页 0 最大也只有 50，可以整页跳过。页 1 里的两条 50 都要排除，只有 65 符合条件。

[范围查找](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L1185-L1316)把候选页分成 `Matches::Some` 和 `Matches::All`。前者需要[在页内计算条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree/flat.rs#L360-L423)，后者可以[直接取该页的地址](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L2575-L2596)。目录筛选有时会多留一页。例如查 `[50, 99)` 时，虽然上限不含 99，这个版本仍把 `min = 99` 的页 2 留了下来。页内再按 `amount < 99` 排除这三条，最终不会返回 99 元的订单。

### 页缓存与比较行数

下面用同一个新打开的 Dataset 依次执行几次查询。`index_comparisons` 在这条路径上按进入页内条件计算的行数累计。一个区间有两个端点，检查一行仍记一次。它不计目录中的二分查找，也不能用来推算 CPU 实际执行了多少条比较指令。

| 金额范围 | 返回订单数 | `index_comparisons` | `parts_loaded` | `index_cache_hits` |
|---|---:|---:|---:|---:|
| `[50, 70]` 首次 | 4 | 8 | 2 | 0 |
| `[50, 70]` 再查 | 4 | 8 | 0 | 2 |
| `[50, 79]` | 5 | 4 | 0 | 2 |
| `(50, 70]` | 1 | 4 | 0 | 1 |
| `[50, 99)` | 5 | 7 | 1 | 2 |

第一次查询加载了页 0 和页 1。第二次[从缓存取出这两页](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L2504-L2568)，省去了重新加载的工作，页内的 8 条记录仍要比较。最后一次新加载了只有 3 条记录的页 2，于是比较行数为 `4 + 0 + 3 = 7`。

`parts_loaded` 统计这里加载了几个 BTree 页。多个页的范围可以一起提交给文件读取器，一次查询还要回表取订单号。因此，加载两页和发出两次存储请求是不同的计数。

## 新订单与旧索引 {#append}

再写入两笔订单。订单 62 付了 59 元，订单 63 的金额还没录入，记为 `NULL`。新数据写入 fragment 1，已经建好的 `by_amount` 仍然只覆盖 fragment 0。

此时再查 50 到 70 元的订单，立刻能多查到订单 62。原因是 Lance 会用索引查 fragment 0，再按原条件扫描[尚未覆盖的 fragment](../../table/read/#indices)。此时打开旧的 `page_data.lance`，里面仍只有 11 行，找不到 59。

### 归并与重新分页

执行 `ds.optimize.optimize_indices()` 后，当前版本的 `by_amount` 指向新的索引段，覆盖 fragment 0 和 1。原来的 11 条索引记录早已按金额排好，新加入的记录也排好序后，就能[把两路记录按金额归并](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L2823-L2869)，按原来的页容量重新分页。

![旧索引三页，加上 59 元和一笔空金额的订单，按金额归并后变为四页。三条 50 元都落在页 1。](merge.excalidraw.svg)

图中的橙色格是两条新增记录。空值排在最前面，把原先页 0 末尾的 50 挤进了页 1。现在三条 50 和一条 59 恰好占满页 1。查 `[50, 70]`，页 0 的最大金额只有 39，页 1 整页命中，只需逐项检查页 2 里的 65、79、99、120。返回的 5 个订单号和优化前相同。

这也说明了维护成本从哪里来。本例只从新增数据里提取了两条待索引的记录，输出的新索引段却有 13 条记录，还要重新生成页目录。合并时能复用旧索引里的金额和行地址，省掉重新从表里读取旧金额的工作。

### 空值与否定条件

合并后页 0 的第一项是空值，最后一项是 39。页目录里的 `min` 和 `max` [直接取自排好序的首尾两条](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L3466-L3482)，因此这一页的 `min = NULL`、`max = 39`、`null_count = 1`。只看 `min` 为空，不能认为整页都没有金额。

- 查 `amount IS NULL`，先通过目录找到含空值的页，再取出空值所在的地址，结果只有订单 63。
- 查 `NOT (amount = 50)`，不能把三笔 50 元以外的所有订单都返回。订单 63 的金额未知，取反后仍然未知。Lance 在[否定条件下跟踪空值](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/expression.rs#L2123-L2133)，即使页 0 里不可能有 50，也会[把含空值的页补进来](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L3265-L3288)，最终只返回 9 笔。

## 行地址与索引版本 {#versions}

本例建表时打开了[稳定行 ID](../../table/row-id/)。前 11 笔订单的行 ID 和行地址刚好相等，只有看到新增的订单 62，才能分清索引里存的是哪个数。

| 订单 62 的标识 | 实际值 | 值的来源 |
|---|---:|---|
| `order_id` | 62 | 商店写入的订单号 |
| `_rowid` | 11 | 这张表分配的稳定行 ID |
| `_rowaddr` | 4,294,967,296 | fragment 1 的第 0 行，`1 × 2³² + 0` |
| 新索引中与 `values = 59` 配对的 `ids` | 4,294,967,296 | 建索引时记录的行地址 |

读取 BTree 时要看索引段的 `index_version`。版本 0 的 `ids` 按 `_rowid` 解释，版本 1 按 `_rowaddr` 解释。把示例里的 `enable_stable_row_ids` 改成 `False`，新建的 BTree 版本会从 1 变成 0，但 59 对应的 `ids` 仍是 4,294,967,296。

这是因为在未启用稳定行 ID 的表里，行 ID 就等于行地址。这个版本的 BTree [建索引时取行地址](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L4293-L4302)，遇到两者相同的表，[沿用版本 0 的标记](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/index/scalar.rs#L652-L669)，旧客户端也能理解这些值。**启用稳定行 ID 后，行地址仍会随数据搬动而变化。** 表合并小文件后，旧地址怎样换成新地址，见[索引 Remap](../remap/)。

[格式文档中的 `key_layout`](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/scalar/btree.md#key-layout)还描述了实验性的版本 2，可以把多个字段编码成一个排序键。`v15.0.0` 的 [BTree 插件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L121-L138)当前版本为 1，[Python 标量索引入口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L3222-L3235)也只接受单列。给 `amount` 和 `order_id` 分别建索引，得到的是两份独立的索引。

## 本地复现 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。下面几段在同一 Python 会话里依次运行。临时目录 `root` 在实验期间需要保留。

### 建表与索引

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.file import LanceFileReader
from lance.indices import IndexConfig

root = tempfile.TemporaryDirectory()
path = Path(root.name) / "orders.lance"
data = pa.table({
    "order_id": range(51, 62),
    "amount": [79, 120, 50, 39, 50, 99, 19, 65, 50, 159, 29],
})
ds = lance.write_dataset(data, path, enable_stable_row_ids=True)
config = IndexConfig("btree", {"zone_size": 4})
ds.create_scalar_index("amount", config, name="by_amount")
```

`zone_size` 的单位是索引记录数，写入页目录后叫 `batch_size`。通常直接用 `ds.create_scalar_index("amount", "BTREE")` 即可，写入器会用[默认页容量](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/btree.rs#L4370-L4389)。

### 索引文件

本例只有一个索引、一个索引段。每次从当前表版本的 `describe_indices()` 取出 UUID，可以避免把旧版本保留的文件当成当前索引。

```python
def index_files(ds):
    segment, = ds.describe_indices()[0].segments
    folder = path / "_indices" / str(segment.uuid)
    lookup = LanceFileReader(folder / "page_lookup.lance").read_all().to_table()
    reader = LanceFileReader(folder / "page_data.lance")
    print(segment.index_version, sorted(segment.fragment_ids))
    print(lookup.schema.metadata[b"batch_size"], lookup.to_pydict())
    print([len(c.pages) for c in reader.metadata().columns])
    return reader.read_all().to_table()

print(index_files(ds).to_pydict())
```

### 执行计划与统计

`check` 返回按订单号排好序的结果，便于与禁用标量索引的扫描对照。每次打印的三个计数依次是页内比较行数、新加载的页数和命中缓存的页数。

```python
def check(ds, condition):
    stats = []
    scan = ds.scanner(columns=["order_id"], filter=condition,
                      scan_stats_callback=stats.append)
    print(scan.explain_plan())
    ids = sorted(scan.to_table()["order_id"].to_pylist())
    baseline = ds.to_table(columns=["order_id"], filter=condition,
                           use_scalar_index=False)
    assert ids == sorted(baseline["order_id"].to_pylist())
    s = stats[-1]
    print(ids, s.index_comparisons, s.parts_loaded, s.index_cache_hits)
    return ids

ds = lance.dataset(path)
query = "amount BETWEEN 50 AND 70"
assert check(ds, query) == [53, 55, 58, 59]
assert check(ds, query) == [53, 55, 58, 59]
assert check(ds, "amount BETWEEN 50 AND 79") == [51, 53, 55, 58, 59]
assert check(ds, "amount > 50 AND amount <= 70") == [58]
assert check(ds, "amount >= 50 AND amount < 99") == [51, 53, 55, 58, 59]
assert check(ds, "amount = 50") == [53, 55, 59]
assert check(ds, "amount = 68") == []
assert check(ds, "amount = 85") == []
```

第一次查询的计划里可以找到下面这一行。

```text
ScalarIndexQuery: query=[amount >= 50 && amount <= 70]@by_amount(BTree)
```

索引内部按金额排序，也不意味着查询结果会按金额返回。比如在追加新订单前，专门取金额最低的三笔，检查同一版本的 Python 扫描计划。

```python
scan = ds.scanner(columns=["order_id", "amount"], order_by=["amount"], limit=3)
print(scan.explain_plan())
assert scan.to_table()["order_id"].to_pylist() == [57, 61, 54]
```

这里实际看到的是 `SortExec: TopK(fetch=3)` 和 `LanceRead`。本次计划读出数据后再选前三名。判断某个查询是否真的利用了索引顺序，需要看具体的执行计划。

### 追加与优化

```python
more = pa.table({"order_id": [62, 63], "amount": [59, None]})
ds = lance.write_dataset(more, path, mode="append")
assert check(ds, query) == [53, 55, 58, 59, 62]
print(index_files(ds).num_rows)
ds.optimize.optimize_indices()
print(index_files(ds).to_pydict())
assert check(ds, query) == [53, 55, 58, 59, 62]
assert check(ds, "amount IS NULL") == [63]
assert check(ds, "NOT (amount = 50)") == [51, 52, 54, 56, 57, 58, 60, 61, 62]
print(ds.to_table(filter="order_id = 62", with_row_id=True,
                  with_row_address=True).to_pydict())
```

优化前后，范围查询都能查到订单 62。变化的是索引段的覆盖范围和页目录。最后一行把订单 62 的 `_rowid` 和 `_rowaddr` 一起读出来，可以和新 `page_data.lance` 中金额 59 下的 `ids` 直接对照。
