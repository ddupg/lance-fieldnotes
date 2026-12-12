---
title: 删除向量
description: 连删两种水果，在三个快照中追踪物理偏移、删除向量和可见行数，区分部分删除、整组移除与实际回收。
weight: 20
---

本文基于 Lance `v15.0.0`。

从四行水果中删掉 apple。读者看到的第二行变成 plum，但文件里的第二行仍然是 apple。要让旧版本和新版本共享这份文件，Lance 给新版本的 fragment 记下一组需要跳过的**物理行偏移**，称为删除向量（deletion vector）。

## 一行删除

![删除向量记录偏移 1，读取时跳过 apple，plum 的物理偏移仍为 2，可见行序号变成 1。](delete.excalidraw.svg)

图中左右两端都从 0 开始数。左边以文件里的物理位置为准，右边只数当前快照看得见的行。删除向量里记的是 `1`，也就是 apple 在 fragment 0 里的偏移。它的业务 `id` 是 20，另一个 fragment 的偏移 1 则属于另一条记录。

沿用[示例表](../../structure/layout/#example)，对比删除前后引用的文件。

```python
ds = fresh()
a = ds.get_fragment(0).metadata.files[0].path
ds.delete("id = 20")
f = ds.get_fragment(0)
assert f.metadata.files[0].path == a
assert (f.metadata.physical_rows, f.metadata.num_deletions, f.count_rows()) == (4, 1, 3)
assert ds.take([1], columns=["text", "_rowaddr"]).to_pylist() == [
    {"text": "plum", "_rowaddr": 2}
]
```

`take([1])` 按可见行序号找第二行。这里所有行都在 fragment 0，返回的[物理行地址](../row-id/)数值恰好等于文件内偏移。`4 - 1 = 3` 可以从元数据算出，但要确定被跳过的是哪一行，还得知道删除向量的内容。

## 连续删除

再删掉 fig。它在当前结果中排第三，物理偏移却仍是 3。

```python
ds.delete("id = 40")
for version in (1, 2, 3):
    snap = lance.dataset(ds.uri, version=version)
    meta = snap.get_fragment(0).metadata
    assert meta.files[0].path == a
    print(version, meta.num_deletions, scores(snap))
assert ds.get_fragment(0).metadata.num_deletions == 2
assert scores(ds) == [(10, 60), (30, 80)]
```

| 快照 | fragment 0 的删除向量 | 可见的业务 id |
|---|---|---|
| 版本 1 | 无 | 10、20、30、40 |
| 版本 2 | `{1}` | 10、30、40 |
| 版本 3 | `{1, 3}` | 10、30 |

同一快照中，一个 fragment 最多引用一份删除向量。版本 3 的新向量必须包含之前删掉的 1。只留下这次新删的 3，读者就又会看到 apple。也不能原地修改版本 2 的文件，否则回看版本 2 时就少了 fig。两个任务同时删除不同行时，提交端也要处理这个问题，详见[并发删除](../../versions/conflicts/)。

## 文件与内联

| 存放方式 | 记录形式 | 读者怎样定位 |
|---|---|---|
| `.arrow` | Arrow IPC 文件中的 UInt32 偏移数组 | 从 `_deletions/` 读取文件 |
| `.bin` | Roaring bitmap，用分块压缩的位图表示整数集合 | 从 `_deletions/` 读取文件 |
| `DeletionFile.inline` | 编码后的 Roaring bitmap | 直接读 manifest 中的字节 |

查看上面临时表里的 `_deletions/`，默认写出的文件名形如 `0-2-<id>.arrow`。前两个数依次是 fragment ID 和构造这份删除记录时的读取版本，最后的随机编号区分多次写入。格式也允许显式记录 `DeletionFile.path`，这时按记录的相对路径找文件，不能再从编号猜路径。

如果有一千个 fragment，每个只删一行，首次读取这些删除向量就可能要打开一千个小文件。把小向量[内联到 manifest](../../structure/config/)能省去这些请求，但之后每份继续引用它们的快照清单也会变大。阈值看位图编码后的字节数。

## 整个 fragment 的移除

继续把余下两行删掉。

```python
ds.delete("id IN (10, 30)")
assert ds.count_rows() == 0
assert list(ds.get_fragments()) == []
assert (Path(ds.uri) / "data" / a).exists()
assert lance.dataset(ds.uri, version=1).count_rows() == 4
```

四个位置都不可见时，新 manifest 直接去掉整个 fragment 条目。表仍有 schema 和版本，旧文件也还在。部分删除积累较多时，[文件合并](../../maintenance/compaction/)可以只把存活行写入新文件。两种情况都要等[清理](../../maintenance/cleanup/)确认没有受保护的快照继续引用旧对象，才有机会释放空间。

参见 [Delete 操作](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/delete.rs)、[删除向量的写入与读取](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/deletion.rs#L71-L210)和[删除文件的三种位置](https://github.com/lance-format/lance/blob/v15.0.0/protos/fragment_metadata.proto#L289-L353)。
