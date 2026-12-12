---
title: Fragment 与数据文件
description: 拆开两个 fragment 的四个文件，沿着 fields 和 column_indices 找到一列，再按行偏移拼回一条记录。
weight: 30
---

本文基于 Lance `v15.0.0`。

先把四行水果分成两组，再给每行算出 `passed`。如果每组原本就有自己的文件，能否只写新增的那一列？可以，前提是知道新文件里的第一个值应该对齐哪一行。

## 行与列

一个 **fragment** 负责表中的一组行。在同一个 fragment 中，可以把不同列放进不同的基础数据文件。各文件按相同的物理行顺序排列，行偏移从 0 开始。

![两个 fragment 各有两行，原文件 A、B 存三列，新增文件 C、D 各存两个 passed 值。](grid.excalidraw.svg)

读 plum 时先找到 fragment 1 的偏移 0。文件 B 的这个位置给出 `(30, plum, 80)`，文件 D 的同一位置给出 `True`。拼接时不必在 D 里再存一份 `id`。如果把 D 中的两个值调换，文件长度仍然正确，但两种水果的结果都会错。

## 字段映射

沿用[示例表](../layout/#example)，让每个初始文件最多装两行。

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

## 嵌套字段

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

## 两种负数

- `fields` 中的 `-2` 表示这个位置原来的字段已不再使用。例如[列重写](../../updates/rewrite/)把 `score` 交给新文件后，旧文件会留下 `[0, 1, -2]`。其他负数也有保留用途，不能当作用户字段。
- `column_indices` 中的 `-1` 表示该字段没有独立物理列。[格式说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/index.md#data-files)用这个占位符描述 2.1 以后的非叶子字段。上面的实验展示了另一种表示，当前写入器直接省掉普通 struct 的父字段映射。不能只靠统计 `-1` 的个数推断有多少层嵌套。

上面找不到 `info` 的独立物理列，读者仍能从它的子列还原整个 struct。换成可空的普通字符串字段 `note`，如果某个旧 fragment 完全没有提供它的数据文件，按表格式这组行的 `note` 都读作 `NULL`。若 manifest 已登记文件路径，实际对象却丢失，读取该列时会报错。

## 物理行数

`physical_rows` 包括已经标记删除的位置。如果删掉 plum，文件 B、D 仍保留两个位置，fig 仍在偏移 1。读取时应用[删除向量](../../io/delete/)即可。对少数位置写入的 [Data Overlay](../../updates/data-overlay/) 另有覆盖位图，不能按基础文件的方式直接拼接。

接下来沿着[字段编号](../schema/)观察改名和改类型。参见 [DataFile 的字段约定](https://github.com/lance-format/lance/blob/v15.0.0/protos/fragment_metadata.proto#L103-L174)、[写入时保存字段映射](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/write/file.rs#L298-L317)和 [2.1 以后的物理列遍历](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader/structural.rs#L190-L213)。
