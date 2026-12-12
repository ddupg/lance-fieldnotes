---
title: Table
description: 从一张四行表出发，沿着 manifest 找到数据，观察写入、更新、并发提交和清理怎样改变一张 Lance 表。
weight: 20
---

本系列按 Lance [`v15.0.0`](https://github.com/lance-format/lance/releases/tag/v15.0.0) 核对。

水果表有四行、三列。加一列 `passed`，再删掉 apple，磁盘上的两份数据文件都还有四行。打开最新版本，看到的却是三行、四列。

![版本 3 的 manifest 记录 fragment 0 的原文件 A、新增列文件 B 和删除向量，最终读取三行四列。](overview.excalidraw.svg)

沿图中的箭头，先选版本，再看这份快照清单（manifest）记下了哪些行和列。图里的四行属于同一个 fragment，读者按位置拼起 A 和 B，跳过 apple 所在的偏移 1。**表格式决定了这些文件怎样共同构成一张表。**

## 阅读路线

- **从文件读出一张表**　从[表目录与快照](structure/layout/)开始，拆开 [manifest](structure/manifest/) 和 [fragment](structure/fragments/)，再看[扫描与随机读取](io/read/)如何找到一行。
- **把结果写回原表**　先对比[新增一列](updates/backfill/)与[改写已有列](updates/rewrite/)，再看[事务提交](versions/commit/)如何让多份文件同时可见。
- **保留与回收历史**　从[分支和标签](versions/refs/)追踪共享文件，比较[文件合并](maintenance/compaction/)与[版本清理](maintenance/cleanup/)各自改变了什么。

各篇 Python 实验共用[四行水果表](structure/layout/#example)，每次 `fresh()` 都创建独立的临时表。索引如何参与读表见[索引覆盖](io/indices/)，索引文件内部的组织方式单列在 [Indices](../indices/)。
