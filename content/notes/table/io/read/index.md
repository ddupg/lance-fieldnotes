---
title: 扫描与随机读取
description: 从一条过滤查询的执行计划看懂列投影和延迟物化，再用有删除记录的表追踪 take 怎样把行序号换成物理位置。
weight: 30
---

本文基于 Lance `v15.0.0`。

要拿到 apple 和 fig 的名字，有两种常见的输入。一种只有规则「分数低于 60」，还不知道它们在第几行。另一种已经知道要读第 2 和第 4 行。前者要筛选，后者可以按位置取值。即使最后拿到相同的两个字符串，两条路径需要读的列也不同。

## 列投影与过滤

沿用[示例表](../../structure/layout/#example)，暂时不建任何索引。指定输出列的过程称为**投影**。这里投影只有 `text`，过滤条件还依赖 `score`。

```python
ds = fresh()
scan = ds.scanner(columns=["text"], filter="score < 60")
print(scan.explain_plan())
assert sorted(scan.to_table()["text"].to_pylist()) == ["apple", "fig"]
assert ds.take([1, 3], columns=["text"])["text"].to_pylist() == ["apple", "fig"]
```

第一条查询中，`id` 既不参与判断，也不参与输出。`score` 必须读取，但可以在过滤完成后丢掉。第二条查询已经知道位置，连分数也不用比较。

## 延迟物化

这个例子的执行计划包含两层 `LanceRead`。略去路径、类型转换等细节，可把关键部分读成下面三行。执行顺序从下往上。

```text
ProjectionExec    输出 text
  LanceRead       根据 _rowid 读取 text
    LanceRead     读取 score，应用 score < 60，输出 _rowid
```

![先读取四行分数，偏移 1 和 3 满足条件，再按这两个位置取 apple 和 fig。](read.excalidraw.svg)

图中 60 和 80 没有进入下一步。对命中的 50、40，底层还要把 `_rowid` 交给上层，告诉它要去哪里找名字。示例表没有启用[稳定行 ID](../row-id/)，这里的 `_rowid` 就是物理行地址。

把某些列推迟到确定命中行之后再取，叫作**延迟物化**。假设 `text` 换成 1,024 维 float32 向量，每个向量的原始数据占 4 KiB。过滤前有 10 万行，真正命中的只有 100 行，那么需要返回的向量只有 400 KiB。先过滤能避免为大量无关行准备向量。

这笔账算的是值的大小。文件按页编码，读一个位置可能需要取回同一页的其他字节。100 个位置集中在一页和散在 100 页，请求开销就不同。可变长字段、过滤用到的列、是否已有[可用索引](../indices/)都会影响计划。不能从命中 0.1% 直接推断存储读取量也只有 0.1%。

## 按位置读取

`ds.take([1])` 的 1 是当前整张表从 0 开始数的可见行序号。它不表示业务 `id = 1`，也不表示某个筛选结果里的第 2 条。给表做一次[删除](../delete/)，再用同一组序号取值。

```python
ds.delete("id = 20")
rows = ds.take([2, 0, 2, 1], columns=["text", "_rowaddr"])
assert rows["text"].to_pylist() == ["fig", "pear", "fig", "plum"]
assert rows["_rowaddr"].to_pylist() == [3, 0, 3, 2]
```

![依次请求可见行序号 2、0、2、1，物理偏移为 3、0、3、2，返回 fig、pear、fig、plum。](take.excalidraw.svg)

图中第一条和第三条请求都指向 fig。第二条请求的 pear 还在原位，最后一条请求的 plum 则要跳过已经删除的 apple。

`take` 保留输入次序，也保留重复请求。内部可以先把请求按序号排列，顺着 manifest 中的 fragment 找位置，算完后把地址放回各自原来的槽位。一个 fragment 一旦有删除记录，只减去前面几个 fragment 的行数还不够，还要跳过本组已经删除的位置。

## 跨 fragment 定位

把同一张表分到两个文件里，再删掉 apple。此时 fragment 0 还剩 pear，fragment 1 有 plum 和 fig。

```python
split = fresh(max_rows_per_file=2, max_rows_per_group=2)
split.delete("id = 20")
row = split.take([1], columns=["text", "_rowaddr"]).to_pylist()[0]
assert row == {"text": "plum", "_rowaddr": 1 << 32}
```

找序号 1 时，先减去 fragment 0 的 **1 个可见行**，余下 0，指向 fragment 1 的第一个位置。若误减物理行数 2，就会错误地停在 fragment 0。这个新地址的数值是 4,294,967,296，下一篇拆开看[行地址与稳定行 ID](../row-id/)。

源码可对照[扫描时先读取的字段](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/scanner/plan.rs#L401-L452)、[可见行序号到物理地址](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/take/offsets.rs#L13-L70)和[有删除记录时的偏移换算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/deletion.rs#L238-L300)。
