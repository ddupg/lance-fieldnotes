---
title: 数据更新策略
description: 用一批模型分数对比 update 和 merge_insert 的匹配与删除规则，跟踪行重写、列重写和 Data Overlay 的文件变化，估算不同更新分布下的读写成本。
weight: 60
aliases:
  - /notes/table/updates/update/
  - /notes/table/updates/rewrite/
  - /notes/table/updates/data-overlay/
---

本文基于 Lance `v15.0.0`。

模型给水果打分，apple 要从 50 分改成 90 分，fig 从 40 分改成 70 分。这两处改动可以是一次规则调整，也可以是另一个任务交回的两条结果。写入时需要做两次选择。

1. **[选择更新接口](#update)**。用旧分数算新分数，选 `update`。收到一批带 `id` 的结果，选 `merge_insert`。后一种情况还要分清[缺列、空值](#null)和[缺行](#missing)各代表什么。
2. **[选择写回方式](#rewrite)**。可以写两条完整记录，也可以换掉所在行分组的整列分数。只改少量位置时，还可以比较实验性的 [Data Overlay](#data-overlay)。

## 示例表 {#example}

| id | text | score |
|---:|---|---:|
| 10 | pear | 60 |
| 20 | apple | 50 |
| 30 | plum | 80 |
| 40 | fig | 40 |

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖。在同一个 Python 会话中运行下面这段，再选要看的小节。`fresh()` 每次都在 `root` 里新建一张四行表，`patch` 是模型返回的两条分数。实验期间需要保留 `root`。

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
patch = pa.table({"id": [20, 40], "score": [90, 70]})
root = tempfile.TemporaryDirectory()

def fresh(**options):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, path, **options)

def scores(ds):
    rows = ds.to_table(columns=["id", "score"]).to_pylist()
    return sorted((r["id"], r["score"]) for r in rows)
```

`id` 是业务编号，行的物理顺序在更新后可能改变。`scores()` 先按 `id` 排序再比较结果，避免把行顺序变化当作分数变化。

## 条件更新与按键合并 {#update}

### 条件更新

只给低于 60 分的水果重新计分。换算规则是旧分数乘 2，再减 10。

![按 score 小于 60 筛选，只有 id 20 和 40 的分数从 50、40 变成 90、70。](filter.excalidraw.svg)

沿着第二行读，50 满足条件，换算后得到 90。第一行恰好是 60，原样保留。

```python
ds = fresh()
ds.update({"score": "score * 2 - 10"}, where="score < 60")
assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70)]
```

`where` 决定改哪些行，字典里每个值都是计算新值的 SQL 表达式。**省略 `where` 会更新所有行。** 如果要把文本改成固定字符串，表达式里还需要 SQL 的引号，例如 `{"text": "'apple'"}`。

### 按键合并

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

### 部分列与空值 {#null}

只重算 apple 和 fig 时，用页首的 `patch` 作为 source。它只有 `id` 和 `score` 两列，省略了 `text`。

```python
ds = fresh()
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

### 未匹配的行 {#missing}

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

### 部分范围的同步

假设这次名单只负责 `id < 30` 的范围，名单里只剩 apple。先把 source 限制为 apple，再把同一个范围写到删除条件里。

```python
ds = fresh()
only_apple = pa.table({"id": [20], "text": ["apple"], "score": [90]})
(ds.merge_insert("id")
   .when_matched_update_all()
   .when_not_matched_by_source_delete("id < 30")
   .execute(only_apple))
assert scores(ds) == [(20, 90), (30, 80), (40, 40)]
```

pear 和 plum 都没有出现在名单里。pear 的 `id = 10` 在同步范围内，所以删除。plum 的 `id = 30` 不在范围内，仍保留 80 分。只过滤 source 而省略删除条件，还会把 plum 和 fig 一起删掉。

这个例子给的是完整的目标字段。`v15.0.0` [不支持](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/merge_insert/job.rs#L1652-L1662)把前面只带 `id`、`score` 的部分列输入和删除未匹配旧行的动作直接组合。同步范围和输入 schema 都要事先明确。

### 相近的接口

| 需求 | 接口 |
|---|---|
| 已知都是新行，直接追加 | `lance.write_dataset(..., mode="append")` |
| 按条件删除已有行 | `ds.delete("score < 60")` |
| 用已有列算出新列 | `ds.add_columns({"passed": "score >= 60"})` |
| 按键把另一张表的新列接到原表上 | `ds.merge(..., left_on="id")` |
| 按键改已有列，或按匹配结果增删行 | `ds.merge_insert("id")` |

源码可从 [LanceDataset](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py) 和 [MergeInsertBuilder](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/_dataset/merge_insert.py) 读起。

## 行重写与列重写 {#rewrite}

水果表有四行，只改两格。apple 的 `score` 从 50 变成 90，fig 从 40 变成 70。下图画的是更新后的表，**绿色和橙色加起来，就是这次要重新写进数据文件的部分**。

![行重写写出 id 20 和 40 的三列，列重写写出四行 score。绿色为新值，橙色为一同写出的原值。](cells.excalidraw.svg)

左边写了六格，因为两行的 `id` 和 `text` 也得带上。右边写了四格，因为 pear 和 plum 的旧分数也得填进去。只数格子还看不出哪边更省，先看文件里发生了什么。

### 初始布局

Lance 把一起存放的一组行称为 **fragment**。`fresh()` 把四行都放进 fragment 0，按 pear、apple、plum、fig 的顺序排列。物理行地址记成 `(fragment ID, 行偏移)`，偏移从 0 开始。apple 在 `(0, 1)`，fig 在 `(0, 3)`。

两种写法都要提交新版本。下面跟踪同一批输入 `{20: 90, 40: 70}`，对照新版本的快照清单（manifest）里哪些文件还在、哪些位置要跳过。

### 行重写

`RewriteRows` 取出要更新的行，补齐没有修改的列，写出完整的新行。新版本给原来的 fragment 附上一份删除向量，记下读旧文件时要跳过的行偏移 1 和 3。

![原 fragment 0 中 id 20 和 40 的旧行被标记删除，新 fragment 1 保存两行新值。](rows.excalidraw.svg)

图里每对数字都是 `id · score`，省略了同样写入新文件的 `text`。读新版本时，先在 fragment 0 看到 pear 和 plum，再到 fragment 1 看到 apple 和 fig。读旧版本仍能看到原来的四行。

**apple 的业务 id 还是 20，地址却从 (0, 1) 变成了 (1, 0)。** 所以别把一次扫描拿到的物理地址当作长期业务编号。启用稳定行 ID的表上，`_rowid` 可以在行搬家时保持不变。默认表也能读出 `_rowid`，但它和物理地址一起变。

### 列重写

`RewriteColumns` 把旧分数 `[60, 50, 80, 40]` 和两条新分数合成一整列，写入同一个 fragment 的新文件。

![旧文件继续提供 id 和 text，新文件按原行顺序提供 60、90、80、70 四个分数。](columns.excalidraw.svg)

红色的旧 `score` 仍在旧文件里。新版本让读者从新文件取这一列，按位置与旧文件的 `id`、`text` 配对。**只有 20 和 40 改了分数，但四个位置一个也不能少。**

如果表有一百个 fragment，而这两条都在 fragment 0，另外九十九个 fragment 的分数列也可以原样复用。

### 文件对照

把同一份 `patch` 写到两张独立的表上。把地址的高 32 位和低 32 位拆开，就能读出 fragment 编号和行偏移。

```python
for mode in ["rewrite_rows", "rewrite_columns"]:
    ds = fresh()
    (ds.merge_insert("id")
       .when_matched_update_all()
       .write_mode(mode)
       .execute(patch))
    assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70)]
    rows = ds.to_table(columns=["id"], with_row_address=True).to_pylist()
    for r in sorted(rows, key=lambda r: r["id"]):
        addr = r["_rowaddr"]
        print(r["id"], (addr >> 32, addr & 0xFFFFFFFF))
    for f in ds.get_fragments():
        print(f.fragment_id, [file.fields for file in f.metadata.files])
```

下面是这次运行的结果。行重写后新行的先后顺序可能变化。

| 写入方式 | id 20 的地址 | id 40 的地址 | 各 fragment 的文件字段 |
|---|---|---|---|
| 行重写 | (1, 0) | (1, 1) | 0 和 1 各有一份 `[0, 1, 2]` |
| 列重写 | (0, 1) | (0, 3) | 0 有两份，`[0, 1, -2]` 和 `[2]` |

这里 0、1、2 分别是 `id`、`text`、`score` 的字段编号。旧文件中的 `-2` 表示这个位置的列已被替换。新文件只负责字段 2。

### 写入量估算 {#cost}

先把每个 fragment 看成一张小表。假设它有 10 万行，每行 1,000 字节，其中要改的列占 10 字节。

| 命中行数 | 行重写，命中行数 × 1,000 B | 列重写，10 万 × 10 B |
|---:|---:|---:|
| 100 | **100 KB** | 1 MB |
| 1,000 | 1 MB | 1 MB |
| 50,000 | 50 MB | **1 MB** |

这里只估算未压缩的数据量。例子里，待改列占整行的 1%，所以改到 1% 的行时，两种写法恰好打平。若把 `text` 换成很宽的向量，整行更贵，列重写就会更早占优。

另一个容易漏掉的变量是**分布**。同样更新一千行，集中在一个 fragment 只需重写一份分数列，散到一百个同样大的 fragment 就要重写一百份。实际选型还要算查找匹配行、压缩、文件请求和维护索引的成本。

### API 与默认行为 {#mode}

| 入口 | v15.0.0 的行为 |
|---|---|
| `ds.update(...)` | 走行重写，即使表达式只改一列 |
| `merge_insert(...).write_mode("auto")` | 通常重写行。source 只提供部分列且走标量索引匹配路径时，匹配更新走列重写 |
| `write_mode("rewrite_rows")` | 明确要求行重写。部分列更新时会放弃上述索引探测路径 |
| `write_mode("rewrite_columns")` | 明确要求列重写。无法表达该操作时会报错 |

`auto` 没有拿上面的字节公式自动比价。**查找匹配行和写回结果是两件事，但当前执行路径会把它们联系起来。** 因此只给 `id` 加一个索引，也可能改变部分列更新的写法。

显式列重写适用于只更新匹配行的任务。source 要省略至少一个目标列，除匹配键外还要提供待更新列，且不能携带 Blob 字段。需要同时插入或删除时，不要强制这一模式。

### 匹配索引的影响 {#btree}

下面只改变一个条件，是否给匹配键 `id` 建 BTree。两张表写入完全相同的 `patch`，都不指定 `write_mode`。

```python
for indexed in (False, True):
    ds = fresh()
    if indexed:
        ds.create_scalar_index("id", "BTREE", name="by_id")
    ds.merge_insert("id").when_matched_update_all().execute(patch)
    layout = [[file.fields for file in f.metadata.files] for f in ds.get_fragments()]
    print(indexed, layout)
    assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70)]
```

| 匹配键 | `layout` | 哪些位置变了 |
|---|---|---|
| 无索引 | `[[[0, 1, 2]], [[0, 1, 2]]]` | 两条新行放到 fragment 1 |
| 先建 BTree | `[[[0, 1, -2], [2]]]` | 在 fragment 0 里换掉分数列 |

这个实验说明，**相同的 Python 更新语句不保证相同的文件布局**。这里索引建在查找用的 `id` 上。若另有索引建在被修改的 `score` 上，还要考虑它的覆盖范围怎样变化。

### 分布式列回填 {#distributed}

模型任务如果已经按 fragment 分工，每个任务可以用 [`fragment.update_columns()`](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/fragment.py#L953-L1035) 在自己负责的一组行里按键对齐。没有匹配上的行保留旧值。同一个键有多条候选值时，接口可能选中其中任意一条，应先按业务规则选好一条。

用一个 fragment 模拟一个任务。仍然只改 apple 和 fig，这次启用稳定行 ID，让表同时维护每行最后更新的版本号。`with_offsets=True` 要求任务返回匹配到的物理偏移，供提交时区分真正修改的行和一起复制过去的行。

```python
ds = fresh(enable_stable_row_ids=True)
fragment = ds.get_fragment(0)
meta, fields, offsets = fragment.update_columns(
    patch, left_on="id", with_offsets=True
)
assert fields == [2]
assert scores(lance.dataset(ds.uri)) == [(10, 60), (20, 50), (30, 80), (40, 40)]

op = lance.LanceOperation.Update(
    updated_fragments=[meta],
    fields_modified=fields,
    update_mode="rewrite_columns",
    updated_fragment_offsets={meta.id: offsets},
)
result = lance.LanceDataset.commit(ds, op, read_version=ds.version)
assert scores(result) == [(10, 60), (20, 90), (30, 80), (40, 70)]
versions = result.to_table(columns=["id", "_row_last_updated_at_version"])
assert versions["_row_last_updated_at_version"].to_pylist() == [1, 2, 1, 2]
```

| 任务返回的内容 | 本例的值 | 提交时的用途 |
|---|---|---|
| `meta` | fragment 0 的新文件映射 | 换掉旧的分数列 |
| `fields` | `[2]` | 标明改动的是 `score` |
| `offsets` | 编码了偏移 1 和 3 的位图 | 只推进 apple 和 fig 的行版本 |

任务写好新文件后，重新打开表仍读到 50 和 40。协调进程收齐各组的结果，在一次 `commit` 里提交新的 fragment 列表、改动字段和各组的偏移。此时表版本变为 2。pear 和 plum 的分数也写进了新文件，行版本却仍是 1，这正是返回匹配偏移的用途。

源码入口包括 [Update 的提交](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/update.rs#L730-L745)、[Merge Insert 的写入限制](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/merge_insert/job.rs#L1017-L1093)和[索引路径选择](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/merge_insert/job.rs#L1428-L1463)。

## Data Overlay（实验性） {#data-overlay}

**Data Overlay 仍是实验性格式。** 这一版的 `update` 和 `merge_insert` 不会自动选择它。它把修改过的值写到单独的补丁文件，读取时再与基础文件拼起来。

2026 年 6 月，Will Jones 在[最初的提案](https://github.com/lance-format/lance/discussions/7401)里举了一个例子。一批 embedding（向量）已经算完了 99%，还剩下散落在表里的 1% 空值。补算的结果拿到了，能不能只写这 1%？

把向量换成容易看清的分数。四行原始分数是 `[60, 50, 80, 40]`，把偏移 1 的 apple 改成 90 分，偏移 3 的 fig 改成 70 分。

| 写法 | 新数据文件要存什么 |
|---|---|
| 行重写 | `(20, apple, 90)` 和 `(40, fig, 70)` |
| 列重写 | `[60, 90, 80, 70]` |
| Data Overlay | `[90, 70]`，另在 fragment 元数据中记下改了哪些位置 |

### 覆盖位图

**Overlay 是挂在 fragment 上的补丁文件。** 只看文件里的 90 和 70，读者还不知道它们属于哪两行。Lance 用一张位图记录每个位置是否有新值，1 表示有，0 表示沿用原值。

![行偏移 1 和 3 对应位图里的两个 1，按顺序分别指向补丁里的 90 和 70。](bitmap.excalidraw.svg)

要读 fig 的分数，先找到它的行偏移 3。这里是从 0 开始数的第四行。

1. 位图的第四位是 1，说明补丁里有它的值。
2. 它是从左往右数的第二个 1。
3. 取补丁里的第二个值，得到 70。

表格式把当前偏移**之前**有多少个 1 叫作 **rank**，用它作为从 0 开始的补丁位置。偏移 1 之前没有 1，取 `values[0] = 90`。偏移 3 之前有一个 1，取 `values[1] = 70`。这样文件里就可以省掉单独一列行地址。

读 [Rust 实现](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/overlay.rs#L182-L192)时会看到 `coverage.rank(offset) - 1`。这是因为 Roaring 位图的 `rank` 把当前位置也算了进去。代码先检查这个位置确实被覆盖，再减去当前位置的 1。

更新多列时，如果每列都改相同的行，就能共享一张位图，称为 **dense**。如果 `score` 改偏移 1、3，`text` 只改偏移 2，每列各记一张位图，称为 **sparse**。这里的区别在于各列有没有共用同一组位置。哪怕一百万行只改两行，只要各列改的是同两行，仍然是 dense。[这一版的写入器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/overlay/writer.rs#L351-L423)在结束写入时比较各字段的覆盖范围，选择对应的表示。

### 多个版本

版本 1 是原表，版本 2 写入刚才的两条分数。版本 3 发现 apple 的新分数不可信，决定把它清空。

![三个版本按行对齐。id 20 先从 50 变成 90，再被显式写成 NULL。id 40 在版本 3 未被覆盖，保留版本 2 的 70。](layers.excalidraw.svg)

图中的 `—` 表示没有写这个位置。读者从右向左找，遇到第一份覆盖该位置的值就停。

- apple 遇到的是 `NULL`，所以结果为空，不能继续往前找 90。
- fig 在版本 3 没有新值，继续读版本 2，得到 70。
- pear 和 plum 一直没有改过，仍然读原文件。

删除向量对最终结果的优先级高于补丁。已删除的位置仍参与位图编号，但行不会因为补丁里还有值就重新出现。对仍可见的行，覆盖顺序由实际提交版本 `committed_version` 决定。同一版本里覆盖同一格时，同一个 fragment 的 `overlays` 列表中靠后的补丁优先。

### 索引与新值 {#overlay-index}

单独看第一次调分，假设在写入补丁前已经为 `score` 建好标量索引。索引里记着 apple 得了 50 分，读者通过补丁读到的却是 90。

![查 50 时旧索引错误命中 id 20，查 90 时旧索引没有命中。两次都要用新分数重新判断。](index.excalidraw.svg)

第一行说明为什么要**去掉旧命中**。第二行说明为什么还得**补回新命中**。查 90 时，旧索引连一个候选都没有。只复查候选行，永远找不到 apple。

因此，对这个普通标量过滤，Lance 还要找出索引构建后被改过分数的行。本例中是 20 和 40，两行都要用当前分数重新判断。只改了 `text` 的补丁不影响这个只依赖 `score` 的索引。

#### 提交顺序

再换一种顺序，建索引和更新分数的任务同时开始。判断索引是否包含新值，需要比较两个版本。

| 时刻 | 发生的事 |
|---|---|
| 版本 1 | 建索引的任务开始读原表 |
| 版本 2 | 新分数提交，apple 变成 90 分 |
| 版本 3 | 建索引的任务完成，索引发布 |

索引发布得晚，读到的却是版本 1。用补丁的提交版本 2 对比索引读取的版本 1，才能知道 apple 的分数已经过期。拿索引发布的版本 3 比，就会漏掉更新。

### 回填示例

`fragment.write_overlay()` 是 Python 内部接口，下面只在独立进程的临时表里试验。运行[页首的初始化代码](#example)后，先从同一个版本取回行地址，再把新分数按地址升序写入。示例只读四行，实际任务可以在筛选待计算行时顺带保留地址。

```python
import os

os.environ["LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES"] = "1"
ds = fresh()
fragment = ds.get_fragment(0)
rows = fragment.to_table(columns=["id"], with_row_address=True)
addr = {r["id"]: r["_rowaddr"] for r in rows.to_pylist()}

with fragment.write_overlay(["score"]) as writer:
    writer.write_batch(pa.table({
        "_rowaddr": pa.array([addr[20], addr[40]], type=pa.uint64()),
        "score": [90, 70],
    }))
    group = writer.finish()

op = lance.LanceOperation.DataOverlay([group])
ds = lance.LanceDataset.commit(ds, op, read_version=ds.version)
assert scores(ds) == [(10, 60), (20, 90), (30, 80), (40, 70)]
```

`finish()` 只把补丁文件写好，`commit` 才让新版本的读者看见它。若其他任务已经重写了这个 fragment，不能直接把旧地址套到新表上。

发布构建检查这个环境变量是否存在，调试构建默认开启。这个开关只影响当前进程。带 Overlay 的表版本会设置功能标记 64，不支持该标记的读写端会拒绝打开相应版本。升级写入端之前，还要核对所有消费端。

### 索引查询验证

新建一张表，打开相同的实验开关。版本 1 建表，版本 2 建好分数索引，版本 3 再发布补丁。让查询分别走默认路径和禁用标量索引的路径，检查旧值和新值。

```python
import os

os.environ["LANCE_ENABLE_UNSTABLE_DATA_OVERLAY_FILES"] = "1"
ds = fresh()
ds.create_scalar_index("score", "BTREE", name="fruit_score")
fragment = ds.get_fragment(0)
with fragment.write_overlay(["score"]) as writer:
    writer.write_batch(pa.table({
        "_rowaddr": pa.array([1, 3], type=pa.uint64()),
        "score": [90, 70],
    }))
    op = lance.LanceOperation.DataOverlay([writer.finish()])
ds = lance.LanceDataset.commit(ds, op, read_version=ds.version)
for indexed in (True, False):
    for score, ids in [(50, []), (90, [20])]:
        result = ds.to_table(columns=["id"], filter=f"score = {score}",
                             use_scalar_index=indexed)
        assert result["id"].to_pylist() == ids
```

这里直接写 1、3，只因为这张新表只有 fragment 0，建索引也没搬动原来的行。换到其他 fragment，需要从相同快照取得完整的行地址。每个字段的偏移要在所有批次中严格递增，否则按 rank 取出的值就会和位置错开。

### 读取与维护

为什么不把每次更新都存成补丁？看三个读者各自要做什么。

| 读者 | 多出来的工作 |
|---|---|
| 只取一行的 `take` | 查覆盖位图，判断值在哪个文件里 |
| 扫描整列的训练任务 | 读取相关补丁，把分散的新值拼回各批次 |
| 用旧分数索引做过滤的查询 | 排除旧记录，再读受影响的行重新判断 |

社区的[早期实验](https://github.com/lance-format/lance/pull/7536#issuecomment-4848828467)用了 100 万行 int32、本地 SSD 和热缓存。每层离散覆盖相同的 1% 位置。

| 补丁层数 | 随机取 100 行 | 扫描整列 |
|---:|---:|---:|
| 0 | 0.5 ms | 11 ms |
| 4 | 0.5 ms | 19 ms |
| 16 | 0.5 ms | 35 ms |

这些数字说明两种读法付出的代价不同。它们来自早期原型，不能用来预测当前版本在对象存储上的延迟。

把补丁里的最新值写回基础数据，可以减少读取时的拼接工作。这个过程叫 compaction。v15.0.0 的默认规划器在执行 compaction 时，会把超过 10 份 Overlay 的 fragment 列为单独完整重写的候选。写到第 11 份并不会自动启动后台任务。

还有另一笔账。即使新分数已经写回基础文件，旧索引里依然可能是 50。去掉补丁时，系统必须同时处理过期的索引覆盖，否则读者连哪几行需要复查都不知道。[索引合并时刷新部分标量索引](https://github.com/lance-format/lance/pull/9941)就是为了解决这一类问题。

### 更新场景对照

| 场景 | 先比较什么 |
|---|---|
| 模型任务失败重试，已有待补行的地址 | 能否按 fragment 聚合后只写缺失的向量 |
| 向量很少改，审核分数经常改 | 只更新分数能否复用向量文件和不依赖分数的向量索引 |
| 新模型重算全部向量 | 新向量本来就要写满一列，优先比较列重写 |
| 每轮训练都要扫完整列 | 发布训练快照前合并补丁，能否摊薄后续多轮扫描成本 |

同样是补 1,000 行，集中在一个 fragment 可以只写一份补丁，散在 1,000 个 fragment 就可能产生 1,000 个小文件。判断值不值得用，先按 fragment 统计更新分布，再把下一轮合并前的读取次数算进去。

**一张宽表里，最值得保留的可能是已经计算好、建好索引、这次又完全没变的那几列。** 评估收益时，既要看这次少写了多少，也要看以后少做了哪些重复工作。

## 延伸阅读

- [最初的投票](https://github.com/lance-format/lance/discussions/7447)和[格式讨论](https://github.com/lance-format/lance/pull/7381)记录了实验范围，以及为何需要重算旧索引没有返回的行。
- [Python 写入器](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/fragment.py#L1292-L1359)、[索引失效判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/format/overlay/staleness.rs)和[合并规划](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/planning.rs)对应上面的三个步骤。
- [ClickHouse Patch Parts](https://clickhouse.com/blog/updates-in-clickhouse-2-sql-style-updates)同样按物理位置写补丁。[Paimon Partial Update](https://paimon.apache.org/docs/master/primary-key-table/merge-engine/partial-update/)则按业务主键组合多路字段，还能让不同字段组独立处理乱序。已有行地址的模型回填和按订单号汇总多路事件，适合的机制也不同。
