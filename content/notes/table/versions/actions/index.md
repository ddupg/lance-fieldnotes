---
title: 组合事务（Transaction V2）
description: 把追加水果和登记批次号放进一次提交，理解 Action、局部编号，以及两笔事务写不同列时为什么还需要声明读过哪些值。
weight: 50
---

本文基于 Lance `v15.0.0`。**Transaction V2 的 Rust API 仍在实验中**，需要写入端按次显式启用。这里的 V2 指事务的表达方式，与 [manifest 的 V2 文件名](../commit/#paths) 分开演进。

## 多个变更

水果表已经导入了六批数据，[表元数据](../../structure/config/)中的 `last_batch` 记着 `"6"`。第七批只有一行 lime。导入程序要追加这行，并把 `last_batch` 更新为 `"7"`，下次运行时从第八批继续。

如果分两次提交，程序恰好在中间退出，会留下什么结果？

| 先提交的操作 | 中断时读者看到的表 | 从批次号继续的后果 |
|---|---|---|
| 先追加 lime | 表里有 lime，批次号仍是 6 | 第七批可能被重复导入 |
| 先更新批次号 | 批次号已经是 7，表里还没有 lime | 第七批可能被跳过 |

常规[事务](../commit/)用一个操作名描述变更，例如 `Append` 或 `UpdateConfig`。**组合事务**（`CompositeOperation`）可以把这两步放在一起，只发布一份新 manifest，读者就不会看到表格中的中间状态。

## 步骤与动作

事务里保留两层信息。`UserStep` 表示用户想做的一步，`Action` 表示这一步对 manifest 的具体修改或需要检查的条件。假设保存 lime 的数据文件在提交之前就已写好。

![追加第七批拆成 AddFragment 和 AddDataFile，登记批次号使用 ConfigUpdate。三个动作一起发布一份包含 lime 和批次号 7 的 manifest。](actions.excalidraw.svg)

图中蓝色的两个动作有先后顺序。`AddFragment` 新建一个物理行数为 1 的 fragment，暂记为 `Local(0)`。`AddDataFile` 再把文件关联到 `Local(0)`，指定它提供的字段。橙色的 `ConfigUpdate` 在 `table_metadata` 里把 `last_batch` 设为 `"7"`。

右边只有一份新 manifest，lime 和批次号一起生效。导入程序重启时仍需核对批次记录。单靠把多个动作放在一起，无法阻止程序主动再追加一次相同的数据。

## 局部编号

原表已经有 fragment 0，为什么这里还敢写 `Local(0)`？

- `Ref::Committed(0)` 指已分配的 fragment 编号 0。
- `Ref::Local(0)` 是当前组合事务内的临时名字，用来让两个动作指向同一个新 fragment。

假设表只分配过 fragment 0，这笔事务直接提交时，临时名字可以解析成 1。如果另一笔兼容的组合事务先追加了别的数据、占用编号 1，在新快照上[重新应用](../conflicts/)这组动作时，`Local(0)` 就能解析成 2。关联数据文件的动作也会用 2，两个动作依然指向同一个 fragment。

## 读依赖

再看一个与批次导入无关的例子。给 apple 保留两列评分，人工分 `score = 50`、模型分 `model_score = 90`。两个任务都想让两列一致，选择的依据却相反。

- A 以模型为准，读 `model_score` 后重写 `score`。
- B 以人工为准，读 `score` 后重写 `model_score`。

| 执行方式 | 最终的 score | 最终的 model_score |
|---|---:|---:|
| A 完成后 B 再读表 | 90 | 90 |
| B 完成后 A 再读表 | 50 | 50 |
| 都从原快照算好结果，只声明各自重写的列 | 90 | 50 |

第三行里，两个任务写的是不同列，两笔组合事务都能提交。结果只是把两列对调了。每个任务都依赖另一个任务恰好改过的值。

为此，写入端可以给 A 加上 `AssertCellsUnchanged`，声明计算依赖读到的 `model_score`，给 B 声明相应的 `score`。当 A 先提交时，B 的前提就不成立，提交端会报告可重试冲突。B 重新读表才能算出正确结果。

这项检查在 `v15.0.0` 按 fragment 内的字段判断。即使只声明读过 apple，另一个事务重写了同一个 fragment 的这列，也可能触发冲突。这个例子直接对应[上游的并发测试](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/tests/dataset_transactions.rs#L3813-L3914)，描述的是显式构造的组合事务。

## 接口与兼容性

Rust 的 `CommitBuilder` 需要调用 `with_experimental_composite_operations(true)`。同一轮并发检查中，两笔组合事务会比较各自改动和声明依赖的范围。若一笔是组合事务，另一笔采用 `Append` 等普通操作，当前实现会返回可重试冲突。

组合事务仍然生成普通 manifest。只要支持快照使用的其他格式特性，读取数据无须理解组合事务。早于 `v14.0.0` 的客户端如果要解码这种事务本身，例如查询事务历史或判断并发冲突，则会失败。

源码入口包括 [Action 格式](https://github.com/lance-format/lance/blob/v15.0.0/protos/transaction/actions.proto#L14-L105)、[Rust 提交开关](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance/src/dataset/write/commit.rs#L329-L365)、[读依赖检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table/src/transaction/action/assert_cells_unchanged.rs#L13-L45)和[两种事务的冲突检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/commit/conflict_resolver/check.rs#L106-L143)。
