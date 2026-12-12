---
title: 分支与标签
description: 让同一张水果表上的两个版本 3 保存不同分数，理解分支从哪里开始、标签如何定位快照，以及哪些文件仍然共享。
weight: 40
---

本文基于 Lance `v15.0.0`。要试一套新的评分规则，还得保留原先训练用的分数。Lance 有两种命名方式。

- **标签（tag）** 给一个指定快照起名字。例如 `baseline` 指向训练用的那一版。
- **分支（branch）** 拥有自己的版本序列。例如在 `trial` 上反复修改分数，主分支仍可独立接收新数据。

## 分支起点

沿用[示例表](../../structure/layout/#example)。先删除 fig，把剩下的三行定为训练基线，再从基线创建实验分支。

```python
main = fresh()
main.delete("id = 40")
main.tags.create("baseline", 2)
trial = main.create_branch("trial", "baseline")

assert main.version == trial.version == 2
assert scores(main) == scores(trial) == [(10, 60), (20, 50), (30, 80)]
assert trial.version_refs() == [{"version": 2}]
```

这里的 `main` 是默认分支。创建标签没有生成新表版本。新分支的第一份 manifest 沿用起点的版本号 **2**，它自己的历史里没有版本 1。

## 分支内的版本号

现在实验分支把 apple 调到 90 分，主分支也恰好收到一次人工修正，把 apple 改成 65 分。

```python
trial.update({"score": "90"}, where="id = 20")
main.update({"score": "65"}, where="id = 20")
assert main.version == trial.version == 3

def apple(ds):
    return dict(scores(ds))[20]

assert apple(main.checkout_version("baseline")) == 50
assert apple(main.checkout_version(3)) == 65
assert apple(main.checkout_version(("trial", 3))) == 90
```

![baseline 指向 main 的版本 2，trial 从这份快照出发，两个分支在版本 3 分别记录 65 和 90 分。](refs.excalidraw.svg)

图中两条向下的箭头代表各自提交一次。`baseline` 仍指向原先的 50 分。

| 版本 | 默认分支 `main` | 实验分支 `trial` |
|---:|---|---|
| 1 | 原始四行 | 尚未创建 |
| 2 | 删除 fig，apple 仍为 50 | 从左边的快照开始，apple 为 50 |
| 3 | apple 改为 65 | apple 改为 90 |

单说「读版本 3」已经无法唯一确定分数。传给 `checkout_version` 的整数在当前分支内查找，字符串按标签查找。要取实验分支最新版本，写 `("trial", None)`。要回到默认分支最新版本，写 `("main", None)`。

## 标签的指向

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

## 文件布局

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

创建分支用的是**浅克隆**，也就是为分支写一份自己的 manifest，通过[源表路径](../../structure/bases/)引用原来的文件。因此一开始不必复制三行数据。两边分别改分后，仍可以共用保存 pear 和 plum 的原文件。**只拷走 `tree/trial/` 并不保证得到一张能独立读取的表。**

分支创建分两步，先占用名字，再写浅克隆的 manifest。创建中断时，可能在分支列表里看到了名字，实际还打不开快照。删除分支也受引用约束。例如只要 `candidate` 仍指向 `trial` 上的版本，Lance 就会拒绝删除这个分支。共享文件的回收规则见[版本清理](../../maintenance/cleanup/)。

源码可对照 [Python 引用接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/_dataset/refs.py)、[分支预留和浅克隆](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L595-L751)、[标签解析](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/refs.rs#L331-L390)和[分支删除检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/refs.rs#L575-L631)。
