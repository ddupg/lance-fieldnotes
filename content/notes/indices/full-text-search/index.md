---
title: 全文索引
description: Lance 全文索引的文件布局、查询过程与格式版本。读完可以理解全文查询如何定位原文、按相关性排序和匹配短语，并区分索引版本与 posting 版本。
weight: 10
---

本文基于 Lance `v15.0.0`。

假设有这样一张表。它只有两列，`id` 是我们自己写入的业务编号，`text` 是要搜索的原文。

| id | text |
|---:|---|
| 0 | `red pear` |
| 1 | `red shared` |
| 2 | `green pear` |
| 3 | `shared shared red` |

搜 `shared`，肉眼就能找到 id 为 1 和 3 的两行。再搜短语 `"red shared"`，只剩 id 为 1 的那行。问题是，**Lance 能不能在读原文之前，就知道这两次该返回谁？** 要回答它，先把最后一行拆开看看。

## 倒排索引

FTS（全文搜索）先用 **tokenizer**（分词器）把文本切成可以查找的 **token**。本例中的 token 就是 `shared`、`red` 这样的单词。这里用了 `simple` tokenizer，关闭了词干提取和停用词过滤，保留 `shared` 的拼写。建索引时开启 `with_position=True`，会记下 token 每次出现的位置，从 0 开始。

| 业务 id 3 的原文 | 位置 0 | 位置 1 | 位置 2 |
|---|---|---|---|
| `shared shared red` | `shared` | `shared` | `red` |

按行读，得到的是“这篇文档有哪些 token”。把四篇文档按 token 重新整理，就能反过来查“这个 token 在哪些文档里”。这就是**倒排索引**。下表每行是一条 **posting**，记录一个 token 在一篇文档中的 `freq`（出现次数）和 `positions`（出现位置）。表中用业务 `id` 对照原文。Lance 落盘时用 `doc_id`，也就是文档在当前 partition 内从 0 开始的编号。

| `token` | 文档（业务 id） | `freq` | `positions` |
|---|---:|---:|---|
| `shared` | 1 | 1 | `[1]` |
| `shared` | 3 | 2 | `[0, 1]` |
| `red` | 0 | 1 | `[0]` |
| `red` | 1 | 1 | `[0]` |
| `red` | 3 | 1 | `[2]` |
| `pear` | 0 | 1 | `[1]` |
| `pear` | 2 | 1 | `[1]` |
| `green` | 2 | 1 | `[0]` |

顺着 `shared` 看前两行，它命中了两篇文档。id 为 3 的文档写了两次 `shared`，对应一条 posting，`freq` 为 2，`positions` 为 `[0, 1]`。Lance 把同一 partition 内一个 token 的所有 posting 收在一份 **posting list**（倒排列表）里。

## 索引文件布局

Lance 把这张表的原文放在 `data/` 下，全文索引的文件放在 `_indices/` 下。先看索引目录。

```text
notes.lance/_indices/<UUID>/
├── metadata.lance        分词设置、posting 格式和 partition 列表 [0, 1]
├── part_0_tokens.lance   partition 0 的词典
├── part_0_invert.lance   partition 0 的 posting lists
├── part_0_docs.lance     partition 0 的文档表
├── part_1_tokens.lance   partition 1 的词典
├── part_1_invert.lance   partition 1 的 posting lists
└── part_1_docs.lance     partition 1 的文档表
```

`metadata.lance` 列出了两个 partition。每个 partition 收录一批文档，有自己的词典、posting lists 和文档表。文件名开头的 `part_0` 或 `part_1` 把属于同一批文档的三个文件串起来。

本例中，partition 0 收录 id 为 0、1 的两行，partition 1 收录 id 为 2、3 的两行。建索引时，工作线程分批处理文本，在内存中积累词典和 posting，达到内存预算就写出一个 partition。因此，一个 partition 可以收录多个 fragment 里的行，同一个 token 也可以出现在多个 partition 里。

## 词典、倒排列表与文档表

先看表中的后两行，也就是 `green pear` 和 `shared shared red` 两篇文档。`token_id` 是 token 在当前 partition 里的编号。图中展示了解码后的词典和 posting lists，以及用于定位原文的文档表。

![partition 1 的三个文件。词典为 shared 查出 token_id=2，posting list 给出 doc_id=1，文档表据此找到业务 id 为 3 的行。](partition-layout.excalidraw.svg)

**词典** 查 `shared` 得到 `token_id=2`，查 `red` 得到 `token_id=3`。实际文件 `part_1_tokens.lance` 用 FST（有限状态转换器）把这份映射编码成字节。早期的 Arrow 词典直接存 `_token` 和 `_token_id` 两列。词典格式记录在 `metadata.lance` 的 `token_set_format` 中。

**Posting list** 用 `token_id=2` 作行下标，读 `part_1_invert.lance` 的第三行，就找到了 `shared` 的 posting list。它命中 `doc_id=1` 这篇文档，`freq=2` 表示出现了两次，`positions=[0, 1]` 表示这两次分别出现在第一个和第二个 token 的位置。

**文档表** 图里的 `doc_id` 是 `part_1_docs.lance` 的行下标。用 `doc_id=1` 读第二行，得到 `_rowid=4294967297` 和 `_num_tokens=3`。用 `_rowid` 取回业务 id 为 3 的原文。`_num_tokens` 表示这篇文档分出了三个 token。

为什么行号是这么大的数？这张表的原文存在两个 fragment 里，前两行在 fragment 0，后两行在 fragment 1。它用物理行地址作为行号，高 32 位是 fragment 编号，低 32 位是该 fragment 内的行偏移。所以 `4294967297 = 1 × 2³² + 1`，指向 fragment 1 的第二行。如果表启用了稳定行号，`_rowid` 可以在数据搬动后保持原值。

## 跨 partition 查询

只查 partition 1 会漏掉业务 id 1。查询文本先经过与建索引一致的处理，得到查询 token，再去两个 partition 的词典里查找。

![查询 shared 同时查两个 partition。两边均命中各自的 doc_id=1，再通过文档表找到业务 id 为 1 和 3 的行。](shared-lookup.excalidraw.svg)

图里的两个 `doc_id=1` 各自指向所在 partition 的第二篇文档。`token_id` 也只在所在的 partition 内使用。本例中，`shared` 在两个 partition 的 `token_id` 都是 2，`red` 在 partition 0 的 `token_id` 是 0，在 partition 1 是 3。图中的箭头表示数据之间的引用关系，执行时可以并行搜索、复用缓存。查询需要原文或业务列时，再按命中行号取回对应列。

同一个例子里，三种查询用到的 posting 信息不同。

| 在 `text` 中查什么 | 命中的业务 id | 索引用了什么信息 |
|---|---|---|
| 单个 token `shared` | 3、1，按相关性降序 | 读取 posting list，再用 `freq`、文档长度和四篇文档的 token 统计打分 |
| 两个 token `red AND shared` | 3、1 | 在各 partition 内对两份 posting list 取文档交集 |
| 相邻且有序的短语 `"red shared"` | 1 | 在交集里核对 `positions`。id 1 的 `red` 在 0，`shared` 在 1。id 3 的 `red` 在 2，后面已经没有 `shared` |

单个 token 查询用的评分方法叫 **BM25**。这张表共 4 篇文档、9 个 token，平均每篇 2.25 个 token，`shared` 出现在其中 2 篇。两篇文档里，`shared` 的稀有程度相同。id 3 的 `freq` 为 2、文档长度为 3，得 **0.871385**。id 1 的 `freq` 为 1、文档长度为 2，得 **0.726154**。短语查询需要 `positions`，建索引时用 `with_position` 保存这项信息。

## 倒排列表的分块

前面用 `shared` 的 `token_id=2` 找到了 `part_1_invert.lance` 的第三行。这一行的 `_posting` 存着 `shared` 的 posting list。

`_posting` 的类型是 `List<LargeBinary>`。Lance 把一组 posting 放在一个 **posting block** 里，每个 `LargeBinary` 存的是一个 posting block 编码后的字节串。

每行的 `_length` 记录整个 posting list 有多少条，文件元数据里的 `posting_block_size` 规定一个 posting block 能装多少条。假设 `shared` 的 posting list 增长到 259 条，按 128 条来分。装满 128 条的是 **full block**，最后不足 128 条的是 **tail block**。

![在同一个 partition 里，竖着是不同 token。沿 shared 这一行横向展开，259 条 posting 分成两个 128 条的 full block 和一个 3 条的 tail block。下方展示四行表中 shared 的一条 posting 及其编码后的六个字节。](posting-block-encoding.excalidraw.svg)

读取时，259 除以 128，商是 2，余数是 3，对应两个 full block 和一个装 3 条的 tail block。

### Posting 编码

Posting 编码把一个 posting block 里各条 posting 的 `doc_id` 和 `freq` 写成紧凑的字节串，减少索引占用的空间和查询要读的数据量。查询时再将需要的 posting block 解码，恢复每条 posting 的 `doc_id` 和 `freq`。

同一个 posting block 里的 `doc_id` 按从小到大排列，可以先记下第一个 `doc_id`，后面的只存与前一个的差值。比如 `256、259、260`，从 `256` 出发，加 `3` 得到 `259`，再加 `1` 就能得到 `260`。这组数字在 full block 和 tail block 里的写法不同。

- **full block 用 bit packing（按位压缩）**。同一个 full block 里的差值使用相同的位宽。如果最大的差值是 `3`，那么 `3` 和 `1` 都只需 `2` 位，存放时可以把这些位接起来。`freq` 单独选位宽。固定数量的等宽整数可以批量解码。
- **V2 的 tail block 用 `varint`（变长整数）**。先写第一个 `doc_id` 和后续差值，再逐个写 `freq`。每个字节用低 7 位存数值的一部分，最高位标记这个数还有没有下一个字节。差值 `3` 和 `1` 分别写成 `03` 和 `01`，更大的数可以用多个字节。

回到开头的四行表。`shared` 在 partition 1 只有一条 posting `(doc_id=1, freq=2)`，因此 `_posting` 里只有一个 tail block。它的六个字节是 `8e fe 66 3f | 01 | 02`，依次是 **block max score**、`doc_id=1` 和 `freq=2`。前 4 字节是在建索引时算出的最高分，用来辅助判断能否跳过这个 posting block。`positions` 的 `[0, 1]` 存在另一列。

### Posting 格式 V1、V2、V3

上面六个字节用的是 V2。继续用同一条 posting `(doc_id=1, freq=2)` 对照三个版本，表中的字节数只算 `doc_id` 和 `freq`。

| posting 格式 | 每个 full block 的文档数 | tail block 中的 `doc_id` 和 `freq` | `positions` 的存储方式 |
|---|---:|---|---|
| V1 | 128 | 两者各用固定 32 位。`(1, 2)` 的数据部分共 8 字节 | 按文档分别压缩和保存 |
| V2 | 128 | `doc_id` 用差值，两者都用变长整数。`(1, 2)` 只需 `01 02` | 同一 token 的多个文档共享位置流，另存每个 posting block 对应的位置偏移 |
| V3 | 128 或 256 | tail block 沿用差值和变长整数编码 | 同样支持共享位置流 |

V2 和 V3 都支持 128 条的 full block，也都用 `varint_delta_v1` 编码 tail block。普通文本采用默认的 `posting_block_size=128` 时，新索引默认写 V2。设为 256 时会写 V3，读取端用单独存储的信息判断能否跳过一个 posting block，因此省去了前面看到的 4 字节 block max score。`code` tokenizer 也要求 V3，即便 `posting_block_size` 仍是 128。

## 索引版本与 posting 版本

本例索引的 `index_version` 和 `posting_format_version` 都是 2。前者描述索引的整体布局，后者描述 posting 的存储格式。

| 位置 | 本例中的值 | 用途 |
|---|---|---|
| 表的 manifest（快照清单）中的索引条目 | `index_version = 2` | 判断读取端是否支持这份索引的整体布局 |
| 同一条目的 FTS 详情 | `posting_format_version = 2` | 让查询规划器根据 posting 格式选择执行路径 |
| `metadata.lance` 和 `part_1_invert.lance` 的文件元数据 | `format_version = 2` | 打开索引和读取 posting 文件时识别格式 |

两个版本号可以不同。以列表元素为文档时，索引布局需要记录元素在行内的位置，因此 `index_version` 为 3，posting 仍然可以用 V2。早期按行建的索引如果使用 Arrow 词典，搭配 V1 或 V2 的 posting 时，`index_version` 为 0。

### 版本兼容性

- **索引布局检查。** 读取端先检查 `index_version`，超过支持上限的索引会从可用索引中排除。
- **旧 manifest。** 如果 FTS 详情里缺少 `posting_format_version`，Lance 会按旧约定补值。`index_version` 为 0 或 1 时补 V1，为 2 时补 V2，为 3 时补 V3。
- **旧文件。** 读取端优先用文件显式记录的 `format_version`。缺少该字段时，`posting_block_size=256` 对应 V3。容量为 128 时，只要文件带有位置布局、位置编码或变长 tail block 的标记，就按 V2 识别，否则按 V1。缺少 `posting_block_size` 时按 128 处理。
