---
title: 行级变更追踪
description: 跟踪 apple 两次改分后的地址和行版本，区分移动、更新与删除，再用五个快照验证怎样只读取新增、修改和消失的行。
weight: 50
---

本文基于 Lance `v15.0.0`。

假设上次训练保留了每行的向量，这次想只为新行和改动过的行重新计算。两次训练之间，apple 的分数从 50 改到 90，又改到 95。它在文件里的位置也换了两次。原地址已找不到当前值，名字也不能告诉我们上次训练后分数有没有改过。

要复用已有结果，先用[稳定行 ID](#row-id) 认出**同一行**，再用[行版本与增量读取](#changes)判断**哪些行发生过变化**。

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

每次提交都会生成新版本。一个版本对应一个可以独立读取的表状态，称为**快照**。快照清单（manifest）记录这一版包含哪些行分组（fragment）。每个 fragment 内的行都有从 0 开始的物理偏移。删掉一行时，可以用删除向量记下这个偏移，其他行无需挪动。

## 行地址与稳定行 ID {#row-id}

### 四种标识

版本 1 的四行都在 fragment 0。先看启用了稳定行 ID 的表。

| 标识 | apple 的值 | 由谁决定 |
|---|---:|---|
| 业务 `id` | 20 | 应用写入的普通列，唯一性取决于业务 |
| 可见行序号 | 1 | 当前快照下按顺序数到的第几条，从 0 开始计数，供 `ds.take()` 使用 |
| `_rowaddr` | 1 | 所在 fragment 和组内的物理偏移 |
| `_rowid` | 1 | 启用稳定行 ID 时，由表给这条逻辑记录分配 |

后三个数字恰好一样。改一下文件布局就能看出各自的含义。

### 地址编码

物理行地址 `_rowaddr` 是一个 64 位无符号整数。高 32 位存 fragment ID，低 32 位存从 0 开始的物理行偏移。下文把它写成一对数字 `(fragment ID, 行偏移)`。

```python
def address(fragment_id, offset):
    return (fragment_id << 32) | offset

def parts(addr):
    return (addr >> 32, addr & 0xFFFFFFFF)

assert address(0, 1) == 1
assert address(1, 0) == 4294967296
assert parts(4294967296) == (1, 0)
```

只要知道地址和对应版本的 manifest，就能定位到一组文件中的同一位置。还要检查这个位置在该快照里是否已经删除。一行从 `(0, 1)` 移到 `(1, 0)` 后，原地址在历史版本里依然有效。

### 更新前后

普通 `update` 会把修改后的整行写进新 fragment，并让旧位置在新快照中失效。让它只改 apple，在两张表上各做一次。

```python
def apple_position(ds):
    cols = ["id", "_rowaddr", "_rowid"]
    row = ds.to_table(columns=cols, filter="id = 20").to_pylist()[0]
    return parts(row["_rowaddr"]), row["_rowid"]

for stable in (False, True):
    ds = fresh(enable_stable_row_ids=stable)
    assert apple_position(ds) == ((0, 1), 1)
    ds.update({"score": "90"}, where="id = 20")
    assert apple_position(ds) == ((1, 0), 1 if stable else 1 << 32)
```

![稳定行 ID 表中，apple 调分后从地址 (0, 1) 移到 (1, 0)，两版的稳定行 ID 都是 1。](row-id.excalidraw.svg)

图中画的是第二轮实验。新文件里的 apple 仍属于逻辑行 1，旧位置在新快照里被标记删除。第一轮实验里默认 `_rowid` 等于 `_rowaddr`，两个值一起变成 4,294,967,296。**看到查询结果里有 `_rowid` 这一列，不能据此推断它跨版本稳定。** 可以检查 `ds.has_stable_row_ids`。

### 分配与反查

启用稳定行 ID 后，manifest 中的 `next_row_id` 记录下一次分配的起点。四行初始数据拿到 `[0, 1, 2, 3]`，下一个可分配的是 4。把 apple 的分数改成 90 仍然保留 ID 1。随后插入一条全新的记录，才会用到 4。

fragment 需要记录从**物理偏移到稳定行 ID** 的映射。刚建表时，四行的序列可以用区间 `[0, 4)` 表示。更新后，新 fragment 的序列是 `[1]`，旧 fragment 的偏移 1 仍有编号 1，但已经不可见。

反过来，外部任务只拿着 ID 1，需要找到当前的可见位置。继续用上面第二轮实验的 `ds`。

```python
assert ds.has_stable_row_ids
assert ds.get_row_addresses([1, 2]).to_pylist() == [1 << 32, 2]
ds.delete("id = 20")
assert ds.get_row_addresses([1, 2]).to_pylist() == [None, 2]

ds.insert(base.slice(1, 1))
assert apple_position(ds)[1] == 4
assert ds.get_row_addresses([1]).to_pylist() == [None]
```

`get_row_addresses` 会按照所选版本的行 ID 序列和删除状态解析地址。连续区间可用减法把 ID 换成偏移，分散的 ID 则需要更一般的反向查找。删除后重新插入同一个业务 `id = 20`，会创建新逻辑行 4。旧 ID 1 已经没有活跃地址，不能据此更新刚插入的 apple。

注意这项检查依赖稳定行 ID。未启用时，`get_row_addresses` 会把输入的地址原样返回，不能用它来确认一行是否仍然存在。

### 行 ID 序列

连续、带少数空洞、非常离散的序列需要的空间不同。Lance 可以用区间、区间加空洞或位图、有序或无序数组等表示。频繁重写后，原来紧凑的区间可能变成许多零散编号，放在每一版 manifest 中就会越来越贵。

这一版允许通过 `lance.row_lineage.spill` 让合适的序列写入 V2 数据文件的隐藏列。比如合并小文件（compaction）时，搬来的旧行已经有确定的 ID，可以随文件写出。新追加的行要等提交时才能确定序列。若另一个写入端先提交并用掉了一段 ID，本次提交就得从最新的 `next_row_id` 重新分配。这类序列仍留在 manifest。隐藏列 `_rowid` 对应保留字段编号 -3，按物理位置与用户列对齐，连被删的位置也要算上。

### 启用与迁移

新表可以直接在创建时传 `enable_stable_row_ids=True`。在已有表上追加数据时传这个参数不会迁移旧行。Rust 提供 `Dataset::migrate_to_stable_row_ids()`，操作顺序如下。

1. 针对 manifest 缺少写入软件版本的旧表，先用当前版本的 Lance 执行一次条件为 `false` 的删除，重新打开最新快照。这样可以修正旧的物理行数，防止漏分 ID。
2. 暂停会修改表数据的写入，停止索引构建和索引提交，移除所有二级索引，避免旧任务把过期的地址提交到新快照。
3. 迁移会给包括已删除位置在内的每个物理位置分配 ID，在同一次提交中启用功能并推进 `next_row_id`。如果发生并发冲突，需要重新发起迁移。成功后再重建索引、恢复写入。

迁移前保存的物理地址不能直接当作迁移后的稳定 ID。表启用稳定行 ID 后，仍可能有索引按物理地址定位。若文件重写改变了这些地址，索引也要更新地址映射。

## 行版本与增量读取 {#changes}

稳定行 ID 只能说明两个位置代表同一行。若计算向量时依据的是旧分数，拿到同一行的新地址也不能直接把结果写回。还要核对输入是否改变，并在提交时检查并发修改。

### 五个版本

重新建一张从版本 1 起就启用稳定行 ID 的表。下面的例子模拟两轮训练之间的四次提交。

```python
ds = fresh(enable_stable_row_ids=True)
ds.update({"score": "90"}, where="id = 20")
ds.insert(pa.table({"id": [50], "text": ["lime"], "score": [65]}))
ds.delete("id = 10")
ds.update({"score": "95"}, where="id = 20")
assert ds.version == 5
```

| 版本 | 此次变更 | 仍然可见的稳定行 ID |
|---|---|---|
| 1 | 初始四行，apple 是 50 分 | 0、1、2、3 |
| 2 | apple 改为 90 分 | 0、1、2、3 |
| 3 | 插入 lime，65 分 | 0、1、2、3、4 |
| 4 | 删除 pear | 1、2、3、4 |
| 5 | apple 改为 95 分 | 1、2、3、4 |

![节选三个稳定行 ID，版本 1 到 5 之间 pear 消失，apple 从 50 经 90 变成 95，lime 新增。](changes.excalidraw.svg)

图中只列出有变化的三行。版本 2 记录了 apple 的 90 分，比较版本 1 和 5 时只会返回最后的 95 分。

首尾都是四行。只比较 `count_rows()`，看不出 pear 被换成了 lime。比较首尾的稳定行 ID 集合能发现新增和删除，却发现不了 apple 的分数已经变化。

### 创建版本与更新版本

在这张启用了稳定行 ID 的表上，Lance 还记录每行最初写入的版本 `_row_created_at_version` 和最近更新的版本 `_row_last_updated_at_version`。刚插入时两者相同。这里的数值是表版本号，无法当作业务发生时间使用。

```python
columns = ["id", "_rowid", "score",
           "_row_created_at_version", "_row_last_updated_at_version"]
for row in sorted(ds.to_table(columns=columns).to_pylist(), key=lambda r: r["id"]):
    print([row[c] for c in columns])
```

| id | `_rowid` | score | 创建版本 | 最近更新版本 |
|---:|---:|---:|---:|---:|
| 20 | 1 | 95 | 1 | 5 |
| 30 | 2 | 80 | 1 | 1 |
| 40 | 3 | 40 | 1 | 1 |
| 50 | 4 | 65 | 3 | 3 |

如果一个 fragment 有一百万行，全部在版本 1 创建，记录一段「从偏移 0 开始的一百万行都属于版本 1」就够了。这种把连续相同的值合成一段的做法叫游程编码。对于可以直接解码的内联版本序列，读者可以先排除整组都不可能命中的 fragment，再检查具体行。没有足够的元数据判定时，仍需读取。

### 增量区间

`ds.delta(begin_version=1, end_version=5)` 选择左开右闭区间 `(1, 5]`。开始版本已经消费过，结束版本要算进去。当 `ds.version == 5` 时，也可以写成 `ds.delta(compared_against=1)`。

```python
delta = ds.delta(begin_version=1, end_version=5)
added = delta.get_inserted_rows().read_all()
changed = delta.get_updated_rows().read_all()
removed = delta.get_deleted_row_ids().read_all()
assert added["id"].to_pylist() == [50]
assert changed["id"].to_pylist() == [20]
assert changed["score"].to_pylist() == [95]
assert removed.to_pylist() == [{"_rowid": 0}]
assert len(delta.list_transactions()) == 4
```

| 入口 | 判断方式 | 结果 |
|---|---|---|
| `get_inserted_rows` | 结束时仍可见，创建版本落在区间内 | lime |
| `get_updated_rows` | 结束时仍可见，开始时已创建，最近更新版本落在区间内 | apple，95 分 |
| `get_deleted_row_ids` | 开始时可见，结束时已找不到这个稳定 ID | pear 的稳定 ID 0 |
| `list_transactions` | 依次读取版本 2 到 5 留下的事务 | 两次更新、一次追加、一次删除 |

**已删除的行无法在版本 5 上扫描出来。** `get_deleted_row_ids()` 返回的是稳定行 ID。要知道它原来是哪种水果，需要在开始快照反查。下面的四行表直接建个字典即可，大表可以只查需要的 ID。

```python
start = lance.dataset(ds.uri, version=1)
names = {r["_rowid"]: r["text"]
         for r in start.to_table(columns=["_rowid", "text"]).to_pylist()}
assert [names[i] for i in removed["_rowid"].to_pylist()] == ["pear"]
```

### 删除与行移动

原来的 fragment 0 在版本 5 多了两个删除位置，分别是 pear 和 apple。为什么 `removed` 里只有 pear？

![原位置消失的两个候选 ID 中，只有 1 在新位置仍然可见，因此删除结果只返回 ID 0。](endpoints.excalidraw.svg)

先对比两个端点的 fragment，找到可能消失的稳定 ID 0 和 1。再看结束快照新出现的位置，仍能找到活跃的 ID 1。因此只报告删除 ID 0，ID 1 对应的 apple 归入更新。

版本 2 存放 90 分的 fragment 里只有一行。第二次改分后，它整个退出了当前快照。这份 fragment 在版本 1 和 5 都不存在，不参与这次端点比较。

### 中间值与保留范围

试着把区间拆开，就可以看到中间的 90 分。

```python
early = ds.delta(begin_version=1, end_version=2)
assert early.get_updated_rows().read_all()["score"].to_pylist() == [90]
```

`get_updated_rows()` 读取的是结束快照中的行，不能从中恢复每一步的前后值。按行读取增量时，插入后又改分的行仍归到插入，返回结束时的值。在区间内插入又删除的行，两端都不可见。要逐次追踪，需要查看各次事务和相应的快照。事务记录的是表操作及相关文件变更。

这里的行级增量接口要求开始和结束快照都支持稳定行 ID。特殊起点 `begin_version=0` 代表建表前的空表，只需要结束快照满足要求。只列事务没有这个要求，但需要能逐个打开区间里的版本。清理历史版本时，既要保住消费端上次完成的快照，也要看是否需要保留全部中间版本。若上游把旧快照的内容恢复为一个新版本，重新出现的旧行可能仍携带很早的创建和更新时间，单靠上述版本过滤无法覆盖这类变化，应额外核对恢复前后的快照。

## 源码与规范

- 行地址与行 ID 可对照 [RowAddress](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/address.rs)、[行 ID 反查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/rowids.rs#L331-L360)和[隐藏列的读取](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/rowids/spill.rs)。
- 已有表的迁移可对照[迁移说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/row_id_lineage.md#enabling-stable-row-ids)和[迁移提交](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L3175-L3231)。
- 增量读取可对照[事务枚举](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L297-L323)、[插入和更新的过滤条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L553-L625)、[端点比较](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L704-L814)和[候选删除 ID 的核对](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/delta.rs#L354-L438)。
