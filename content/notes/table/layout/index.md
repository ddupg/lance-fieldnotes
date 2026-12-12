---
title: 表快照的存储结构
description: 从加列和删除留下的文件还原三个快照，解析 manifest 文件尾，按字段编号和行偏移拼回一行数据，再看 Fragment Metadata Tree 提案如何减少重复元数据。
weight: 10
---

本文基于 Lance `v15.0.0`。

一张四行的水果表，先根据分数加一列 `passed`，再删掉 apple。两份数据文件都还有四行，打开表却只能读到三行。要解释这个结果，可以从三个地方入手。

| 要查的内容 | 入口 | 在这张表里看到的结果 |
|---|---|---|
| 读哪一版 | [表目录](#layout)中的 `_versions/` | 三次写入留下三份快照清单（manifest） |
| 这一版包含哪些数据 | [Manifest](#manifest) | 版本 3 包含一个行分组（fragment），其中三行可见 |
| 一行的值存在哪里 | [Fragment](#fragments) 的文件列表 | 原来的三列和新增列分开存，按相同的行偏移对齐 |

Python 中的 `LanceDataset` 对应选定了一个版本的表。这个版本下读到的表状态叫**快照**。

## 示例表 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖。包名是 `pylance`，导入名是 `lance`。下面的 `fresh()` 每次都在临时目录里建一张新表。保留 `root` 到实验结束，运行这段后可以任选一节试验。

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
```

## 表目录与快照 {#layout}

### 初始目录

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

这里有三个容易混淆的数字。表的第一个版本是 **1**。默认的 V2 命名把版本号从 `2^64 - 1` 中减掉，得到上面那串长数字。事务文件名里的 **0** 则表示建表时还没有前一个版本。可选的 `latest_version_hint.json` 帮助查找最新版本。判断某一版是否存在，要看这个版本实际发布的 manifest。

### 三个快照

先给每行算出是否及格，再删掉 apple。初始的四行都在 fragment 0。新增列也属于这一组行，删除时只需在这一组里记下要跳过的物理位置。这些位置的集合叫**删除向量**，偏移从 0 开始。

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

### 其他目录

| 目录 | 哪一步会用到 |
|---|---|
| `_deletions/` | 删除向量存到独立文件时，记录跳过哪些行 |
| `_indices/` | 索引保存可供查询的数据结构 |
| `_refs/`、`tree/` | 标签和分支记录引用、保存分支自己的表 |
| `_blobs/` | Blob v2 可在这里独立存放由表管理的大对象 |

这些目录按需出现。有些数据文件还可以放在表目录之外。判断一个文件是否属于当前快照，依据是 manifest 中的引用。

源码与规范见[目录布局](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/layout.md)和 [Python 写表入口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L5817-L5852)。

## Manifest {#manifest}

本例的第三次提交做了什么？删除 `id = 20`。第三次提交之后能读到哪些行和列？答案还要包括前一次增加的 `passed`。Lance 把前一种信息记在 transaction（事务）里，后一种信息记在 manifest 里。

### 快照内容

从版本 3 的 manifest 出发，可以还原下面这份简表。为突出字段间的关系，文件名仍用 A、B 代替，删除向量里的偏移 1 是读对应文件后才知道的。

| 入口 | 本例中的含义 |
|---|---|
| `version`、`timestamp` | 第 3 版及提交时间 |
| `fields` | `id`、`text`、`score`、`passed`，以及各自的编号和类型 |
| `fragments[0].files` | A 提供前三列，B 提供 `passed` |
| `fragments[0].physical_rows` | 文件里有 4 个位置 |
| `fragments[0].deletion_file` | 指向一份记录了 1 个删除位置的文件 |
| `index_section` | 本例没建索引。有索引时按偏移读索引元数据 |
| `transaction_file`、`transaction_section` | 可通过外部文件名、文件内偏移找到提交记录 |

快照里的文件引用已经反映了之前的加列操作。即使直接打开版本 3，也不用先从版本 1 的事务开始重放。另一面是，哪怕只追加一行，普通布局也要在新 manifest 中描述继续使用的所有 fragment。大量小 fragment 会增加每次提交和打开表时处理的元数据量。文末的 [Fragment Metadata Tree 提案](#tree)试图减少这些重复记录。

### 文件尾 {#footer}

一份 `.manifest` 文件里除了 Protobuf 编码的 `Manifest` 消息，还可以有索引区和事务区。Protobuf 是一种把带编号的字段编码成字节的格式。读者先找文件尾最后 16 字节，再按其中的偏移回到消息开头。

![可选的索引区和事务区位于消息之前，文件尾的偏移指向长度前缀，紧接着是 Manifest 消息。](footer.excalidraw.svg)

图中箭头落在 **4 字节长度前缀**上。长度只计算消息本身，不含前缀和文件尾。文件尾依次存放 8 字节偏移、两个 2 字节格式版本号和 4 字节标识 `LANC`。

用[本页定义的 `fresh()`](#example) 单独建一张只有版本 1 的表，便能直接选中目录里唯一的 manifest。这里用 `struct` 按小端序读文件尾，验证它指向的消息边界。

```python
import struct

ds = fresh()
file = next((Path(ds.uri) / "_versions").glob("*.manifest"))
buf = file.read_bytes()
pos, major, minor, magic = struct.unpack_from("<qHH4s", buf, len(buf) - 16)
size, = struct.unpack_from("<I", buf, pos)
assert magic == b"LANC"
assert pos + 4 + size + 16 == len(buf)
print(pos, size, len(buf))
```

一次本地运行得到 `221 271 512`。从位置 221 读 4 字节长度，接着取 271 字节消息，最后 16 字节恰好到 512。随机文件名、时间戳和写入选项都可能影响尺寸。SDK 可以先取文件尾的一段，消息超出这一段时再补读。

### 三种编号

| 字段 | 用途 |
|---|---|
| `version` | 选定分支上的哪一次快照 |
| `max_fragment_id` | 这一历史中已经分配或预留到的最大 fragment ID，删除 fragment 不会让它回退 |
| `next_row_id` | 启用稳定行 ID后，下一次给新行分配 ID 的起点 |

例如单个 fragment 0 的四行表，即使已经有三个版本，`max_fragment_id` 依然可以是 0。提交次数、fragment 个数、行数各自变化。

文件布局可对照 [Manifest 定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/table.proto#L38-L272)、[写入顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/manifest.rs#L252-L310)和[文件尾解析](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/manifest.rs#L68-L166)。

## Fragment 与数据文件 {#fragments}

现在把四行水果拆成两组，第一组是 pear、apple，第二组是 plum、fig。仍然给每行计算 `passed`。这次每组都有自己的原文件和新增列文件，下图重新用 A、B 表示两组的原文件，C、D 表示新增列文件。

### 行与列

一个 **fragment** 负责表中的一组行。在同一个 fragment 中，可以把不同列放进不同的基础数据文件。各文件按相同的物理行顺序排列，行偏移从 0 开始。

![两个 fragment 各有两行，原文件 A、B 存三列，新增文件 C、D 各存两个 passed 值。](grid.excalidraw.svg)

读 plum 时先找到 fragment 1 的偏移 0。文件 B 的这个位置给出 `(30, plum, 80)`，文件 D 的同一位置给出 `True`。拼接时不必在 D 里再存一份 `id`。如果把 D 中的两个值调换，文件长度仍然正确，但两种水果的结果都会错。

### 字段映射

让每个初始文件最多装两行。打印加列后每个 fragment 的文件映射，再单独读第二组的 `passed`。

```python
ds = fresh(max_rows_per_file=2, max_rows_per_group=2)
ds.add_columns({"passed": "score >= 60"})
for fragment in ds.get_fragments():
    meta = fragment.metadata
    print(fragment.fragment_id, meta.physical_rows)
    for file in meta.files:
        print(file.fields, file.column_indices)
assert ds.get_fragment(1).to_table(columns=["passed"])["passed"].to_pylist() == [True, False]
```

两个 fragment 都打印出下面两组映射。

| 文件 | `fields` | `column_indices` |
|---|---|---|
| 原文件 A 或 B | `[0, 1, 2]` | `[0, 1, 2]` |
| 新文件 C 或 D | `[3]` | `[0]` |

`fields` 记录表里的**字段编号**，`column_indices` 记录当前文件内部的**物理列编号**。在本例的 V2 数据文件中，两个数组按位置配对。`passed` 在表里是字段 3，在文件 D 里却是唯一一列，应该读第 0 列。只读 `passed` 时，原来的三列不必参与取值。

### 嵌套字段

把 `text` 和 `score` 包进一个名为 `info` 的 struct。现在表面上只有 `id` 和 `info` 两列，schema 却有四个字段，依次是 `id`、`info`、`info.text` 和 `info.score`，编号 0 到 3。父字段 `info` 需不需要自己占一个物理列，取决于数据文件格式。

下面用同一份输入写出三个版本的文件。每次写到新的表目录，三张表的快照版本都是 1。

```python
info = pa.StructArray.from_arrays(
    [base["text"].combine_chunks(), base["score"].combine_chunks()],
    names=["text", "score"],
)
nested = pa.table({"id": base["id"], "info": info})
folder = Path(tempfile.mkdtemp(dir=root.name))
for fmt in ("2.0", "2.1", "2.2"):
    table = lance.write_dataset(nested, folder / f"fruit-{fmt}.lance",
                                data_storage_version=fmt)
    data_file = table.get_fragment(0).metadata.files[0]
    print(fmt, data_file.fields, data_file.column_indices)
    assert table.version == 1
    assert table.to_table().to_pylist() == nested.to_pylist()
```

| 文件格式 | `fields` | `column_indices` | `info.score` 的物理列编号 |
|---|---|---|---:|
| 2.0 | `[0, 1, 2, 3]` | `[0, 1, 2, 3]` | 3 |
| 2.1 | `[0, 2, 3]` | `[0, 1, 2]` | 2 |
| 2.2 | `[0, 2, 3]` | `[0, 1, 2]` | 2 |

2.0 给父字段 1 分配了物理列 1。从 2.1 起，这类普通的非打包 struct 把父字段是否为空等结构信息交给子列编码。父字段仍在 schema 里，写出的文件映射却跳过了编号 1。要找 `info.score`，在 `fields` 中找到 3，再读同一位置的 `column_indices`，就得到物理列 2。

这个例子也解释了为什么不能把字段编号当成文件里的列号。即使表的 schema 完全相同，直接去 2.2 文件读物理列 3 也会越界。更早的 V1 数据文件中，`column_indices` 为空，读者要按旧格式的 schema 和字段顺序推导位置。

### 两种负数

- `fields` 中的 `-2` 表示这个位置原来的字段已不再使用。例如列重写把 `score` 交给新文件后，旧文件会留下 `[0, 1, -2]`。其他负数也有保留用途，不能当作用户字段。
- `column_indices` 中的 `-1` 表示该字段没有独立物理列。[格式说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/index.md#data-files)用这个占位符描述 2.1 以后的非叶子字段。上面的实验展示了另一种表示，当前写入器直接省掉普通 struct 的父字段映射。不能只靠统计 `-1` 的个数推断有多少层嵌套。

上面找不到 `info` 的独立物理列，读者仍能从它的子列还原整个 struct。换成可空的普通字符串字段 `note`，如果某个旧 fragment 完全没有提供它的数据文件，按表格式这组行的 `note` 都读作 `NULL`。若 manifest 已登记文件路径，实际对象却丢失，读取该列时会报错。

### 物理行数

`physical_rows` 包括已经标记删除的位置。回到两组水果的例子。如果删掉 plum，文件 B、D 仍保留两个位置，fig 仍在偏移 1。读取时应用删除向量即可。实验性的 Data Overlay 只存某些位置的新值，要先用覆盖位图把物理偏移换算成补丁里的位置，才能读出正确的值。

参见 [DataFile 的字段约定](https://github.com/lance-format/lance/blob/v15.0.0/protos/fragment_metadata.proto#L103-L174)、[写入时保存字段映射](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/write/file.rs#L298-L317)和 [2.1 以后的物理列遍历](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader/structural.rs#L190-L213)。

## Fragment Metadata Tree 提案 {#tree}

**Fragment Metadata Tree 仍是格式提案。** 这一版已定义元数据结构，但[读写能力测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/feature_flags.rs#L1236-L1244)明确拒绝这种布局。下面推演提案里的快照，不能用这一版的 SDK 创建这样的表。

### 平铺清单

普通表在每个版本的 manifest 里列出全部 fragment。假设表有 10 万个 fragment，给其中一个挂上删除文件，其余 99,999 个的描述也会出现在新清单里。数据文件已经可以跨版本复用，重复写的这部分是**文件路径、列映射、行数等元数据**。

提案把这些记录按 fragment ID 排进一棵树。树中对象一旦写好就不再修改。若这次变更很小，新版 manifest 可以引用原来的树根，附上变更就能提交。读者要把两者合起来看。

### 叶子与行

假设版本 1 刚写完两组水果，还没有加列。树根 R 直接指向两片叶子 A、B，分别描述数据文件 A0、B0。这里用字母区分元数据和实际存放水果的文件。

| 叶子 | 路由下界 `min_key` | 叶子里的一条记录 | 对应数据文件中的业务 id |
|---|---:|---|---|
| A | 0 | fragment 0，文件 A0，物理行数 2 | 10、20 |
| B | 1 | fragment 1，文件 B0，物理行数 2 | 30、40 |

![树根 R 按 fragment ID 找到叶子 A 或 B，叶子记录指向数据文件 A0 或 B0。](tree.excalidraw.svg)

图里从上到下有两次查找。第一次找到描述 fragment 的记录，第二次根据记录里的文件路径去取水果数据。

叶子也是 Lance 文件，**一行描述一个 fragment**。pear 和 apple 的两行数据都在 A0 里，叶子 A 只存一条记录。最后一列是为了方便对照，树不会用业务 `id` 查水果。

查 fragment 0 时，选下界不超过 0 的最右一个子节点，得到 A。B 的范围从 1 一直到 `2^32` 之前，哪怕现在只存了 fragment 1，也能确定将来 fragment 2 走哪条路径。更大的树会在根和叶子之间增加中间节点，逐层用相同的规则选择。

| 对象 | 提案中的存放位置 | 内容 |
|---|---|---|
| 根 | manifest 内，或 `_bt/root/{uuid}.root` | 子节点列表、暂存的变更、下一个序号 |
| 中间节点 | `_bt/node/{uuid}.node` | 子节点列表、这个范围内暂存的变更 |
| 叶子 | `_bt/leaf/{uuid}.lance` | 按 fragment ID 递增排列的完整记录 |

### 两次删除

假设建表时的动作 1、2 已写入叶子，根 R 是外部对象。接下来两个版本都复用 R。

| 版本 | 新动作 | manifest 的 `mutations_since_root` | fragment 0 的最终状态 |
|---|---|---|---|
| 1 | 已写入叶子 | 空 | pear、apple 都可见 |
| 2 | 3 · `add_deletion_file`，删除偏移 1 的 apple | `[3]` | 只剩 pear 可见 |
| 3 | 4 · `remove_fragment`，删除 pear 后移除整个 fragment 0 | `[3, 4]` | 记录已移除 |

版本 3 仍然带着动作 3。因为它和版本 2 指向同一份 R，**每份 manifest 都要记全相对 R 的变更**。打开版本 3 无需回头读版本 2。若改为把根直接写入 manifest，根本身就要包含完整状态，`mutations_since_root` 必须为空。

一般情况下，沿途的根和中间节点还可能在 `buffer` 中存着变更。读者收集路径上和 manifest 里针对这个 fragment 的动作，按 `action_sequence` 从小到大应用到叶子记录上。叶子里还没有记录时，也可以从空状态开始执行新增动作。这个序号给树中的动作排序，同一表版本可以有多个动作。

### 行数变化

如果统计总行数也要读完所有叶子，查一张大表的成本仍然很高。父节点为每棵子树记录汇总值，每条动作同时记录三个差值。

| 状态或动作 | fragment 数 | 物理行数 | 可见行数 |
|---|---:|---:|---:|
| 根 R 下两片叶子合计 | 2 | 4 | 4 |
| 动作 3 的变化 | 0 | 0 | −1 |
| 动作 4 的变化 | −1 | −2 | −1 |
| 版本 3 合计 | 1 | 2 | 2 |

动作 4 从当前快照中扣掉两行物理数据，却只少了一行可见数据，因为 apple 已经在动作 3 中扣过一次。把动作 4 单独加到 R 上，会算出两行物理数据却有三行可见。

变更积累后，可以把它们写进新的叶子。父节点指向叶子的记录中有个 `materialized_through_action_sequence`，表示截至哪个序号的动作已全部计入这片叶子。若新叶子已包含动作 3，上层就不能再保存这条待执行的动作，否则会重复扣减。

### 快照边界

树负责保存已经验证过的 fragment 状态。并发写入是否冲突仍由表事务判断。写入端要先写好新增的树对象，再提交 manifest。只要旧版本还引用 R 和 A，就不能因为版本 3 已经移除了 fragment 0 而直接删除它们。

树布局的 manifest 要设置 `fragment_tree`，清空平铺的 `fragments`，并在读写两组功能标记中设置 `FLAG_FRAGMENT_TREE`（4096）。忽略这个标记的读者会把一张仍有 plum 和 fig 的表看成空表。这也是读写端必须检查格式能力的原因。

可对照 [FragmentTree 和 FragmentAction 定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/fragment_metadata.proto#L367-L470)、[manifest 的两种布局](https://github.com/lance-format/lance/blob/v15.0.0/protos/table.proto#L41-L51)和[提案中的路由、动作与计数规则](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/fragment_metadata.md#routing)。
