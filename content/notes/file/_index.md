---
title: File
description: Lance 文件按列组织数据，每列独立分页。页内的结构编码和压缩方式决定了怎样还原一行，也决定了随机读取时可以跳过多少字节。
weight: 10
no_list: true
---

本系列按 Lance [`v15.0.0`](https://github.com/lance-format/lance/releases/tag/v15.0.0) 核对，示例以文件格式 `2.2` 为主。每篇都从一个独立的 `.lance` 文件出发。只想复现其中一个实验时，先运行该篇开头的准备代码，再从相应的二级标题开始。

一份文件有 4,096 行，每行一个 `id` 和一条向量。只取行号 1,450，应该去读第几页？

![文件里 id 分成两页，vector 分成四页。行号 1450 在两列对应不同页和不同的页内位置。](overview.excalidraw.svg)

图里两列共用一排行号，页的边界却各不相同。`id` 的第 0 页从行号 0 开始，目标在页内位置 1,450。`vector` 的第 1 页从行号 1,024 开始，目标在页内位置 `1450 - 1024 = 426`。知道了页和页内位置，还要看这一页怎样编码，才能算出需要读取的字节。

## 文件组织与读写

- [文件的物理布局](layout/)　拆开一份 719 字节的文件，从[文件尾](layout/#footer)找到列元数据，再沿着[字符串偏移](layout/#lookup)取回三个字节。最后对照[文件版本](layout/#versions)辨认旧文件。
- [列式写入](write/)　把同样的四批输入交给两列，观察[独立分页](write/#pages)和实际写出顺序。调整[列缓存](write/#buffer)与[单批行数](write/#limits)，分辨哪些参数能改变页大小。
- [随机读取](read/)　从一组[乱序和重复行号](read/#rows)恢复请求顺序，量出[范围合并](read/#ranges)多读的字节，再看[缓存](read/#cache)省掉了哪次读取。

## 数据编码

- [嵌套数据的结构编码](nested/)　区分空列表、空值和只有一个空元素的列表。沿着[多层列表的边界](nested/#boundaries)拼回原来的行，比较[结构体](nested/#struct)、[定长向量](nested/#fixed)和 [Map](nested/#map)如何映射到物理列。
- [数据页布局](pages/)　从原始字节解析 [MiniBlock](pages/#miniblock) 的块目录和块头，定位[跨块的列表](pages/#lists)。再看 [FullZip](pages/#fullzip) 怎样直接定位一条宽数据，以及写入器[选择布局](pages/#choice)的依据。
- [列值压缩策略](compression/)　给同一组整数[换个顺序](compression/#integers)，比较压缩后的长度。用[页字典](compression/#dictionary)、[字符串片段](compression/#strings)和[浮点数字节排列](compression/#floats)解释数据分布怎样影响编码效果。

如果手里的是一张表，先从[表快照的存储结构](../table/layout/)找到每列对应的文件。表层决定哪些行和列可见，文件层负责把指定位置的值读出来。
