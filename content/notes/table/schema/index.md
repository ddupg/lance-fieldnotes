---
title: Schema 演进
description: 从改名、改类型到分批回填模型分数，跟踪字段编号和文件映射，判断哪些变更只改元数据、哪些要为已有行写出新值。
weight: 20
---

本文基于 Lance `v15.0.0`。

水果表有一列人工打出的 `score`。如果把它改名为 `rating`，四个分数要不要重写？如果保留 `score`，旁边加一列模型算出的 `model_score`，目前只有 apple 和 fig 算完了，剩下两行从哪里读到空值？

| id | text | score | 希望新增的 model_score |
|---:|---|---:|---:|
| 10 | pear | 60 | NULL |
| 20 | apple | 50 | 90 |
| 30 | plum | 80 | NULL |
| 40 | fig | 40 | 70 |

这两件事都改变了表的 **schema**，也就是字段的名字、类型、能否为空以及父子关系。判断一次变更要写多少数据，可以分别查两份信息。

- 每个版本有一份 **manifest**（快照清单）。它记录当前 schema，用 **field ID**（字段编号）标识字段。
- 表中的一组行叫作一个 **fragment**。一个 fragment 可以有多个数据文件，文件的 `fields` 记录其中各列对应的字段编号。读者按当前 schema 选择要取的编号，再按相同的物理位置对齐各列。

改名和改类型时，重点看[字段编号的变化](#schema)。如果手头已有一批模型结果，可以直接看[加列与回填](#backfill)，按目标列是否已经存在来选接口。

## 实验表 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow` 准备环境。先运行这一段，再选下面的实验。每次调用 `fresh()` 都会在临时目录里新建一张只有前三列的表。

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

def fresh(**options):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, str(path), **options)

def scores(ds):
    rows = ds.to_table(columns=["id", "score"]).to_pylist()
    return sorted((r["id"], r["score"]) for r in rows)

def field_ids(ds):
    return [(f.name(), f.id()) for f in ds.lance_schema.fields()]
```

`field_ids()` 读出顶层字段名和编号。`scores()` 按业务编号 `id` 排序，方便检查原分数有没有变化。实验结束前保留 `root`，否则临时文件会被清理。

## Schema 与字段编号 {#schema}

### 字段树

建表输入没有指定编号时，Lance 从 0 开始按深度优先顺序分配 field ID。先给父字段分配编号，再依次处理它的子字段。假设把水果名和分数包进一个名为 `info` 的 struct（结构体），就会得到下面这棵字段树。

| 字段路径 | `id` | `parent_id` | `logical_type` |
|---|---:|---:|---|
| `id` | 0 | -1 | `int64` |
| `info` | 1 | -1 | `struct` |
| `info.text` | 2 | 1 | `string` |
| `info.score` | 3 | 1 | `int64` |

顶层字段的 `parent_id` 为 -1。读到 `info.score` 的 `parent_id = 1`，就知道它属于字段 1 这个 struct。无论文件里有没有给 `info` 分配独立物理列，这个父子关系都保存在 schema 里。

### 建表时的编号

回到水果表的三列。也可以把编号放在输入的 Arrow 字段元数据 `lance:field_id` 里。只给 `id` 指定编号 7，另外两列会从已给出的最大编号之后接着分配。

```python
key = base.schema.field("id").with_metadata({"lance:field_id": "7"})
numbered = base.cast(base.schema.set(0, key))
path = Path(tempfile.mkdtemp(dir=root.name)) / "numbered.lance"
custom = lance.write_dataset(numbered, path)
assert field_ids(custom) == [("id", 7), ("text", 8), ("score", 9)]
```

从别的表复制 Arrow schema 建表时，值得先检查这些元数据。即使字段名和类型都和示例表一样，若输入带了原表的编号，第一列也未必是 0。显式给出的非负编号在整棵字段树中必须唯一，建表时还要小于 `2^30`。

### 同名与同一字段

在默认编号的表里，把 `score` 改名为 `rating`，再把 64 位整数改成 32 位整数。接着删掉 `rating`，用公式 `id + 1` 新增一列同名的 `score`。每一步都把当前 schema 和文件的字段映射打印出来。

```python
ds = fresh()

def inspect_fields(ds):
    files = [f.fields for f in ds.get_fragments()[0].metadata.files]
    print(ds.version, field_ids(ds), files)

original = ds.get_fragment(0).metadata.files[0].path
inspect_fields(ds)
ds.alter_columns({"path": "score", "name": "rating"})
inspect_fields(ds)
assert ds.get_fragment(0).metadata.files[0].path == original
ds.alter_columns({"path": "rating", "data_type": pa.int32()})
inspect_fields(ds)
assert ds.schema.field("rating").type == pa.int32()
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

看版本 2 和 3。改名只要把字段 2 的名字从 `score` 改成 `rating`，旧文件里的四个分数仍然能读。改类型时，尽管这些分数都能放进 32 位整数，仍需用新的物理表示写出四个值。读者要找的 `rating` 变成了字段 3，旧文件里的字段 2 还在，占着磁盘空间，却已经不在当前 schema 里。

为什么版本 5 重新用了 3，没用 2？版本 4 已经看不到第三列，但原文件还承担着 `id`、`text` 两列，文件的 `fields` 里仍有 2。只含字段 3 的文件则从这个版本的引用列表里消失了。默认表按当前版本仍引用的最大编号继续分配，所以下一个编号是 3。

这里有两个陷阱。版本 1 和 5 都叫 `score`，但算法已经变了。版本 3 和 5 都有编号 3，却对应两列不同的数据。**默认表中，单独保存列名或编号都不足以在任意历史版本间识别同一列。**

### 不可复用的编号

如果外部系统要长期跟踪字段，可以显式启用不可复用的 field ID。第一次调用 Rust 的 `migrate_to_non_reusable_field_ids()` 启用这项能力时，会提交一个新版本，在 manifest 中设置 `max_allocated_field_id`。初始值取这个快照的 schema、基础数据文件和按位置存放局部更新的 Overlay 文件仍引用的最大非负字段编号。后来分配了更大的编号，这个值随之升高，删列时不会降低。

从同一份版本 1 出发，比较两条路径。上面沿用刚才的实验，下面按启用不可复用编号后的规则推算。迁移本身占用版本 2，后续各步的版本号都多 1。两边把 `score` 改名为 `rating` 时都保留编号 2，改成 32 位整数后都分配到编号 3。

![两条路径都把编号 3 的 rating 删除。默认表又把 3 分给 score，启用不可复用编号的表保留分配记录，给 score 分配 4。](field-ids.excalidraw.svg)

差别出现在图中间。删掉 `rating` 后，两份快照引用的最大字段编号都是 2。下方的版本 5 还记着 `max_allocated_field_id = 3`，所以版本 6 新增的 `score` 从 4 开始分配。

这项迁移只约束启用后的分配，无法消除以前发生的复用。启用时会在 manifest 的 `writer_feature_flags` 中设置 `FLAG_NON_REUSABLE_FIELD_IDS`。所有写入端都要理解这个约束或拒绝写入，否则可能丢失分配记录。启用前的历史仍可读，但 `restore` 不能再把未启用的旧快照恢复为当前状态，因为旧快照里的编号可能已经有其他含义。独立修改的分支也可能各自分配出相同的编号，跨表、跨分支引用还要带上表和分支身份。

### 整表覆盖

新建一张默认表，把 `score` 放在第一列，按新顺序执行 `overwrite`，用输入替换表中的所有数据和 schema。输入仍是原来四行，也没有显式携带 field ID。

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

## 加列与回填 {#backfill}

现在保留四个人工分数，再给这四行增加模型结果。选择接口时先看目标列是否已经存在，再看新值如何定位到行。

| 目标列 | 拿到的输入 | 写入方式 |
|---|---|---|
| 还没有 `passed` | 每行都能用 `score` 计算 | `add_columns` 加一列表达式结果 |
| 还没有 `model_score` | 一批带业务编号的分数 | `merge` 按键加列 |
| 还没有 `model_score` | 只知道结果类型，值尚未算完 | `add_columns` 先登记可空字段 |
| 已有 `model_score` | 只收到部分行的结果 | `merge_insert` 匹配现有行，回填这一列 |

### 表达式加列

先从能算出所有值的情形开始。给每行加一个是否及格的标记 `passed`。

```python
ds = fresh()
original = ds.get_fragment(0).metadata.files[0].path
ds.add_columns({"passed": "score >= 60"})
files = ds.get_fragment(0).metadata.files
assert files[0].path == original
assert [file.fields for file in files] == [[0, 1, 2], [3]]
assert files[1].column_indices == [0]
assert ds.to_table()["passed"].to_pylist() == [True, False, True, False]
```

表达式只依赖 `score`。Lance 按原有行顺序得到四个布尔值，写入一个新文件，再把它挂回 fragment 0。表里的字段 3 对应新文件里的第 0 列，读者按 fragment 内的物理行偏移把各列对齐。偏移从 0 开始，第二个布尔值 `False` 跟原文件中偏移 1 的 apple 配对。已有的 `id`、`text` 和 `score` 可以继续用原文件。

### 按键加列

模型结果来自另一个任务，顺序是 fig、apple、lime，其中 lime 的业务编号是 50，尚未出现在水果表里。直接按顺序填入水果表，第一行的 pear 就会拿到 fig 的分数。结果里有业务 `id`，可以按键做一次左连接，保留左边水果表中的所有行。

```python
ds = fresh()
predictions = pa.table({"id": [40, 20, 50], "model_score": [70, 90, 65]})
ds.merge(predictions, left_on="id")
assert ds.to_table()["model_score"].to_pylist() == [None, 90, None, 70]
assert scores(ds) == [(10, 60), (20, 50), (30, 80), (40, 40)]
```

![按 id 把打乱顺序的三条模型分数接到水果表，pear 和 plum 为 NULL，lime 在左边没有匹配行。](join-column.excalidraw.svg)

沿图里的箭头看，输入第一条的 70 去了最后一行。`ds.merge` 给已有行引入新列，原表里找不到的 lime 不会被插入。右侧的连接键必须唯一，重复键会报错，空键也最多出现一次。实际运行时，如果 `id = 20` 在右侧出现两次，会收到 `Duplicate right-side join key` 错误。要先决定用哪条模型结果。

### 空列与分批回填

模型可能分几天才算完。下游想先按最终 schema 开发，即使暂时还没有结果，也希望能读到 `model_score`。对这里的 V2 文件表，可以先用一个可空的 Arrow 字段创建全空列。接下来把水果分成两个 fragment，观察只回填其中一个的情形。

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

现在只收到 apple 的结果。这次 `model_score` 已经存在，需要按 `id` 修改原来的值。`merge_insert` 先按键匹配，`when_matched_update_all()` 更新匹配行中输入提供的字段。这里显式指定 `rewrite_columns`，让写入端为受影响的 fragment 写一整列，其他列继续使用旧文件。

```python
def fill(ds, fruit_id, value):
    patch = pa.table({"id": [fruit_id], "model_score": [value]})
    (ds.merge_insert("id")
       .when_matched_update_all()
       .write_mode("rewrite_columns")
       .execute(patch))

fill(ds, 20, 90)
assert ds.version == 3
assert mappings(ds) == [[[0, 1, 2], [3]], [[0, 1, 2]]]
assert ds.to_table()["model_score"].to_pylist() == [None, 90, None, None]
```

![版本 2 只有空列定义，版本 3 在 fragment 0 增加含 NULL 和 90 的文件，fragment 1 仍无对应文件。](empty-column.excalidraw.svg)

图里有两种读出 `NULL` 的路径。pear 所在的 fragment 0 已经有字段 3 的文件，里面第一个值就是 `NULL`。plum 和 fig 所在的 fragment 1 只有原来三列的数据文件，读者按 schema 为字段 3 补空。两种路径交给下游的是同一种空值。若快照已经登记了文件，实际去读却找不到它，就会报错，不能按全空列处理。

### 回填范围

继续在版本 3 的表上接收两批分数。先收到 fig，再收到 pear。两个批次都只填一格，可以直接比较新旧文件名，看看每批影响了哪些位置。

```python
def model_files(ds):
    return {f.fragment_id: file.path
            for f in ds.get_fragments()
            for file in f.metadata.files if 3 in file.fields}

v3 = model_files(ds)
fill(ds, 40, 70)
v4 = model_files(ds)
assert set(v3) == {0} and set(v4) == {0, 1}
assert v3[0] == v4[0]
assert ds.to_table()["model_score"].to_pylist() == [None, 90, None, 70]

fill(ds, 10, 85)
v5 = model_files(ds)
assert v4[0] != v5[0] and v4[1] == v5[1]
assert ds.to_table()["model_score"].to_pylist() == [85, 90, None, 70]
```

fig 在 fragment 1，版本 4 只为这一组新写 `[NULL, 70]`，继续用 fragment 0 的文件。pear 和 apple 同在 fragment 0，版本 5 则把原来的 `[NULL, 90]` 换成 `[85, 90]`。即使这次只算出 85，原来的 90 也得再写一遍。

**如果等 pear 和 apple 都算完再一起回填，fragment 0 的模型列只需写一份。** 当每组行很多，新值分散到许多批次时，按 fragment 收集结果能减少重复写入。若必须尽早公布零星结果，也可以评估实验性的 Data Overlay。它只写变化的值和位置，代价是读取时还要把多份补丁叠到原列上。

### 键与完成状态

表里的 `id` 是普通业务列。字段编号 0 标识这一列，列里的 10、20 才标识水果。本例靠输入保证每种水果只有一个编号。Lance 允许在非空叶子字段的元数据中用 `lance-schema:unenforced-primary-key` 声明主键，祖先字段也须非空，且不能位于 list 或 map 内。`unenforced` 表示写入端并不普遍检查唯一性。按键回填前仍需处理重复键。聚簇键描述数据的组织方式，也不能代替业务唯一性检查。

还有一个与编号无关的问题。最后只有 plum 的 `model_score` 是 `NULL`。如果模型允许返回空值，`model_score IS NULL` 就无法区分「还没算」和「算完了但没有得分」。需要按进度重试时，可以另存一个完成标记。

## 源码入口

- **字段分配与变更**可对照 [Schema 规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/schema.md#field-ids)、[类型变更](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/schema_evolution.rs)、[不可复用编号迁移](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L3232-L3273)和[整表覆盖的编号测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/tests/dataset_migrations.rs#L1090-L1193)。
- **加列与回填**可对照 [Python 的 merge 和 add_columns](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L2192-L2302)、[全空列测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/schema_evolution.rs#L4478-L4557)和[缺失字段的处理](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/index.md#data-evolution)。
