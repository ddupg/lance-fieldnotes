---
title: 表维护
description: 跟踪两份文件合并后的四个版本，找出能回收的文件和仍依赖它们的快照，再看数据排列如何影响读取范围和聚簇标记。
weight: 90
---

本文基于 Lance `v15.0.0`。

两份小文件合成一份，最新版本只用打开一个数据文件。再数一遍目录，数据文件却从 2 个变成了 3 个。原来两份文件何时能删？如果查询经常只要其中几行，合成一个大文件一定更合适吗？

维护一张表时，可以先分清这三个目标。

| 目标 | 需要先查清的事 |
|---|---|
| [文件合并](#compaction)（compaction） | 哪些行需要重写，行地址和索引要怎样跟着变 |
| [版本清理](#cleanup)（cleanup） | 哪些快照还要保留，哪些文件已经失去最后一处引用 |
| [聚簇](#clustering)（clustering） | 经常一起读取的行能否放在一起，重写后的数据是否仍满足原来的排列规则 |

## 实验表 {#example}

表中的一组行叫作一个 **fragment**，有自己的编号和数据文件。下面把前两种水果写进 fragment 0，后两种写进 fragment 1。每次提交都会生成一份 **manifest**（快照清单），记录这个版本需要哪些 fragment 和文件。不同版本可以引用同一份文件。

| 业务 id | text | score | 初始 fragment | 组内行偏移 |
|---:|---|---:|---:|---:|
| 10 | pear | 60 | 0 | 0 |
| 20 | apple | 50 | 0 | 1 |
| 30 | plum | 80 | 1 | 0 |
| 40 | fig | 40 | 1 | 1 |

用 `python -m pip install pylance==15.0.0 pyarrow` 准备环境。先运行下面的代码，再选一个主题实验。`fresh()` 每次都会创建独立的临时表。保留 `root`，直到实验完成。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.optimize import Compaction

base = pa.table({
    "id": [10, 20, 30, 40],
    "text": ["pear", "apple", "plum", "fig"],
    "score": [60, 50, 80, 40],
})
root = tempfile.TemporaryDirectory()

def fresh(**options):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, str(path), **options)

def scores(ds):
    rows = ds.to_table(columns=["id", "score"]).to_pylist()
    return sorted((r["id"], r["score"]) for r in rows)

def layout(ds):
    return [(f.fragment_id, f.metadata.physical_rows, f.metadata.num_deletions)
            for f in ds.get_fragments()]
```

`layout()` 返回每组行的 fragment ID、物理行数和已删除行数。`scores()` 按业务编号 `id` 排序，检查行移动后读到的分数。调用 `fresh(max_rows_per_file=2, max_rows_per_group=2)` 得到上表的布局，不传参数时四行都放在一个 fragment 里。

## 文件合并 {#compaction}

### 删除物化

把每个文件限制在两行，先删除 pear。它的业务编号是 10，存放在 fragment 0 的第一个位置。部分删除会给这个 fragment 留下一份**删除向量**，记下读者要跳过的物理位置。原数据文件仍有两行。

```python
ds = fresh(max_rows_per_file=2, max_rows_per_group=2)
ds.delete("id = 10")

opts = {"target_rows_per_fragment": 4}
plan = Compaction.plan(ds, opts)
assert len(plan.tasks) == 1
assert layout(ds) == [(0, 2, 1), (1, 2, 0)]
data = Path(ds.uri) / "data"
assert len(list(data.glob("*.lance"))) == 2
```

fragment 0 的物理行数是 2，删除了 1 行。fragment 1 的两行都还在。计划里只有一个任务，要一起重写两个 fragment。生成计划本身不会改表。下面的 `compact_files` 用相同参数重新规划并执行。

```python
metrics = ds.optimize.compact_files(**opts)
assert layout(ds) == [(2, 3, 0)]
assert scores(ds) == [(20, 50), (30, 80), (40, 40)]
assert (metrics.fragments_removed, metrics.fragments_added) == (2, 1)
assert len(list(data.glob("*.lance"))) == 3
```

下面每行依次是业务编号 `id`、水果名和物理行地址。地址写成 `(fragment ID, 行偏移)`，偏移从 0 开始计算。

![旧 fragment 0 中的 pear 已被删除，apple 从 (0, 1) 移到 (2, 0)。旧 fragment 1 中的 plum 和 fig 依次移到 (2, 1) 和 (2, 2)。](compact.excalidraw.svg)

左上角的 pear 被跳过，apple 就成为右边新文件的第一行。plum、fig 紧跟在它后面，三行的偏移依次是 0、1、2。

**删除物化**指重写时只写仍可见的行，让删除结果体现在新文件里。合并前后，读者都看到三行。物理行数从 4 变成 3，目标行数 4 并不要求把新文件填满。

### 两次提交

这次调用从版本 2 走到了版本 4。中间的版本 3 也可以单独打开。

```python
assert ds.version == 4
reserved = lance.dataset(ds.uri, version=3)
assert layout(reserved) == [(0, 2, 1), (1, 2, 0)]
```

| 版本 | 提交操作 | 读者看到的 fragment |
|---:|---|---|
| 2 | `Delete`，标记 pear 已删除 | 0、1 |
| 3 | `ReserveFragments`，预留编号 2 | 0、1 |
| 4 | `Rewrite`，用新 fragment 替换原来的两个 | 2 |

先预留编号，提交方就能在发布前确定新行地址。若表上已有 BTree 索引按旧地址定位 apple，就可以把 `(0, 1)` 换成 `(2, 0)`。这种把索引中的旧地址映射到新地址的处理叫作 **Remap**。中间预留编号的版本仍引用原文件，读者看不到尚未发布的新行。

最终提交会从任务规划时读取的版本 2 开始检查并发变更。假设重写期间另一位写入者又删掉了 apple，直接采用刚写好的三行就会让 apple 重新出现。即使提交者后来打开了更高的版本，也不能拿它替代规划时的读取版本。

### 合并条件

默认规划器按 manifest 里 fragment 的顺序找相邻的候选。普通小文件要有邻居才值得合并，删除比例高的 fragment 即使单独一个也值得重写。

| 判断 | 默认行为 |
|---|---|
| 删除比例 | 已删除行数除以物理行数，严格大于 10% 就可以单独重写 |
| 小文件 | 物理行数低于目标行数时考虑与邻居合并。若能用单个数据文件的大小判断，达到 `min_bytes_per_file` 就排除 |
| 索引覆盖 | 按索引片段（segment）的覆盖范围划分任务，避免把只建了部分索引的新 fragment 误标为已全部覆盖 |

默认目标是 1,048,576 行，`min_bytes_per_file` 默认为输出文件大小上限的 95%。多文件、带删除标记或带局部更新补丁（Data Overlay）的 fragment 无法用一个文件的大小代表重写后的体积，这时小文件判断只看行数。

例如，把四行写进**同一个** fragment，删掉一行，删除比例正好是 25%。把阈值从 25% 调到 24%，合并计划就会改变。

```python
single = fresh()
single.delete("id = 10")

def tasks(threshold):
    options = {"materialize_deletions_threshold": threshold}
    return len(Compaction.plan(single, options).tasks)

assert tasks(0.25) == 0
assert tasks(0.24) == 1
```

### 索引覆盖

把两个很小的 fragment 合在一起，有时也会碰到索引的边界。一个索引可以由多个独立片段（segment）组成。每个 segment 记录自己覆盖了哪些 fragment。查询时，没有被覆盖的 fragment 要另外扫描。

先给最初的四行建 BTree，再追加 lime。fragment 0 已经有索引，fragment 1 还没有。两个 fragment 的行数都低于目标 10，规划器仍然没有给出合并任务。

```python
indexed = fresh()
indexed.create_scalar_index("id", "BTREE", name="ids")
extra = pa.table({"id": [50], "text": ["lime"], "score": [65]})
appended = lance.write_dataset(extra, indexed.uri, mode="append")
assert layout(appended) == [(0, 4, 0), (1, 1, 0)]
assert len(Compaction.plan(appended, {"target_rows_per_fragment": 10}).tasks) == 0
```

若把两组行写进同一个新 fragment，仅靠旧索引里的四条记录就宣称覆盖全部五行，查 `id = 50` 便会漏掉 lime。这里规划器按覆盖范围分组后，每组只有一个小 fragment，也没有其他重写原因，因而都留在原处。

### 列文件合并

另一类小文件来自逐列回填。给四行水果加一列 `passed`，同一个 fragment 里就有了两个文件。只想减少一次打开文件的开销，可以让 **repack** 把分散的列重新装入较少的文件。

```python
wide = fresh()
wide.add_columns({"passed": "score >= 60"})
assert len(wide.get_fragment(0).metadata.files) == 2

wide.optimize.compact_files(scope="repack_columns", max_data_files_per_fragment=1)
assert len(wide.get_fragment(0).metadata.files) == 1
assert layout(wide) == [(0, 4, 0)]
```

这里仍是 fragment 0，行地址和索引覆盖都没变。默认不设 `max_data_files_per_fragment`，也就不会单凭列文件多而触发 repack。这个参数是触发条件，不能保证合并后一定达标。例如，repack 会跳过含 V1 文件的 fragment，也不会移走包含 Blob（大对象）列的文件。

如果一次调用同时规划了 fragment 重写和列文件合并，Lance 先发布 `Rewrite`，再单独提交列文件替换 `DataReplacement`。后者失败时，前者仍然生效。

## 版本清理 {#cleanup}

回到开头两份文件合成一份的实验。合并结果的 `metrics.files_removed` 统计从当前布局中移除的文件。实际存储里多出来的那份数据文件，是版本 4 刚写出的三行。只要版本 3 还要读原来的文件，就不能删掉它们。

### 版本与文件

把原来的两个数据文件简写成 A、B，删除文件叫 D，合并后的数据文件叫 C。表中只列这四个文件，省略每个版本的 manifest 和事务记录。

| 版本 | 操作 | 引用的文件 | 可见的业务 id |
|---:|---|---|---|
| 1 | 写入四行 | A、B | 10、20、30、40 |
| 2 | 删除 pear | A、B、D | 20、30、40 |
| 3 | 预留新 fragment ID | A、B、D | 20、30、40 |
| 4 | 合并完成 | C | 20、30、40 |

![分别保留版本 3 和 4、只保留版本 4、保留版本 1 和 4，能回收的文件依次是零个、三个和一个。](cleanup.excalidraw.svg)

图里的绿色一列是所有保留快照引用文件的并集。第三行保留了没有删除记录的初始版本，仍需保留两个原文件，但删除文件 D 已经没有用途。

只清理版本 1 和 2，版本 3 还要用 A、B、D，四个文件一个都不能删。如果只保留版本 4，A、B、D 就都可以回收。**要看每个文件最后一处引用是否消失。**

### 清理预览

为了能单独验证，下面从临时表重新生成这四个版本。清理调用都使用 `explain_` 前缀，只预览，不删除。

```python
ds = fresh(max_rows_per_file=2, max_rows_per_group=2)
ds.delete("id = 10")
ds.optimize.compact_files(target_rows_per_fragment=4)
assert ds.version == 4

def preview(**options):
    report = ds.explain_cleanup_old_versions(include_files=True, **options)
    stats = report.stats
    return (stats.old_versions, stats.data_files_removed, stats.deletion_files_removed)

assert preview(versions=[1, 2]) == (2, 0, 0)
assert preview(retain_versions=1) == (3, 2, 1)
```

这三个数依次是预计移除的旧版本数、数据文件数、删除文件数。第一次预览的后两项都是 0，候选里仍有对应的 manifest 和事务文件。要逐个检查路径，可在函数内查看 `report.candidate_files`。默认最多列出 1,000 项，`candidate_files_truncated` 表示清单是否被截断，汇总统计仍包含全部候选。

### 标签保护

训练任务需要可重复地读到原始四行。可以给某个版本取一个名字，称为**标签**（tag）。给版本 1 加上 `train` 标签，再预览只留最新版本的策略。

```python
ds.tags.create("train", 1)
assert preview(retain_versions=1, error_if_tagged_old_versions=False) == (2, 0, 1)
```

版本 1 保住了 A、B。版本 2 和 3 仍可过期，所以 D 可以删除。默认命中过期的 tag 版本会报错，`error_if_tagged_old_versions=False` 让清理跳过受保护版本，继续处理其他版本。

### 分支与浅克隆

有两种办法可以从版本 1 开始另一条写入历史。**分支**在源表登记名字和分叉点，随后可以独立提交。**浅克隆**把快照元数据写到新的表目录，复用已有文件。这里比较登记在源表的分支和单独创建的浅克隆。两者都能读到 A、B，源表清理时能发现的引用却不同。

下面再做两次独立实验，创建分支或浅克隆后，仍在源表上删除 pear 并合并文件。

```python
def candidates(branch):
    source = fresh(max_rows_per_file=2, max_rows_per_group=2)
    if branch:
        source.create_branch("train", 1)
    else:
        target = Path(source.uri).parent / "clone.lance"
        source.shallow_clone(target, 1)
    source.delete("id = 10")
    source.optimize.compact_files(target_rows_per_fragment=4)
    return source.explain_cleanup_old_versions(retain_versions=1)

assert candidates(True).stats.data_files_removed == 0
assert candidates(False).stats.data_files_removed == 2
```

| 版本 1 的使用者 | 预览中可删除的数据文件数 | 原因 |
|---|---:|---|
| 分支 `train` | 0 | 源表能找到该分支，并检查其保留版本对源文件的引用 |
| 独立浅克隆 `clone.lance` | 2 | 引用记在克隆表里，源表的分支列表里没有它 |

因此，独立浅克隆还在使用源文件时，要在**源表**保留对应版本，例如先创建 tag。只保留克隆表自己的 manifest，源表清理后再读克隆表就可能找不到文件。长时间运行的任务也应预留足够的历史窗口，打开旧版本的句柄不会自动登记成 tag。

### 保留规则

真正的清理入口是 `ds.cleanup_old_versions(...)`。预览和执行之间如果又有提交或标签变化，实际候选会重新计算。清理掉 manifest 后，即使原数据文件因为其他引用还在，也不能再靠这个版本号读取或恢复当时的快照。

| 选择 | 对版本的影响 |
|---|---|
| 不传参数 | 按提交时间选择超过 14 天的版本 |
| `retain_versions=3` | 保留最近三个版本，历史中间有缺号时仍按实际存在的版本计数 |
| `versions=[1, 2]` | 只把列出的版本纳入候选 |
| `older_than=timedelta(days=7)` | 只考虑提交时间早于七天前的版本 |

同时指定后面几项时，候选要满足所有条件。清理所读取的版本及后续版本受到保护。若想保留稀疏历史，可以用 `KeepOne` 按 UTC 时间窗口保留最新的一次提交，配合 `RemoveAll` 设置最终过期时间。

### 未确认的文件

还有一类文件没有出现在任何可见的 manifest 里。它可能是失败写入留下的，也可能是另一个写入任务刚刚写好、还没来得及提交的。Lance 对这类受管理的文件会看最后修改时间，默认保护最近 7 天内的文件。

这个 7 天和上面默认的 14 天作用不同。本例的 A、B、D 能被旧 manifest 证明属于已完成的提交，所以即使刚写完，显式只保留最新版本的预览也能把它们列出来。`delete_unverified=True` 会绕过未确认文件的时间保护，与正在执行的写入并发时可能删掉对方待提交的文件。

另一个入口 `expire_versions` 只让版本过期，留下数据文件。它省去了逐份读取待过期 manifest 来核对文件的工作，但也可能让遗留文件失去已提交的证据。后续再运行 `cleanup_old_versions` 时，仍要考虑上述时间保护。

## 聚簇元数据 {#clustering}

文件合并改变了当前布局，清理决定旧布局保留多久。还有一个直接影响查询成本的选择。即使保留同样多的文件，把哪几行写进同一个文件也会改变读者要打开的文件数。

查找 `score >= 60` 的水果。每个 fragment 存两行，假设读者能拿到每个 fragment 准确的分数上下界。按开头水果表的顺序写入，前两行是 60、50 分，后两行是 80、40 分。

![原顺序下两个 fragment 的分数范围是 50 到 60、40 到 80，都需要读取。按分数升序写入后，第一个 fragment 的范围是 40 到 50，可以跳过。](cluster.excalidraw.svg)

横条两端分别是最低分和最高分。上面两条都碰到或跨过 60 分这条线，两个 fragment 都要读。按分数升序重排后，红色横条完全落在 60 分左边，最高分只有 50。读者可以跳过这个 fragment，只读包含 60、80 分的另一个。

把经常一起读取的数据放在一起，叫作**聚簇**（clustering）。在第二种布局里，读者跳过 fragment 0 的依据是它的最高分。只知道写入时用过哪条聚簇规则，还推不出这个上界。

如果把排序后的两个 fragment 合成一个，新 fragment 的分数范围就变成 40 到 80。单看这一级的统计信息，已经无法排除任何一个文件。合并减少了需要打开的文件数，也可能让过滤时能跳过的数据变少。实际还能不能在文件内部跳过一部分数据，取决于更细粒度的索引和统计信息。

### 数据排列与标记

先在 Arrow 中把四行排好序，再交给 Lance 写入。

```python
ordered = base.sort_by([("score", "ascending")])
path = Path(tempfile.mkdtemp(dir=root.name)) / "sorted.lance"
ds = lance.write_dataset(ordered, path, max_rows_per_file=2, max_rows_per_group=2)
parts = ds.get_fragments()
assert [f.to_table()["score"].to_pylist() for f in parts] == [[40, 50], [60, 80]]
assert [f.metadata.clustering_id for f in parts] == [None, None]
```

两组分数已经分开，两个 `clustering_id` 却都为空。普通写入不会观察这几行的排序，再猜出一条规则。反过来，登记规则也不会把已有数据重新排序。

### 定义与引用

假设有个负责组织数据的程序，称为 **provider**。它的第一版规则是按分数升序排列。下面是一条假想的聚簇定义，放在 `Manifest.clustering` 列表中。

| 字段 | 示例值 | 含义 |
|---|---|---|
| `id` | `1` | 表内分配的定义编号，从 1 开始 |
| `columns` | `[2]` | 聚簇列的字段编号（field ID），这里 2 代表 `score` |
| `provider` | `org.example.fruit` | 解释这条规则的程序标识，区分大小写 |
| `version` | `1` | provider 自己给布局规则分配的版本号 |

升序的含义由这个 provider 解释。它也可以把额外参数放在 `Manifest.table_metadata` 的自定义键下。Lance 要求 `columns` 非空、有顺序且没有重复的 field ID。

组织好的 fragment 可以记录 `clustering_id = 1`，索引的一个独立片段（segment）也可以自己引用定义。下一批如果采用另一套规则，就新建定义 2。**同一个版本里，有些 fragment 可以引用定义 1，有些引用定义 2，还有些不带标记。** 查询时仍要依据有效的统计信息或能覆盖相应 fragment 的索引来跳过数据。

### 重写后的标记

假设两次独立写入都按分数升序排列，第一批是 `[50, 80]`，第二批是 `[40, 60]`。即使两批都标记了定义 1，顺序拼起来也会得到 `[50, 80, 40, 60]`。80 后面跟着 40，已经不满足升序。

| 操作 | `clustering_id` 的处理 |
|---|---|
| 在同一个 fragment 上记录部分删除，或为它增添一列 | 保留原标记 |
| 普通文件合并重写出新 fragment | 不继承输入标记，即使输入的标记相同 |
| Remap 只转换 BTree segment 中的地址 | 即使 UUID 变化也保留标记 |
| 多个索引 segment 合并成一个新 segment | 不自动继承输入标记 |

Rust 的 `DefaultCompactionPlanner::plan_groups` 允许调用方把 fragment 分组，并通过 `output_clustering_id` 指定每组输出使用的定义。Lance 检查提交时该定义是否存在，输出是否真的遵守规则由调用方保证。普通 Python `compact_files` 没有按任意列聚簇的参数。

### 定义变更与兼容性

Rust 写入端通过 `CommitBuilder::with_clustering_definitions` 随 `UpdateConfig` 提交希望保留的完整定义列表。如果表里已有定义 1 和 2，只提交定义 2 就意味着移除定义 1。只要仍有 fragment 或索引 segment 引用定义 1，提交就会失败。

已分配的定义不能原地改写。`max_clustering_id` 记录分配过的最大编号。即使删掉定义 2，下一个编号也是 3，旧编号不会被解释为另一条规则。

这里还有两项会影响旧客户端和历史版本的约束。

- 有聚簇定义、引用或非零 `max_clustering_id` 的版本会设置写入标记 `FLAG_OBJECT_METADATA`。不认识它的写入端应拒绝写入，读取端可以忽略聚簇元数据。
- 若表允许复用 field ID，首次分配定义时会同时启用 field ID 不可复用的约束。这样即使删掉 `score`，以后也不会把字段 2 分给另一列。启用前的快照仍可读，但不能再用 `restore` 恢复为当前状态。清空聚簇定义也不会解除该约束。

## 源码入口

- **文件合并**可从[候选判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/planning.rs#L970-L1018)、[索引覆盖分组](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/planning.rs#L1739-L1795)、[编号预留与提交](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/commit.rs)和[列文件合并](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/optimize/repack.rs)读起。
- **版本清理**可从 [Python 清理与预览接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L2914-L3221)、[版本筛选](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/cleanup/expiry.rs)、[分支依赖检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/cleanup.rs#L2274-L2337)和[文件回收判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/cleanup/file_verdict.rs#L151-L177)读起。
- **聚簇元数据**可从[聚簇格式规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/clustering.md)、[定义提交接口](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/commit.rs#L119-L153)、[分组规划](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/optimize/planner.rs#L157-L192)和[聚簇元数据的读写与恢复测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/tests/dataset_clustering_metadata.rs)读起。
