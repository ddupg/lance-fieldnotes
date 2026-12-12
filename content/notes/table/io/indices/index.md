---
title: 索引覆盖
description: 给水果表建 BTree 后再追加和删除，跟踪索引覆盖的 fragment，理解查询如何补读新行、排除旧命中。
weight: 60
---

本文基于 Lance `v15.0.0`。

给 `score` 建好索引时，全表只有 apple 得了 50 分。之后追加 lime，也是 50 分。旧的索引文件不会因为追加自动长出一条记录，为什么查 `score = 50` 还能读到两行？

## 索引与 segment

Lance 用名字标识一个逻辑索引。索引可以拆成多个独立的**索引段**（segment），每个 segment 有自己的 UUID 和文件，负责一组 fragment。下面用 BTree 做例子。BTree 能按分数找到候选行，本文只关心它能负责表的哪一部分。

从[示例表](../../structure/layout/#example)开始，给最初四行建索引，再追加一行。

```python
ds = fresh()
ds.create_scalar_index("score", "BTREE", name="fruit_score")
ds.insert(pa.table({"id": [50], "text": ["lime"], "score": [50]}))

def coverage(ds):
    index = next(i for i in ds.describe_indices() if i.name == "fruit_score")
    return {fid for segment in index.segments for fid in segment.fragment_ids}

assert ds.version == 3
assert [f.fragment_id for f in ds.get_fragments()] == [0, 1]
assert coverage(ds) == {0}
```

| 快照 | 表中的 fragment | `fruit_score` 覆盖的 fragment |
|---|---|---|
| 版本 1，建表 | 0 | 还没有索引 |
| 版本 2，建索引 | 0 | 0 |
| 版本 3，追加 | 0、1 | 0 |

manifest 的 `index_section` 指向索引元数据区。其中每个 `IndexMetadata` 描述一个 segment。`fragment_bitmap` 是一组 fragment ID，告诉读者这个 segment 的覆盖范围。对同一个索引，把各段当前覆盖的 fragment 合在一起，再从表的完整列表里减掉它们，就能找出还需要扫描的部分。

## 一次等值过滤

![对 score 等于 50 的查询，fragment 0 用 BTree 找到 apple，fragment 1 扫描找到 lime。](coverage.excalidraw.svg)

图中两行各有一个命中。索引只回答了 fragment 0 的问题。即使索引对这个等值条件能给出精确结果，fragment 1 的新数据仍要应用相同条件。

```python
def matches(ds, use_index=True):
    result = ds.to_table(columns=["id"], filter="score = 50",
                         use_scalar_index=use_index)
    return sorted(result["id"].to_pylist())

print(ds.scanner(columns=["id"], filter="score = 50").explain_plan())
assert matches(ds) == matches(ds, False) == [20, 50]
```

这次计划中能看到 `ScalarIndexQuery` 使用了 `fruit_score`，上层 `LanceRead` 负责两个 fragment。执行器可以在一次读取中处理这两部分，不一定显示两棵独立的计划树。关闭标量索引再算一次，是验证这条查询有没有漏行的直接方法。

如果显式指定 `fast_search=True`，在使用索引的这条查询里会跳过没有覆盖的 fragment。对照默认查询就能看到区别。

```python
fast = ds.to_table(columns=["id"], filter="score = 50", fast_search=True)
assert fast["id"].to_pylist() == [20]
```

lime 仍然在表里，只是这次查询没有去读 fragment 1。需要完整结果时，要把这个选项和索引覆盖进度放在一起看。

## 补建与删除

先让索引覆盖新增的 lime，再删除原来得 50 分的 apple。

```python
ds.optimize.optimize_indices()
assert coverage(ds) == {0, 1}
assert matches(ds) == [20, 50]

ds.delete("id = 20")
assert coverage(ds) == {0, 1}
assert matches(ds) == matches(ds, False) == [50]
```

这次覆盖集合没有缩小。fragment 0 还有其他三行，索引对它仍有用。读者要把候选行和当前快照的[删除向量](../delete/)对照，剔除 apple。**索引覆盖某个 fragment，并不保证索引中每个旧位置在当前快照都可见。**

## 索引失效的范围

回到删除前的快照，设想把 apple 从 50 分改成 90 分。查 50 要排除旧命中，查 90 还要找到这条记录。只按删除向量过滤旧地址，无法解决所有更新方式。

| 数据发生的变化 | 查询还要做什么 |
|---|---|
| 追加新 fragment | 扫描索引尚未覆盖的 fragment |
| 行重写 | 排除旧位置，在新 fragment 中查找 |
| 同一 fragment 内替换整列 | 对依赖这列的索引撤销受影响的 fragment 覆盖，重新判断 |
| [Data Overlay](../../updates/data-overlay/) 修改少量位置 | 识别建索引后变过的值，排除旧命中并重算 |
| [文件合并](../../maintenance/compaction/)改变物理地址 | 更新地址映射或撤销失效的覆盖，见[索引 Remap](../../../indices/remap/) |

还有一个容易混淆的名字 `covering_fields`。它声明索引携带哪些**列值**，`fragment_bitmap` 描述负责哪些 **fragment**。要从索引直接返回列值，还必须[逐段核对实际存储的 schema](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/index.md#serving-carried-columns)，不满足条件时仍要去数据文件取值。假设一份按 `score` 查找的索引还带上 `text` 供直接返回。即使分数没改，只把 apple 改名为 apple-red，旧索引里的名字也过期了。判断更新是否影响索引，必须把携带的列一起考虑。

索引文件的具体结构见 [Indices](../../../indices/)。表格式侧可核对 [IndexMetadata](https://github.com/lance-format/lance/blob/v15.0.0/protos/table.proto#L346-L460)、[索引的覆盖规则](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/index.md#basic-concepts)和[索引覆盖范围计算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/scanner/source.rs#L507-L542)与[逐个 fragment 应用过滤条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/io/exec/filtered_read.rs#L1113-L1191)。
