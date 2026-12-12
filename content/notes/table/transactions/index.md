---
title: 事务提交机制
description: 用两批水果比较一次提交和两次提交的可见结果，判断并发写入时哪些文件能复用、哪些操作要重算，再看如何让数据和批次号同时生效。
weight: 70
---

本文基于 Lance `v15.0.0`。

水果表原来有四行，任务 A 负责追加 lime，任务 B 负责追加 kiwi。A 早十分钟写完，读表的人会不会先看到五行？这取决于谁来提交。如果由一个协调进程收齐两个任务的结果再提交，表可以从四行直接变成六行。如果两个任务各自提交，就会多出一个五行的版本。

文件可以分头写，**哪几份文件从哪一版开始可见，取决于[一次提交](#commit)发布的快照**。两个任务分别提交时，后提交的一方还要检查[并发冲突](#conflicts)。如果每批数据都要和导入进度一起生效，可以看[组合事务](#actions)的例子。

## 示例环境 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖。先运行这段初始化代码，后面每个实验都用 `fresh()` 在临时目录里建一张新表。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.commit import CommitConflictError
from lance.fragment import write_fragments

root = tempfile.TemporaryDirectory()
base = pa.table({
    "id": [10, 20, 30, 40],
    "text": ["pear", "apple", "plum", "fig"],
    "score": [60, 50, 80, 40],
})
batch = pa.table({
    "id": [50, 60], "text": ["lime", "kiwi"], "score": [65, 75],
})

def fresh():
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, str(path))

def scores(ds):
    rows = ds.to_table(columns=["id", "score"]).to_pylist()
    return sorted((r["id"], r["score"]) for r in rows)
```

`id` 是业务编号。`scores()` 读出每件水果的编号和分数，按编号排序，方便比较不同版本的内容。实验结束前保留 `root`，避免临时目录被清理。

## 一次提交的可见范围 {#commit}

### 数据文件与快照

新表的版本号是 1，四行水果一起存进一个数据文件。Lance 把一起管理的一组行叫作 **fragment**，本例最初只有编号为 0 的 fragment。每个版本都有一份 **manifest**（快照清单），记录这一版有哪些 fragment、各列去哪些文件里读、哪些行要跳过。

用两次 `write_fragments` 模拟两个任务。这个接口把数据写到表目录里，返回描述新 fragment 的元数据。先不提交，重新打开表看一眼。

```python
ds = fresh()
a = write_fragments(batch.slice(0, 1), ds)
b = write_fragments(batch.slice(1, 1), ds)

files = list((Path(ds.uri) / "data").glob("*.lance"))
assert len(files) == 3
assert lance.dataset(ds.uri).count_rows() == 4
```

磁盘上已有三个文件，版本 1 的 manifest 只引用了 fragment 0，读者仍然只看到四行。现在由协调进程把两份元数据放进**同一次追加**。

```python
op = lance.LanceOperation.Append(a + b)
latest = lance.LanceDataset.commit(ds, op, read_version=ds.version)
assert (latest.version, latest.count_rows()) == (2, 6)
assert [f.fragment_id for f in latest.get_fragments()] == [0, 1, 2]
assert lance.dataset(ds.uri).count_rows() == 6
assert ds.count_rows() == 4
```

![原文件继续提供四行。任务 A 写入 lime，任务 B 写入 kiwi，两份文件经一次 Append 提交成为 fragment 1 和 2，版本 2 可见六行。](publish.excalidraw.svg)

图中绿色和橙色两条线在 `Append` 处汇合。协调进程只合并元数据，原来的四行也继续用原文件。Lance 在构建新 manifest 时给两个新 fragment 分配编号 1 和 2。发布前后，磁盘上始终是这三个数据文件。

两个断言看似矛盾。重新打开表能读到六行，原来的 `ds` 仍读到四行。原因是一个 `LanceDataset` 对象持有打开时选定的快照。这里 `commit` 返回了新版本的对象 `latest`，`ds` 仍停在版本 1。

### 事务与快照

**Transaction**（事务）描述这次要改什么。刚才的 `commit` 把准备变更时读取的版本号 `read_version` 和追加操作 `Append` 组成一笔事务。可以从提交结果反查它。

```python
tx = latest.read_transaction(2)
assert tx.read_version == 1
assert isinstance(tx.operation, lance.LanceOperation.Append)
assert len(tx.operation.fragments) == 2
```

版本 2 的事务只列出**新增的两个** fragment，版本 2 的 manifest 记录**当前的三个** fragment。读取版本 2 时可以直接按清单找文件，无须从版本 1 重放事务。其他写入任务要判断这次提交有没有影响自己，才需要查看变更内容。

普通追加默认把事务写到 `_transactions/{read_version}-{uuid}.txn`。本例文件名以 `1-` 开头，`uuid` 区分不同事务。小事务还会内嵌在 manifest 文件里，`transaction_section` 记录起始位置。单独的事务文件可能先于 manifest 写好，所以数 `.txn` 文件不能判断提交成功了几次。

### 版本文件名 {#paths}

重新打开表时，Lance 需要找到最新的 manifest。在本例的 `_versions/` 下，版本 2 的文件名反而比版本 1 **小 1**。

| 表版本 | V1 路径命名 | V2 路径命名 |
|---:|---|---|
| 1 | `1.manifest` | `18446744073709551614.manifest` |
| 2 | `2.manifest` | `18446744073709551613.manifest` |

V2 用 `2^64 - 1 - version` 算文件名里的数字，左边补零到 20 位。在按字典序列举对象的存储上，最新的普通版本排在最前面，找到第一份有效的普通 manifest 就可以停。即使有十万版，也不用列完十万个文件名。

本地文件系统可以直接读目录。对列举结果无序的对象存储，Lance 可以先读 `latest_version_hint.json`，核实提示的版本，再探查有没有更新的版本。提示缺失或过旧时仍可列举目录。提示文件写失败也不会撤销已提交的版本。

V1、V2 在这里仅指路径命名。Python 新建表默认用 V2，早于 `0.17.0` 的客户端读不了这种路径。已有表保留原方案，不能靠下一次追加切换命名。

### 原子发布

两个进程都读到版本 1，就可能同时准备发布版本 2。它们会算出同一个最终路径。要保证不同读者打开版本 2 时看到同一份内容，必须只允许其中一个进程发布成功。

对直接管理 manifest 的表，Lance 通过 `CommitHandler` 适配存储提供的原子操作。

| 提交方式 | 如何避免覆盖别人刚提交的版本 |
|---|---|
| 条件写入 | 只有最终路径还不存在，才允许创建该对象 |
| 条件重命名 | 先写临时路径，再以目标不存在为条件重命名 |

也可以让外部存储协调。以 `ExternalManifestStore` 的默认流程为例，两个进程先写各自的临时 manifest，外部存储为版本 2 选定其中一份。选中的内容复制到正式路径后，提交才生效。如果写入进程在选定后中断，使用这套协议的读者可以接着完成复制。

源码可对照 [Transaction 定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/transaction/transaction.proto#L11-L45)、[构建与发布](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/transaction.rs#L517-L704)、[路径命名](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/commit.rs#L85-L114)、[版本发现](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/commit.rs#L307-L332)和[外部存储协议](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/commit/external_manifest.rs#L122-L154)。

## 并发冲突与 Rebase {#conflicts}

只有一个进程能发布版本 2，另一个进程写好的文件还能用吗？Lance 允许多个任务先计算、写文件，到提交时才检查期间的变化，这叫作**乐观并发控制**。能否沿用之前的结果，要看已提交的事务改变了什么。

### 两次追加

这次让任务 A 和 B 各自提交。两者都从版本 1 出发，A 追加 lime，B 追加 kiwi。用 `return_transaction=True` 让 `write_fragments` 直接返回待提交的事务。只要先准备好两笔事务，再依次提交，就能稳定复现第二个任务遇到旧快照的情形。

```python
ds = fresh()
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

沿图中右边的绿色箭头看，B 从版本 1 开始工作，生成版本 3 时却要保留版本 2 已经提交的 lime。直接拿自己的旧快照加上 kiwi，就会丢掉 lime。

提交端检查版本 1 之后已经发布的事务，发现 A 只做了追加，B 写好的文件仍然有效。于是保留版本 2 的两个 fragment，再给 kiwi 分配 fragment 2。把待提交的变更应用到更新的快照上，叫作 **rebase**。

这里 B 复用了文件，事务中的 `read_version` 仍为 1。只看这笔事务最终提交为版本 3，无法推断它准备数据时读的就是版本 2。

### 删除向量合并

换一张新表。A 删除 apple，B 删除 fig。两行都在 fragment 0 里。Lance 用**删除向量**记录不再可见的物理位置，位置从 0 开始计数。四行按 pear、apple、plum、fig 排列，两个任务分别要标记位置 1 和 3。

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

| 任务 | 按版本 1 算出的待删位置 | 提交后 fragment 0 的删除向量 |
|---|---|---|
| A | `{1}` | `{1}` |
| B | `{3}` | `{1, 3}` |

如果 B 直接换上自己的 `{3}`，apple 就会重新出现。这里数据文件没动，B 又保留了自己命中的行地址 `affected_rows`。提交端可以检查这些位置和当前已删除的位置有没有交集。两者不重叠，就取并集，写回新的删除向量。此时连 B 的事务内容也改了，记录中的 `read_version` 随之变成 2。

这次合并依赖提交端拿到具体行地址。手工拼装一笔 `Delete` 事务，只带删除文件和过滤表达式，遇到相同 fragment 上的并发删除时就可能需要重新执行。

### 操作顺序与重试

判断冲突要分清哪一方已经提交。下表列出四种典型组合。

| 已经提交的操作 | 正要提交的操作 | 处理方式 |
|---|---|---|
| `Append` | `Append` | 保留前一批，再加后一批 |
| `Rewrite` 把 fragment 0 的行搬到了新文件，替换了旧 fragment | `Delete` 还在删 fragment 0 中的行 | 可重试，需要按新快照重新定位 |
| `Overwrite` 覆盖整张表 | 按旧表准备的 `Append` | 两者不兼容，旧表的假设已失效 |
| `Append` | 常规 `Overwrite` | 可以继续覆盖，刚追加的行也可能从最新快照消失 |

后两行的顺序对调，结果就变了。覆盖整张表本来就要换掉已有内容。反过来，按旧表的列定义写好的文件不能擅自接到被替换的表上。下面先准备追加 lime 和 kiwi，再用原表的前两行覆盖整表。即使这次刚好保留了相同的列定义，待提交的追加仍然会被拒绝。

```python
ds = fresh()
pending = write_fragments(batch, ds, return_transaction=True)
replacement = lance.write_dataset(base.slice(0, 2), ds, mode="overwrite")
assert replacement.version == 2
try:
    lance.LanceDataset.commit(ds, pending)
except CommitConflictError as error:
    assert not error.retryable
else:
    raise AssertionError("旧表的追加意外提交成功")
assert lance.dataset(ds.uri).count_rows() == 2
```

收到 `CommitConflictError` 时，`retryable=True` 表示可以重新读取并计算操作。例如文件合并搬过行之后，必须重新定位待删的行。把旧事务的版本号改成最新值，会跳过本应检查的变化。若为 `False`，先确认业务上是否仍应对新表执行该操作。

源码可对照 [Append 与 Overwrite 的检查方向](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/conflict_resolver/check.rs#L518-L626)、[删除向量的合并](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/conflict_resolver/finish.rs#L74-L235)和 [Python 冲突异常](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/commit.py)。

## 组合事务（Transaction V2） {#actions}

### 数据与批次号

两笔普通 `Append` 可以相继成功，即使都追加了 `id = 50`，Lance 也不会自动按业务编号去重。假设导入程序用表元数据里的 `last_batch` 记录已经完成的批次。现在它是 `"6"`，第七批只有一行 lime。导入程序要追加这行，并把 `last_batch` 改成 `"7"`，下次运行时从第八批继续。

开头的两个任务都在追加，收齐后可以用一个 `Append` 提交。这次要做的两件事分别是追加行和修改表元数据。如果分别提交，程序恰好在中间退出，就会留下两种结果。

| 先提交的操作 | 中断时读者看到的表 | 从批次号继续的后果 |
|---|---|---|
| 先追加 lime | 表里有 lime，批次号仍是 6 | 第七批可能被重复导入 |
| 先更新批次号 | 批次号已经是 7，表里还没有 lime | 第七批可能被跳过 |

常规事务用一个操作名描述变更，例如 `Append` 或 `UpdateConfig`。**组合事务**（`CompositeOperation`）能把两步放在一起，只发布一份新 manifest。它属于 **Transaction V2**，这里的 V2 指事务的表达方式，与[版本文件名](#paths)分开演进。`v15.0.0` 的 Rust API 仍在实验中，下面按 Rust 实现推演。

### 步骤与动作

组合事务里保留两层信息。`UserStep` 表示用户想做的一步，`Action` 表示这一步对 manifest 的具体修改或需要检查的条件。假设保存 lime 的数据文件在提交之前已经写好。

![追加第七批拆成 AddFragment 和 AddDataFile，登记批次号使用 ConfigUpdate。三个动作一起发布一份包含 lime 和批次号 7 的 manifest。](actions.excalidraw.svg)

图中蓝色的两个动作有先后顺序。`AddFragment` 新建一个物理行数为 1 的 fragment，暂记为 `Local(0)`。`AddDataFile` 再把文件关联到 `Local(0)`，指定它提供的字段。橙色的 `ConfigUpdate` 在 `table_metadata` 里把 `last_batch` 设为 `"7"`。

右边只有一份新 manifest，lime 和批次号一起生效。导入程序重启时仍需核对批次记录。单靠把多个动作放在一起，无法阻止程序主动再追加一次相同的数据。

### 局部编号

表里已有 fragment 0，动作里的 `Local(0)` 却可以指向一个新 fragment。这里有两种编号。

- `Ref::Committed(0)` 指已分配的 fragment 编号 0。
- `Ref::Local(0)` 是当前组合事务内的临时名字，用来让两个动作指向同一个新 fragment。

假设表只分配过 fragment 0，这笔事务直接提交时，临时名字可以解析成 1。如果另一笔兼容的组合事务先追加了别的数据、占用编号 1，在新快照上重新应用这组动作时，`Local(0)` 就能解析成 2。关联数据文件的动作也会用 2，两个动作依然指向同一个 fragment。

### 读依赖

一笔事务能否在新快照上继续执行，还取决于计算新值时读了什么。给 apple 保留两列评分，人工分 `score = 50`、模型分 `model_score = 90`。两个任务都想让两列一致，选择的依据却相反。

- A 以模型为准，读 `model_score` 后重写 `score`。
- B 以人工为准，读 `score` 后重写 `model_score`。

| 执行方式 | 最终的 score | 最终的 model_score |
|---|---:|---:|
| A 完成后 B 再读表 | 90 | 90 |
| B 完成后 A 再读表 | 50 | 50 |
| 都从原快照算好结果，只声明各自重写的列 | 90 | 50 |

第三行里，两个任务写的是不同列，两笔组合事务都能提交，结果只是把两列对调了。每个任务都依赖另一个任务恰好改过的值。

为此，写入端可以给 A 加上 `AssertCellsUnchanged`，声明计算依赖读到的 `model_score`，给 B 声明相应的 `score`。当 A 先提交时，B 的前提就不成立，提交端会报告可重试冲突。B 重新读表才能算出正确结果。

这项检查在 `v15.0.0` 按 fragment 内的字段判断。即使只声明读过 apple，另一个事务重写了同一个 fragment 的这列，也可能触发冲突。这个例子直接对应[上游的并发测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/tests/dataset_transactions.rs#L3813-L3914)，描述的是显式构造的组合事务。

### 接口与兼容性

Rust 的 `CommitBuilder` 需要按次调用 `with_experimental_composite_operations(true)`。同一轮并发检查中，两笔组合事务会比较各自改动和声明依赖的范围。若一笔是组合事务，另一笔采用 `Append` 等普通操作，当前实现会返回可重试冲突。

组合事务仍然生成普通 manifest。只要支持快照使用的其他格式特性，读取数据无须理解组合事务。早于 `v14.0.0` 的客户端如果要解码这种事务本身，例如查询事务历史或判断并发冲突，则会失败。

源码可对照 [Action 格式](https://github.com/lance-format/lance/blob/v15.0.0/protos/transaction/actions.proto#L14-L105)、[Rust 提交开关](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/commit.rs#L329-L365)、[读依赖检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/transaction/action/assert_cells_unchanged.rs#L13-L45)和[两种事务的冲突检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/conflict_resolver/check.rs#L106-L143)。
