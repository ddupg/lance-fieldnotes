---
title: 表配置与兼容性
description: 对照业务元数据和表配置，观察同一次删除怎样改变存储方式，理解读写端分别要检查哪些功能标记。
weight: 50
---

本文基于 Lance `v15.0.0`。

要给水果表记两件事。第一件是「这批分数来自模型 A」，第二件是「很短的删除向量直接放进 manifest」。前者供人查阅，后者会改变下一次写入的文件布局。它们都能表示成键值对，应该存到不同位置。

## 元数据与配置

| 位置 | 适合记录什么 | Python 写入入口 |
|---|---|---|
| `Manifest.table_metadata` | 整张表的业务说明，如来源批次 | `update_metadata` |
| `Manifest.schema_metadata` | 随 Arrow schema 传递的说明 | `update_schema_metadata` |
| `Field.metadata` | 某一列的单位、扩展类型或编码选项 | `update_field_metadata` |
| `Manifest.config` | 写入、文件合并和清理等操作使用的表级配置 | `update_config` |

表级配置的键和值都是字符串。`lance.` 前缀留给 Lance，应用自己的键可以带应用名前缀。配置变更也要提交，每个版本可以有不同的值。

沿用[示例表](../layout/#example)，分别给表、schema 和 `score` 写一句说明。把结果交给一个只接收 Arrow 表的程序，哪些说明会跟着数据过去？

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

## 一次删除

再给两张临时表执行同一个删除条件。第一张沿用默认配置，第二张允许把编码后不超过 256 字节的删除向量放进 manifest。

```python
for inline in (False, True):
    ds = fresh()
    ds.update_metadata({"demo.model": "A"})
    if inline:
        ds.update_config({"lance.deletions.inline_max_bytes": "256"})
    ds.delete("id = 20")
    deletion = ds.get_fragment(0).metadata.deletion_file
    files = list((Path(ds.uri) / "_deletions").glob("*"))
    print(ds.version, ds.metadata, ds.config(), len(files))
    assert (deletion.inline is not None) == inline
    assert len(files) == (0 if inline else 1)
    assert ds.count_rows() == 3
    assert lance.dataset(ds.uri, version=1).metadata == {}
```

| 表 | 删除后的版本 | 独立删除文件 | 原因 |
|---|---:|---:|---|
| 默认 | 3 | 1 | 建表、设置元数据、删除 |
| 允许内联 | 4 | 0 | 多一次配置提交，删除向量足够小 |

这里的 256 是字节数。换成一份更大的[删除向量](../../io/delete/)，即使配置相同，也可能写出独立文件。检查当前快照时，直接看 `deletion_file.inline` 比数目录里的文件更可靠，因为旧快照的删除文件可能还在目录里。

## 配置与已有数据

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

## 功能标记

manifest 用两组位标记声明能力要求。`reader_feature_flags` 约束读者，`writer_feature_flags` 约束写者。一位对应一项能力，可以同时开启多位。读者可以忽略不认识的普通配置键，但遇到自己无法处理的必需读取标记时，必须拒绝读取。

| 本例涉及的能力 | 位值 | 要求 | 忽略后的影响 |
|---|---:|---|---|
| 表配置 | `1 << 3` | 写 | 下次提交可能丢失或违反配置 |
| 有删除记录 | `1 << 0` | 读、写 | 已删除行可能重新出现 |
| 内联删除向量 | `1 << 19` | 读、写 | 读者可能去找不存在的删除文件 |

把上图对应到这三位。蓝色的内联上限只出现在版本 3、4，要求写者理解表配置。版本 4 到 6 都有删除记录，其中只有绿色的两行要求读写端支持内联向量。

假设某个旧读者支持独立删除文件，却不认识内联向量，其他能力都兼容。它能读版本 3，必须拒绝版本 4 和 5，到版本 6 又能读取。一个写入端若不认识表配置，即使能读版本 3，也不能据此继续写。还有些标记会保留到后续版本，例如启用[不可复用字段编号](../schema/)后，写者必须一直维护分配记录。

## 版本的含义

本系列用 SDK `15.0.0` 写出的第一张默认表，`ds.version` 是 1，`ds.data_storage_version` 是 `2.2`，manifest 路径采用 [V2 命名](../../versions/commit/#paths)。分别对应软件发布、表快照、数据文件格式和文件命名。判断旧客户端能否打开某个快照，要同时核对功能标记和实际引用的文件格式。允许混用 V2 文件小版本的表还要逐文件检查版本号。

参见 [Python 元数据与配置更新](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L1336-L1492)、[配置规范](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/table_config.md)、[功能标记表](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/versioning.md)和[提交时设置标记的代码](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/feature_flags.rs#L422-L507)。
