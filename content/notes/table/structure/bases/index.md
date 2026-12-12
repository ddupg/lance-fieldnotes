---
title: 多存储路径
description: 从 DataFile 的 base_id 还原数据文件路径，用本地实验区分表根目录和外部文件目录，判断迁移时还依赖哪些对象。
weight: 60
---

本文基于 Lance `v15.0.0`。

假设把历史数据放进归档目录，新写入的数据留在水果表旁边。打开 `fruit.lance` 时只看到一半数据文件，查询却能读到全部行。关键在于 manifest 给文件记录的 **base**（解析相对路径的起点）。

## 数据文件路径

假设 `DataFile.path` 是 `A.lance`，表根目录是 `/fruit.lance`。先查 `base_id`，有值时到当前 manifest 的 `base_paths` 里取对应条目。然后看 `is_dataset_root`，决定是否还要加一层 `data/`。

| `base_id` | 对应的路径和含义 | 实际文件 |
|---|---|---|
| 未填写 | 使用当前表根目录 | `/fruit.lance/data/A.lance` |
| 1 | `/archive` 是表根目录 | `/archive/data/A.lance` |
| 2 | `/archive` 直接是文件目录 | `/archive/A.lance` |

`base_id` 是这份清单里的编号。比较两张表是否指向同一个对象，要把路径解析完。同样的编号在另一张表里可以指向别处。

## 本地实验

沿用[示例表](../layout/#example)，把首批四行定向写入临时目录 `cold`，再按默认位置追加 lime。

```python
from lance import DatasetBasePath

cold = Path(tempfile.mkdtemp(dir=root.name)) / "cold"
cold.mkdir()
ds = fresh(
    initial_bases=[DatasetBasePath(cold.as_uri(), name="cold",
                                   is_dataset_root=False)],
    target_bases=["cold"],
)
ds.insert(pa.table({"id": [50], "text": ["lime"], "score": [65]}))
old, new = [f.metadata.files[0] for f in ds.get_fragments()]
print(ds.base_paths(), old.base_id, new.base_id)
assert (cold / old.path).is_file()
assert (Path(ds.uri) / "data" / new.path).is_file()
expected = [(10, 60), (20, 50), (30, 80), (40, 40), (50, 65)]
assert scores(lance.dataset(ds.uri)) == expected
```

这里 `initial_bases` 注册了一个可用位置，`target_bases` 按名字选定本次写入的位置。第一次写出的文件带有 `base_id = 1`，对应 `cold`。第二次追加没有指定目标，文件的 `base_id` 是 `None`，回到表根目录下的 `data/`。两次写入的位置由调用方选择，Lance 不会按水果的新旧自动迁移文件。

## 副本的外部依赖

只复制 `fruit.lance/`，带走了两份 manifest 和 lime 的文件。旧四行仍指向原机器上的 `cold`。在同一台机器上，副本也能读通五行，因为它还能访问原目录。

下面给临时表做一份副本，读出五行，再把它们一起写进副本自己的 `data/`。这里用 [overwrite](../../io/write/) 演示新旧快照各自的引用，只对新建的临时副本操作。

```python
import shutil

target = Path(tempfile.mkdtemp(dir=root.name)) / "copy.lance"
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

## 行数与数据可读性

把实验里的临时目录 `cold` 改个名字，模拟迁移后无法访问原路径。实验结束立即改回。

```python
away = cold.rename(cold.with_name("cold-away"))
try:
    old_snapshot = lance.dataset(target, version=2)
    assert not (cold / old.path).exists()
    assert old_snapshot.count_rows() == 5
    assert scores(lance.dataset(target, version=3)) == expected
finally:
    away.rename(cold)
```

这里版本 2 的 `count_rows()` 仍然得到 5。因为两个 fragment 的行数已记在元数据里，没有过滤条件时，Lance 可以把 4 和 1 加起来，不必打开那份已经找不到的文件。对缺少可信行数的旧 fragment，计数仍可能需要额外读取。

在改回目录名之前，如果把 `old_snapshot.count_rows()` 换成 `old_snapshot.to_table()`，本地实验会报 `Not found`，错误里指向 `cold` 下的数据文件。版本 3 则可以读出全部五行的分数。**行数正确、最新快照可读、所有保留快照可读，是三个不同的检查结果。**

## 迁移与共享

迁移前先列出需要保留的版本、标签和分支。逐份解析 manifest，把实际引用的对象路径合并去重。若继续共享原存储，要确认目标环境能访问这些路径，且源端会保留相应文件。若副本要独立使用，在新环境验证时就应隔离原路径，检查每个要保留的快照。

[分支与浅克隆](../../versions/refs/)同样会复用源表对象。需要保留的文件包括引用到的数据、删除记录和索引等。单独创建的浅克隆还要考虑[源表清理](../../maintenance/cleanup/)能否发现它的依赖。

这个例子中的 `scores()` 只读取 `id` 和 `score`，单独存放的其他列、未参与查询的索引和大对象都要另行验证。不同对象的路径规则也有差别。

| 对象 | 解析时要检查的内容 |
|---|---|
| 索引 | 表根目录下使用 `_indices/`，非表根目录的 base 则直接作为索引目录 |
| 独立删除文件 | 这一版 Rust 实现要求显式指定的 base 是表根目录，从其 `_deletions/` 查找 |
| [Managed Blob](../../extensions/blob/) | 描述符自带相对路径，不能再套用数据文件的规则补一层 `data/` |

参见 [BasePath 规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/layout.md#base-path-system)、[三类文件的路径解析](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/base.rs#L202-L267)、[通过元数据计数的条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/table.rs#L996-L1020)和[多路径测试](https://github.com/lance-format/lance/blob/v15.0.0/python/python/tests/test_multi_base.py)。
