---
title: 数据写入语义
description: 比较同一批库存的追加和覆盖，追踪连续删除如何改变快照。用内联删除向量验证表配置的生效时间和旧客户端的兼容条件。
weight: 30
---

本文基于 Lance `v15.0.0`。

水果表里已经有四行。现在收到一批两行的数据，lime 和 kiwi。如果它们是新到货的品种，表里应该有六行。如果这是今天的完整库存，表里应该只剩两行。输入的 Arrow 表完全相同，差别在于新快照应该保留哪些旧 fragment。

Lance 把一组一起存放的行称为 **fragment**。一次提交发布一个新版本，每个版本都有自己的快照清单（manifest）。清单决定读者会看到哪些 fragment，以及每组里应该跳过哪些行。

| 库存变化 | 写入操作 | 新版本的可见行数 |
|---|---|---:|
| 新到 lime 和 kiwi | [追加](#write)新文件，保留原来的四行 | 6 |
| 盘点后只剩 lime 和 kiwi | [覆盖](#overwrite)，只引用本批数据 | 2 |
| 原来的 apple 售罄 | [删除](#delete)，跳过它在文件中的位置 | 3 |

## 库存样本 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖。`base` 是最初的库存，`batch` 是新收到的清单。先在一个 Python 会话里运行下面这段，保留临时目录 `root`。后面每个实验都用 `fresh()` 从原来的四行开始。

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
batch = pa.table({
    "id": [50, 60], "text": ["lime", "kiwi"], "score": [65, 75],
})
root = tempfile.TemporaryDirectory()

def fresh(**options):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, str(path), **options)

def scores(ds):
    rows = ds.to_table(columns=["id", "score"]).to_pylist()
    return sorted((r["id"], r["score"]) for r in rows)

def files(ds):
    return {f.fragment_id: f.metadata.files[0].path for f in ds.get_fragments()}
```

`scores()` 按业务编号 `id` 排序后返回分数，方便对照两份库存。`files()` 按 fragment 编号列出每组第一份文件的路径。本例每组只有一份数据文件，正好可以用它追踪文件的去留。

## 追加与覆盖 {#write}

### 追加

让初始库存每两行写成一个 fragment。先记下这两组的文件名，再把 `batch` 追加进去。

```python
before = fresh(max_rows_per_file=2, max_rows_per_group=2)
after = lance.write_dataset(batch, before.uri, mode="append")
assert (before.version, before.count_rows()) == (1, 4)
assert (after.version, after.count_rows()) == (2, 6)
assert list(files(after)) == [0, 1, 2]
assert all(files(after)[i] == name for i, name in files(before).items())
```

把随机文件名简写成 A、B、C，可以看到新快照复用了原来的两份文件。

| 版本 | fragment 0 | fragment 1 | fragment 2 |
|---|---|---|---|
| 1 | A，pear、apple | B，plum、fig | — |
| 2 | A，pear、apple | B，plum、fig | C，lime、kiwi |

`append` 产生了新的数据文件 C 和新的 manifest。A 和 B 在两份清单里都能找到。即使 B 里还有空间，普通追加也会单独写新文件，已经发布的 B 不再打开续写。

变量 `before` 仍停在原快照，因为调用时传的是路径，追加结果由 `after` 接收。若调用 `before.insert(batch)`，这个 Python 对象会随操作前进到新的版本。两种写法都能用原版本号重新打开历史快照。

### 覆盖 {#overwrite}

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

这次版本 2 的清单里只保留一个新 fragment，编号仍从 2 开始。编号 0 和 1 已经分配过。旧文件还在，版本 1 仍然要用它们。**覆盖决定下一版读什么，版本清理才决定旧文件何时可以回收。**

### 建表与已有表

| `mode` | 路径还没有表 | 路径已经有表 |
|---|---|---|
| `create`，默认 | 建立版本 1 | 报错，避免意外覆盖 |
| `append` | 建表 | 按现有 schema 处理输入，追加新行 |
| `overwrite` | 建表 | 以新输入替换快照中的数据，可以同时替换 schema |

普通追加不按业务 `id` 去重。如果上游把同一批发送两次，lime、kiwi 都会重复。要按键处理已有行和新行，用 `ds.merge_insert("id")`。如果输入只有一列模型得分，需要给现有的四行增加字段，用 `ds.add_columns` 或按键合并新列，以免把四个数当成四条新记录。

### 文件边界 {#files}

一次提交可以包含多个文件，连续多次提交也可能留下许多小文件。回到原来的四行，取消每个文件最多两行的限制，对照「一次写四行」和「分四次写一行」。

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

这几个参数都无法把已经分别提交的四次写入折回一次。可以让多个任务分别写文件再统一提交，减少版本数。若要把已有的小文件合成大文件，可以用 compaction 把存活的行重新写到更少的文件里。

源码入口包括 [Python 写入模式](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L5862-L5886)、[按文件切分输入](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/write/fragments.rs#L735-L775)和[检查文件大小](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/write/fragments.rs#L291-L335)。

## 删除向量 {#delete}

这次在一张独立的表里把四行都放进 fragment 0，再删掉 apple。读者看到的第二行变成 plum，但文件里的第二行仍然是 apple。要让旧版本和新版本共享这份文件，Lance 给新版本的 fragment 记下一组需要跳过的**物理行偏移**，称为删除向量（deletion vector）。

### 一行删除

![删除向量记录偏移 1，读取时跳过 apple，plum 的物理偏移仍为 2，可见行序号变成 1。](delete.excalidraw.svg)

图中左右两端都从 0 开始数。左边以文件里的物理位置为准，右边只数当前快照看得见的行。删除向量里记的是 `1`，也就是 apple 在 fragment 0 里的偏移。它的业务 `id` 是 20，另一个 fragment 的偏移 1 则属于另一条记录。

对比删除前后的文件路径、行数，再按可见位置取第二行。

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

`take([1])` 按可见行序号找第二行。这里所有行都在 fragment 0，返回的物理行地址数值恰好等于文件内偏移。`4 - 1 = 3` 可以从元数据算出，但要确定被跳过的是哪一行，还得知道删除向量的内容。

### 连续删除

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

同一快照中，一个 fragment 最多引用一份删除向量。版本 3 的新向量必须包含之前删掉的 1。只留下这次新删的 3，读者就又会看到 apple。也不能原地修改版本 2 的文件，否则回看版本 2 时就少了 fig。两个任务如果都从版本 1 开始，各自只看见自己删除的位置，后提交的任务也需要把先提交的结果合进来，才能保留两次删除。

### 文件与内联

| 存放方式 | 记录形式 | 读者怎样定位 |
|---|---|---|
| `.arrow` | Arrow IPC 文件中的 UInt32 偏移数组 | 从 `_deletions/` 读取文件 |
| `.bin` | Roaring bitmap，用分块压缩的位图表示整数集合 | 从 `_deletions/` 读取文件 |
| `DeletionFile.inline` | 编码后的 Roaring bitmap | 直接读 manifest 中的字节 |

这张临时表里两次删除都写出了 Arrow IPC 文件。直接读这两份文件，可以核对版本 3 是否保留了第一次删除的位置。

```python
for path in sorted((Path(ds.uri) / "_deletions").glob("*.arrow")):
    offsets = pa.ipc.open_file(path).read_all()["row_id"].to_pylist()
    print(path.name, sorted(offsets))
```

| 文件名（随机部分省略） | `row_id` 升序排列后 | 这一版跳过的水果 |
|---|---|---|
| `0-1-<id>.arrow` | `[1]` | apple |
| `0-2-<id>.arrow` | `[1, 3]` | apple、fig |

这里的 `row_id` 列存的是 fragment 内的物理偏移。再看第二个文件名 `0-2-<id>.arrow`。前两个数依次是 fragment ID 和构造这份删除记录时的读取版本，最后的随机编号区分多次写入。格式也允许显式记录 `DeletionFile.path`，这时按记录的相对路径找文件，不能再从编号猜路径。

如果有一千个 fragment，每个只删一行，首次读取这些删除向量就可能要打开一千个小文件。把小向量[内联到 manifest](#inline)能省去这些请求，但之后每份继续引用它们的快照清单也会变大。阈值看位图编码后的字节数。

### 整个 fragment 的移除

继续把余下两行删掉。

```python
ds.delete("id IN (10, 30)")
assert ds.count_rows() == 0
assert list(ds.get_fragments()) == []
assert (Path(ds.uri) / "data" / a).exists()
assert lance.dataset(ds.uri, version=1).count_rows() == 4
```

四个位置都不可见时，新 manifest 直接去掉整个 fragment 条目。表仍有 schema 和版本，旧文件也还在。部分删除积累较多时，文件合并可以只把存活行写入新文件。两种情况都要等版本清理确认没有受保护的快照继续引用旧对象，才有机会释放空间。

参见 [Delete 操作](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/delete.rs)、[删除向量的写入与读取](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/deletion.rs#L71-L210)和[删除文件的三种位置](https://github.com/lance-format/lance/blob/v15.0.0/protos/fragment_metadata.proto#L289-L353)。

## 表配置与格式兼容性 {#config}

要给水果表记两件事。第一件是「这批分数来自模型 A」，第二件是「很短的删除向量直接放进 manifest」。前者供人查阅，后者会改变下一次写入的文件布局。它们都能表示成键值对，应该存到不同位置。

### 元数据与配置

| 位置 | 适合记录什么 | Python 写入入口 |
|---|---|---|
| `Manifest.table_metadata` | 整张表的业务说明，如来源批次 | `update_metadata` |
| `Manifest.schema_metadata` | 随 Arrow schema 传递的说明 | `update_schema_metadata` |
| `Field.metadata` | 某一列的单位、扩展类型或编码选项 | `update_field_metadata` |
| `Manifest.config` | 写入、文件合并和清理等操作使用的表级配置 | `update_config` |

表级配置的键和值都是字符串。`lance.` 前缀留给 Lance，应用自己的键可以带应用名前缀。配置变更也要提交，每个版本可以有不同的值。

在新建的库存表上，分别给表、schema 和 `score` 写一句说明。把结果交给一个只接收 Arrow 表的程序，哪些说明会跟着数据过去？

```python
info = fresh()
info.update_metadata({"demo.model": "A", "demo.batch": "7"})
info.update_schema_metadata({"demo.schema": "fruit"})
info.update_field_metadata({"score": {"demo.unit": "points"}})
arrow = info.to_table()
assert info.metadata == {"demo.model": "A", "demo.batch": "7"}
assert arrow.schema.metadata[b"demo.schema"] == b"fruit"
assert arrow.schema.field("score").metadata[b"demo.unit"] == b"points"
assert b"demo.model" not in arrow.schema.metadata
```

Arrow 接收方可以从 schema 找到 `demo.schema`，从字段找到分数的单位。要知道哪一个模型给这批水果打了分，还要回到表的 `metadata`。表级配置同样有独立的读取入口 `ds.config()`。

这些更新接口默认只修改传入的键。例如 `info.update_metadata({"demo.model": "B"})` 会留下批次 7。把一个键的值设为 `None` 可删除该键。若传 `replace=True`，就用这次给出的内容替换相应范围的整份映射，未传入的旧键也会消失。

### 内联删除向量 {#inline}

在两张独立的临时表上删除 apple。四行都在 fragment 0，apple 的物理偏移是 1。第一张使用默认配置，第二张允许把编码后不超过 256 字节的删除向量放进 manifest。

```python
for inline in (False, True):
    ds = fresh()
    ds.update_metadata({"demo.model": "A"})
    if inline:
        ds.update_config({"lance.deletions.inline_max_bytes": "256"})
    ds.delete("id = 20")
    deletion = ds.get_fragment(0).metadata.deletion_file
    deletion_files = list((Path(ds.uri) / "_deletions").glob("*"))
    print(ds.version, ds.metadata, ds.config(), len(deletion_files))
    assert (deletion.inline is not None) == inline
    assert len(deletion_files) == (0 if inline else 1)
    assert ds.count_rows() == 3
    assert lance.dataset(ds.uri, version=1).metadata == {}
```

| 表 | 删除后的版本 | 独立删除文件 | 原因 |
|---|---:|---:|---|
| 默认 | 3 | 1 | 建表、设置元数据、删除 |
| 允许内联 | 4 | 0 | 多一次配置提交，删除向量足够小 |

这里的 256 是字节数。换成一份更大的删除向量，即使配置相同，也可能写出独立文件。检查当前快照时，直接看 `deletion_file.inline` 比数目录里的文件更可靠，因为旧快照的删除文件可能还在目录里。

### 配置与已有数据

接着用循环结束时的第二张表。删掉刚才的配置键，版本 4 的内联向量会立刻变成外部文件吗？

```python
before = ds.get_fragment(0).metadata.deletion_file.inline
ds.update_config({"lance.deletions.inline_max_bytes": None})
assert ds.version == 5 and ds.config() == {}
assert ds.get_fragment(0).metadata.deletion_file.inline == before

ds.delete("id = 10")
after = ds.get_fragment(0).metadata.deletion_file
assert ds.version == 6 and after.inline is None
assert after.num_deleted_rows == 2
assert scores(ds) == [(30, 80), (40, 40)]
assert scores(lance.dataset(ds.uri, version=5)) == [(10, 60), (30, 80), (40, 40)]
```

![第二张表的版本 3 只设置内联上限。版本 4 和 5 都在 manifest 中保存偏移 1，版本 6 才写出含偏移 0 和 1 的独立删除文件。](inline.excalidraw.svg)

图中的集合记录物理行偏移，0 是 pear，1 是 apple。看中间两行，版本 5 的内联上限已经清空，绿色的 `{1}` 却和版本 4 完全一样。到版本 6 再删 pear，写入端才需要生成新的删除向量。这一次按默认规则写出独立文件，里面同时记录 apple 和 pear 的位置。**表配置决定接下来怎么写，读者要按当前快照实际引用的内容读。**

### 功能标记 {#flags}

manifest 用两组位标记声明能力要求。`reader_feature_flags` 约束读者，`writer_feature_flags` 约束写者。一位对应一项能力，可以同时开启多位。读者可以忽略不认识的普通配置键，但遇到自己无法处理的必需读取标记时，必须拒绝读取。

| 本例涉及的能力 | 位值 | 要求 | 忽略后的影响 |
|---|---:|---|---|
| 表配置 | `1 << 3` | 写 | 下次提交可能丢失或违反配置 |
| 有删除记录 | `1 << 0` | 读、写 | 已删除行可能重新出现 |
| 内联删除向量 | `1 << 19` | 读、写 | 读者可能去找不存在的删除文件 |

把上图对应到这三位。蓝色的内联上限只出现在版本 3、4，要求写者理解表配置。版本 4 到 6 都有删除记录，其中只有绿色的两行要求读写端支持内联向量。

假设某个旧读者支持独立删除文件，却不认识内联向量，其他能力都兼容。它能读版本 3，必须拒绝版本 4 和 5，到版本 6 又能读取。一个写入端若不认识表配置，即使能读版本 3，也不能据此继续写。还有些标记会保留到后续版本，例如启用不可复用字段编号后，写者必须一直维护分配记录。

### 版本的含义

用 SDK `15.0.0` 调用 `ds = fresh()` 后，`ds.version` 是 1，`ds.data_storage_version` 是 `2.2`，manifest 路径采用 V2 命名。分别对应软件发布、表快照、数据文件格式和文件命名。判断旧客户端能否打开某个快照，要同时核对功能标记和实际引用的文件格式。允许混用 V2 文件小版本的表还要逐文件检查版本号。

参见 [Python 元数据与配置更新](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L1336-L1492)、[配置规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/table_config.md)、[功能标记表](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/versioning.md)和[提交时设置标记的代码](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/feature_flags.rs#L422-L507)。

## 相关操作

- 同一批可能包含新行和旧行时，[按键合并](../updates/#update)可以把插入和更新放在一次提交里。
- 多个任务独立写文件时，[事务提交](../transactions/#commit)决定何时让读者看到这批新文件。
- 删除后要回收空间时，[文件合并与版本清理](../maintenance/#cleanup)分别处理存活行和旧版本引用。
