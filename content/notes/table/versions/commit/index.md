---
title: 事务与提交
description: 分两次写文件、一次提交，观察四行水果如何一起变成六行，理解 Transaction、manifest 和版本文件名各自的作用。
weight: 10
---

本文基于 Lance `v15.0.0`。水果表有四行，任务 A 准备追加 lime，任务 B 准备追加 kiwi。希望读者要么看到原来的四行，要么看到完整的六行。即使 A 早十分钟写完，也不能提前把 lime 放进表里。

## 文件与可见性

沿用[示例表](../../structure/layout/#example)。在本地用两次 `write_fragments` 模拟两个任务。每个任务写一份数据文件，返回描述文件的 fragment 元数据。平常直接[写表](../../io/write/)即可，这里把写文件和发布版本拆开观察。

```python
from lance.fragment import write_fragments

ds = fresh()
batch = pa.table({
    "id": [50, 60], "text": ["lime", "kiwi"], "score": [65, 75],
})
a = write_fragments(batch.slice(0, 1), ds)
b = write_fragments(batch.slice(1, 1), ds)

files = list((Path(ds.uri) / "data").glob("*.lance"))
assert len(files) == 3
assert lance.dataset(ds.uri).count_rows() == 4
```

重新打开这张表，磁盘上明明有三个文件，读到的仍是四行。读者根据版本 1 的 [manifest](../../structure/manifest/) 找数据。这份快照清单只引用了最初的 fragment 0。

让一个协调进程收齐两个任务的元数据，把它们放进**同一次追加**。

```python
op = lance.LanceOperation.Append(a + b)
latest = lance.LanceDataset.commit(ds, op, read_version=ds.version)
assert (latest.version, latest.count_rows()) == (2, 6)
assert [f.fragment_id for f in latest.get_fragments()] == [0, 1, 2]
assert ds.count_rows() == 4
```

![原文件继续提供四行。A 写入 lime，B 写入 kiwi，两份文件经一次 Append 提交成为 fragment 1 和 2，版本 2 一起看见六行。](publish.excalidraw.svg)

图中蓝线表示原有的四行继续使用原文件。绿色和橙色两条线在 `Append` 处汇合，合在一起的是文件的元数据。构建新 manifest 时，Lance 给两个新 fragment 分配编号 1 和 2。发布前后，磁盘上始终是这三个数据文件。

**一次提交决定一批变更何时一起可见。** 如果每个任务自己调用一次 `write_dataset(..., mode="append")`，中间就会多出一个只有五行的版本。

## 事务记录

**Transaction**（事务）描述这次要改什么。刚才的 `commit` 把准备变更时读取的版本号 `read_version` 和追加操作 `Append` 组成一笔事务。可以从提交结果反查它。

```python
tx = latest.read_transaction(2)
assert tx.read_version == 1
assert isinstance(tx.operation, lance.LanceOperation.Append)
assert len(tx.operation.fragments) == 2
```

注意这里的两个数。版本 2 的事务只带**新增的两个** fragment，版本 2 的 manifest 记录**当前的三个** fragment。读表时直接使用快照就够了。遇到并发提交，写入端才需要弄清中间的版本分别改过什么。

普通追加默认把事务写到 `_transactions/{read_version}-{uuid}.txn`。本例文件名以 `1-` 开头，`uuid` 区分不同事务。小事务还会内嵌在 manifest 文件里，`transaction_section` 记录起始位置。单独的事务文件可能先于 manifest 写好，所以数 `.txn` 文件不能判断提交成功了几次。

## 版本文件名 {#paths}

在 `_versions/` 下找版本 2，默认看到的是一串比版本 1 **小 1** 的数字。

| 表版本 | V1 路径命名 | V2 路径命名 |
|---:|---|---|
| 1 | `1.manifest` | `18446744073709551614.manifest` |
| 2 | `2.manifest` | `18446744073709551613.manifest` |

V2 用 `2^64 - 1 - version` 算文件名里的数字，左边补零到 20 位。在按字典序列举对象的存储上，最新的普通版本排在最前面，找到第一份有效的普通 manifest 就可以停。表有十万版时，也不用列完十万个文件名。

本地文件系统可以直接读目录。对列举结果无序的对象存储，Lance 还可以先读 `latest_version_hint.json`，核实提示的版本并向后探查。提示文件写失败并不撤销已提交的版本。

V1、V2 在这里仅指路径命名。Python 新建表默认用 V2，早于 `0.17.0` 的客户端读不了这种路径。已有表保留原方案，不能靠下一次 append 切换命名。

## 原子发布

两个进程都要发布版本 2 时，必须只有一个能成功。对直接管理 manifest 的表，Lance 通过 `CommitHandler` 适配存储提供的原子操作。

| 提交方式 | 如何避免覆盖别人刚提交的版本 |
|---|---|
| 条件写入 | 只有最终路径还不存在，才允许创建该对象 |
| 条件重命名 | 先写临时路径，再以目标不存在为条件重命名 |

另一种做法是用外部存储协调。以 `ExternalManifestStore` 的默认流程为例，两个进程先写各自的临时 manifest，外部存储为版本 2 选定其中一份。选中的内容复制到正式路径后，提交才生效。如果写入进程在选定后中断，使用这套协议的读者可以接着完成复制。

另一个进程的文件怎么办？这取决于两个事务是否兼容，下一篇看[并发冲突与 Rebase](../conflicts/)。

源码入口包括 [Transaction 定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/transaction/transaction.proto#L11-L45)、[构建与发布](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/transaction.rs#L517-L704)、[路径命名](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/commit.rs#L85-L114)、[版本发现](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/commit.rs#L307-L332)和[外部存储协议](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/commit/external_manifest.rs#L122-L154)。
