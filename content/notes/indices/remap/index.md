---
title: 索引 Remap
description: Lance 如何在 compaction 后把索引里的旧物理行地址换成新地址，以及立即重写和延迟 remap 各自在什么时候付出代价。
weight: 20
---

本文基于 Lance [`v15.0.0`](https://github.com/lance-format/lance/releases/tag/v15.0.0)。Compaction 可以改变一行的物理地址，而索引还指向旧地址。**Remap** 就是把索引里的旧地址转换为当前地址。

## 物理行地址

一张表只有一列整数 `key`。四行数据分在两个 fragment，每个 fragment 两行。对 `key` 建一个 BTree，查 `key = 20` 时，索引给出这行的物理地址。地址的高 32 位是 fragment ID，低 32 位是 fragment 内从 0 开始的行偏移，下文简写成 `(fragment ID, 行偏移)`。

建完索引后，删除 `key = 10`，再做 compaction：

![每个方框列出 key 和行地址。旧 fragment 0 中的 10 被删除，20 从 (0, 1) 移到 (2, 0)；旧 fragment 1 中的 30、40 分别移到 (2, 1)、(2, 2)。](row-address-map.excalidraw.svg)

图中 `10` 没有新地址。`20`、`30`、`40` 按原来的顺序写入 fragment 2。

`key = 20` 的旧地址 `(0, 1)` 已经找不到了。只把 fragment ID 换成 `2` 会得到 `(2, 1)`，指向 `key = 30`。正确的新地址是 `(2, 0)`。

## 行地址映射

普通 compaction 按源 fragment 的顺序读出存活行，并按同样的顺序写入目标 fragment。本例的存活地址依次是 `(0, 1)`、`(1, 0)`、`(1, 1)`，所以它们对应目标 fragment 的偏移 `0`、`1`、`2`。如果写出了多个目标 fragment，就按每个目标 fragment 的行数把这个序列切开，再计算 fragment 内的偏移。

因此，Lance 可以用源和目标 fragment 的信息，加上存活旧地址的位图 `changed_row_addrs`，恢复整组映射。位图里找不到 `(0, 0)`，但它属于这次重写的源 fragment，因此表示该行没有新地址；一个不属于这次重写的地址则不因这次映射而改变。这个区别决定了索引要丢弃哪个引用、保留哪个引用。参见 [ordered compaction 的映射格式](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/system/frag_reuse.md#ordered-compaction)。

## 立即 Remap

`defer_index_remap` 默认为 `false`。Lance 用旧 BTree 的条目写出新 segment：把 `20` 的地址换成 `(2, 0)`，丢弃已删除的 `10`。新 fragment 和新 segment 在同一次提交里发布。索引名 `key_idx` 不变，segment UUID 变了；查询从新索引文件里直接读到新地址。参见 [compaction 的 remap 路径](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/commit.rs#L446-L468)。

![立即 remap：compaction 把旧 BTree 的 (0, 1) 转为 (2, 0)，写入新 BTree；查询再用新 BTree 直接定位到 fragment 2。](eager-remap.excalidraw.svg)

地址转换发生在图的上半部分。查询 `key = 20` 时，新 BTree 已经存好 `(2, 0)`。

## 延迟 Remap

打开 `defer_index_remap=True` 后，同一次提交会发布新 fragment 和 **Fragment Reuse Index（FRI）** 的映射记录。FRI 是名为 `__lance_frag_reuse` 的系统索引。`key_idx` 保留原来的 segment UUID 和索引文件；查询读到 `20` 的旧地址 `(0, 1)` 时，通过 FRI 得到 `(2, 0)`。没有新地址的行会被排除。索引文件虽然还引用 fragment 0 和 1，查询看到的有效覆盖范围已经是 fragment 2。

![延迟 remap：compaction 保留旧 BTree，同时提交 FRI 映射和 fragment 2；查询时应用 FRI 将旧 BTree 的 (0, 1) 转为 (2, 0)。](deferred-remap.excalidraw.svg)

地址转换发生在图的下半部分。旧 BTree 仍存 `(0, 1)`，读取索引时用 FRI 转成 `(2, 0)`。

延迟 remap 把重写索引文件的工作移出了这次 compaction，代价是读索引时要加载和应用映射；转换后的索引数据可以缓存。连续几次重写后，旧地址可能要沿多段映射才能到达当前 fragment。后续可以把转换结果重新写进索引文件；只有当仍依赖某段历史的索引都追上后，那段映射才可以从当前版本的 FRI 中裁剪。参见 [FRI 的使用方式和读取成本](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/system/frag_reuse.md#expected-use-pattern)。

| 对本例中 `key_idx` 的影响 | 立即 Remap | 延迟 Remap |
|---|---|---|
| compaction 提交时 | 写出新索引 segment | 保留旧 segment，提交 FRI 映射 |
| 读取索引时 | 直接使用新地址 | 将旧地址转换为新地址 |
| 主要开销 | 重写受影响的索引文件 | 加载映射、转换地址 |

两种模式都只是在维护已有覆盖；原本未被索引的行不会因为 compaction 自动加入索引。某个新 fragment 没有有效索引覆盖时，查询需要扫描它。参见[压实后的索引覆盖](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/index.md#compaction-and-remapping)。

## 稳定行 ID

表启用稳定行 ID 后，`_rowid` 表示行的逻辑身份，存活行在 compaction 前后保持同一个 `_rowid`；`_rowaddr` 仍表示会变化的物理位置。表是否启用稳定行 ID 和索引存哪种标识是两件事。比如用 `v15.0.0` 新建的 BTree，即使在启用了稳定行 ID 的表上也存物理地址，因此行一旦搬家，索引仍要换地址或失去对这些行的覆盖。存稳定行 ID 的索引则不用因为行搬家而换行 ID。FRI 只转换物理地址；`v15.0.0` 不允许存稳定行 ID 的索引与 FRI 共存。参见 [BTree 的格式版本判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/format/index.rs#L276-L283)和[稳定行 ID 的索引限制](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/system/frag_reuse.md#stable-row-ids)。

## Python 复现

用 `pylance==15.0.0` 运行。每行输出依次是：是否延迟 remap、segment UUID 是否不变、`key = 20` 查到的物理地址。最后一行直接查询 FRI：`key = 10` 的旧地址映射为 `None`。

```python
from pathlib import Path
from tempfile import TemporaryDirectory

import lance
import pyarrow as pa

data = pa.table({"key": [10, 20, 30, 40]})

with TemporaryDirectory() as directory:
    for deferred in (False, True):
        path = Path(directory) / f"{deferred}.lance"
        ds = lance.write_dataset(
            data, path, max_rows_per_file=2, max_rows_per_group=2
        )
        ds.create_scalar_index("key", "BTREE", name="key_idx")
        before = ds.describe_indices()[0].segments[0]
        old_addrs = ds.to_table(with_row_address=True)["_rowaddr"].combine_chunks()

        ds.delete("key = 10")
        ds.optimize.compact_files(
            target_rows_per_fragment=4,
            defer_index_remap=deferred,
        )

        ds = lance.dataset(path)
        indices = {index.name: index for index in ds.describe_indices()}
        after = indices["key_idx"].segments[0]
        hits = ds.to_table(filter="key = 20", with_row_address=True)
        print(deferred, before.uuid == after.uuid, hits["_rowaddr"].to_pylist())
        if deferred:
            print(ds.remap_row_addrs(old_addrs).to_pylist())
```

```text
False False [8589934592]
True True [8589934592]
[None, 8589934592, 8589934593, 8589934594]
```
