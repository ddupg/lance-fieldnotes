---
title: 扩展功能
description: 对照大对象存储、流式写入和 fragment 元数据树，区分已实现的读写能力、实验性接口与格式提案。
weight: 60
---

以下三篇都按 Lance `v15.0.0` 核对，可以分别阅读。

| 主题 | 例子 | 这一版的支持范围 |
|---|---|---|
| [Blob v2](blob/) | 同一张表两次读取，外部图片变了 | 文件格式 2.2 起支持，Managed 存储需显式开启 |
| [MemWAL](mem-wal/) | 写入端已经读到 90 分，基础表仍是 50 分 | 实验性，可用 Python 复现 |
| [Fragment Metadata Tree](fragment-metadata/) | 删除一行，下一版沿用整棵树 | 格式提案，读写端均未启用 |
