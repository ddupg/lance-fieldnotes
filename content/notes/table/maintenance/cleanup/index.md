---
title: 版本清理
description: 用四个版本算出哪些文件可以回收，预览清理结果，理解 tag、分支和独立浅克隆对文件保留的不同影响。
weight: 20
---

本文基于 Lance `v15.0.0`。

[文件合并](../compaction/)把两个数据文件合成了一个。磁盘上数据文件的数量却从 2 增加到 3。只要还允许读旧版本，读者就可能要打开原来的两个文件。

## 版本与文件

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

## 清理预览

沿用[示例表](../../structure/layout/#example)。下面只在临时表上写入数据、创建 tag，所有清理调用都使用 `explain_` 前缀，只预览，不删除。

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

## 引用保护

训练任务需要可重复地读到原始四行。在版本 1 上创建一个名为 `train` 的 tag，再做一次相同的预览。

```python
ds.tags.create("train", 1)
assert preview(retain_versions=1, error_if_tagged_old_versions=False) == (2, 0, 1)
```

版本 1 保住了 A、B。版本 2 和 3 仍可过期，所以 D 可以删除。默认命中过期的 tag 版本会报错，`error_if_tagged_old_versions=False` 让清理跳过受保护版本，继续处理其他版本。

## 分支与浅克隆

另做两次独立试验，分别从没有 tag 的版本 1 创建[分支](../../versions/refs/)或浅克隆。两者都能引用源表的 A、B。再在源表上执行相同的删除和合并，看源表能发现哪些引用。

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

## 保留规则

真正的清理入口是 `ds.cleanup_old_versions(...)`。预览和执行之间如果又有提交或标签变化，实际候选会重新计算。清理掉 manifest 后，不能再靠该版本号[读取或恢复](../../versions/history/)。

| 选择 | 对版本的影响 |
|---|---|
| 不传参数 | 按提交时间选择超过 14 天的版本 |
| `retain_versions=3` | 保留最近三个版本，历史中间有缺号时仍按实际存在的版本计数 |
| `versions=[1, 2]` | 只把列出的版本纳入候选 |
| `older_than=timedelta(days=7)` | 只考虑提交时间早于七天前的版本 |

同时指定后面几项时，候选要满足所有条件。清理所读取的版本及后续版本受到保护。若想保留稀疏历史，可以用 `KeepOne` 按 UTC 时间窗口保留最新的一次提交，配合 `RemoveAll` 设置最终过期时间。

## 未确认的文件

还有一类文件没有出现在任何可见的 manifest 里。它可能是失败写入留下的，也可能是另一个写入任务刚刚写好、还没来得及提交的。Lance 对这类受管理的文件会看最后修改时间，默认保护最近 7 天内的文件。

这个 7 天和上面默认的 14 天作用不同。本例的 A、B、D 能被旧 manifest 证明属于已完成的提交，所以即使刚写完，显式只保留最新版本的预览也能把它们列出来。`delete_unverified=True` 会绕过未确认文件的时间保护，与正在执行的写入并发时可能删掉对方待提交的文件。

另一个入口 `expire_versions` 只让版本过期，留下数据文件。它省去了逐份读取待过期 manifest 来核对文件的工作，但也可能让遗留文件失去已提交的证据。后续再运行 `cleanup_old_versions` 时，仍要考虑上述时间保护。

源码入口包括 [Python 清理与预览接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L2914-L3221)、[版本筛选](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/cleanup/expiry.rs)、[分支依赖检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/cleanup.rs#L2274-L2337)和[文件回收判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/cleanup/file_verdict.rs#L151-L177)。
