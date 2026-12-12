---
title: 行地址与稳定行 ID
description: 跟踪 apple 从一个 fragment 移到另一个 fragment，区分业务键、行序号、_rowaddr 和 _rowid，并理解稳定行 ID 的存储与反查。
weight: 40
---

本文基于 Lance `v15.0.0`。

一个任务读出 apple，花十分钟算出了新分数。在它回写之前，另一个任务已把这一行搬到别的文件。第一次读到的数字，哪些还能指向这行数据？

## 四种标识

从[水果表](../../structure/layout/#example)的版本 1 开始。假设四行都在 fragment 0，且建表时启用了稳定行 ID。

| 标识 | apple 的值 | 由谁决定 |
|---|---:|---|
| 业务 `id` | 20 | 应用写入的普通列，唯一性取决于业务 |
| 可见行序号 | 1 | 当前快照下按顺序数到的第几条，供 [take](../read/) 使用 |
| `_rowaddr` | 1 | 所在 fragment 和文件内的物理偏移 |
| `_rowid` | 1 | 启用稳定行 ID 时，由表给这条逻辑记录分配 |

后三个数字恰好一样。改一下文件布局就能看出各自的含义。

## 地址编码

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

## 更新前后

普通 `update` 会[写出新行](../../updates/rewrite/)。让它只改 apple，分别在默认表和开启稳定行 ID 的表上观察。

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

## 分配与反查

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

## 序列的存储

连续、带少数空洞、非常离散的序列需要的空间不同。Lance 可以用区间、区间加空洞或位图、有序或无序数组等表示。频繁重写后，原来紧凑的区间可能变成许多零散编号，放在每一版 manifest 中就会越来越贵。

这一版允许通过 `lance.row_lineage.spill` 让合适的序列写入 V2 数据文件的隐藏列。比如 compaction 搬来的旧行已经有确定的 ID，可以随文件写出。新追加的行可能因[并发提交](../../versions/conflicts/)而重新分号，提交时才确定的序列仍留在 manifest。隐藏列 `_rowid` 对应保留字段编号 -3，按物理位置与用户列对齐，连被删的位置也要算上。

## 稳定性的边界

- 同一行搬家时 ID 可保持不变，但值可能已经变了。回填前还要核对计算依赖的输入是否改变，可结合[行版本](../changes/)和提交时的冲突检查。
- 已有表在追加时传 `enable_stable_row_ids=True` 不会完成迁移。Rust 提供 `migrate_to_stable_row_ids()`。迁移前要按[迁移说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/row_id_lineage.md#enabling-stable-row-ids)处理旧版行数元数据、停写并移除二级索引，迁移后重建。迁移前保存的地址不能直接当作迁移后的稳定 ID。
- 表启用稳定行 ID，也不代表每种索引都按稳定 ID 定位。存物理地址的索引在文件重写后仍需[地址映射](../../../indices/remap/)。

源码入口包括 [RowAddress](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/address.rs)、[行 ID 反查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/rowids.rs#L331-L360)、[隐藏列的读取](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/rowids/spill.rs)和[迁移提交](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset.rs#L3175-L3231)。
