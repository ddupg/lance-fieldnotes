---
title: 行重写与列重写
description: 对照同一次分数回填的两种文件布局，理解 fragment、行地址和列替换，并根据更新密度与列宽选择 merge_insert 的写入方式。
weight: 20
---

本文基于 Lance `v15.0.0`。

水果表有四行，只改两格。apple 的 `score` 从 50 变成 90，fig 从 40 变成 70。下图画的是更新后的表，**绿色和橙色加起来，就是这次要重新写进数据文件的部分**。

![行重写写出 id 20 和 40 的三列，列重写写出四行 score。绿色为新值，橙色为一同写出的原值。](cells.excalidraw.svg)

左边写了六格，因为两行的 `id` 和 `text` 也得带上。右边写了四格，因为 pear 和 plum 的旧分数也得填进去。只数格子还看不出哪边更省，先看文件里发生了什么。

## 初始布局

把四行放在同一个 [fragment](../../structure/fragments/) 中，按 pear、apple、plum、fig 的顺序排列。物理行地址记成 `(fragment ID, 行偏移)`，偏移从 0 开始。apple 在 `(0, 1)`，fig 在 `(0, 3)`。

两种写法都要提交新版本。下面跟踪同一批输入 `{20: 90, 40: 70}`，对照新版本的 [manifest](../../structure/manifest/) 里哪些文件还在、哪些位置要跳过。

## 行重写

`RewriteRows` 取出要更新的行，补齐没有修改的列，写出完整的新行。原来那两个位置在新版本里加入[删除向量](../../io/delete/)。

![原 fragment 0 中 id 20 和 40 的旧行被标记删除，新 fragment 1 保存两行新值。](rows.excalidraw.svg)

图里每对数字都是 `id · score`，省略了同样写入新文件的 `text`。读新版本时，先在 fragment 0 看到 pear 和 plum，再到 fragment 1 看到 apple 和 fig。读旧版本仍能看到原来的四行。

**apple 的业务 id 还是 20，地址却从 (0, 1) 变成了 (1, 0)。** 所以别把一次扫描拿到的物理地址当作长期业务编号。启用[稳定行 ID](../../io/row-id/)的表上，`_rowid` 可以在行搬家时保持不变。默认表也能读出 `_rowid`，但它和物理地址一起变。

## 列重写

`RewriteColumns` 把旧分数 `[60, 50, 80, 40]` 和两条新分数合成一整列，写入同一个 fragment 的新文件。

![旧文件继续提供 id 和 text，新文件按原行顺序提供 60、90、80、70 四个分数。](columns.excalidraw.svg)

红色的旧 `score` 仍在旧文件里。新版本让读者从新文件取这一列，按位置与旧文件的 `id`、`text` 配对。**只有 20 和 40 改了分数，但四个位置一个也不能少。**

如果表有一百个 fragment，而这两条都在 fragment 0，另外九十九个 fragment 的分数列也可以原样复用。

## 文件对照

沿用[示例表里的 `fresh()` 和 `scores()`](../../structure/layout/#example)，在两张独立的表上对比。把地址的高 32 位和低 32 位拆开，就能读出 fragment 编号和行偏移。

```python
patch = pa.table({"id": [20, 40], "score": [90, 70]})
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

## 写入方式的选择

先把每个 fragment 看成一张小表。假设它有 10 万行，每行 1,000 字节，其中要改的列占 10 字节。

| 命中行数 | 行重写，命中行数 × 1,000 B | 列重写，10 万 × 10 B |
|---:|---:|---:|
| 100 | **100 KB** | 1 MB |
| 1,000 | 1 MB | 1 MB |
| 50,000 | 50 MB | **1 MB** |

这里只估算未压缩的数据量。例子里，待改列占整行的 1%，所以改到 1% 的行时，两种写法恰好打平。若把 `text` 换成很宽的向量，整行更贵，列重写就会更早占优。

另一个容易漏掉的变量是**分布**。同样更新一千行，集中在一个 fragment 只需重写一份分数列，散到一百个同样大的 fragment 就要重写一百份。实际选型还要算查找匹配行、压缩、文件请求和维护索引的成本。

## API 与默认行为

| 入口 | v15.0.0 的行为 |
|---|---|
| `ds.update(...)` | 走行重写，即使表达式只改一列 |
| `merge_insert(...).write_mode("auto")` | 通常重写行。source 只提供部分列且走标量索引匹配路径时，匹配更新走列重写 |
| `write_mode("rewrite_rows")` | 明确要求行重写。部分列更新时会放弃上述索引探测路径 |
| `write_mode("rewrite_columns")` | 明确要求列重写。无法表达该操作时会报错 |

`auto` 没有拿上面的字节公式自动比价。**查找匹配行和写回结果是两件事，但当前执行路径会把它们联系起来。** 因此只给 `id` 加一个索引，也可能改变部分列更新的写法。

显式列重写适用于只更新匹配行的任务。source 要省略至少一个目标列，除匹配键外还要提供待更新列，且不能携带 Blob 字段。需要同时插入或删除时，不要强制这一模式。

## 匹配索引的影响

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

这个实验说明，**相同的 Python 更新语句不保证相同的文件布局**。这里索引建在查找用的 `id` 上。若另有索引建在被修改的 `score` 上，还要考虑它的[覆盖范围](../../io/indices/)怎样变化。

## 分布式列回填

已经按 fragment 分工的任务可以用 [`fragment.update_columns()`](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/fragment.py) 在每个 fragment 内按键对齐，没匹配上的位置保留旧值。它默认返回新的 fragment 元数据和修改过的字段编号，**还需要由调用方[统一提交](../../versions/commit/)**。同一个键有多条候选值时，应先按业务规则选好一条。

如果计算昂贵的向量只差零星几个位置，重写整行会带上其他大列，重写整列又要复制大量已有向量。下一篇的 [Data Overlay](../data-overlay/) 尝试把写入范围缩到真正改动的单元格。

源码入口包括 [Update 的提交](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/update.rs#L730-L745)、[Merge Insert 的写入限制](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/merge_insert/job.rs#L1017-L1093)和[索引路径选择](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/merge_insert/job.rs#L1428-L1463)。
