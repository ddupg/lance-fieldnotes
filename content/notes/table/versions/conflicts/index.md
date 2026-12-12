---
title: 并发冲突与 Rebase
description: 用两个基于同一快照的写入任务，区分可以直接合并、需要重新计算和不能沿用原事务的三种情况。
weight: 20
---

本文基于 Lance `v15.0.0`。上一篇把 lime 和 kiwi 放进[同一次提交](../commit/)。这次两个任务各自提交。它们读的都是版本 1，谁也不知道另一个任务的存在。

## 两次追加

沿用[示例表](../../structure/layout/#example)。不必真的开两个进程。先让双方都写好文件、生成事务，再按顺序提交，就能稳定复现第二个任务遇到旧快照的情况。

```python
from lance.fragment import write_fragments

ds = fresh()
batch = pa.table({
    "id": [50, 60], "text": ["lime", "kiwi"], "score": [65, 75],
})
a = write_fragments(batch.slice(0, 1), ds, return_transaction=True)
b = write_fragments(batch.slice(1, 1), ds, return_transaction=True)
assert a.read_version == b.read_version == 1

v2 = lance.LanceDataset.commit(ds, a)
v3 = lance.LanceDataset.commit(ds, b)
assert (v2.version, v2.count_rows()) == (2, 5)
assert (v3.version, v3.count_rows()) == (3, 6)
assert scores(v3)[-2:] == [(50, 65), (60, 75)]
assert v3.read_transaction(3).read_version == 1
```

![A 和 B 都从版本 1 准备数据，A 先提交 lime，B 再将 kiwi 追加到已有五行的版本 2。](rebase.excalidraw.svg)

图中右边的绿色箭头是关键。B 虽然从版本 1 开始工作，生成版本 3 时却要保留版本 2 已经提交的 lime。

假如 B 直接拿自己的旧快照加上 kiwi，版本 3 就会丢掉 lime。Lance 让 B 检查版本 1 之后已经提交的事务。A 只是追加，B 写好的文件仍然有效，于是可以把 B 的追加操作应用到版本 2 上。

| 快照 | fragment 0 | fragment 1 | fragment 2 |
|---|---|---|---|
| 版本 1 | 原来四行 | — | — |
| 版本 2 | 原来四行 | lime | — |
| 版本 3 | 原来四行 | lime | kiwi |

把待提交的变更应用到更新的快照上，叫作 **rebase**。上面的 B 复用了已写好的文件，保留 `read_version = 1`，最终提交到版本 3。由此可见，`read_version` 无需等于最终版本号减一。

## 删除向量合并

换一张新表。A 删除 apple，B 删除 fig。它们都要改 fragment 0 的[删除向量](../../io/delete/)，也就是记录哪些物理位置不再可见的集合。

```python
a = fresh()
b = lance.dataset(a.uri)
a.delete("id = 20")
assert (a.version, b.version) == (2, 1)
b.delete("id = 40")
assert b.version == 3
assert scores(b) == [(10, 60), (30, 80)]
assert b.read_transaction(3).read_version == 2
```

| 任务 | 读版本 1 后算出的待删位置 | 提交后 fragment 0 的删除向量 |
|---|---|---|
| A | `{1}` | `{1}` |
| B | `{3}` | `{1, 3}` |

如果 B 直接换上自己的 `{3}`，apple 就会重新出现。这里数据文件没动，B 又保留了自己命中的行地址 `affected_rows`，提交端可以检查这些位置和当前已经删除的位置有没有交集。两者不重叠，就取并集，写回新的删除向量。此时连 B 的事务内容也改了，记录中的 `read_version` 随之变成 2。

这个例子依赖提交端拿到了具体行地址。手工拼装一笔 `Delete` 事务，只带删除文件和过滤表达式，遇到相同 fragment 上的并发删除时就可能需要重新执行。

## 冲突的处理

Lance 允许多个任务先计算、写文件，到提交时才检查期间的变化。这种方式叫作**乐观并发控制**。检查要区分哪一方已经提交。

| 已经提交的操作 | 正要提交的操作 | 处理方式 |
|---|---|---|
| `Append` | `Append` | 保留前一批，再加后一批 |
| [文件合并](../../maintenance/compaction/)通过 `Rewrite` 搬走 fragment 0 | `Delete` 还在删 fragment 0 中的行 | 可重试，需要按新快照重新定位 |
| `Overwrite` | 按旧表准备的 `Append` | 两者不兼容，旧表的假设已失效 |
| `Append` | 常规 `Overwrite` | 可以继续覆盖，刚追加的行也可能从最新快照消失 |

后两行的顺序对调，结果就变了。覆盖整张表本来就要换掉已有内容，反过来，按旧 schema 写好的文件不能擅自接到被替换的表上。可以用同一批数据验证。

```python
from lance.commit import CommitConflictError

ds = fresh()
pending = write_fragments(batch, ds, return_transaction=True)
replacement = lance.write_dataset(base.slice(0, 2), ds, mode="overwrite")
try:
    lance.LanceDataset.commit(ds, pending)
except CommitConflictError as error:
    assert not error.retryable
else:
    raise AssertionError("旧表的追加意外提交成功")
assert lance.dataset(ds.uri).count_rows() == 2
```

如果调用方收到的 `CommitConflictError` 带有 `retryable=True`，说明可以重新读取并计算操作。例如文件合并搬过行之后，必须重新定位待删的行。把旧事务的版本号改成最新值，会跳过本应检查的变化。若为 `False`，先确认业务上是否仍应对新表执行该操作。

并发兼容也不保证业务去重。两个任务即使都追加了 `id = 50`，这里的普通 `Append` 也不会按业务编号替你合并。若本来就在同步一批有键的记录，可对照[按键合并](../../updates/update/)的匹配规则。

源码可对照 [Append 与 Overwrite 的检查方向](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/conflict_resolver/check.rs#L518-L626)、[删除向量的合并](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/conflict_resolver/finish.rs#L74-L235)和 [Python 冲突异常](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/commit.py)。
