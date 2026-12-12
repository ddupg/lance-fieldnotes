---
title: 文件合并
description: 用两个 fragment 追踪 compaction 的规划、行地址变化和提交过程，区分删除物化与同一 fragment 内的列文件合并。
weight: 10
---

本文基于 Lance `v15.0.0`。

四行水果分在两个 fragment 里，每个 fragment 各有一个数据文件。删掉 pear 后，第一个文件里还有两行，读的时候才跳过 pear。把剩下的三行一起写到一个新文件里，既少读一个数据文件，也不用再跳过已删除的位置。这是 **compaction** 的一种常见用法。

## 删除物化

沿用[示例表](../../structure/layout/#example)，把每个文件限制在两行。先做[删除](../../io/delete/)，再看合并计划。

```python
from lance.optimize import Compaction

ds = fresh(max_rows_per_file=2, max_rows_per_group=2)
ds.delete("id = 10")

def layout(ds):
    return [(f.fragment_id, f.metadata.physical_rows, f.metadata.num_deletions)
            for f in ds.get_fragments()]

opts = {"target_rows_per_fragment": 4}
plan = Compaction.plan(ds, opts)
assert len(plan.tasks) == 1
assert layout(ds) == [(0, 2, 1), (1, 2, 0)]
```

三个数字依次是 fragment ID、物理行数、已删除行数。计划里只有一个任务，要一起重写两个 fragment。生成计划本身不会改表。下面的 `compact_files` 用相同参数重新规划并执行。

```python
metrics = ds.optimize.compact_files(**opts)
assert layout(ds) == [(2, 3, 0)]
assert scores(ds) == [(20, 50), (30, 80), (40, 40)]
assert (metrics.fragments_removed, metrics.fragments_added) == (2, 1)
```

下面每行依次是业务编号 `id`、水果名和[行地址](../../io/row-id/)。行地址写成 `(fragment ID, 行偏移)`。

![旧 fragment 0 中的 pear 已被删除，apple 从 (0, 1) 移到 (2, 0)。旧 fragment 1 中的 plum 和 fig 依次移到 (2, 1) 和 (2, 2)。](compact.excalidraw.svg)

左上角的 pear 被跳过，apple 就成为右边新文件的第一行。plum、fig 紧跟在它后面，三行的偏移依次是 0、1、2。

**删除物化**指重写时只写仍可见的行，让删除结果体现在新文件里。合并前后，读者都看到三行。物理行数从 4 变成 3，目标行数 4 并不要求把新文件填满。

## 两次提交

这次调用从版本 2 走到了版本 4。中间的版本 3 也可以单独打开。

```python
assert ds.version == 4
reserved = lance.dataset(ds.uri, version=3)
assert layout(reserved) == [(0, 2, 1), (1, 2, 0)]
```

| 版本 | 提交操作 | 读者看到的 fragment |
|---:|---|---|
| 2 | `Delete`，标记 pear 已删除 | 0、1 |
| 3 | `ReserveFragments`，预留编号 2 | 0、1 |
| 4 | `Rewrite`，用新 fragment 替换原来的两个 | 2 |

先预留编号，提交方就能在发布前确定新行地址。若已有 BTree 用旧地址定位 apple，就可以把 `(0, 1)` 换成 `(2, 0)`。预留编号不会提前暴露新行。最终提交仍以任务规划时读取的版本 2 检查[并发冲突](../../versions/conflicts/)，避免忽略重写期间发生的删除。

## 合并条件

默认规划器按 manifest 里 fragment 的顺序找相邻的候选。普通小文件要有邻居才值得合并，删除比例高的 fragment 即使单独一个也值得重写。

| 判断 | 默认行为 |
|---|---|
| 删除比例 | 已删除行数除以物理行数，严格大于 10% 就可以单独重写 |
| 小文件 | 物理行数低于目标行数时考虑与邻居合并。若能用单个数据文件的大小判断，达到 `min_bytes_per_file` 就排除 |
| [索引覆盖](../../io/indices/) | 按索引片段（segment）的覆盖范围划分任务，避免把只建了部分索引的新 fragment 误标为已全部覆盖 |

默认目标是 1,048,576 行，`min_bytes_per_file` 默认为输出文件大小上限的 95%。多文件、带删除标记或带 [Data Overlay](../../updates/data-overlay/) 的 fragment 无法用一个文件的大小代表重写后的体积，这时小文件判断只看行数。

例如，把四行写进**同一个** fragment，删掉一行，删除比例正好是 25%。把阈值从 25% 调到 24%，合并计划就会改变。

```python
single = fresh()
single.delete("id = 10")

def tasks(threshold):
    options = {"materialize_deletions_threshold": threshold}
    return len(Compaction.plan(single, options).tasks)

assert tasks(0.25) == 0
assert tasks(0.24) == 1
```

再看索引。假设先给 fragment 0 建 BTree，再追加 fragment 1。两个都很小，但 BTree 只认识第一个。按上述边界分组后，每组都只剩一个小 fragment，若没有其他重写原因，这次就没有合并任务。索引如何跟随行地址变化，见[索引 Remap](../../../indices/remap/)。

## 列文件合并

另一类小文件来自逐列回填。给四行水果加一列 `passed`，同一个 fragment 里就有了两个文件。只想减少一次打开文件的开销，可以让 **repack** 把分散的列重新装入较少的文件。

```python
wide = fresh()
wide.add_columns({"passed": "score >= 60"})
assert len(wide.get_fragment(0).metadata.files) == 2

wide.optimize.compact_files(scope="repack_columns", max_data_files_per_fragment=1)
assert len(wide.get_fragment(0).metadata.files) == 1
assert layout(wide) == [(0, 4, 0)]
```

这里仍是 fragment 0，行地址和索引覆盖都没变。默认不设 `max_data_files_per_fragment`，也就不会单凭列文件多而触发 repack。这个参数是触发条件，不能保证合并后一定达标。例如，repack 会跳过含 V1 文件的 fragment，也不会移走包含 [Blob](../../extensions/blob/) 列的文件。

如果一次调用同时规划了 fragment 重写和列文件合并，Lance 先发布 `Rewrite`，再单独提交列文件替换 `DataReplacement`。后者失败时，前者仍然生效。

最后，`metrics.files_removed` 统计从这次布局中移除的文件。版本 3 还要读原来的文件，它们何时能从存储中删除，见[版本清理](../cleanup/)。

源码入口包括[候选判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/planning.rs#L970-L1018)、[索引覆盖分组](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/planning.rs#L1739-L1795)、[编号预留与提交](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/commit.rs)和[列文件合并](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/repack.rs)。
