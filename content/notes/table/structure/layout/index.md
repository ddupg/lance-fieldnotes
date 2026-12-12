---
title: 表目录与快照
description: 写一张四行的 Lance 表，观察加列和删行留下的文件，理解不同版本怎样共享数据。
weight: 10
---

本文基于 Lance `v15.0.0`。

一份 `.lance` 文件能存下四行水果，但只把这份文件交给另一个人，他看不到后来补上的一列，也不知道哪一行已被删除。Lance 用一份 **manifest**（快照清单）记录某一版表包含哪些行和列，以及应该去哪里读它们。Python 里的 `LanceDataset` 对应选定了一个版本的表。

## 示例表 {#example}

| id | text | score |
|---:|---|---:|
| 10 | pear | 60 |
| 20 | apple | 50 |
| 30 | plum | 80 |
| 40 | fig | 40 |

用 `python -m pip install pylance==15.0.0 pyarrow` 准备环境。包名是 `pylance`，导入名是 `lance`。后续各篇提到「示例表」时，先在同一个 Python 会话里运行下面一段就够了。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa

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
```

每次调用 `fresh()` 都会在临时目录里新建一张表。保留 `root` 变量直到实验结束。`scores()` 按业务编号 `id` 排序，方便在行顺序变化后比对结果。

## 初始目录

```python
ds = fresh()
path = Path(ds.uri)
for file in sorted(path.rglob("*")):
    if file.is_file():
        print(file.relative_to(path))
assert ds.version == 1 and ds.count_rows() == 4
```

下面是一次本地写入的结果，随机文件名缩写为 A 和 UUID。

```text
fruit.lance/
  _versions/
    18446744073709551614.manifest
    latest_version_hint.json
  _transactions/
    0-<UUID>.txn
  data/
    A.lance
```

这里有三个容易混淆的数字。表的第一个版本是 **1**。默认的 V2 命名把版本号从 `2^64 - 1` 中减掉，得到上面那串长数字。事务文件名里的 **0** 则表示建表时还没有前一个版本。可选的 `latest_version_hint.json` 帮助查找最新版本，具体发现与提交过程见[事务提交](../../versions/commit/)。

## 三个快照

先给每行算出是否及格，再删掉 apple。这里把一起存放的四行称作一个 **fragment**。新增列和原来的列属于同一个 fragment。

```python
ds.add_columns({"passed": "score >= 60"})
ds.delete("id = 20")
for version in (1, 2, 3):
    snap = lance.dataset(ds.uri, version=version)
    print(version, snap.schema.names, snap.count_rows(),
          len(snap.get_fragment(0).metadata.files))
```

![三份 manifest 都引用 A，版本 2 起还引用 B，版本 3 多了一份记录行偏移 1 的删除向量。](snapshots.excalidraw.svg)

沿图中每行从左往右看。相同字母表示同一份文件。版本 2 增加了 B，存放四个布尔值。版本 3 只需再记下要跳过的位置，A、B 都保持原样。

| 版本 | 读到的列 | 可见行数 | fragment 0 的数据文件数 |
|---|---|---:|---:|
| 1 | id、text、score | 4 | 1 |
| 2 | id、text、score、passed | 4 | 2 |
| 3 | id、text、score、passed | 3 | 2 |

直接扫描 `data/` 会漏掉版本 3 的删除信息。把两个文件当成两批行拼接，又会把「新增一列」误解为「追加一批行」。**读表先选版本，再按这个版本的 manifest 读文件。**

## 其他目录

| 目录 | 哪一步会用到 |
|---|---|
| `_deletions/` | [删除向量](../../io/delete/)存到独立文件时，记录跳过哪些行 |
| `_indices/` | [索引](../../io/indices/)保存可供查询的数据结构 |
| `_refs/`、`tree/` | [标签和分支](../../versions/refs/)记录引用、保存分支自己的表 |
| `_blobs/` | [Blob v2](../../extensions/blob/) 可在这里独立存放由表管理的大对象 |

这些目录按需出现。有些数据文件甚至位于[另一个存储路径](../bases/)。下一篇打开一份 [manifest](../manifest/)，看读者如何找到所需的信息。

源码与规范见[目录布局](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/layout.md)和 [Python 写表入口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L5817-L5852)。
