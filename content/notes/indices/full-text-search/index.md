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

## 倒排列表的分块编码

仍看 partition 1 里的 `shared`。这条 posting 是 `(doc_id=1, freq=2)`。`_posting` 这一行只有一个块，包含下面六个字节。`positions` 单独存放。

| 这个块的字节（十六进制） | 表示什么 |
|---|---|
| `8e fe 66 3f` | 块头。按当前 partition 的统计量算出的块内最高分，存成 4 字节浮点数。跨 partition 查询使用整体统计量时，会按查询的打分方式另取上界 |
| `01` | 这块中第一个命中的 `doc_id` 是 1 |
| `02` | 这篇文档中，`shared` 出现 2 次 |

常见 token 的 posting list 可能很长。Lance 按命中文档数把列表分块压缩，查找时能逐块解码。这份索引每满 128 篇为一整块。`shared` 在 partition 1 只命中一篇，所以眼前看到的是不足一块的**尾块**。在这份索引用的 V2 格式里，尾块先存各 `doc_id`，再存对应的 `freq`。第一个编号直接写，后续编号只写与前一个的差。这些数按大小使用不同的字节数，像 1 和 2 都只占一个字节。`positions` 单独解码出 `[0, 1]`，单个 token 查询可以跳过这一步。

## 索引版本与 posting 版本

`v15.0.0` 是本文使用的 **Lance 软件版本**。打开这张表的索引，还有两个值都等于 2 的版本号。要区分它们，沿着打开索引的顺序读。

| 位置 | 本例中的值 | 用途 |
|---|---|---|
| 表的 manifest（快照清单）中的索引条目 | `index_version = 2` | 判断当前读取端是否支持这份索引的整体布局 |
| 同一条目的 FTS 详情 | `posting_format_version = 2` | 让查询规划器根据倒排格式选择执行路径 |
| `metadata.lance` | `token_set_format=fst`、`format_version=2`、`posting_block_size=128` | 打开索引时确定词典格式、posting 格式和块大小 |
| `part_1_invert.lance` | `format_version=2`、`posting_tail_codec=varint_delta_v1` | 按这个 partition 的编码规则解读上一节的六个字节 |

`varint_delta_v1` 是尾块编码的名字，用它的这个 posting 文件是 **V2**。如果回头去 `metadata.lance` 的 `params` JSON 里找版本，会发现里面只有分词与布局设置。创建索引时可以用参数 `format_version` 指定目标，写完后，实际选用的版本记录在独立的 `format_version` 元数据项中。

### 文档粒度与词典格式

如果是在普通文本列上新建索引，Lance 15.0.0 默认写 FST 词典，索引版本跟随选定的 posting 版本，所以这四行文本的索引是 **2 / 2**。索引布局也取决于“什么算一篇文档”。如果索引建在列表元素上，每个元素可以单独作为文档，就要记录它在表行中的位置。读取端必须能把一个命中定位到行内的具体元素，因此这种布局使用索引版本 3。`freq` 和 `positions` 仍然可以按 V2 编码。这个组合就是 **索引版本 3 / posting 版本 2**。

还会遇到另一种组合。对于按行建的旧索引，使用 Arrow 词典且 posting 为 V1 或 V2 时，`InvertedIndex::index_version()` 返回 **0**。因此 **索引版本 0 / posting 版本 2** 也是有意义的。这里的 0 是早期索引布局的兼容编号，posting 编码从 V1 算起。v15 的索引框架先检查索引版本，超出支持上限的索引会从可用索引里排除。

### Posting 格式 V1、V2、V3

假设把 `(doc_id=1, freq=2)` 分别按三个版本写一遍。文档里始终有两个 `shared`，落到文件里的字节却可以不同。

| posting 格式 | 每个整块的文档数 | 尾块中的 `doc_id` 和 `freq` | `positions` 的存储方式 |
|---|---:|---|---|
| V1 | 128 | 两者各用固定 32 位。`(1, 2)` 的数据部分共 8 字节 | 按文档分别压缩和保存 |
| V2 | 128 | `doc_id` 用差值，两者都用变长整数。`(1, 2)` 只需 `01 02` | 同一 token 的多个文档共享位置流，另存块偏移便于定位 |
| V3 | 128 或 256 | 沿用变长差值尾块，另外支持更大的整块布局 | 同样支持共享位置流 |

**看到 128 和 `varint_delta_v1`，仍然分不出是 V2 还是 V3。** 两种版本都允许这个组合。普通文本采用默认的 128 文档块时，新索引默认写 V2。选择 256 文档块时会写 V3，这种块用单独的跳块信息，省去了前面看到的 4 字节分数头。`code` tokenizer 也要求 V3，即便块长仍是 128。

### 旧格式兼容性

**manifest 里缺少 `posting_format_version`** 时，v15 整理索引详情会按旧约定补值。索引版本为 0 或 1 时填 V1，2 时填 V2，3 时填 V3。如果详情已经显式写了 posting 版本，就保留那个值。

**文件里缺少 `format_version`** 时，读取端还能看文件自己的布局。比如旧文件用 128 文档块，且写有共享位置流标记 `shared_stream_v2`，就按 V2 读。更早的文件若没有块长标记，块长取 128。如果也没有共享位置流或变长差值尾块的标记，就按 V1 读。这些是给早期文件准备的兼容规则。回到这张表，文件中明写着 `format_version=2`，读取端直接按 V2 解释那六个字节。
