---
title: BloomFilter
description: 从两个都查不到的运单号出发，追踪 BloomFilter 如何跳过整段数据。用文件中的 32 个字节复原一次误判，比较每段行数和误判率对候选行数的影响。
weight: 14
---

本文基于 Lance `v15.0.0`。

包裹按到站顺序写入，运单号却没有顺序。客服拿着一个运单号来查，需要知道它有没有在本站出现过。

在一张 43 行的到站表里，查 `P999`，Lance 跳过了全部原始记录。换成 `P182`，它扫描了 16 行。两次查询的结果都是空的。

差别来自 **BloomFilter**（布隆过滤器）。它能证明一批记录里一定没有某个值。只要还存在可能，就把这一批交还给扫描器核对。`P182` 是一次真实的误判，下面可以把它追溯到其他运单号写下的八个位。

## 运单号的查找 {#zones}

每次到站扫描产生一条记录。`id` 从 0 开始递增，`code` 是运单号。这里把号码缩短为字母 P 加三位数字。按写入顺序，每 16 行建一份过滤器。这样的一段行叫 **zone**。本例 43 行都在同一个 fragment（表里的一组行）中，共分成三个 zone。

| zone | 原表的 `id` | 开头几条 `code` | 最后一条 |
|---|---|---|---|
| 0 | 0 至 15 | P019、P156、P293、P430… | P074 |
| 1 | 16 至 31 | P211、P348、P485、P622… | P266 |
| 2 | 32 至 42 | P403、P540、P677、P814… | P773 |

先只看 zone 0。最小的号是 `P019`，最大的号是 `P978`。`P500` 在两者之间，只靠最小值和最大值无法排除这一段。BloomFilter 会为实际出现的值做标记。查 `P500` 时，它在三个 zone 里都找到了缺失的标记，可以全部跳过。

![P019 和 P182 都让第一个 zone 进入复查，只有 P019 有结果。P999 在三个 zone 中都被排除。](zones.excalidraw.svg)

图里前两行从索引得到的候选范围完全相同，都是 `[0, 16)`。查 `P019` 时，第一行就是要找的记录。查 `P182` 时，读完 16 行仍然没有一行符合。第三行的 `P999` 在索引这一步就已经排除了所有可能。

这里有两个容易混在一起的数量。

- **候选行数**取决于有几个 zone 通过检查，以及它们各自覆盖多少行。即使 `P019` 确实存在，也要把同一段另外 15 行列入候选。
- **过滤器误判**指一个根本没有该值的 zone 却通过了检查。`P182` 在 zone 0 发生了一次误判。扫描器核对原始值之后，返回的结果依然正确。

## 32 字节里的八个位置 {#block}

### 过滤器的写入

Lance 使用 **Split Block Bloom Filter**，简写为 SBBF。把一份过滤器划成若干个 32 字节的块。每块有 256 个位，分成八个 32 位的整数，下面称为八个**字**（word），编号 0 到 7。

写入一个非空运单号时，从这份过滤器里选一个块，在块内每个字里各选一位，全部置为 1。过滤器初始全为 0。后来的号码只会继续置位，已经为 1 的位置仍为 1。同一个号重复出现十次，打下的标记和出现一次一样，因此过滤器也不能用于计数。

用 `P019` 做一次计算。把四个字符的 UTF-8 字节交给种子为 0 的 `XXH64` 哈希函数，得到一个固定的 64 位整数 `0xcbe1d38bddaf7e0d`。高低两半分工不同。

![P019 的哈希高 32 位选择块，低 32 位决定八个位号。按这些位号检查三个 zone，只有第一个 zone 的八个位全为 1。](probe.excalidraw.svg)

图中上方的高 32 位用来选择块。若有 `N` 个块，块号是 `(高 32 位 × N) >> 32`。这里每个 zone 只有一个块，所以都选中块 0。**选块是在一份过滤器里面选，不会根据运单号选出某个 zone。** 三个 zone 都要检查。

低 32 位 `0xddaf7e0d` 分别乘以八个固定常数。每次只保留乘积的低 32 位，再取其中最高的 5 位。5 位恰好能表示 0 到 31，对应一个字内的位号。以字 0 为例，计算是 `((0xddaf7e0d × 0x47b6137b) & 0xffffffff) >> 27 = 24`。

### 查询的排除条件

查找时做完全相同的计算。图中蓝色一行是 `P019` 要检查的八个位号。下面三行是分别从三个过滤器的对应位置读出的值。图中展示了全部八位供对照，实际判断遇到第一个 0 即可结束。

从文件中取出每个过滤器的前四字节，手工检查字 0 的第 24 位。位号从最低位 0 开始，字段用小端序写入，所以第 24 位就是第四个字节的最低位。

| zone | 字 0 的四个字节 | 第 24 位 | 下一步 |
|---|---|---:|---|
| 0 | `27 43 90 a9` | 1 | 其余七位也都为 1，保留这段 |
| 1 | `04 75 21 38` | 0 | 立刻排除 |
| 2 | `80 30 8a 47` | 1 | 字 1 的第 4 位为 0，排除 |

如果 `P019` 曾经写入 zone 1，它一定会把字 0 的第 24 位置为 1，后面的写入也不会把它清零。现在这个位置为 0，就足以证明它没在这一段出现。这是 BloomFilter 能安全跳过整段的依据。

## 一次误判 {#collision}

把 zone 0 的 16 个运单号全部展开，就可以自己检查到底有没有 `P182`。

```text
P019  P156  P293  P430  P567  P704  P841  P978
P115  P252  P389  P526  P663  P800  P937  P074
```

`P182` 的哈希值是 `0x95f9baf79f3ca1c0`，要检查的位号分别为 `8、26、10、8、4、9、5、17`。把上面 16 个号逐个做同样的运算，就能找出各位置是被谁写成 1 的。

![P182 对应的八个位由不同号码置为 1。P252 单独写入字 0 的第 8 位和字 5 的第 9 位，还与 P074 一起写入字 6 的第 5 位。](collision.excalidraw.svg)

图里的 `P252` 同时贡献了三个标记，`P704` 补上字 2 的第 10 位，`P293` 补上字 3 的第 8 位。八列合起来，`P182` 要检查的所有位都齐了。这里不需要找到一个和 `P182` 的 64 位哈希完全相同的号码。不同号码留下的标记就可以凑齐一次误判。

文件里只留下置位后的结果，不记录上图的写入者。图里的名字是拿原表逐个重算出来的。也正因为标记可以共享，如果删除 `P252` 时把它写过的位置直接清零，字 6 的第 5 位也会被清掉，原本存在的 `P074` 反而可能被漏掉。

## 索引文件与执行计划 {#plan}

### 一行对应一个 zone

本例的 `_indices/<UUID>/bloomfilter.lance` 只有三行。下面把二进制列换成长度，便于观察。

| `fragment_id` | `zone_start` | `zone_length` | `has_null` | `bloom_filter_data` |
|---:|---:|---:|---|---:|
| 0 | 0 | 16 | false | 32 B |
| 0 | 16 | 16 | false | 32 B |
| 0 | 32 | 11 | true | 32 B |

`zone_start` 是 fragment 内的起始行偏移。`zone_length` 描述地址范围，末尾的 11 行单独成段。这里没有删除，范围长度恰好等于记录数。建索引时遇到 fragment 边界会切段，若可见行的物理位置有空洞，还要区分地址跨度和实际参与建索引的行数。

文件元数据中的 `bloomfilter_item = 16` 和 `bloomfilter_probability = 0.01` 记录了建索引的参数。当前版本打开索引时会分批读入各个 zone 的过滤器。搜索时逐个检查，命中哪一段，就把那一段的物理行地址加入候选集合。跳过原表数据也需要先支付读取和检查索引的成本。

### 候选行与返回行

`code = 'P182'` 对应的执行计划中，可以看到这样的两层关系。

```text
LanceRead: projection=[id], full_filter=code = Utf8("P182"), refine_filter=--
  ScalarIndexQuery: query=[code = P182]@code_idx(BloomFilter)
```

对普通等值查询，索引返回 `AtMost`，意思是实际结果最多包含这些候选行。扫描器仍然保留 `full_filter` 核对运单号。只看 `projection=[id]` 或 `refine_filter=--`，容易误以为已经不必检查 `code`。`P182` 的执行数据能直接看出复查的作用。

| 过滤条件 | 索引比较次数 | 候选上界 `max_allowed` | `rows_scanned` | 返回的 `id` |
|---|---:|---:|---:|---|
| `code = 'P019'` | 3 | 16 | 16 | 0 |
| `code = 'P182'` | 3 | 16 | 16 | 空 |
| `code = 'P999'` | 3 | 0 | 0 | 空 |
| `code IN ('P019', 'P211')` | 6 | 32 | 32 | 0、16 |
| `code IS NULL` | 0 | 1 | 1 | 39 |

表中比较次数和上界取自 `ScalarIndexQuery`，扫描行数取自 `LanceRead`。本例中含两个值的 `IN` 被规划为两个等值结果取并集，因此是两次各检查三个 zone。`rows_scanned` 是行数，不能直接换算成设备读取的字节数。

`code > 'P990'` 需要知道值的顺序，哈希位无法提供这种信息。`code <> 'P019'` 也不能简单地对候选取反，否则同在 zone 0 的另外 15 条记录会被漏掉。这两个条件在本例的执行计划中都没有使用 BloomFilter，扫描了 43 行。

### 空值的独立路径

`id = 39` 是一次运单号缺失的扫描。zone 2 的 `has_null = true` 只能说明 11 行中至少有一行为空。要精确定位到第 39 行，靠的是文件元数据里的 `null_bitmap = 1`。这个 1 是[全局缓冲区](../../file/layout/#lookup)的编号，里面另存一份记录空值地址的位图。

这份位图可用时，`IS NULL` 直接拿到精确集合，所以实测没有做 zone 比较。若打开的是缺少该缓冲区的旧索引，读取器只能先按 `has_null` 保留可能包含空值的段，再交给扫描器核对。理解这两条路径，比单看本例索引段的 `index_version = 0` 更有用。

## 过滤器大小的取舍 {#sizing}

建索引时可以调整两个参数。`number_of_items` 既控制一个 zone 容纳的行数，也作为估算过滤器空间时预期的不同值个数。`probability` 是为一份过滤器设定的目标误判概率。它不会保证每一百次查询正好有一次误判，也不能直接当成整张表的误判概率。

仍然使用这 43 行，按同样的顺序写入。每次重建一份索引，只调整下表中的参数。字节数只统计 `bloom_filter_data`，不含地址、空值位图和文件元数据。

| 每段行数上限 | 目标概率 | 过滤器数 × 单份长度 | 查 `P019` 扫描行数 | 查 `P182` 扫描行数 |
|---:|---:|---:|---:|---:|
| 8 | 0.01 | 6 × 32 B | 8 | 0 |
| 16 | 0.01 | 3 × 32 B | 16 | 16 |
| 16 | 0.00057 | 3 × 64 B | 16 | 0 |
| 32 | 0.01 | 2 × 64 B | 32 | 32 |
| 8,192 | 0.00057 | 1 × 32,768 B | 43 | 0 |

前两行里，每段减到八条之后，总空间从 96 字节增到 192 字节，单次等值查询要检查的过滤器数量也翻了一倍。好处是 `P019` 只需复查八行。`P182` 的误判也消失了，因为前面那八个位置的写入者被分到了两段，两份过滤器各自都凑不齐。

第二行和第三行保持分段不变。降低目标概率会让每份过滤器变大。现在每份有两个块，运单号的哈希高位开始起作用。即使仍处在同一段，不同号码也可能写入不同的块。`P182` 再次被排除了，`P019` 仍要复查 16 行。

最后一行用的是本版本在未设置环境变量时的默认参数。当前实现按分块模型估算误判率，寻找满足目标的 2 的幂字节数，再限制在 32 B 到 128 MiB 之间。即使只有 43 行，也按预期容量分配。这个小样本展示了参数的影响，真实工作负载还要看查询中缺失值的比例、同一运单号分散在多少段，以及一次复查需要读多少数据。

当查询以“这批记录里有没有这个号”为主，数据又没有明显顺序时，BloomFilter 可以排除大量无关段。若需要按编号范围找出具体行，可以对照 [BTree](../btree/)。若过滤的是基本按到站时间排列的时间列，可以对照 [ZoneMap](../zonemap/)。

## 本地复现 {#example}

安装 `python -m pip install pylance==15.0.0 pyarrow==20.0.0`。第一段准备一张独立的表，后面的小节都可以从这张表出发。只有重算哈希需要额外安装 `python -m pip install xxhash==3.5.0`。

### 到站记录

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa
from lance.file import LanceFileReader
from lance.indices import IndexConfig

root = tempfile.TemporaryDirectory()
codes = [f"P{(137 * i + 19) % 1000:03}" for i in range(43)]
codes[39] = None
data = pa.table({"id": range(43), "code": codes})

def build(name, n, probability):
    path = Path(root.name) / f"{name}.lance"
    ds = lance.write_dataset(data, path)
    cfg = IndexConfig("bloomfilter", {"number_of_items": n,
                                      "probability": probability})
    ds.create_scalar_index("code", cfg)
    file, = (path / "_indices").glob("*/bloomfilter.lance")
    reader = LanceFileReader(file)
    return ds, reader.read_all().to_table()

ds, zones = build("parcels", 16, 0.01)
print(zones.schema.metadata)
print(zones.select(["fragment_id", "zone_start", "zone_length", "has_null"]))
filters = zones["bloom_filter_data"].to_pylist()
assert [len(b) for b in filters] == [32, 32, 32]
```

### 索引与全表扫描对照

```python
for predicate in [
    "code = 'P019'", "code = 'P182'", "code = 'P999'", "code = 'P500'",
    "code IN ('P019', 'P211')", "code IS NULL", "code <> 'P019'", "code > 'P990'",
]:
    scan = ds.scanner(columns=["id"], filter=predicate)
    print(scan.analyze_plan())
    expected = ds.to_table(columns=["id"], filter=predicate, use_scalar_index=False)
    ids = sorted(scan.to_table()["id"].to_pylist())
    assert ids == sorted(expected["id"].to_pylist())
    print(predicate, ids)
```

### 误判的逐位验证

这里按主例中的**单块**过滤器解码。先从 16 个运单号重新构造全部 32 字节，与文件逐字节比对。再反向追踪 `P182` 检查的位置。换成多个块的参数后要加上选块步骤。

```python
import struct
import xxhash

salts = (0x47b6137b, 0x44974d91, 0x8824ad5b, 0xa2b7289d,
         0x705495c7, 0x2df1424b, 0x9efc4947, 0x5c6bfb31)

def positions(code):
    h = xxhash.xxh64_intdigest(code.encode(), seed=0)
    return [((h * salt) & 0xffffffff) >> 27 for salt in salts]

words = [0] * 8
for code in codes[:16]:
    for j, bit in enumerate(positions(code)):
        words[j] |= 1 << bit
assert struct.pack("<8I", *words) == filters[0]

def check(code, buf):
    block = struct.unpack("<8I", buf)
    return [(w >> b) & 1 for w, b in zip(block, positions(code))]

for query in ("P019", "P182", "P999"):
    print(query, positions(query), [check(query, buf) for buf in filters])

assert "P182" not in codes and all(check("P182", filters[0]))
for j, bit in enumerate(positions("P182")):
    owners = [c for c in codes[:16] if positions(c)[j] == bit]
    print(j, bit, owners)
```

### 参数对照

```python
import re

for n, p in [(8, 0.01), (16, 0.01), (16, 0.00057), (32, 0.01), (8192, 0.00057)]:
    sample, stats = build(f"test-{n}-{p}", n, p)
    sizes = [len(b) for b in stats["bloom_filter_data"].to_pylist()]
    print(n, p, sizes)
    for code in ("P019", "P182"):
        plan = sample.scanner(columns=["id"], filter=f"code = '{code}'").analyze_plan()
        print(code, re.findall(r"rows_scanned=\d+", plan))
```

## 源码与格式

- [分段边界](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zoned.rs#L364-L486)与 [zone 的候选集合](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/zoned.rs#L621-L647)给出了从原始地址到候选范围的计算方式。
- [哈希与选块](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/bloomfilter/sbbf.rs#L290-L318)、[八个常数和掩码](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/bloomfilter/sbbf.rs#L76-L150)可与 [Parquet 的 Split Block Bloom Filter 规范](https://parquet.apache.org/docs/file-format/bloomfilter/)对照。
- [打开索引](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bloomfilter.rs#L157-L192)、[支持的条件](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/expression.rs#L852-L919)和[空值查询](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bloomfilter.rs#L596-L638)解释了普通等值和 `IS NULL` 两条路径。
- [默认参数与文件字段](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-index/src/scalar/bloomfilter.rs#L1028-L1084)、[空间估算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/bloomfilter/sbbf.rs#L170-L231)和[长度限制](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/utils/bloomfilter/sbbf.rs#L273-L288)决定每个 zone 实际拿到多少字节。
