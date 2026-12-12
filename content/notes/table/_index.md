---
title: Table
description: Lance 用快照把分散在不同文件里的行和列组织成一张表。这里记录表的读写、事务、历史版本和存储维护。
weight: 20
no_list: true
---

本系列按 Lance [`v15.0.0`](https://github.com/lance-format/lance/releases/tag/v15.0.0) 核对。每篇自带示例数据和初始化代码。只想复现一个实验时，运行该篇开头的准备代码，再从相应的二级标题开始即可。

水果表有四行、三列。加一列 `passed`，再删掉 apple，磁盘上的两份数据文件都还有四行。打开最新版本，看到的却是三行、四列。

![版本 3 的 manifest 记录 fragment 0 的原文件 A、新增列文件 B 和删除向量，最终读取三行四列。](overview.excalidraw.svg)

沿图中的箭头，先选版本，再看这份快照清单（manifest）记下了哪些行和列。图里的四行属于同一个行分组（fragment）。读取时按位置拼起 A 和 B，跳过 apple 所在的偏移 1，就得到了最新版本的三行。

## 表结构与字段

- [表快照的存储结构](layout/)　从表目录找到并解析 [Manifest 文件尾](layout/#footer)，按 [Fragment 的字段映射](layout/#fragments)拼回一行，再看 [Fragment Metadata Tree 提案](layout/#tree)如何减少重复记录。
- [Schema 演进](schema/)　对照改名和改类型时的[字段编号](schema/#schema)，再给已有行[新增一列并分批回填](schema/#backfill)模型分数。
- [Blob](blob/)　用一列照片演示 Blob v2 如何[按范围读取](blob/#ranges)二进制数据，比较[外部引用和导入副本](blob/#ingest)的生命周期。

## 数据读写

- [数据写入语义](write/)　比较[追加和覆盖](write/#write)各自保留哪些旧数据，观察[删除向量](write/#delete)如何随连续删除而变化，以及[表配置](write/#config)何时生效。
- [数据读取路径](read/)　对照[条件扫描](read/#read)和[按位置随机读取](read/#take)，看查询如何补读[索引未覆盖的行](read/#indices)。
- [行级变更追踪](row-id/)　用[稳定行 ID](row-id/#row-id) 识别地址变动后的同一行，再用[增量读取](row-id/#changes)找出两次训练之间新增、修改和删除的行。
- [数据更新策略](updates/)　选择 [`update` 或 `merge_insert`](updates/#update)，再比较[行重写、列重写](updates/#rewrite)和 [Data Overlay](updates/#data-overlay)。
- [MemWAL（实验性）](mem-wal/)　对照普通扫描和写入端的合并扫描，追踪流式写入的数据何时记入[分片日志](mem-wal/#shards)，何时[合入基础表](mem-wal/#merge)。

## 事务、历史与维护

- [事务提交机制](transactions/)　让两个任务的结果[同时可见](transactions/#commit)，判断发生[并发冲突](transactions/#conflicts)时哪些文件可以复用，哪些需要重算。
- [表版本管理](versions/)　[恢复旧快照](versions/#history)，用[分支和标签](versions/#refs)保留不同评分，追踪[浅克隆](versions/#bases)引用的外部文件。
- [表维护](maintenance/)　追踪[文件合并](maintenance/#compaction)后增加的存储量，判断[版本清理](maintenance/#cleanup)能回收哪些文件，再看[聚簇](maintenance/#clustering)如何影响读取范围。
