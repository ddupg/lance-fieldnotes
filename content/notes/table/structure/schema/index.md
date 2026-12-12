---
title: Schema 与字段编号
description: 跟踪 score 改名、改类型、删除和重建时的字段编号，理解跨版本引用一列需要哪些条件。
weight: 40
---

本文基于 Lance `v15.0.0`。

给 `score` 改名为 `rating`，通常不必改写四个分数。把它从 64 位整数改成 32 位整数，尽管四个数都放得下，文件的物理表示也要变。区分这两种操作的线索是 **field ID**（字段编号）。

## 字段树

**Schema** 描述列名、类型、能否为空以及字段间的父子关系。建表输入没有指定编号时，Lance 从 0 开始按深度优先顺序分配 field ID。先给父字段分配编号，再依次处理它的子字段。沿用[嵌套字段的例子](../fragments/)，把水果名和分数包进 `info` 这个 struct。

| 字段路径 | `id` | `parent_id` | `logical_type` |
|---|---:|---:|---|
| `id` | 0 | -1 | `int64` |
| `info` | 1 | -1 | `struct` |
| `info.text` | 2 | 1 | `string` |
| `info.score` | 3 | 1 | `int64` |

顶层字段的 `parent_id` 为 -1。读到 `info.score` 的 `parent_id = 1`，就知道它属于字段 1 这个 struct。无论文件里有没有给 `info` 分配独立物理列，这个父子关系都保存在 schema 里。

## 建表时的编号

回到没有嵌套的[示例表](../layout/#example)。也可以把编号放在输入的 Arrow 字段元数据 `lance:field_id` 里。只给 `id` 指定编号 7，另外两列会从已给出的最大编号之后接着分配。

```python
def field_ids(ds):
    return [(f.name(), f.id()) for f in ds.lance_schema.fields()]

key = base.schema.field("id").with_metadata({"lance:field_id": "7"})
numbered = base.cast(base.schema.set(0, key))
path = Path(tempfile.mkdtemp(dir=root.name)) / "numbered.lance"
custom = lance.write_dataset(numbered, path)
assert field_ids(custom) == [("id", 7), ("text", 8), ("score", 9)]
```

从别的表复制 Arrow schema 建表时，值得先检查这些元数据。即使字段名和类型都和示例表一样，若输入带了原表的编号，第一列也未必是 0。显式给出的非负编号在整棵字段树中必须唯一，建表时还要小于 `2^30`。

## 同名与同一字段

用 `fresh()` 新建一张默认编号的表，连做四次变更。每一步都把当前 schema 和实际引用的文件字段打印出来。

```python
ds = fresh()

def inspect_fields(ds):
    files = [f.fields for f in ds.get_fragments()[0].metadata.files]
    print(ds.version, field_ids(ds), files)

inspect_fields(ds)
ds.alter_columns({"path": "score", "name": "rating"})
inspect_fields(ds)
ds.alter_columns({"path": "rating", "data_type": pa.int32()})
inspect_fields(ds)
ds.drop_columns(["rating"])
inspect_fields(ds)
ds.add_columns({"score": "id + 1"})
inspect_fields(ds)
assert scores(ds) == [(10, 11), (20, 21), (30, 31), (40, 41)]
```

| 版本 | 第三列 | 文件里的 `fields` | 变化 |
|---|---|---|---|
| 1 | score，编号 2 | `[0, 1, 2]` | 写入三列 |
| 2 | rating，编号 2 | `[0, 1, 2]` | 改名后仍读原列 |
| 3 | rating，编号 3 | `[0, 1, 2]`、`[3]` | 改类型产生替代字段，旧文件仍提供前两列 |
| 4 | 无 | `[0, 1, 2]` | 当前 schema 只剩编号 0、1 |
| 5 | score，编号 3 | `[0, 1, 2]`、`[3]` | 计算一列全新的值，重新用到编号 3 |

为什么版本 5 重新用了 3，没用 2？版本 4 已经看不到第三列，但原文件还承担着 `id`、`text` 两列，文件的 `fields` 里仍有 2。只含字段 3 的文件则从这个版本的引用列表里消失了。默认表按当前版本仍引用的最大编号继续分配，所以下一个编号是 3。

这里有两个陷阱。版本 1 和 5 都叫 `score`，但算法已经变了。版本 3 和 5 都有编号 3，却对应两列不同的数据。**默认表中，单独保存列名或编号都不足以在任意历史版本间识别同一列。**

## 不可复用的编号

如果外部系统要长期跟踪字段，可以显式启用不可复用的 field ID。第一次调用 Rust 的 `migrate_to_non_reusable_field_ids()` 启用这项能力时，会提交一个新版本，在 manifest 中设置 `max_allocated_field_id`。初始值取这个快照的 schema、基础文件和 Overlay 文件仍引用的最大非负字段编号。后来分配了更大的编号，这个值随之升高，删列时不会降低。

从同一份版本 1 出发，比较两条路径。上面沿用刚才的实验，下面按启用不可复用编号后的规则推算。迁移本身占用版本 2，后续各步的版本号都多 1。两边把 `score` 改名为 `rating` 时都保留编号 2，改成 32 位整数后都分配到编号 3。

![两条路径都把编号 3 的 rating 删除。默认表又把 3 分给 score，启用不可复用编号的表保留分配记录，给 score 分配 4。](field-ids.excalidraw.svg)

差别出现在图中间。删掉 `rating` 后，两份快照引用的最大字段编号都是 2。下方的版本 5 还记着 `max_allocated_field_id = 3`，所以版本 6 新增的 `score` 从 4 开始分配。

这项迁移只约束启用后的分配，无法消除以前发生的复用。它要求所有写入端遵守相应的[写入功能标记](../config/)。启用前的历史仍可读，但不允许直接[恢复](../../versions/history/)到未启用的版本。独立修改的分支也可能各自分配出相同的编号，跨表、跨分支引用还要带上表和分支身份。

## 整表覆盖

新建一张默认表，把 `score` 放在第一列，按新顺序执行 [overwrite](../../io/write/)。输入仍是原来四行，也没有显式携带 field ID。

```python
original = fresh()
reordered = base.select(["score", "id", "text"])
replaced = lance.write_dataset(reordered, original.uri, mode="overwrite")
assert field_ids(original) == [("id", 0), ("text", 1), ("score", 2)]
assert field_ids(replaced) == [("score", 0), ("id", 1), ("text", 2)]
assert scores(original) == scores(replaced)
```

编号 0 从 `id` 变成了 `score`。这里的 overwrite 提交了整套替代 schema，默认表又从 0 开始分配。若只是在查询时按 `score, id, text` 的顺序投影，表的 schema 和字段编号都不会变。

若先在原表启用不可复用编号，最高编号为 2，同样的覆盖会为 `score`、`id`、`text` 分别分配 3、4、5。这条规则也适用于嵌套字段。即使新旧字段的名称、顺序和类型完全一致，整表覆盖后也要重新解析字段引用。

## 业务主键

水果的 `id` 是普通业务列。字段编号 0 标识这一列，列里的 10、20 才标识水果。可以在非空叶子字段上用 `lance-schema:unenforced-primary-key` 声明主键，祖先字段也须非空，且不能位于 list 或 map 内。`unenforced` 表示写入时并不普遍检查唯一性。[按键更新](../../updates/update/)前仍需处理重复键。[聚簇键](../../maintenance/clustering/)另外描述数据的组织方式。

参见 [Schema 规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/schema.md#field-ids)、[类型变更](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/schema_evolution.rs)、[不可复用编号迁移](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L3232-L3273)和[整表覆盖的编号测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/tests/dataset_migrations.rs#L1090-L1193)。
