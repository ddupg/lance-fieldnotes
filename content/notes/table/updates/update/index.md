---
title: 条件更新与合并更新
description: 用四行数据对照 update 和 merge_insert，区分匹配、插入和删除，理解增量回填与全量同步的区别。
weight: 10
---

本文基于 Lance `v15.0.0`。本篇只看更新后哪些行会变。

| id | text | score |
|---:|---|---:|
| 10 | pear | 60 |
| 20 | apple | 50 |
| 30 | plum | 80 |
| 40 | fig | 40 |

我们要把 apple 从 50 分改成 90 分，fig 从 40 分改成 70 分。选哪个接口，取决于**新分数从哪里来**。

| 手里有什么 | 适合的接口 |
|---|---|
| 一条换算规则，可以直接用旧分数算出新分数 | `update` |
| 一个模型刚算完的结果表，里面有 `id` 和新分数 | `merge_insert` |

## 示例表 {#example}

运行下文代码前，先执行[表目录与快照里的公共示例](../../structure/layout/#example)，得到 `base`、`fresh()` 和 `scores()`。每次调用 `fresh()` 都从同样四行开始。要把模型分数保存到另一列，见[加列与回填](../backfill/)。

## 条件更新

只给低于 60 分的水果重新计分。换算规则是旧分数乘 2，再减 10。

![按 score 小于 60 筛选，只有 id 20 和 40 的分数从 50、40 变成 90、70。](filter.excalidraw.svg)

沿着第二行读，50 满足条件，换算后得到 90。第一行恰好是 60，原样保留。

```python
ds = fresh()
ds.update({"score": "score * 2 - 10"}, where="score < 60")
assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70)]
```

`where` 决定改哪些行，字典里每个值都是计算新值的 SQL 表达式。**省略 `where` 会更新所有行。** 如果要把文本改成固定字符串，表达式里还需要 SQL 的引号，例如 `{"text": "'apple'"}`。

## 按键合并

换个场景，模型发来三条结果。两条属于已有水果，还有一种新水果 lime。原表叫 **target**，本批结果叫 **source**。用 `id` 把两边的记录对齐，就得到三种情况。

![按 id 匹配。10、30 只在原表，20、40 两边都有，50 只在本批。](join.excalidraw.svg)

图里的每一行都是一条独立规则。这里保留 10 和 30，更新 20 和 40，插入 50。把更新和插入合在一次提交里，通常叫 **upsert**。

```python
ds = fresh()
source = pa.table({
    "id": [20, 40, 50],
    "text": ["apple", "fig", "lime"],
    "score": [90, 70, 65],
})
(ds.merge_insert("id")
   .when_matched_update_all()
   .when_not_matched_insert_all()
   .execute(source))
assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70), (50, 65)]
```

| 这条记录出现在哪里 | 可以指定的动作 | 本例 |
|---|---|---|
| 两边都有 | `when_matched_update_all()` 或 `when_matched_delete()` | 更新 |
| 只有 source 有 | `when_not_matched_insert_all()` | 插入 |
| 只有 target 有 | `when_not_matched_by_source_delete()` | 没指定，保留 |

如果只接受更高的分数，可以写 `when_matched_update_all("source.score > target.score")`。先按 `id` 匹配，再判断分数。已有的水果即使没有涨分，也不会变成待插入的新水果。

## 部分列与空值

第二天，模型只重算了 apple 和 fig。这次 source 只有两列，连 `text` 都没带。

```python
ds = fresh()
patch = pa.table({"id": [20, 40], "score": [90, 70]})
ds.merge_insert("id").when_matched_update_all().execute(patch)
assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70)]
assert sorted(ds.to_table()["text"].to_pylist()) == ["apple", "fig", "pear", "plum"]
```

这里的 `update_all` 用 source 提供的列更新匹配行。**缺一列**表示保留原列。如果要把 apple 的分数清空，需要显式提供 `score`，写入与目标列类型相同的空值。

```python
clear = pa.table({"id": [20], "score": pa.array([None], type=pa.int64())})
ds.merge_insert("id").when_matched_update_all().execute(clear)
assert scores(ds) == [(10, 60), (20, None), (30, 80), (40, 70)]
```

`pa.array([None])` 默认推断为 Arrow 的 `null` 类型，和原列的 `int64` 不匹配。这里把类型写全，才能表达「这一格的值为空」。原列还要允许空值。

## 未匹配的行

**缺一行**要看 source 代表的范围。下图两次都只收到 20 和 40。第一行表示一次增量回填，第二行表示用完整名单同步全表。

![同样只收到 id 20 和 40，增量回填会保留 10 和 30，完整同步带删除规则时会删除 10 和 30。](missing.excalidraw.svg)

只有当 source 确实代表同步范围内的完整名单时，才能把缺席解释为删除。把这个动作加到每天的增量批次里，会把当天没重算的水果也删掉。

```python
ds = fresh()
snapshot = pa.table({
    "id": [20, 40], "text": ["apple", "fig"], "score": [90, 70],
})
(ds.merge_insert("id")
   .when_matched_update_all()
   .when_not_matched_by_source_delete()
   .execute(snapshot))
assert scores(ds) == [(20, 90), (40, 70)]
```

## 部分范围的同步

假设这次名单只负责 `id < 30` 的范围，名单里只剩 apple。先把 source 限制为 apple，再把同一个范围写到删除条件里。

```python
ds = fresh()
only_apple = snapshot.slice(0, 1)
(ds.merge_insert("id")
   .when_matched_update_all()
   .when_not_matched_by_source_delete("id < 30")
   .execute(only_apple))
assert scores(ds) == [(20, 90), (30, 80), (40, 40)]
```

pear 和 plum 都没有出现在名单里。pear 的 `id = 10` 在同步范围内，所以删除。plum 的 `id = 30` 不在范围内，仍保留 80 分。只过滤 source 而省略删除条件，还会把 plum 和 fig 一起删掉。

这个例子给的是完整的目标字段。`v15.0.0` [不支持](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/merge_insert/job.rs#L1652-L1662)把前面只带 `id`、`score` 的部分列输入和删除未匹配旧行的动作直接组合。同步范围和输入 schema 都要事先明确。

## 相近的接口

| 需求 | 接口 |
|---|---|
| 已知都是新行，[直接追加](../../io/write/) | `lance.write_dataset(..., mode="append")` |
| 按条件[删除已有行](../../io/delete/) | `ds.delete("score < 60")` |
| 用已有列[算出新列](../backfill/) | `ds.add_columns({"passed": "score >= 60"})` |
| 按键把另一张表的新列接到原表上 | `ds.merge(..., left_on="id")` |
| 按键改已有列，或按匹配结果增删行 | `ds.merge_insert("id")` |

这里的 `id` 是自己写入的业务编号。示例特意按它排序后检查结果，因为更新可能改变行的物理顺序。下一篇用同一批分数看[行重写与列重写](../rewrite/)。

源码可从 [LanceDataset](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py) 和 [MergeInsertBuilder](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/_dataset/merge_insert.py) 读起。
