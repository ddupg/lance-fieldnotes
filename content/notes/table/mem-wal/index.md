---
title: MemWAL（实验性）
description: 给同一行连续改分再删除，对比普通扫描和写入端的合并扫描，理解分片日志、内存表、SSTable 如何衔接，以及何时才能清理小表。
weight: 65
---

本文基于 Lance `v15.0.0`。**MemWAL 是实验性功能。**

普通的追加写入（append）每提交一批数据都会发布一个表版本。如果每隔几毫秒就来一小批分数，很多写入端会反复竞争同一个版本号。

MemWAL 允许把写入分到多个 **shard**（分片）。每个 shard [独立记录日志](#shards)和[发布小表](#sstable)，积累一批数据后再[合入原来的 Lance 表](#merge)。下文把这张原表叫**基础表**。在合入之前，即使写入端已经成功返回，普通查询也可能读到旧分数。

## 基础表与合并扫描 {#example}

### 主键与分片

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖，在同一 Python 会话中运行示例。表里只放两行，保留管理临时目录的 `root` 直到实验结束。

把非空的 `id` 声明为 `unenforced primary key`，即由调用方在普通写入时保证主键唯一。MemWAL 用这个键识别同一行的多次写入。这里只手动指定一个 shard。

```python
import tempfile
import uuid
from pathlib import Path

import lance
import pyarrow as pa

root = tempfile.TemporaryDirectory()
path = Path(root.name) / "events.lance"
schema = pa.schema([
    pa.field("id", pa.int64(), nullable=False,
             metadata={"lance-schema:unenforced-primary-key": "true"}),
    pa.field("text", pa.string()),
    pa.field("score", pa.int64()),
])
base = pa.table({
    "id": [10, 20], "text": ["pear", "apple"], "score": [60, 50],
}, schema=schema)
ds = lance.write_dataset(base, path)
ds.initialize_mem_wal()
shard = str(uuid.uuid4())
assert ds.version == 2
```

### 两种读法

用一次 `put` 把 apple 从 50 分先改到 70 分，再改到 90 分。随后用一次 `delete` 删除它。每一步都比较基础表和写入端的结果。

```python
def base_score():
    return ds.to_table(columns=["score"], filter="id = 20")["score"].to_pylist()

with ds.mem_wal_writer(shard, durable_write=True) as writer:
    writer.put(pa.table({
        "id": [20, 20], "text": ["apple", "apple"], "score": [70, 90],
    }, schema=schema))
    latest = writer.lsm_scanner().to_table()
    assert [r["score"] for r in latest.to_pylist() if r["id"] == 20] == [90]
    assert writer.lsm_scanner().filter("score = 50").to_table().num_rows == 0
    assert base_score() == [50]

    writer.delete(pa.table({"id": [20]}))
    after = writer.lsm_scanner().to_table()
    assert after["id"].to_pylist() == [10]
    assert base_score() == [50]

assert ds.latest_version == 2
assert base_score() == [50]
```

版本 1 建表，版本 2 初始化 MemWAL。两次写入都发生在 shard 内，没有向基础表发布版本 3。

![id 为 20 的记录在基础表中始终为 50 分，合并扫描先读到 90 分，删除后不再返回这行](wal-read.excalidraw.svg)

图中只看 `id = 20`。普通扫描 `ds.to_table()` 只读基础表，两次都得到 50 分。写入端的 `writer.lsm_scanner()` 还会读到内存表（MemTable）。改分后，合并扫描取最后写入的 90 分。删除后，最新记录是删除标记，整行都不再返回。

LSM 是 Log-Structured Merge。合并扫描要把分散在几层里的记录按主键合起来，保留每个键的最新状态。

**查 50 分时，基础表里的 apple 虽然满足条件，也必须排除。** 如果先按分数筛选再去重，90 分的新记录会被提前丢掉，反而让基础表里的 50 分通过。合并扫描必须检查同一个键是否已经有更新的记录，即便新值不满足过滤条件。

## 分片写入 {#shards}

### 写入端接管

每个 shard 都有自己的状态清单（manifest），记录有效写入端的编号、已经发布的小表和日志进度。每个 shard 同时只有一个有效写入端。新写入端接管时，在分片 manifest 里递增 `writer_epoch`。旧写入端再次发布分片状态时，发现编号落后就必须停止。

### 内存索引与预写日志

在示例使用的 MemTable 模式下，`put` 先把 70、90 两条记录按顺序放进内存，再安排预写日志（WAL）的持久化和内存索引的更新。这两件事可以并行推进。

![put 先写 MemTable，内存索引和 WAL 并行更新，冻结后再写出 SSTable 并发布分片 manifest](wal-write.excalidraw.svg)

图中右上方有两条路径。内存索引把 `id = 20` 指向 90 分那一行，WAL 把这批写入存成 `wal/` 下的 Arrow IPC 流文件，供进程崩溃后恢复。下方的路径等到 MemTable 冻结后才开始。写入端将它写成 shard 下独立的小型 Lance 表（SSTable），再把目录、代次和日志进度记到分片自己的 manifest 里。

### 写入成功的条件

假设内存索引已经能定位到 90 分，WAL 还在等待写出。`durable_write=True` 时，`put` 还要等 WAL 持久化才能成功返回。设为 `False` 时，`put` 仍会等内存索引更新，但此时就可以返回，写入端能读到 90 分。如果进程在 WAL 落盘前崩溃，这笔已返回的写入可能丢失。两种模式都无需等待 SSTable 发布或基础表合入。

### 合并扫描的可见范围

MemTable 写满后会冻结，新的写入进入下一张 MemTable。写入端的合并扫描会同时考虑活跃和等待写出的冻结 MemTable，以及本 shard 已发布的 SSTable 和基础表。每个时刻已经发布的状态称为快照。`LsmScanner.from_snapshots` 可以合并指定的 shard 快照和基础表，读不到其他进程仍在内存里的行。本例使用的是写入端的合并扫描，因此在小表发布前就能看到刚写入的 90 分。

## SSTable 与删除标记 {#sstable}

### 代内去重与跨代删除

每个 shard 的 SSTable 按 `generation` 从 1 起编号。这里的 SSTable 仍按写入顺序存行，不要求按主键排序。示例退出 `with` 时，写入端将三条记录写成第一代 SSTable。

| 物理偏移 | id | score | `_tombstone` | 该代的删除向量 |
|---:|---:|---:|---|---|
| 0 | 20 | 70 | false | 隐藏 |
| 1 | 20 | 90 | false | 隐藏 |
| 2 | 20 | NULL | true | 保留 |

这里有两种不同的删除。

- **删除向量**记录这张小表中应当跳过的物理偏移。偏移 0 和 1 上的旧分数都被同一代里更晚的操作覆盖，所以扫描小表时只剩偏移 2。
- **删除标记**（tombstone）是保留下来的最后一行。合并扫描需要它来挡住更早的 SSTable 或基础表里的旧 apple，再把标记本身从结果里去掉。假如直接丢弃这三行，就再也看不出 apple 被删过。

### 分片目录

可以直接打开这张临时小表核对。示例目录是新建的，只做了一次成功的写出。实际系统应按分片 manifest 指定的路径读，重试时可能留下同一代的多个目录。

```python
dir_id = ds.mem_wal_index_details()["dir_id"]
folder = path / f"_{dir_id}_mem_wal" / shard
generation, = folder.glob("*_gen_1")
sst = lance.dataset(generation)
assert sst.get_fragments()[0].metadata.physical_rows == 3
assert sst.to_table(columns=["id", "_tombstone"]).to_pylist() == [
    {"id": 20, "_tombstone": True}
]
```

`get_fragments()` 列出小表的行分组（fragment）。这个例子只有一个分组，`physical_rows` 包含已经被删除向量隐藏的两行，因此等于 3。

这一版新建的目录带 `dir_id`。旧表的 `dir_id` 为空时才使用 `_mem_wal/`。有主键的 SSTable 还会在 `_pk_index/` 下写独立的 BTree，帮助读者判断某个键是否已出现在更新的一代。它和用户建在 `_indices/` 下的索引分开存放。

同一个主键必须始终分配给同一个 shard。否则两个 shard 各有一份第一代 SSTable，无法靠代次判断哪条更新。没有主键时可以用只追加模式，重复值都要保留。

## 恢复与合入 {#merge}

### 日志位置与代次

一次写出可以包含多条日志。比如上述两次调用各持久化一条日志，关闭写入端时只生成一张小表。恢复和合入各有自己的进度。

| 记录位置 | 字段 | 含义 |
|---|---|---|
| 分片 manifest | `replay_after_wal_entry_position` | 从这个位置的下一条 WAL 开始恢复 |
| 分片 manifest | `current_generation` | 下一张 SSTable 是第几代 |
| 基础表系统索引 | `compacted_sstables` | 每个 shard 已合入基础表的最新一代 |
| 基础表系统索引 | `index_catchup` | 各索引已覆盖这些合入数据的进度 |

如果前两条日志已经由第一代覆盖，恢复从日志 3 开始，下一张小表是第二代。即使基础表暂时还没合入第一代，恢复时也无需把它重新写一遍。

### 合入基础表

基础表用系统索引 `__lance_mem_wal` 保存配置和进度。合入任务按 shard 内从旧到新的顺序处理，在同一次事务提交中发布数据和合入进度。这样，读取基础表新版本时，既能看到合入的数据，也知道哪些代不必再读。若两个任务同时尝试合入第一代，后提交的任务不能再把进度从 1 推到 1，必须重新检查最新状态。

合入后，构造普通合并扫描的输入时要排除基础表已经接收的代。把过期的小表也算进去，可能让旧分数盖过基础表的新值。能否清理这张小表还要检查索引覆盖和历史快照的需要。仅凭写入端已关闭，无法判断这些工作是否完成。

## 源码与规范

- 写入与读取可对照[写入流程与返回条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/mem_wal/write/writer.rs#L1747-L1826)、[Python 读取接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/mem_wal.py#L330-L401)和[跨代过滤](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/mem_wal/scanner/planner.rs#L190-L247)。
- 文件与进度可对照[分片目录规则](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/system_index/mem_wal.rs#L48-L62)、[WAL 恢复](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/mem_wal/write/replay.rs#L84-L130)、[SSTable 写出](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/mem_wal/memtable/flush.rs#L324-L384)和[合入进度校验](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/system_index/mem_wal.rs#L598-L669)。
