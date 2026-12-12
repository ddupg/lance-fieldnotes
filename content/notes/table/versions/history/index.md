---
title: 历史版本与恢复
description: 对照 checkout_version、checkout_latest 和 restore，分清切换读取快照与发布新版本，并观察恢复后 fragment 编号的变化。
weight: 30
---

本文基于 Lance `v15.0.0`。训练任务开始时，水果表有四行。另一个进程补进了 lime，训练任务读到的行数会立刻变成五行吗？

## 当前版本与最新版本

沿用[示例表](../../structure/layout/#example)，用两个 `LanceDataset` 对象分别代表训练任务和写入任务。

```python
reader = fresh()
lime = pa.table({"id": [50], "text": ["lime"], "score": [65]})
writer = lance.write_dataset(lime, reader.uri, mode="append")

assert (reader.version, reader.latest_version) == (1, 2)
assert reader.count_rows() == 4
assert writer.count_rows() == 5
```

`reader.version` 是训练任务正在使用的快照版本。`reader.latest_version` 查询当前分支已经发布到哪一版，查询本身不会切换快照。只要版本 1 引用的文件仍可用，训练任务继续用这个对象读，就能看到相同的四行。

```python
snapshot = writer.checkout_version(1)
assert scores(snapshot) == scores(reader)
assert writer.version == 2

reader.checkout_latest()
assert (reader.version, reader.count_rows()) == (2, 5)
```

这两个接口的返回方式不同。`checkout_version(1)` 返回指定快照的对象，原来的 `writer` 仍在版本 2。`checkout_latest()` 直接切换当前对象，不能写成 `reader = reader.checkout_latest()`。

## 版本列表

要找出误写发生在哪一批，可以先比较最近几版的摘要，再打开对应的快照。

```python
recent = writer.versions(descending=True, limit=2)
assert [(v["version"], v["metadata"]["total_rows"]) for v in recent] == [
    (2, "5"), (1, "4"),
]
```

| 想知道什么 | 入口 | 读到的内容 |
|---|---|---|
| 当前快照的行数、文件数等摘要 | `ds.get_version()` | 来自已加载的 manifest |
| 分支上还保留哪些普通版本 | `ds.version_refs()` | 版本号，无需逐个解析 manifest |
| 最近几版的时间和摘要 | `ds.versions(descending=True, limit=2)` | 读取选中版本的 manifest |
| 哪笔事务发布了版本 2 | `ds.read_transaction(2)` | 可用时返回[事务记录](../commit/) |

如果只知道一次训练的开始时间，可以用 `lance.dataset(uri, asof=when)`。这个版本的 Python SDK 会遍历版本信息，选出提交时间**严格早于** `when` 的最大版本号。指定 `version` 时以版本号为准。需要日后复现一次训练，直接记录所用分支和版本号更准确。

## 恢复提交

假设确认 lime 属于另一张表。只想检查原来的四行，读 `snapshot` 就够了。要让**接下来打开表的人**也看到四行，可以在这张临时表上恢复版本 1。

```python
snapshot.restore()
assert (snapshot.version, snapshot.count_rows()) == (3, 4)
assert lance.dataset(snapshot.uri).count_rows() == 4
assert snapshot.checkout_version(2).count_rows() == 5

tx = snapshot.read_transaction(3)
assert (tx.read_version, tx.operation.version) == (2, 1)
```

这里同时出现三个版本号。恢复前的最新版本是 2，要恢复的目标是 1，实际发布的是 3。版本 3 重新引用版本 1 的数据和索引，版本 2 仍在历史里。

还有个容易忽略的细节。现在给恢复后的表补进正确的水果 kiwi，新 fragment 会拿到哪个编号？

```python
kiwi = pa.table({"id": [60], "text": ["kiwi"], "score": [75]})
current = lance.write_dataset(kiwi, snapshot, mode="append")
assert [f.fragment_id for f in current.get_fragments()] == [0, 2]
```

![版本 3 恢复版本 1 的四行，仍保留分配过的最大 fragment 编号 1。版本 4 给 kiwi 分配编号 2。](restore.excalidraw.svg)

沿绿色箭头比较版本 1 和 3。两列都只有提供原来四行的 fragment 0，底部的 `max_fragment_id`（分配过的最大 fragment 编号）却分别是 0 和 1。版本 2 已把编号 1 分给 lime，恢复时保留了这条分配记录，所以版本 4 的 kiwi 得到 2。

## 恢复边界

- **整表范围。** 恢复会把整个目标快照重新发布。期间其他任务追加的正确数据也可能从最新版本消失。只想撤回一行时，先考虑[按条件删除](../../io/delete/)。
- **版本保留。** [清理历史版本](../../maintenance/cleanup/)后，被清掉的版本无法再用来恢复。需要长期保留的快照可以加[标签](../refs/)。
- **格式兼容。** 如果后来启用了[不可复用的字段编号](../../structure/schema/)，启用前缺少 `max_allocated_field_id` 的快照仍可以读取，但无法直接恢复。后来才启用稳定行 ID 的表，也禁止恢复到没有稳定行 ID 的版本。

## 独立版本

还有一类快照不会出现在 `versions()` 里。使用 V2 路径的表可以在低层提交时指定 `detached=True`，得到一个脱离普通版本序列的快照，称为 **detached version**。

```python
from lance.fragment import write_fragments

ds = fresh()
pending = write_fragments(lime, ds, return_transaction=True)
trial = lance.LanceDataset.commit(ds, pending, detached=True)
assert ds.latest_version == 1
assert ds.version_refs() == [{"version": 1}]
assert ds.checkout_version(trial.version).count_rows() == 5
```

这个版本号由[随机数生成](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/detached.rs#L99-L102)，最高位固定为 1，文件名带 `d` 前缀。要再次读取，记下返回的 `trial.version`。如果希望后续的多轮修改能按一个名字连续访问，更适合用[分支与标签](../refs/)。

源码可对照 [Python 版本接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L2654-L2744)、[按时间选择快照](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/__init__.py#L337-L361)、[恢复事务](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L1173-L1191)和[恢复时的编号与兼容性检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/transaction/manifest_build.rs#L255-L338)。
