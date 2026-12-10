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

下面的示例都从这四行出发。每次调用 `fresh()` 都会写一张独立的临时表，方便对照。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa

base = pa.table({
    "id": [10, 20, 30, 40],
    "text": ["pear", "apple", "plum", "fig"],
    "score": [60, 50, 80, 40],
})
root = tempfile.TemporaryDirectory()

def fresh():
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, str(path))

def scores(ds):
    rows = ds.to_table(columns=["id", "score"]).to_pylist()
    return sorted((r["id"], r["score"]) for r in rows)
```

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

## 增量回填与全量同步

第二天，模型只重算了 apple 和 fig。这次 source 只有两列，连 `text` 都没带。

```python
ds = fresh()
patch = pa.table({"id": [20, 40], "score": [90, 70]})
ds.merge_insert("id").when_matched_update_all().execute(patch)
assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70)]
assert sorted(ds.to_table()["text"].to_pylist()) == ["apple", "fig", "pear", "plum"]
```

这里的 `update_all` 用 source 提供的列更新匹配行。**缺一列**表示保留原列，显式传入一列 `NULL` 则会尝试把对应值改成空值。

**缺一行**又是什么含义？比较下面两批都只包含 20、40 的输入。上面是一批补算结果，下面是一份完整名单，携带了这两行的全部字段。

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

若只同步一个分区，还要用删除条件限制 target 的范围。仅仅过滤 source，范围外的旧行也会被判为未匹配。

## 相近的接口

| 需求 | 接口 |
|---|---|
| 已知都是新行，直接追加 | `lance.write_dataset(..., mode="append")` |
| 按条件删除已有行 | `ds.delete("score < 60")` |
| 用已有列算出一列新的值 | `ds.add_columns({"passed": "score >= 60"})` |
| 按键把另一张表的新列接到原表上 | `ds.merge(..., left_on="id")` |
| 按键改已有列，或按匹配结果增删行 | `ds.merge_insert("id")` |

这里的 `id` 是自己写入的业务编号。示例特意按它排序后检查结果，因为更新可能改变行的物理顺序。下一篇用同一批分数看[行重写与列重写](../rewrite/)。

源码可从 [LanceDataset](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py) 和 [MergeInsertBuilder](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/_dataset/merge_insert.py) 读起。
