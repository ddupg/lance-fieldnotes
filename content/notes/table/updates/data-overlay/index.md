---
title: Data Overlay（实验性）
description: 从两格分数的补丁看懂覆盖位图、版本顺序和索引重算，判断稀疏回填什么时候能省下整行或整列重写。
weight: 30
---

本文基于 Lance `v15.0.0`。**Data Overlay 仍是实验性格式。** 这一版的 `update` 和 `merge_insert` 不会自动选择它。先了解常规的[行重写与列重写](../rewrite/)，再看它补了哪一块。

2026 年 6 月，Will Jones 在[最初的提案](https://github.com/lance-format/lance/discussions/7401)里举了一个例子。一批 embedding（向量）已经算完了 99%，还剩下散落在表里的 1% 空值。补算的结果拿到了，能不能只写这 1%？

先把向量换成容易看清的数字。还是那张水果表，apple 从 50 分改到 90 分，fig 从 40 分改到 70 分。

| 写法 | 新数据文件要存什么 |
|---|---|
| 行重写 | `(20, apple, 90)` 和 `(40, fig, 70)` |
| 列重写 | `[60, 90, 80, 70]` |
| Data Overlay | `[90, 70]`，另在 fragment 元数据中记下改了哪些位置 |

## 覆盖位图

**Overlay 是挂在 fragment 上的补丁文件。** 只看文件里的 90 和 70，读者还不知道它们属于哪两行。Lance 用一张位图记录每个位置是否有新值，1 表示有，0 表示沿用原值。

![行偏移 1 和 3 对应位图里的两个 1，按顺序分别指向补丁里的 90 和 70。](bitmap.excalidraw.svg)

要读 fig 的分数，先找到它的行偏移 3。这里是从 0 开始数的第四行。

1. 位图的第四位是 1，说明补丁里有它的值。
2. 它是从左往右数的第二个 1。
3. 取补丁里的第二个值，得到 70。

表格式把当前偏移**之前**有多少个 1 叫作 **rank**，用它作为从 0 开始的补丁位置。偏移 1 之前没有 1，取 `values[0] = 90`。偏移 3 之前有一个 1，取 `values[1] = 70`。这样文件里就可以省掉单独一列行地址。

读 [Rust 实现](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/overlay.rs#L182-L192)时会看到 `coverage.rank(offset) - 1`。这是因为 Roaring 位图的 `rank` 把当前位置也算了进去。代码先检查这个位置确实被覆盖，再减去当前位置的 1。

更新多列时，如果每列都改相同的行，就能共享一张位图，称为 **dense**。如果 `score` 改偏移 1、3，`text` 只改偏移 2，每列各记一张位图，称为 **sparse**。这里的区别在于各列有没有共用同一组位置。哪怕一百万行只改两行，只要各列改的是同两行，仍然是 dense。[这一版的写入器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/overlay/writer.rs#L351-L423)在结束写入时比较各字段的覆盖范围，选择对应的表示。

## 多个版本

版本 1 是原表，版本 2 写入刚才的两条分数。版本 3 发现 apple 的新分数不可信，决定把它清空。

![三个版本按行对齐。id 20 先从 50 变成 90，再被显式写成 NULL。id 40 在版本 3 未被覆盖，保留版本 2 的 70。](layers.excalidraw.svg)

图中的 `—` 表示没有写这个位置。读者从右向左找，遇到第一份覆盖该位置的值就停。

- apple 遇到的是 `NULL`，所以结果为空，不能继续往前找 90。
- fig 在版本 3 没有新值，继续读版本 2，得到 70。
- pear 和 plum 一直没有改过，仍然读原文件。

[删除向量](../../io/delete/)对最终结果的优先级高于补丁。已删除的位置仍参与位图编号，但行不会因为补丁里还有值就重新出现。对仍可见的行，覆盖顺序由实际提交版本 `committed_version` 决定。同一版本里覆盖同一格时，同一个 fragment 的 `overlays` 列表中靠后的补丁优先。

## 索引与新值

单独看第一次调分，假设在写入补丁前已经为 `score` 建好[标量索引](../../io/indices/)。索引里记着 apple 得了 50 分，读者通过补丁读到的却是 90。

![查 50 时旧索引错误命中 id 20，查 90 时旧索引没有命中。两次都要用新分数重新判断。](index.excalidraw.svg)

第一行说明为什么要**去掉旧命中**。第二行说明为什么还得**补回新命中**。查 90 时，旧索引连一个候选都没有。只复查候选行，永远找不到 apple。

因此，对这个普通标量过滤，Lance 还要找出索引构建后被改过分数的行。本例中是 20 和 40，两行都要用当前分数重新判断。只改了 `text` 的补丁不影响这个只依赖 `score` 的索引。

### 提交顺序

再换一种顺序，建索引和更新分数的任务同时开始。判断索引是否包含新值，需要比较两个版本。

| 时刻 | 发生的事 |
|---|---|
| 版本 1 | 建索引的任务开始读原表 |
| 版本 2 | 新分数提交，apple 变成 90 分 |
| 版本 3 | 建索引的任务完成，索引发布 |

索引发布得晚，读到的却是版本 1。用补丁的提交版本 2 对比索引读取的版本 1，才能知道 apple 的分数已经过期。拿索引发布的版本 3 比，就会漏掉更新。

## 回填示例

`fragment.write_overlay()` 是 Python 内部接口，下面只在独立进程的临时表里试验。沿用[示例表里的 `fresh()` 和 `scores()`](../../structure/layout/#example)，先从同一个版本取回行地址，再把新分数按地址升序写入。示例只读四行，实际任务可以在筛选待计算行时顺带保留地址。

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

## 索引查询验证

把上面的实验重复一次。这次版本 1 建表，版本 2 建好分数索引，版本 3 再发布补丁。让查询分别走默认路径和禁用标量索引的路径，检查旧值和新值。

```python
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

这里直接写 1、3，只因为这张新表只有 fragment 0，建索引也没搬动原来的行。换到其他 fragment，需要从相同快照取得完整的[行地址](../../io/row-id/)。每个字段的偏移要在所有批次中严格递增，否则按 rank 取出的值就会和位置错开。

## 读取与维护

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

把补丁里的最新值写回基础数据，可以减少读取时的拼接工作。这个过程叫 [compaction](../../maintenance/compaction/)。v15.0.0 的默认规划器在执行 compaction 时，会把超过 10 份 Overlay 的 fragment 列为单独完整重写的候选。写到第 11 份并不会自动启动后台任务。

还有另一笔账。即使新分数已经写回基础文件，旧索引里依然可能是 50。去掉补丁时，系统必须同时处理过期的索引覆盖，否则读者连哪几行需要复查都不知道。[索引合并时刷新部分标量索引](https://github.com/lance-format/lance/pull/9941)就是为了解决这一类问题。

## 生产场景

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
