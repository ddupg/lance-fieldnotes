---
title: 表版本管理
description: 从一次训练用的快照出发，区分读取旧版和恢复整表，用标签和分支保留不同评分，再沿 manifest 追踪浅克隆和跨目录副本依赖的文件。
weight: 80
---

本文基于 Lance `v15.0.0`。

训练任务启动时，水果表有四行。后来有人追加了一行 lime，又在实验分支上改了评分。下周要复现训练，把当时的版本号记下来就够了吗？

在同一张表里，主分支和实验分支都可能有版本 3，里面的分数却不同。即使找到了正确的版本，把它所在的目录复制到另一台机器，仍可能漏掉实际存放分数的文件。复现一次读取，需要先确定[分支和标签](#refs)指向的[历史快照](#history)，再保留这份快照引用的文件，包括[浅克隆和多存储路径](#bases)引入的外部文件。

## 示例环境 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖。先运行下面的代码，后面的历史版本、分支、浅克隆实验各自从一张新的临时表开始。

```python
import shutil
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.fragment import write_fragments

root = tempfile.TemporaryDirectory()
base = pa.table({
    "id": [10, 20, 30, 40],
    "text": ["pear", "apple", "plum", "fig"],
    "score": [60, 50, 80, 40],
})
lime = pa.table({"id": [50], "text": ["lime"], "score": [65]})
kiwi = pa.table({"id": [60], "text": ["kiwi"], "score": [75]})

def fresh(**options):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, str(path), **options)

def scores(ds):
    rows = ds.to_table(columns=["id", "score"]).to_pylist()
    return sorted((r["id"], r["score"]) for r in rows)

def apple(ds):
    return dict(scores(ds))[20]
```

`fresh()` 返回打开临时表的 `LanceDataset` 对象。`scores()` 按业务编号 `id` 列出分数，`apple()` 只取 apple 的分数。实验结束前请保留 `root` 变量。

新表的版本号是 1。每个版本有一份 **manifest**（快照清单），记录该版本的列、数据文件和删除信息等。清单把一起管理的一组行称为 **fragment**。最初四行存在同一个文件里，属于 fragment 0。追加数据时，新清单可以继续引用原文件，再加上新 fragment。

## 历史版本与恢复 {#history}

### 当前版本与最新版本

先用两个对象代表训练任务和写入任务。训练任务打开版本 1，写入任务另行追加 lime，产生版本 2。

```python
reader = fresh()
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

`checkout_version(1)` 返回指定快照的对象，原来的 `writer` 仍在版本 2。`checkout_latest()` 直接切换当前对象，不能写成 `reader = reader.checkout_latest()`。两种操作都只影响调用方读到的内容，表里仍然只有两个版本。

### 版本列表

如果训练结果有差异，可以先比较最近几版的摘要，再打开对应快照。这里版本 2 的行数比版本 1 多了一行。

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
| 哪笔事务发布了版本 2 | `ds.read_transaction(2)` | 记录可用时，能看到这次提交做了哪些变更 |

只知道训练开始时间时，可以用 `lance.dataset(uri, asof=when)`。这个版本的 Python SDK 会遍历版本信息，选出提交时间**严格早于** `when` 的最大版本号。指定 `version` 时以版本号为准。要精确复现一次训练，直接记录所用表、分支和版本号更可靠。

### 恢复提交

假设确认 lime 属于另一张表。只想检查原来的四行，读版本 1 就够了。要让**接下来打开表的人**也看到四行，需要用 `restore()` 把目标快照重新发布。下面在一张新的临时表上重现同样的误写并恢复。

```python
ds = fresh()
writer = lance.write_dataset(lime, ds.uri, mode="append")
snapshot = writer.checkout_version(1)
snapshot.restore()

assert (snapshot.version, snapshot.count_rows()) == (3, 4)
assert lance.dataset(snapshot.uri).count_rows() == 4
assert snapshot.checkout_version(2).count_rows() == 5

tx = snapshot.read_transaction(3)
assert (tx.read_version, tx.operation.version) == (2, 1)
```

这里同时出现三个版本号。恢复事务基于最新版本 2，要恢复的目标是 1，实际发布的是 3。版本 3 重新引用版本 1 的数据和索引，版本 2 仍在历史里。

现在给恢复后的表补进正确的水果 kiwi。虽然最新快照里只剩 fragment 0，新 fragment 也不会拿到编号 1。

```python
current = lance.write_dataset(kiwi, snapshot, mode="append")
assert current.version == 4
assert [f.fragment_id for f in current.get_fragments()] == [0, 2]
```

![版本 3 恢复版本 1 的四行，仍保留分配过的最大 fragment 编号 1。版本 4 给 kiwi 分配编号 2。](restore.excalidraw.svg)

沿绿色箭头比较版本 1 和 3。两列都只有提供原来四行的 fragment 0，底部的 `max_fragment_id`（分配过的最大 fragment 编号）却分别是 0 和 1。版本 2 已把编号 1 分给 lime，恢复时保留了这条分配记录，所以版本 4 的 kiwi 得到 2。

### 恢复边界

- **整表范围。** 恢复会把整个目标快照重新发布。期间其他任务追加的正确数据也可能从最新版本消失。只想撤回一行时，先考虑用 `delete` 按条件删除。
- **版本保留。** 清理历史版本时，被清掉的版本无法再用来恢复。打开一个旧版本的对象不会自动保护它。需要长期保留的快照可以加标签。
- **编号兼容。** 如果后来规定已分配的字段编号不能再给其他列，启用前缺少 `max_allocated_field_id`（分配过的最大字段编号）的快照仍可以读取，但无法直接恢复。同样，如果后来启用了跨文件重写仍保持不变的稳定行 ID，就不能恢复到没有稳定行 ID 的版本。两项限制都避免把已经发出去的编号重新分给别的对象。

### 独立版本

如果只想试着加入 lime，既不让训练任务看到，也不推进当前分支的版本号，可以用一次独立提交。采用 V2 文件名的表（本例新建表的默认设置）可以在低层提交时指定 `detached=True`，得到一个脱离普通版本序列的快照，称为 **detached version**。

```python
ds = fresh()
pending = write_fragments(lime, ds, return_transaction=True)
trial = lance.LanceDataset.commit(ds, pending, detached=True)
assert ds.latest_version == 1
assert ds.version_refs() == [{"version": 1}]
assert ds.checkout_version(trial.version).count_rows() == 5
```

这里 `write_fragments` 先写文件并返回待提交事务。提交得到的版本号由[随机数生成](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/detached.rs#L99-L102)，最高位固定为 1，manifest 文件名带 `d` 前缀。它不会出现在 `versions()` 里。要再次读取，需要记下 `trial.version`。

源码可对照 [Python 版本接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L2654-L2744)、[按时间选择快照](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/__init__.py#L337-L361)、[恢复事务](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L1173-L1191)和[恢复时的编号与兼容性检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/transaction/manifest_build.rs#L255-L338)。

## 分支与标签 {#refs}

独立版本适合保存一次试验结果。如果还要连续几轮试验，每次都从上一次的结果调整评分，就需要一条能独立向前推进的版本序列。同时，训练用的原始分数最好也有一个固定的名字。

- **标签（tag）** 给一个指定快照起名字。例如 `baseline` 指向训练用的那一版。
- **分支（branch）** 拥有自己的版本序列。例如在 `trial` 上反复修改分数，默认分支 `main` 仍可独立接收新数据。

### 分支起点

另起一张表，先删除 fig，把剩下的三行定为训练基线，再从基线创建实验分支。

```python
main = fresh()
main.delete("id = 40")
main.tags.create("baseline", 2)
trial = main.create_branch("trial", "baseline")

assert main.version == trial.version == 2
assert scores(main) == scores(trial) == [(10, 60), (20, 50), (30, 80)]
assert trial.version_refs() == [{"version": 2}]
```

创建标签没有生成新表版本。新分支的第一份 manifest 沿用起点的版本号 **2**，它自己的历史里没有版本 1。

### 分支内的版本号

现在实验分支把 apple 调到 90 分，主分支也恰好收到一次人工修正，把 apple 改成 65 分。

```python
trial.update({"score": "90"}, where="id = 20")
main.update({"score": "65"}, where="id = 20")
assert main.version == trial.version == 3

assert apple(main.checkout_version("baseline")) == 50
assert apple(main.checkout_version(3)) == 65
assert apple(main.checkout_version(("trial", 3))) == 90
```

![baseline 指向 main 的版本 2，trial 从这份快照出发，两个分支在版本 3 分别记录 65 和 90 分。](refs.excalidraw.svg)

图中两条向下的箭头代表各自提交一次。`baseline` 仍指向原先的 50 分。单说「读版本 3」已经无法唯一确定分数。

传给 `checkout_version` 的整数在当前分支内查找，字符串按标签查找。要取实验分支的最新版本，写 `("trial", None)`。要回到默认分支的最新版本，写 `("main", None)`。

### 标签的指向

假设要把实验结果交给评测任务。创建标签时可以让 Lance 取一次实验分支的最新版本。

```python
main.tags.create("candidate", ("trial", None))
ref = main.tags.get("candidate")
assert (ref["branch"], ref["version"]) == ("trial", 3)

trial.update({"score": "95"}, where="id = 20")
assert apple(trial) == 95
assert apple(main.checkout_version("candidate")) == 90
```

`None` 在创建时就被解析成了具体的版本号 3。分支走到版本 4，标签仍指向版本 3。需要改指向时可以显式调用 `main.tags.update("candidate", ("trial", 4))`。如果评测结果要求可复现，记录解析出的分支和版本号，并为它保留一个不再移动的标签。

### 分支目录

以下是本例用到的主要路径，省略事务、删除文件和版本提示文件。

```text
fruit.lance/
  _refs/
    branches/trial.json
    tags/baseline.json
    tags/candidate.json
  _versions/             # main 的 manifest
  data/                  # 原始数据和 main 写入的新数据
  tree/trial/
    _versions/           # trial 自己的 manifest
    data/                # trial 写入的新数据
```

`trial.json` 记下来源分支、起始版本 `parentVersion = 2` 和分支标识等信息。分支继续提交时，要从它自己的 `_versions/` 找最新版本。标签文件统一放在表根目录，`candidate.json` 里的 `branch` 和 `version` 则直接给出了要读的快照。

检查起点的文件名就会发现，`trial` 自己的 `data/` 下找不到提供最初三行数据的文件。

```python
start = trial.checkout_version(2)
shared = start.get_fragment(0).metadata.files[0]
assert shared.path == main.checkout_version(2).get_fragment(0).metadata.files[0].path
assert (Path(main.uri) / "data" / shared.path).is_file()
assert not (Path(trial.uri) / "data" / shared.path).exists()
assert apple(start) == 50
```

原因是创建分支用的是**浅克隆**，即写一份自己的 manifest，通过它引用原来的文件。因此一开始不必复制三行数据。两边分别改分后，仍可以共用保存 pear 和 plum 的原文件。**只拷走 `tree/trial/` 并不保证得到一张能独立读取的表。**

创建分支分两步，先占用名字，再写浅克隆的 manifest。创建中断时，可能在分支列表里看到了名字，实际还打不开快照。在只有名字的阶段，清理任务还无法从分支 manifest 发现它对源表的依赖。若这期间可能清理源表，可以像本例一样提前给来源版本加标签。删除分支也受引用约束。例如只要 `candidate` 仍指向 `trial` 上的版本，Lance 就会拒绝删除这个分支。

源码可对照 [Python 引用接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/_dataset/refs.py)、[分支预留和浅克隆](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L595-L751)、[标签解析](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/refs.rs#L331-L390)和[分支删除检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/refs.rs#L575-L631)。

## 浅克隆与多存储路径 {#bases}

### 源表与克隆表

一份清单怎样同时找到源表的旧文件和自己写的新文件？关键是 **base**，也就是解析文件相对路径的起点。一个数据文件的描述信息 `DataFile` 里有两个与位置相关的字段，`path` 是相对路径，`base_id` 指定从哪里开始找。

除了创建分支，也可以把一份快照浅克隆成另一张独立的表。下面给源表版本 1 加上标签，在旁边创建 `clone.lance`，然后只向克隆表追加 lime。

```python
source = fresh()
source.tags.create("seed", 1)
target = Path(source.uri).with_name("clone.lance")
clone = source.shallow_clone(target, 1)
clone.insert(lime)

shared, local = [f.metadata.files[0] for f in clone.get_fragments()]
assert (shared.base_id, local.base_id) == (0, None)
origin = clone.base_paths()[shared.base_id]
assert origin.is_dataset_root
assert Path(origin.path) == Path(source.uri)
assert (Path(origin.path) / "data" / shared.path).is_file()
assert (target / "data" / local.path).is_file()
assert (source.count_rows(), clone.count_rows()) == (4, 5)
```

本例最容易误读的是 `0` 和 `None`。**编号 0 是有效的 base 编号**，在这份 manifest 中指向源表。`None` 才表示使用当前表自己的目录。因此读前四行要去 `fruit.lance/data/`，读 lime 要去 `clone.lance/data/`。

浅克隆得到的表可以独立提交，文件的寿命却仍相互关联。源表清理时能检查已创建分支的 manifest，独立的 `clone.lance` 却不在源表分支列表里。给源表的版本 1 加上 `seed` 标签，就是为了在克隆表需要这些文件期间保护它们。只有克隆表自己的 manifest 并不能让源表知道哪些文件还在使用。

### 路径解析

给定 `DataFile.path = A.lance`，当前表根目录为 `/fruit.lance`。若文件带有 `base_id`，就到当前 manifest 的 `base_paths` 中查对应条目，再用 `is_dataset_root` 决定是否补一层 `data/`。

| `base_id` | 对应的路径和含义 | 实际文件 |
|---|---|---|
| 未填写 | 使用当前表根目录 | `/fruit.lance/data/A.lance` |
| 1 | `/archive` 是表根目录 | `/archive/data/A.lance` |
| 2 | `/archive` 直接是文件目录 | `/archive/A.lance` |

`base_id` 只在这份清单中有意义。比较两张表是否指向同一个对象，要把路径解析完。同样的编号在另一张表里可以指向别处。

### 归档目录

多路径也可以在建表时显式指定。把首批四行写进临时目录 `cold`，再按默认位置追加 lime。这里 `cold` 直接存文件，`is_dataset_root=False`。

```python
cold = Path(tempfile.mkdtemp(dir=root.name)) / "cold"
cold.mkdir()
ds = fresh(
    initial_bases=[
        lance.DatasetBasePath(cold.as_uri(), name="cold", is_dataset_root=False)
    ],
    target_bases=["cold"],
)
ds.insert(lime)
old, new = [f.metadata.files[0] for f in ds.get_fragments()]
assert (old.base_id, new.base_id) == (1, None)
assert (cold / old.path).is_file()
assert (Path(ds.uri) / "data" / new.path).is_file()
expected = [(10, 60), (20, 50), (30, 80), (40, 40), (50, 65)]
assert scores(lance.dataset(ds.uri)) == expected
```

`initial_bases` 注册了一个可用位置，`target_bases` 按名字选定本次写入的位置。第一次写出的文件带有 `base_id = 1`，对应 `cold`。第二次追加没有指定目标，文件回到表根目录下的 `data/`。两次写入的位置由调用方选择，Lance 不会按水果的新旧自动迁移文件。

### 副本的外部依赖

只复制 `fruit.lance/`，带走了两份 manifest 和 lime 的文件。旧四行仍指向原机器上的 `cold`。在同一台机器上，副本也能读通五行，因为它还能访问原目录。

下面先复制临时表，再用 `mode="overwrite"` 把五行全部重写到副本自己的 `data/`。整表覆盖也会产生新版本，因此可以比较各版的引用。

```python
target = Path(ds.uri).with_name("copy.lance")
shutil.copytree(ds.uri, target)
copied = lance.dataset(target)
assert scores(copied) == expected
local = lance.write_dataset(copied.to_table(), target, mode="overwrite")
assert local.version == 3

for version in (1, 2, 3):
    snap = lance.dataset(target, version=version)
    refs = [file.base_id for f in snap.get_fragments() for file in f.metadata.files]
    print(version, list(snap.base_paths()), refs)
```

![副本的三个版本。版本 1 和 2 共同引用 cold 下的四行，版本 2 还读副本里的 lime，版本 3 只引用副本里重写的五行。](locations.excalidraw.svg)

沿着版本 2 的两条箭头看，橙色箭头指向副本外的 `cold/`，绿色箭头指向副本里的 `data/`，对应程序打印的 `[1, None]`。版本 1 只有 `[1]`，版本 3 只有 `[None]`。

只看 `base_paths()`，三份快照都登记了 `cold`，却只有前两份实际从那里读分数。反过来，只检查版本 3 的数据文件，又会漏掉版本 1 和 2 仍然依赖的路径。

### 行数与数据可读性

把实验里的临时目录 `cold` 改个名字，模拟迁移后无法访问原路径。实验结束立即改回。

```python
away = cold.rename(cold.with_name("cold-away"))
try:
    old_snapshot = lance.dataset(target, version=2)
    assert not (cold / old.path).exists()
    assert old_snapshot.count_rows() == 5
    try:
        old_snapshot.to_table()
    except pa.ArrowInvalid as error:
        assert "Not found" in str(error) and old.path in str(error)
    else:
        raise AssertionError("缺少归档文件，版本 2 却读出了全部行")
    assert scores(lance.dataset(target, version=3)) == expected
finally:
    away.rename(cold)
```

版本 2 的 `count_rows()` 仍然得到 5。两个 fragment 的行数已记在元数据里，没有过滤条件时，Lance 可以把 4 和 1 加起来，不必打开那份已经找不到的文件。对缺少可信行数的旧 fragment，计数仍可能需要额外读取。

同一个对象调用 `to_table()` 就会报 `Not found`，错误指向 `cold` 下的数据文件。版本 3 则可以读出全部五行的分数。**行数正确、最新快照可读、所有保留快照可读，是三个不同的检查结果。**

### 迁移检查

要在另一台机器上复现训练，先列出需要保留的表、分支和版本，解析标签的实际指向。逐份检查 manifest，把引用的对象路径合并去重。

本例中的 `scores()` 只读取 `id` 和 `score`。如果其他列单独存放，或查询没有用到索引和大对象，这次检查就覆盖不到它们。不同对象的路径规则也有差别。

| 对象 | 解析时要检查的内容 |
|---|---|
| 索引 | 表根目录下使用 `_indices/`，非表根目录的 base 则直接作为索引目录 |
| 独立删除文件 | 这一版 Rust 实现要求显式指定的 base 是表根目录，从其 `_deletions/` 查找 |
| Managed Blob（由 Lance 管理的大对象） | 描述符自带相对路径，不能再套用数据文件的规则补一层 `data/` |

如果继续共享原存储，确认目标环境能访问这些路径，且源端会保留相应文件。跨存储的浅克隆还要留意访问参数。创建时返回的对象继承了源表的存储配置，换一个进程重新打开时，可能需要通过 `lance.dataset(..., base_store_params=...)` 单独提供源端配置。如果副本要独立使用，验收时应隔离原路径，实际读取每一个需要保留的快照。

源码可对照 [Python 浅克隆与源端配置](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L5018-L5087)、[BasePath 规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/layout.md#base-path-system)、[三类文件的路径解析](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/base.rs#L202-L267)、[通过元数据计数的条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/table.rs#L996-L1020)、[分支依赖检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/cleanup.rs#L2274-L2337)和[多路径测试](https://github.com/lance-format/lance/blob/v15.0.0/python/python/tests/test_multi_base.py)。
