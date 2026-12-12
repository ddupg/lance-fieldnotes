---
title: 追加与覆盖
description: 用相同的两行输入比较 append 和 overwrite，追踪 fragment 的保留、分配和文件复用，理解一次写入如何拆成多个文件。
weight: 10
---

本文基于 Lance `v15.0.0`。

水果表里已经有四行。现在收到一批两行的数据，lime 和 kiwi。如果它们是新到货的品种，表里应该有六行。如果这是今天的完整库存，表里应该只剩两行。输入的 Arrow 表完全相同，差别在于新快照应该保留哪些旧 fragment。

## 追加

沿用[示例表](../../structure/layout/#example)。先让四行分成两个 [fragment](../../structure/fragments/)，记下每组行对应的数据文件。

```python
batch = pa.table({
    "id": [50, 60], "text": ["lime", "kiwi"], "score": [65, 75],
})

def files(ds):
    return {f.fragment_id: f.metadata.files[0].path for f in ds.get_fragments()}

before = fresh(max_rows_per_file=2, max_rows_per_group=2)
after = lance.write_dataset(batch, before.uri, mode="append")
assert (before.version, before.count_rows()) == (1, 4)
assert (after.version, after.count_rows()) == (2, 6)
assert list(files(after)) == [0, 1, 2]
assert all(files(after)[i] == name for i, name in files(before).items())
```

`files` 只查看每个 fragment 的第一份文件，足够观察这次没有加列的写入。把随机文件名简写成 A、B、C，两个版本的内容就很清楚了。

| 版本 | fragment 0 | fragment 1 | fragment 2 |
|---|---|---|---|
| 1 | A，pear、apple | B，plum、fig | — |
| 2 | A，pear、apple | B，plum、fig | C，lime、kiwi |

`append` 产生了新的数据文件 C 和新的 [manifest](../../structure/manifest/)。A 和 B 在两份清单里都能找到。即使 B 里还有空间，普通追加也会单独写新文件，已经发布的 B 不再打开续写。

变量 `before` 仍停在原快照，因为调用时传的是路径，追加结果由 `after` 接收。若调用 `before.insert(batch)`，这个 Python 对象会随操作前进到新的版本。两种写法都能用原版本号[重新打开历史快照](../../versions/history/)。

## 覆盖

重新建一张独立的四行表，把同一批输入当作全量数据。

```python
original = fresh(max_rows_per_file=2, max_rows_per_group=2)
current = lance.write_dataset(batch, original.uri, mode="overwrite")
assert current.version == 2
assert scores(current) == [(50, 65), (60, 75)]
assert list(files(current)) == [2]
assert scores(lance.dataset(current.uri, version=1)) == scores(original)
```

![相同的输入写到两个独立的表，追加保留 A、B 并引入 C，覆盖只保留 C。](append.excalidraw.svg)

图里把两次实验中分别写出的 lime 和 kiwi 文件都简记为 C。两边都写了两行，最终的行数却取决于 A、B 是否仍被引用。

这次版本 2 的清单里只保留一个新 fragment，编号仍从 2 开始。编号 0 和 1 已经分配过。旧文件还在，版本 1 仍然要用它们。**覆盖决定下一版读什么，[版本清理](../../maintenance/cleanup/)才决定旧文件何时可以回收。**

## 建表与已有表

| `mode` | 路径还没有表 | 路径已经有表 |
|---|---|---|
| `create`，默认 | 建立版本 1 | 报错，避免意外覆盖 |
| `append` | 建表 | 按现有 schema 处理输入，追加新行 |
| `overwrite` | 建表 | 以新输入替换快照中的数据，可以同时替换 schema |

普通追加不按业务 `id` 去重。如果上游把同一批发送两次，lime、kiwi 都会重复。要按键处理已有行和新行，用[合并更新](../../updates/update/)。如果输入只有一列模型得分，需要给现有的四行增加字段，用[加列与回填](../../updates/backfill/)，以免把四个数当成四条新记录。

## 文件边界

上面同样是建一个版本，四行数据却写出了两个文件。把实验再缩小一步，对照「一次写四行」和「分四次写一行」。

```python
whole = fresh()
path = Path(tempfile.mkdtemp(dir=root.name)) / "piecewise.lance"
for i in range(4):
    piecewise = lance.write_dataset(base.slice(i, 1), path, mode="append")
assert scores(whole) == scores(piecewise)
assert (whole.version, len(whole.get_fragments())) == (1, 1)
assert (piecewise.version, len(piecewise.get_fragments())) == (4, 4)
```

`max_rows_per_file` 限制单个文件的行数，默认 1,048,576。`max_bytes_per_file` 是按已写字节检查的软上限，批次和内部缓冲会影响切换文件的时机。旧文件格式还有行组这个单位，`max_rows_per_group` 控制其行数。默认的 V2 文件写入路径按文件行数切分输入，不要把每个行组当成独立的 fragment。

这几个参数都无法把已经分别提交的四次写入折回一次。可以让多个任务[分别写文件再统一提交](../../versions/commit/)，减少版本数。若要把已有的小文件合成大文件，则需要[文件合并](../../maintenance/compaction/)。

源码入口包括 [Python 写入模式](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L5862-L5886)、[按文件切分输入](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/write/fragments.rs#L735-L775)和[检查文件大小](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/write/fragments.rs#L291-L335)。
