---
title: 聚簇元数据
description: 用按分数组织的两批水果解释 clustering_id 的含义，区分布局规则、实际排列和可用于跳过数据的统计信息。
weight: 30
---

本文基于 Lance `v15.0.0`。

查找 `score >= 60` 的水果。每个 fragment 存两行，假设读者能拿到每个 fragment 准确的分数上下界。按[示例表](../../structure/layout/#example)的顺序写入，前两行是 60、50 分，后两行是 80、40 分。

![原顺序下两个 fragment 的分数范围是 50 到 60、40 到 80，都需要读取。按分数升序写入后，第一个 fragment 的范围是 40 到 50，可以跳过。](cluster.excalidraw.svg)

横条两端分别是最低分和最高分。上面两条都碰到或跨过 60 分这条线，两个 fragment 都要读。按分数升序重排后，红色横条完全落在 60 分左边，最高分只有 50。读者可以跳过这个 fragment，只读包含 60、80 分的另一个。

把经常一起读取的数据放在一起，叫作**聚簇**（clustering）。在第二种布局里，读者敢跳过 fragment 0，依据是它的最高分。只知道写入时用过哪条聚簇规则，还推不出这个上界。

## 数据排列与标记

先在 Arrow 中把四行排好序，再交给 Lance 写入。

```python
ordered = base.sort_by([("score", "ascending")])
path = Path(tempfile.mkdtemp(dir=root.name)) / "sorted.lance"
ds = lance.write_dataset(ordered, path, max_rows_per_file=2, max_rows_per_group=2)
parts = ds.get_fragments()
assert [f.to_table()["score"].to_pylist() for f in parts] == [[40, 50], [60, 80]]
assert [f.metadata.clustering_id for f in parts] == [None, None]
```

两组分数已经分开，两个 `clustering_id` 却都为空。普通写入不会观察这几行的排序，再猜出一条规则。反过来，登记规则也不会把已有数据重新排序。

## 定义与引用

假设有个负责组织数据的程序，称为 **provider**。它的第一版规则是按分数升序排列。下面是一条假想的聚簇定义，放在 `Manifest.clustering` 列表中。

| 字段 | 示例值 | 含义 |
|---|---|---|
| `id` | `1` | 表内分配的定义编号，从 1 开始 |
| `columns` | `[2]` | 聚簇列的 [field ID](../../structure/schema/)，这里 2 代表 `score` |
| `provider` | `org.example.fruit` | 解释这条规则的程序标识，区分大小写 |
| `version` | `1` | provider 自己给布局规则分配的版本号 |

升序的含义由这个 provider 解释。它也可以把额外参数放在 `Manifest.table_metadata` 的自定义键下。Lance 要求 `columns` 非空、有顺序且没有重复的 field ID。

组织好的 fragment 可以记录 `clustering_id = 1`，索引的一个独立片段（segment）也可以自己引用定义。下一批如果采用另一套规则，就新建定义 2。**同一个版本里，有些 fragment 可以引用定义 1，有些引用定义 2，还有些不带标记。** 查询时仍要依据有效的统计信息或[索引覆盖](../../io/indices/)来跳过数据。

## 重写后的标记

假设两次独立写入都按分数升序排列，第一批是 `[50, 80]`，第二批是 `[40, 60]`。即使两批都标记了定义 1，顺序拼起来也会得到 `[50, 80, 40, 60]`。80 后面跟着 40，已经不满足升序。

| 操作 | `clustering_id` 的处理 |
|---|---|
| 在同一个 fragment 上记录部分删除，或为它增添一列 | 保留原标记 |
| 普通[文件合并](../compaction/)重写出新 fragment | 不继承输入标记，即使输入的标记相同 |
| [Remap](../../../indices/remap/) 只转换 BTree segment 中的地址 | 即使 UUID 变化也保留标记 |
| 多个索引 segment 合并成一个新 segment | 不自动继承输入标记 |

Rust 的 `DefaultCompactionPlanner::plan_groups` 允许调用方把 fragment 分组，并通过 `output_clustering_id` 指定每组输出使用的定义。Lance 检查提交时该定义是否存在，输出是否真的遵守规则由调用方保证。普通 Python `compact_files` 没有按任意列聚簇的参数。

## 定义变更与兼容性

Rust 写入端通过 `CommitBuilder::with_clustering_definitions` 随 `UpdateConfig` 提交希望保留的完整定义列表。如果表里已有定义 1 和 2，只提交定义 2 就意味着移除定义 1。只要仍有 fragment 或索引 segment 引用定义 1，提交就会失败。

已分配的定义不能原地改写。`max_clustering_id` 记录分配过的最大编号。即使删掉定义 2，下一个编号也是 3，旧编号不会被解释为另一条规则。

这里还有两项会影响旧客户端和历史版本的约束。

- 有聚簇定义、引用或非零 `max_clustering_id` 的版本会设置写入标记 `FLAG_OBJECT_METADATA`。不认识它的写入端应拒绝写入，读取端可以忽略聚簇元数据。
- 若表允许复用 field ID，首次分配定义时会同时启用 field ID 不可复用的约束。这样即使删掉 `score`，以后也不会把字段 2 分给另一列。启用前的快照仍可读，但不能再用 [restore](../../versions/history/) 恢复。清空聚簇定义也不会解除该约束。

源码入口包括[聚簇格式规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/clustering.md)、[定义提交接口](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/commit.rs#L119-L153)、[分组规划](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/optimize/planner.rs#L157-L192)和[聚簇元数据的读写与恢复测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/tests/dataset_clustering_metadata.rs)。
