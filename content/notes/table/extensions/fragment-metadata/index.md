---
title: Fragment Metadata Tree（提案）
description: 以同一个 fragment 的两次删除为例，沿树查找记录、应用有序变更，算出每个快照的物理行数和可见行数。
weight: 30
---

本文基于 Lance `v15.0.0`。**Fragment Metadata Tree 仍是格式提案。** 这一版已定义元数据结构，但[读写能力测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/feature_flags.rs#L1236-L1244)明确拒绝这种布局。下面推演提案里的快照，不能用这一版的 SDK 创建这样的表。

## 平铺清单

普通表在每个版本的 [manifest](../../structure/manifest/) 里列出全部 fragment。假设表有 10 万个 fragment，给其中一个挂上删除文件，其余 99,999 个的描述也会出现在新清单里。数据文件已经可以跨版本复用，重复写的这部分是**文件路径、列映射、行数等元数据**。

提案把这些记录按 fragment ID 排进一棵树。树中对象一旦写好就不再修改。若这次变更很小，新版 manifest 可以引用原来的树根，附上变更就能提交。读者要把两者合起来看。

## 叶子与行

把[水果表](../../structure/layout/#example)分成两个 fragment，假设版本 1 的树根 R 直接指向两片叶子。

| 叶子 | 路由下界 `min_key` | 叶子里的一条记录 | 对应数据文件中的业务 id |
|---|---:|---|---|
| A | 0 | fragment 0，文件 A0，物理行数 2 | 10、20 |
| B | 1 | fragment 1，文件 B0，物理行数 2 | 30、40 |

![树根 R 按 fragment ID 找到叶子 A 或 B，叶子记录指向数据文件 A0 或 B0。](tree.excalidraw.svg)

图里从上到下有两次查找。第一次找到描述 fragment 的记录，第二次根据记录里的文件路径去取水果数据。

叶子也是 Lance 文件，**一行描述一个 fragment**。pear 和 apple 的两行数据都在 A0 里，叶子 A 只存一条记录。最后一列是为了方便对照，树不会用业务 `id` 查水果。

查 fragment 0 时，选下界不超过 0 的最右一个子节点，得到 A。B 的范围从 1 一直到 `2^32` 之前，哪怕现在只存了 fragment 1，也能确定将来 fragment 2 走哪条路径。更大的树会在根和叶子之间增加中间节点，逐层用相同的规则选择。

| 对象 | 提案中的存放位置 | 内容 |
|---|---|---|
| 根 | manifest 内，或 `_bt/root/{uuid}.root` | 子节点列表、暂存的变更、下一个序号 |
| 中间节点 | `_bt/node/{uuid}.node` | 子节点列表、这个范围内暂存的变更 |
| 叶子 | `_bt/leaf/{uuid}.lance` | 按 fragment ID 递增排列的完整记录 |

## 两次删除

假设建表时的动作 1、2 已写入叶子，根 R 是外部对象。接下来两个版本都复用 R。

| 版本 | 新动作 | manifest 的 `mutations_since_root` | fragment 0 的最终状态 |
|---|---|---|---|
| 1 | 已写入叶子 | 空 | pear、apple 都可见 |
| 2 | 3 · `add_deletion_file`，删除偏移 1 的 apple | `[3]` | 只剩 pear 可见 |
| 3 | 4 · `remove_fragment`，删除 pear 后移除整个 fragment 0 | `[3, 4]` | 记录已移除 |

版本 3 仍然带着动作 3。因为它和版本 2 指向同一份 R，**每份 manifest 都要记全相对 R 的变更**。打开版本 3 无需回头读版本 2。若改为把根直接写入 manifest，根本身就要包含完整状态，`mutations_since_root` 必须为空。

一般情况下，沿途的根和中间节点还可能在 `buffer` 中存着变更。读者收集路径上和 manifest 里针对这个 fragment 的动作，按 `action_sequence` 从小到大应用到叶子记录上。叶子里还没有记录时，也可以从空状态开始执行新增动作。这个序号给树中的动作排序，同一表版本可以有多个动作。

## 行数变化

如果统计总行数也要读完所有叶子，查一张大表的成本仍然很高。父节点为每棵子树记录汇总值，每条动作同时记录三个差值。

| 状态或动作 | fragment 数 | 物理行数 | 可见行数 |
|---|---:|---:|---:|
| 根 R 下两片叶子合计 | 2 | 4 | 4 |
| 动作 3 的变化 | 0 | 0 | −1 |
| 动作 4 的变化 | −1 | −2 | −1 |
| 版本 3 合计 | 1 | 2 | 2 |

动作 4 从当前快照中扣掉两行物理数据，却只少了一行可见数据，因为 apple 已经在动作 3 中扣过一次。把动作 4 单独加到 R 上，会算出两行物理数据却有三行可见。

变更积累后，可以把它们写进新的叶子。父节点指向叶子的记录中有个 `materialized_through_action_sequence`，表示截至哪个序号的动作已全部计入这片叶子。若新叶子已包含动作 3，上层就不能再保存这条待执行的动作，否则会重复扣减。

## 快照边界

树改变的是已验证的 fragment 状态如何保存。[并发冲突](../../versions/conflicts/)仍按表事务处理。写入端要先写好新增的树对象，再提交 manifest。只要旧版本还引用 R 和 A，就不能因为版本 3 已经移除了 fragment 0 而直接删除它们。

树布局的 manifest 要设置 `fragment_tree`，清空平铺的 `fragments`，并在读写两组功能标记中设置 `FLAG_FRAGMENT_TREE`（4096）。忽略这个标记的读者会把一张仍有 plum 和 fig 的表看成空表。这也是读写端必须检查[格式能力](../../structure/config/)的原因。

可对照 [FragmentTree 和 FragmentAction 定义](https://github.com/lance-format/lance/blob/v15.0.0/protos/fragment_metadata.proto#L367-L470)、[manifest 的两种布局](https://github.com/lance-format/lance/blob/v15.0.0/protos/table.proto#L41-L51)和[提案中的路由、动作与计数规则](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/fragment_metadata.md#routing)。
