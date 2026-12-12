---
title: Manifest
description: 解析一份 manifest 文件的尾部，找到快照、索引与事务记录，理解为什么读取一个版本不必回放全部历史。
weight: 20
---

本文基于 Lance `v15.0.0`。

[水果表](../layout/)的版本 3 删掉了 apple。只读这次删除的条件 `id = 20`，还缺一个信息，之前表里有哪些行？Lance 把**一次提交做过的变更**和**提交完成后的表状态**分开记录。前者叫 transaction（事务），后者由这个版本的 manifest 描述。

## 快照内容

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

快照里的文件引用已经反映了之前的加列操作。即使直接打开版本 3，也不用先从版本 1 的事务开始重放。另一面是，哪怕只追加一行，普通布局也要在新 manifest 中描述继续使用的所有 fragment。大量小 fragment 会增加每次提交和打开表时处理的元数据量。[Fragment 元数据树](../../extensions/fragment-metadata/)讨论了这个问题的另一种设计。

## 文件尾

一份 `.manifest` 文件里除了 Protobuf 编码的 `Manifest` 消息，还可以有索引区和事务区。Protobuf 是一种把带编号的字段编码成字节的格式。读者先找文件尾最后 16 字节，再按其中的偏移回到消息开头。

![可选的索引区和事务区位于消息之前，文件尾的偏移指向长度前缀，紧接着是 Manifest 消息。](footer.excalidraw.svg)

图中箭头落在 **4 字节长度前缀**上。长度只计算消息本身，不含前缀和文件尾。文件尾依次存放 8 字节偏移、两个 2 字节格式版本号和 4 字节标识 `LANC`。

沿用[示例表](../layout/#example)，只创建一个版本，保证目录里只有一份 manifest。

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

## 三种编号

| 字段 | 用途 |
|---|---|
| `version` | 选定分支上的哪一次快照 |
| `max_fragment_id` | 这一历史中已经分配或预留到的最大 fragment ID，删除 fragment 不会让它回退 |
| `next_row_id` | 启用[稳定行 ID](../../io/row-id/)后，下一次给新行分配 ID 的起点 |

例如单个 fragment 0 的四行表，即使已经有三个版本，`max_fragment_id` 依然可以是 0。提交次数、fragment 个数、行数各自变化。

继续看 [fragment 与数据文件](../fragments/)。文件布局可对照 [Manifest 定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/table.proto#L38-L272)、[写入顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/manifest.rs#L252-L310)和[文件尾解析](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/io/manifest.rs#L68-L166)。
