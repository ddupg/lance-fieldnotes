---
title: 数据读取路径
description: 用四行水果对照条件扫描和按位置读取，再追踪一条 BTree 查询怎样补读新行、排除旧命中，判断什么时候可能漏掉结果。
weight: 40
---

本文基于 Lance `v15.0.0`。

要取出 apple 和 fig 的名字，手头的信息会决定从哪里读。只知道「分数低于 60」，就得先[按条件找出匹配行](#read)。已知要取第 2 和第 4 行，就可以直接[按位置读取](#take)。如果给分数建好索引后又追加了新行，还得看[索引覆盖了哪些数据](#indices)，补扫没进索引的部分。

## 示例表 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖。在同一个 Python 会话中运行下面的代码。每次调用 `fresh()` 都会新建一张表，实验结束前保留管理临时目录的 `root`。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa

root = tempfile.TemporaryDirectory()
base = pa.table({
    "id": [10, 20, 30, 40],
    "text": ["pear", "apple", "plum", "fig"],
    "score": [60, 50, 80, 40],
})

def fresh(**options):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "fruit.lance"
    return lance.write_dataset(base, path, **options)
```

Lance 每提交一次表变更，都会发布一个新版本。读某个版本时，能看到的表状态叫**快照**。每个快照有一份清单（manifest），列出它包含的行分组（fragment）。一个 fragment 可以有多份数据文件，分别存储不同的列。普通列按组内行偏移对齐。这个例子的四行最初都在 fragment 0。

## 条件扫描 {#read}

### 列投影与过滤

先在没有索引的表上比较两种读法。指定输出列的过程称为**投影**。这里投影只有 `text`，过滤条件还依赖 `score`。

```python
ds = fresh()
scan = ds.scanner(columns=["text"], filter="score < 60")
print(scan.explain_plan())
assert sorted(scan.to_table()["text"].to_pylist()) == ["apple", "fig"]
assert ds.take([1, 3], columns=["text"])["text"].to_pylist() == ["apple", "fig"]
```

`scanner()` 构造扫描计划，`explain_plan()` 显示执行步骤，`to_table()` 执行查询并返回 Arrow 表。第一条查询中，`id` 既不参与判断，也不参与输出。`score` 必须读取，但可以在过滤完成后丢掉。第二条查询已经知道位置，连分数也不用比较。

### 延迟物化

这个例子的执行计划包含两层 `LanceRead`。略去路径、类型转换等细节，可把关键部分读成下面三行。执行顺序从下往上。

```text
ProjectionExec    输出 text
  LanceRead       根据 _rowid 读取 text
    LanceRead     读取 score，应用 score < 60，输出 _rowid
```

![先读取四行分数，偏移 1 和 3 满足条件，再按这两个位置取 apple 和 fig。](read.excalidraw.svg)

图中 60 和 80 没有进入下一步。对命中的 50、40，底层还要把 `_rowid` 交给上层，告诉它要去哪里找名字。在示例表的默认设置下，`_rowid` 等于物理行地址 `_rowaddr`。这里四行全在 fragment 0，地址就是从 0 开始数的行偏移。若启用稳定行 ID，`_rowid` 可以在行搬到其他文件后保持不变，读取时要先解析出当前地址。

把某些列推迟到确定命中行之后再取，叫作**延迟物化**。假设 `text` 换成 1,024 维 float32 向量，每个向量的原始数据占 4 KiB。过滤前有 10 万行，真正命中的只有 100 行，那么需要返回的向量只有 400 KiB。先过滤能避免为大量无关行准备向量。

这笔账算的是值的大小。文件按页编码，读一个位置可能需要取回同一页的其他字节。100 个位置集中在一页和散在 100 页，请求开销就不同。可变长字段、过滤用到的列、是否已有可用索引都会影响计划。不能从命中 0.1% 直接推断存储读取量也只有 0.1%。

## 按位置读取 {#take}

`ds.take([1])` 的 1 是当前整张表从 0 开始数的可见行序号。它不表示业务 `id = 1`，也不表示某个筛选结果里的第 2 条。删掉 apple 后，Lance 在 fragment 0 里用**删除向量**记下要跳过的物理偏移 1，其他行还留在原位。再按可见行序号取数，原来的序号 1 已经指向 plum。

```python
ds = fresh()
ds.delete("id = 20")
rows = ds.take([2, 0, 2, 1], columns=["text", "_rowaddr"])
assert rows["text"].to_pylist() == ["fig", "pear", "fig", "plum"]
assert rows["_rowaddr"].to_pylist() == [3, 0, 3, 2]
```

![依次请求可见行序号 2、0、2、1，物理偏移为 3、0、3、2，返回 fig、pear、fig、plum。](take.excalidraw.svg)

图中第一条和第三条请求都指向 fig。第二条请求的 pear 还在原位，最后一条请求的 plum 则要跳过已经删除的 apple。

`take` 保留输入次序，也保留重复请求。内部可以先把请求按序号排列，顺着 manifest 中的 fragment 找位置，算完后把地址放回各自原来的槽位。一个 fragment 一旦有删除记录，只减去前面几个 fragment 的行数还不够，还要跳过本组已经删除的位置。

### 跨 fragment 定位

把同一张表分到两个文件里，再删掉 apple。此时 fragment 0 还剩 pear，fragment 1 有 plum 和 fig。

```python
split = fresh(max_rows_per_file=2, max_rows_per_group=2)
split.delete("id = 20")
row = split.take([1], columns=["text", "_rowaddr"]).to_pylist()[0]
assert row == {"text": "plum", "_rowaddr": 1 << 32}
```

找序号 1 时，先减去 fragment 0 的 **1 个可见行**，余下 0，指向 fragment 1 的第一个位置。若误减物理行数 2，就会错误地停在 fragment 0。

物理行地址把 fragment ID 放在高 32 位，把组内物理偏移放在低 32 位。plum 在 fragment 1 的偏移 0，地址就是 `(1 << 32) | 0`，即 4,294,967,296。

## 索引覆盖 {#indices}

给 `score` 建好索引时，全表只有 apple 得了 50 分。之后追加一行 lime，也是 50 分。旧的索引文件没有这条新记录。下面用同一个条件 `score = 50` 对比默认查询、全表扫描和只查索引覆盖范围的结果。

### 索引段

Lance 用名字标识一个逻辑索引。索引可以拆成多个独立的**索引段**（segment），每个 segment 有自己的 UUID 和文件，负责一组 fragment。这里建一个名为 `fruit_score` 的 BTree 索引，它能按分数查到候选行。

```python
ds = fresh()
ds.create_scalar_index("score", "BTREE", name="fruit_score")
ds.insert(pa.table({"id": [50], "text": ["lime"], "score": [50]}))

def coverage(ds):
    index = next(i for i in ds.describe_indices() if i.name == "fruit_score")
    return {fid for segment in index.segments for fid in segment.fragment_ids}

assert ds.version == 3
assert [f.fragment_id for f in ds.get_fragments()] == [0, 1]
assert coverage(ds) == {0}
```

| 快照 | 表中的 fragment | `fruit_score` 覆盖的 fragment |
|---|---|---|
| 版本 1，建表 | 0 | 还没有索引 |
| 版本 2，建索引 | 0 | 0 |
| 版本 3，追加 | 0、1 | 0 |

manifest 的 `index_section` 指向索引元数据区。其中每个 `IndexMetadata` 描述一个 segment。`fragment_bitmap` 是一组 fragment ID，告诉读者这个 segment 的覆盖范围。对同一个索引，把各段当前覆盖的 fragment 合在一起，再从表的完整列表里减掉它们，就能找出还需要扫描的部分。

### 一次等值过滤

![对 score 等于 50 的查询，fragment 0 用 BTree 找到 apple，fragment 1 扫描找到 lime。](coverage.excalidraw.svg)

图中两行各有一个命中。索引只回答了 fragment 0 的问题。即使索引对这个等值条件能给出精确结果，fragment 1 的新数据仍要应用相同条件。

```python
def matches(ds, use_index=True):
    result = ds.to_table(columns=["id"], filter="score = 50",
                         use_scalar_index=use_index)
    return sorted(result["id"].to_pylist())

print(ds.scanner(columns=["id"], filter="score = 50").explain_plan())
assert matches(ds) == matches(ds, False) == [20, 50]
```

这次计划中能看到 `ScalarIndexQuery` 使用了 `fruit_score`，上层 `LanceRead` 负责两个 fragment。执行器可以在一个读取节点中处理这两部分，不一定显示两棵独立的计划树。关闭标量索引再算一次，是验证这条查询有没有漏行的直接方法。

如果显式指定 `fast_search=True`，在使用索引的这条查询里会跳过没有覆盖的 fragment。对照默认查询就能看到区别。

```python
fast = ds.to_table(columns=["id"], filter="score = 50", fast_search=True)
assert fast["id"].to_pylist() == [20]
```

lime 仍然在表里，只是这次查询没有去读 fragment 1。需要完整结果时，要把这个选项和索引覆盖进度放在一起看。

### 补建与删除

先让索引覆盖新增的 lime，再删除原来得 50 分的 apple。

```python
ds.optimize.optimize_indices()
assert coverage(ds) == {0, 1}
assert matches(ds) == [20, 50]

ds.delete("id = 20")
assert coverage(ds) == {0, 1}
assert matches(ds) == matches(ds, False) == [50]
```

这次覆盖集合没有缩小。fragment 0 还有其他三行，索引对它仍有用。读取时要把候选行和当前快照的删除向量对照，剔除 apple。**索引覆盖某个 fragment，并不保证索引中每个旧位置在当前快照都可见。**

### 更新对索引的影响

回到删除前的快照，设想把 apple 从 50 分改成 90 分。查 50 要排除旧命中，查 90 还要找到这条记录。只按删除向量过滤旧地址，无法解决所有更新方式。

| 数据发生的变化 | 查询还要做什么 |
|---|---|
| 追加新 fragment | 扫描索引尚未覆盖的 fragment |
| 行重写 | 排除旧位置，在新 fragment 中查找 |
| 同一 fragment 内替换整列 | 对依赖这列的索引撤销受影响的 fragment 覆盖，重新判断 |
| 用 Data Overlay 为少量位置单独写入新值 | 识别建索引后变过的值，排除旧命中并重算 |
| 文件合并改变物理地址 | 把旧地址映射到新地址，或撤销失效的覆盖 |

### 索引携带的列值

假设一份按 `score` 查找的索引还带上 `text`，这样查名字时可以直接从索引取值。即使分数没改，只把 apple 改名为 apple-red，旧索引里的名字也过期了。判断更新是否影响索引，必须把携带的列一起考虑。

`fragment_bitmap` 描述索引段负责哪些 **fragment**。`covering_fields` 声明这个段携带哪些**列值**。维护任务重建索引时可能保留了声明，却没能保留列值。因此要逐段核对索引文件实际存储的字段（schema），确认该列存在，并且对应表里的同一个字段。无法确认时，仍要按行地址到数据文件取值。

## 源码与延伸阅读

- 扫描与定位可对照[扫描时先读取的字段](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/scanner/plan.rs#L401-L452)、[可见行序号到物理地址](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/take/offsets.rs#L13-L70)和[有删除记录时的偏移换算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/deletion.rs#L238-L300)。
- 索引元数据可对照 [IndexMetadata](https://github.com/lance-format/lance/blob/v15.0.0/protos/table.proto#L346-L460)、[索引的覆盖规则](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/index.md#basic-concepts)和[直接返回索引携带的列值](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/index/index.md#serving-carried-columns)。
- 过滤查询可对照[索引覆盖范围计算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/scanner/source.rs#L507-L542)和[逐个 fragment 应用过滤条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/io/exec/filtered_read.rs#L1113-L1191)。
- 更多[索引类型](../../indices/)与[索引 Remap](../../indices/remap/)另有专文。
