---
title: 行版本与增量读取
description: 用五个快照对比事务列表、插入行、更新行和删除 ID，解释为什么连改两次只能读到最后一个值，行搬家却不会被报告成删除。
weight: 50
---

本文基于 Lance `v15.0.0`。

上次训练读到版本 1，今天表已经到了版本 5。想复用上次算好的向量，只处理发生变化的记录。期间 apple 改过两次分数，第一次 90，第二次 95。如果要更新训练集，只需拿到 95。如果要追查是谁把 90 改成了 95，就得保留两次变更的记录。这两种需求用到的信息不同。

## 五个版本

沿用[示例表](../../structure/layout/#example)，从建表起就启用[稳定行 ID](../row-id/)。这样同一条记录即使换过物理地址，在两个快照里也能对应起来。

```python
ds = fresh(enable_stable_row_ids=True)
ds.update({"score": "90"}, where="id = 20")
ds.insert(pa.table({"id": [50], "text": ["lime"], "score": [65]}))
ds.delete("id = 10")
ds.update({"score": "95"}, where="id = 20")
assert ds.version == 5
```

| 版本 | 此次变更 | 仍然可见的稳定行 ID |
|---|---|---|
| 1 | 初始四行，apple 是 50 分 | 0、1、2、3 |
| 2 | apple 改为 90 分 | 0、1、2、3 |
| 3 | 插入 lime，65 分 | 0、1、2、3、4 |
| 4 | 删除 pear | 1、2、3、4 |
| 5 | apple 改为 95 分 | 1、2、3、4 |

![节选三个稳定行 ID，版本 1 到 5 之间 pear 消失，apple 从 50 经 90 变成 95，lime 新增。](changes.excalidraw.svg)

图中只列出有变化的三行。中间的版本 2 说明 apple 一度改成 90 分，后面会看到，比较版本 1 和 5 时不会返回这个中间值。

首尾都是四行。只比较 `count_rows()`，连有一行被换掉了都看不出来。比较首尾的稳定行 ID 集合能发现新增和删除，却仍然发现不了 apple 的两次修改。

## 创建版本与更新版本

为此，Lance 还记录每行最初写入的版本 `_row_created_at_version` 和最近更新的版本 `_row_last_updated_at_version`。刚插入时两者相同。这里的数值是表版本号，无法当作业务发生时间使用。

```python
columns = ["id", "_rowid", "score",
           "_row_created_at_version", "_row_last_updated_at_version"]
for row in sorted(ds.to_table(columns=columns).to_pylist(), key=lambda r: r["id"]):
    print([row[c] for c in columns])
```

| id | `_rowid` | score | 创建版本 | 最近更新版本 |
|---:|---:|---:|---:|---:|
| 20 | 1 | 95 | 1 | 5 |
| 30 | 2 | 80 | 1 | 1 |
| 40 | 3 | 40 | 1 | 1 |
| 50 | 4 | 65 | 3 | 3 |

如果一个 fragment 有一百万行，全部在版本 1 创建，记录一段「从偏移 0 开始的一百万行都属于版本 1」就够了。这种把连续相同的值合成一段的做法叫游程编码。对于可以直接解码的内联版本序列，读者可以先排除整组都不可能命中的 fragment，再检查具体行。没有足够的元数据判定时，仍需读取。

## 增量区间

`ds.delta(begin_version=1, end_version=5)` 选择左开右闭区间 `(1, 5]`。开始版本已经消费过，结束版本要算进去。当 `ds.version == 5` 时，也可以写成 `ds.delta(compared_against=1)`。

```python
delta = ds.delta(begin_version=1, end_version=5)
added = delta.get_inserted_rows().read_all()
changed = delta.get_updated_rows().read_all()
removed = delta.get_deleted_row_ids().read_all()
assert added["id"].to_pylist() == [50]
assert changed["id"].to_pylist() == [20]
assert changed["score"].to_pylist() == [95]
assert removed.to_pylist() == [{"_rowid": 0}]
assert len(delta.list_transactions()) == 4
```

| 入口 | 判断方式 | 结果 |
|---|---|---|
| `get_inserted_rows` | 结束时仍可见，创建版本落在区间内 | lime |
| `get_updated_rows` | 结束时仍可见，开始时已创建，最近更新版本落在区间内 | apple，95 分 |
| `get_deleted_row_ids` | 开始时可见，结束时已找不到这个稳定 ID | pear 的稳定 ID 0 |
| `list_transactions` | 依次读取版本 2 到 5 留下的事务 | 两次更新、一次追加、一次删除 |

**已删除的行无法在版本 5 上扫描出来。** `get_deleted_row_ids()` 返回的是稳定行 ID。要知道它原来是哪种水果，需要在开始快照反查。下面的四行表直接建个字典即可，大表可以只查需要的 ID。

```python
start = lance.dataset(ds.uri, version=1)
names = {r["_rowid"]: r["text"]
         for r in start.to_table(columns=["_rowid", "text"]).to_pylist()}
assert [names[i] for i in removed["_rowid"].to_pylist()] == ["pear"]
```

## 删除与行移动

原来的 fragment 0 在版本 5 多了两个[删除位置](../delete/)，分别是 pear 和 apple。为什么 `removed` 里只有 pear？

![原位置消失的两个候选 ID 中，只有 1 在新位置仍然可见，因此删除结果只返回 ID 0。](endpoints.excalidraw.svg)

先对比两个端点的 fragment，找到可能消失的稳定 ID 0 和 1。再看结束快照新出现的位置，仍能找到活跃的 ID 1。因此只报告删除 ID 0，ID 1 对应的 apple 归入更新。

版本 2 存放 90 分的 fragment 里只有一行。第二次改分后，它整个退出了当前快照。这份 fragment 在版本 1 和 5 都不存在，不参与这次[端点比较](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L704-L814)。

## 中间值与保留范围

试着把区间拆开，就可以看到中间的 90 分。

```python
early = ds.delta(begin_version=1, end_version=2)
assert early.get_updated_rows().read_all()["score"].to_pylist() == [90]
```

按行读取增量时，插入后又改分的行仍归到插入，返回结束时的值。在区间内插入又删除的行，两端都不可见。逐次追踪时，需要查看各次事务和相应的快照，事务里的文件变更也不能直接当成每行的前后值。

非零的起止版本都要支持稳定行 ID，行级接口才能做这里的比较。只列事务没有这个要求，但需要能逐个打开区间里的版本。制定[清理策略](../../maintenance/cleanup/)时，既要保住消费端上次完成的快照，也要看是否需要保留全部中间版本。若上游执行了[历史恢复](../../versions/history/)，重新出现的旧行可能仍携带很早的创建和更新时间，单靠上述版本过滤无法覆盖这类变化，应额外核对恢复前后的快照。

源码可对照[事务枚举](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L297-L323)、[插入和更新的过滤条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L553-L625)和[候选删除 ID 的核对](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L354-L438)。
