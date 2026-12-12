---
title: 加列与回填
description: 对比表达式加列、按键接入外部结果和先建空列再分批回填，用文件映射看懂没有数据文件的列怎样返回 NULL。
weight: 5
---

本文基于 Lance `v15.0.0`。

模型给 apple 打了 90 分，给 fig 打了 70 分。产品想把它们和原分数逐行比较。这时要保留 `score`，旁边加一列 `model_score`。已有四行，模型只发来两条，剩下两个位置怎么办？

## 表达式加列

先从能算出所有值的情形开始。沿用[示例表](../../structure/layout/#example)，给每行加一个是否及格的标记。

```python
ds = fresh()
original = ds.get_fragment(0).metadata.files[0].path
ds.add_columns({"passed": "score >= 60"})
files = ds.get_fragment(0).metadata.files
assert files[0].path == original
assert [file.fields for file in files] == [[0, 1, 2], [3]]
assert ds.to_table()["passed"].to_pylist() == [True, False, True, False]
```

表达式只依赖 `score`。Lance 按原有行顺序得到四个布尔值，写入一个新文件，再把它挂回 fragment 0。表里的字段 3 对应新文件里的第 0 列，读者按[物理行偏移](../../structure/fragments/)把各列对齐。已有的 `id`、`text` 和 `score` 可以继续用原文件。

## 按键加列

模型结果来自另一个任务，顺序是 fig、apple、lime。直接按顺序填入水果表，第一行的 pear 就会拿到 fig 的分数。结果里有业务 `id`，可以按键做一次左连接，保留左边水果表中的所有行。

```python
ds = fresh()
predictions = pa.table({"id": [40, 20, 50], "model_score": [70, 90, 65]})
ds.merge(predictions, left_on="id")
assert ds.to_table()["model_score"].to_pylist() == [None, 90, None, 70]
assert scores(ds) == [(10, 60), (20, 50), (30, 80), (40, 40)]
```

![按 id 把打乱顺序的三条模型分数接到水果表，pear 和 plum 为 NULL，lime 在左边没有匹配行。](join-column.excalidraw.svg)

沿图里的箭头看，输入第一条的 70 去了最后一行。`ds.merge` 给已有行引入新列，原表里找不到的 lime 不会被插入。右侧的连接键必须唯一，重复键会报错。若原先已经有 `model_score`，想把结果填回那一列，改用[合并更新](../update/)。

## 空列与分批回填

模型可能分几天才算完。下游想先按最终 schema 开发，即使暂时还没有结果，也希望能读到 `model_score`。对这里的 V2 文件表，可以先用一个可空的 Arrow 字段创建全空列。

```python
ds = fresh(max_rows_per_file=2, max_rows_per_group=2)

def mappings(ds):
    return [[file.fields for file in f.metadata.files] for f in ds.get_fragments()]

before = mappings(ds)
ds.add_columns(pa.field("model_score", pa.int64()))
assert ds.version == 2
assert mappings(ds) == before == [[[0, 1, 2]], [[0, 1, 2]]]
assert ds.to_table()["model_score"].null_count == 4
```

这次变的是 manifest 中的 schema。两个 fragment 都没有提供字段 3 的文件。读者知道要返回一个可空的 int64 列，也知道每组有两行，就能分别构造两个空值。

现在只收到 apple 的结果。显式选用[列重写](../rewrite/)，把它写到已有的 `model_score`。

```python
patch = pa.table({"id": [20], "model_score": [90]})
(ds.merge_insert("id")
   .when_matched_update_all()
   .write_mode("rewrite_columns")
   .execute(patch))
assert mappings(ds) == [[[0, 1, 2], [3]], [[0, 1, 2]]]
assert ds.to_table()["model_score"].to_pylist() == [None, 90, None, None]
```

![版本 2 只有空列定义，版本 3 在 fragment 0 增加含 NULL 和 90 的文件，fragment 1 仍无对应文件。](empty-column.excalidraw.svg)

图里有两种读出 `NULL` 的路径。pear 所在的 fragment 0 已经有字段 3 的文件，里面第一个值就是 `NULL`。plum 和 fig 所在的 fragment 1 连文件都没有，读者按 schema 补空。两种路径交给下游的是同一种空值。

## 回填范围

如果下一批只有 fig，列重写只需要处理 fragment 1。若先收到 pear，fragment 0 的同一列就要再写一遍，同时保留 apple 的 90 分。每个 fragment 越大、计算结果越分散，按任务完成顺序逐条提交的重复写入就越多。

工程上可以先按 fragment 归集结果，再比较批量回填和[稀疏补丁](../data-overlay/)的读写开销。如果模型本身也可能算出合法的空值，单靠 `model_score IS NULL` 无法区分「还没算」和「算完了但没有得分」，还需要单独记录完成状态。

参见 [Python 的 merge 和 add_columns](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L2192-L2302)、[全空列测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/schema_evolution.rs#L4478-L4557)和[缺失字段的处理](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/index.md#data-evolution)。
