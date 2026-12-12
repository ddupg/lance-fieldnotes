---
title: 列值压缩策略
description: 用一列传感器编号算出两种排列相差的 344 字节，再从真实文件里拆开字典、字符串和浮点数的编码，判断压缩设置实际改变了哪些数据。
weight: 50
---

本文基于 Lance `v15.0.0`，实验使用稳定文件格式 `2.2`。

八台传感器各采样 128 次。把 1,024 条记录按采样时间写入，设备编号从 0 到 7 轮流出现。把同一批记录按设备编号写入，每个编号连续出现 128 次。两列都是 `uint32`，每种编号的出现次数也完全相同，写进 Lance 后，编号列的页缓冲区却分别占 **404 字节和 60 字节**。

差别来自数据里不同形式的冗余。小整数有许多用不到的高位，连续重复的值可以只记一次。换成设备名称，即使出现次序打乱，也能给每种名称[分配一个短编号](#dictionary)。如果连完整的值都很少重复，还可以利用[字符串里的公共片段](#strings)和[浮点数里的相同字节](#floats)。

## 单列实验 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow==20.0.0` 安装依赖。先运行这段代码，再任选一节实验。`measure` 每次新建一个单列、单页的临时文件，关闭写入器后重新打开，先核对所有值，再输出大小。

```python
import tempfile
from pathlib import Path

import pyarrow as pa
from lance.file import LanceFileReader, LanceFileWriter

root = tempfile.TemporaryDirectory()

def measure(values, dtype, settings=None):
    path = Path(tempfile.mkdtemp(dir=root.name)) / "sensor.lance"
    field = pa.field("value", dtype, metadata=settings or {})
    data = pa.Table.from_arrays(
        [pa.array(values, type=dtype)], schema=pa.schema([field])
    )
    with LanceFileWriter(path, version="2.2") as writer:
        writer.write_batch(data)

    reader = LanceFileReader(path)
    assert reader.read_all().to_table()["value"] == data["value"]
    page, = reader.metadata().columns[0].pages
    sizes = [buf.size for buf in page.buffers]
    stats = reader.file_statistics().columns[0]
    assert sum(sizes) == stats.size_bytes
    print(data.nbytes, sizes, stats.size_bytes, writer.size_bytes)
    return page
```

先分清输出的四个量。以按时间交替写入的设备编号为例。

```python
page = measure(list(range(8)) * 128, pa.uint32())
print(page.encoding)
```

| 输出 | 这次的值 | 范围 |
|---|---:|---|
| `data.nbytes` | 4,096 | Arrow 这列数据占用的字节，本例每个编号占 4 字节 |
| `sizes` | `[4, 400]` | 页里每个缓冲区的长度 |
| `stats.size_bytes` | 404 | 这个物理列所有页的缓冲区长度之和 |
| `writer.size_bytes` | 735 | 整个文件，含缓冲区之间的对齐填充、列元数据和文件尾等 |

后面的尺寸比较统一用第三项，它能把不同列分开计量。第四项还包括列的编码描述等开销。例如一张符号表放进了编码描述，它会增加文件大小，却不会计入这一列的页缓冲区。评估实际存储费用时要看第四项。

`page.encoding` 打印页的编码描述，内容比较长。这个例子里只需找下面几处。

```text
MiniBlockLayout
  value_compression
    InlineBitpacking
      uncompressed_bits_per_value = 32
  dictionary = None
  num_items = 1024
```

这里省略了调试输出里的包装层。`MiniBlockLayout` 描述值怎样分组。一组值组成一个可单独定位的小块，称为 **MiniBlock**。`value_compression` 描述组里的值怎样表示。`InlineBitpacking` 表示把整数压到更少的位上，把这组需要的位数记在块内。读回后仍是 32 位整数。`dictionary = None` 表示本页不需要查字典。

下面用描述里的英文名核对写入器的选择。调试字符串和默认策略会随软件版本变化，应用程序应通过读取接口取值。

## 整数的排列 {#integers}

```python
by_time = list(range(8)) * 128
by_device = sorted(by_time)

a = measure(by_time, pa.uint32())
b = measure(by_device, pa.uint32())
assert "InlineBitpacking" in a.encoding
assert "Rle" in b.encoding
```

![同样的 1,024 个编号，交替排列时每个编号需要 3 位，按设备分组后只有 8 个连续片段。](order.excalidraw.svg)

图中上面一行把 `0, 1, …, 7` 重复 128 次，每两个相邻编号都不同。下面一行是 128 个 0、128 个 1，直到 128 个 7。实验只取出这一列作比较。实际调整写入顺序时，采样时间和测量值也必须跟着自己的设备编号一起移动。

### 位打包

`uint32` 的 7 写成二进制，只有最低三位是 1。这一组里没有更大的编号，每个值只留 3 位就够了。位打包（bitpacking）把这些位紧密排列，值和字节不必一一对齐。

这份文件里有一个块。按 `2.2` 写入器的布局，可以把那 404 字节逐项算出来。

| 位置 | 内容 | 字节 |
|---|---|---:|
| 第一个页缓冲区 | 块目录中的一项 | 4 |
| 第二个页缓冲区 | 块头及对齐填充 | 8 |
| 同上 | 本组使用的位数 3，用一个 `uint32` 记录 | 4 |
| 同上 | `1024 × 3 ÷ 8` | 384 |
| 同上 | 数据末尾补到 8 字节对齐 | 4 |
| 合计 | `4 + 400` | **404** |

写入器[每 1,024 个值统计一次位宽](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/statistics.rs#L354-L404)。把一组的位模式逐个按位或，就知道最高哪一位被用过。`uint32` 的数值最大值可以帮助心算。对有符号整数，负数的最高位也是 1，不能只看绝对值。

### 离群值的影响

往编号里放一个 `2**31`，它的最高位为 1。这次再加一组没有离群值的编号，观察影响能传多远。

```python
small = list(range(8)) * 128
wide = [2**31] + small[1:]
one = measure(wide, pa.uint32())
two = measure(wide + small, pa.uint32())
assert "Flat" in one.encoding
assert "InlineBitpacking" in two.encoding
```

| 同一页中的输入 | 每组位宽 | 页缓冲区 | 实际选择 |
|---|---|---|---|
| 只有 `wide` | 32 | `[4, 4104]` | `Flat`，直接存原始位模式 |
| `wide + small` | 32、3 | `[8, 4512]` | `InlineBitpacking`，第一组 32 位，第二组 3 位 |

**一页可以共用一个编码名称，各块用的位数却不同。** 只有 `wide` 时，位打包还得额外存位宽，直接存 4,096 字节更省。再加上第二组，两个块的打包数据连同位宽共占 `(4096 + 4) + (384 + 4) = 4488` 字节，小于原来的 8,192 字节。计入两个块头及填充，第二个页缓冲区变成了 4,512 字节。

这里有个会影响小样本的细节。[位打包的估算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/compression.rs#L495-L527)按完整的 1,024 个位置计费，最后一组不足时也要[补齐再编码](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/physical/bitpacking.rs#L103-L179)。用八行数据测试很容易看到 `Flat`，放大到一整组就会有不同结果。

### 游程编码

回到按设备排列的 1,024 个编号。相邻且相同的一段值叫一个**游程**。游程编码（Run Length Encoding，RLE）分别记录每段是什么值和连续出现多少次。读到第 4 段时，编号是 3，长度是 128，解码后就是 128 个 3。

| 位置 | 内容 | 字节 |
|---|---|---:|
| 块目录 | 一项 | 4 |
| 块头及填充 | 要记录两个内部缓冲区的长度 | 16 |
| 游程值 | `[0, 1, 2, 3, 4, 5, 6, 7]`，每个 4 字节 | 32 |
| 游程长度 | 8 个 128，每个 1 字节 | 8 |
| 合计 | `4 + 56` | **60** |

文件格式 `2.2` 的这条路径用 `uint8` 存长度。相同值连续出现 300 次时，单个长度最多表示 255，至少要拆成两段。块边界也可能把一段切开。因此只数有几种设备，算不出 RLE 要多少空间。

### 选择条件

对本例的普通定宽值，`2.2` 默认先看 RLE 能否胜过原始值，并与位打包的估算比较。交替排列时有 1,024 个游程，光存值和长度就要 `1024 × 5 = 5120` 字节，超过原始值。分组排列时这两项只占 40 字节，也小于位打包的 388 字节。前面的两种选择就能解释了。

[格式说明的 RLE 小节](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/file/encoding.md#run-length-encoding-rle)提到默认比率 0.5。在 `v15.0.0` 的[实际判断](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/compression.rs#L219-L329)里，只有显式传入 `rle-threshold` 才增加比率限制。下例让每个值恰好重复两次，同时把最高位设为 1，让位打包无利可图。

```python
pairs = [2**31 + i // 2 for i in range(1024)]
for cutoff in (None, "0.5", "0.51"):
    options = {} if cutoff is None else {"lance-encoding:rle-threshold": cutoff}
    page = measure(pairs, pa.uint32(), options)
    print(cutoff, "Rle" in page.encoding)
```

| 显式设置 | 游程比率 `512 ÷ 1024` | 选择 | 页缓冲区字节数 |
|---|---|---|---:|
| 无 | 不额外限制 | RLE | 2,580 |
| `0.5` | 等于阈值，未通过 | Flat | 4,108 |
| `0.51` | 严格小于阈值，通过 | RLE | 2,580 |

即使通过比率检查，RLE 还得通过大小比较。写入器会先利用游程数估计大小上下界，只有靠这些界限分不出优劣时才进一步计数。这里比较的是编码后数据的估计值，外层块头、填充和文件尾都没有参与这场比较。

## 页字典 {#dictionary}

现在把传感器的类型也记下来。日志中 8,192 条记录只有三种名称，`camera` 总是隔一条出现，连续重复很少。可以建立一张**页字典**，每个名称保存一次，原来的每个位置只放一个整数编号。这里直接写入普通的 Arrow 字符串列，读回来仍是字符串列。字典只在这个页内使用。

```python
names = ["laser", "camera", "lidar", "camera"] * 2048
page = measure(names, pa.string())
assert "num_dictionary_items: 3" in page.encoding
assert "InlineBitpacking" in page.encoding
assert "CompressionAlgorithmLz4" in page.encoding
print(page.encoding)
```

![laser、camera、lidar 分配到编号 0、1、2，字典和逐行编号分别编码。](dictionary.excalidraw.svg)

第 2 条和第 4 条记录都存编号 1，解码时查到同一个 `camera`。图中的两条路径正好对应编码描述里的两个字段。

- `value_compression` 负责逐行编号。只有 0、1、2，每个编号只需 2 位。分成八个块，每块有 1,024 个编号。每块的有效位占 256 字节，带上块头、位宽和填充后占 272 字节。合计 `8 × 272 = 2176` 字节。
- `dictionary` 负责三个名称的内容和位置。字典值走独立的整块压缩路径，这次用 LZ4，写出 43 字节。

再加上 32 字节块目录，一共 `32 + 2176 + 43 = 2251` 字节。即使只想读出一条名称，拿到短编号也还需要字典。不同页可以给同一名称分配不同的编号，不能拿它当跨页的设备类型 ID。

### 字典预算

如果每条日志都有一个唯一标识，硬给它们编短号会同时保存原始字符串和大量编号。写入器会先做[候选筛选](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L1766-L1892)，再在构造字典时[逐项检查预算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/dict.rs#L282-L365)。以这列普通字符串为例，以下是没有设置环境变量或字段选项时的行为。

| 检查 | 默认规则 | 本例 |
|---|---|---|
| 值的个数 | 少于 100 个就跳过 | 8,192 个 |
| 样本 | 最多抽取 4,096 个值，可靠样本中不同值比例达到 98% 就跳过，还会估计整页的不同值个数 | 样本只会出现很少几种名称 |
| 字典项数 | 最多取值个数的一半，上限 100,000 项 | 允许 4,096 项，只用了 3 项 |
| 字典内容 | 变长值的原始内容默认最多 8 MiB | `5 + 6 + 5 = 16` 字节 |
| 整体大小 | 字典内容、字典偏移和全部编号合计不得超过输入数据块的 80% | 估计 `16 + 4 × 4 + 8192 × 4 = 32800` 字节，在预算内 |

最后一行按每个编号 4 字节估算。此时还没有运行位打包，不能拿最后写出的 2,251 字节反推能否通过预算。字典一旦获选，写入器就用编号形成 MiniBlock。即使原来的字符串很长，整页也可以按这些短编号分块。

### 两条压缩路径

给字段加上 `lance-encoding:compression=none`，字典还会存在吗？把逐行编号和字典值分开试一次。

```python
for options in (
    {"lance-encoding:compression": "none"},
    {"lance-encoding:dict-values-compression": "none"},
):
    page = measure(names, pa.string(), options)
    assert "num_dictionary_items: 3" in page.encoding
```

| 字段设置 | 块目录 | 逐行编号 | 字典 | 合计 |
|---|---:|---:|---:|---:|
| 默认 | 32 | 2,176 | 43 | 2,251 |
| `compression=none` | 32 | 32,832 | 43 | 32,907 |
| `dict-values-compression=none` | 32 | 2,176 | 40 | 2,248 |

第二行的编号换成了 `Flat`。每个编号 4 字节，八个块各有 8 字节块头和填充。字典依然用 LZ4。第三行只有字典值的压缩被关掉了。这份字典太小，去掉 LZ4 反而少占 3 字节。这也说明设置字段参数时需要先分清自己要调整的是哪一块数据。

## 字符串的公共片段 {#strings}

每个采样文件都有唯一的路径，例如 `cam-left-00000/2025-06-25` 和 `cam-left-00001/2025-06-25`。给完整路径分配编号没有节省，但 `cam-left-` 和日期仍然有大量重复。**FSST**（Fast Static Symbol Table）从样本学习常见的字节片段，建立符号表，用短代码代替片段。解码时拿这一页的符号表逐段展开，就能还原原来的字节。

```python
paths = [f"cam-left-{i:05}/2025-06-25" for i in range(4096)]
for codec in (None, "none", "zstd"):
    options = {} if codec is None else {"lance-encoding:compression": codec}
    page = measure(paths, pa.string(), options)
    assert "num_dictionary_items: 0" in page.encoding
    print(codec, "Fsst" in page.encoding, "General" in page.encoding)
```

| 设置 | 此次在 `value_compression` 里看到的结构 | 页缓冲区字节数 |
|---|---|---:|
| 默认 | `Fsst` 包着 `Variable` | 44,896 |
| `none` | `Variable` | 119,424 |
| `zstd` | `General` 包着 `Variable` | 19,928 |

`Variable` 将变长值的起止位置和内容一起记录。FSST 先缩短每个字符串，依然可以从偏移找到单个压缩后的字符串。写入器把[每页一份的符号表](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/physical/fsst.rs#L4-L15)放在编码描述里。表里的 44,896 字节还要加上描述等开销，才能和完整文件大小对照。

`General` 表示又包了一层通用压缩。这里给出 `zstd` 后，写入器用普通变长布局组织这些路径，然后对每个块分别运行 Zstd。读者需要先解开目标块才能使用里面的偏移。压缩率有优势，随机取一行时多出来的解压工作也要算进去。

### 数据类型的影响

再把完全相同的路径作为二进制值写入。

```python
binary = measure([s.encode("utf-8") for s in paths], pa.binary())
assert "Fsst" not in binary.encoding
assert "Variable" in binary.encoding
```

这次页缓冲区占 119,424 字节。`2.2` 的[变长 MiniBlock 策略](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/compression.rs#L853-L907)会检查类型。没有显式指定压缩时，普通字符串在最长值至少 5 字节、数据块大小至少 32 KiB 时可进入 FSST 路径。这里的[数据块大小](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/data.rs#L990-L992)包含偏移。`Binary` 和 `LargeBinary` 不自动走这条路径。写入时如果已经把路径转成了二进制，内容再像字符串也不会改变这项判断。

### 大值的单独压缩

把每条记录加长到 40 KiB 以上。这里用连续的 `M` 作填充，好处是很容易看出通用压缩是否发生，实际的 JPEG 或视频片段通常没有这样的重复度。

```python
payloads = [f"cam-left-{i:05}/" + "M" * 40960 for i in range(10)]
page = measure(payloads, pa.string())
assert "FullZipLayout" in page.encoding
assert "CompressionAlgorithmZstd" in page.encoding
```

这次只有 10 个值，跳过页字典。最长值超过了默认选择 MiniBlock 的范围，进入 **FullZip** 布局。变长值沿用独立的边界，通用压缩可以对每个值分别执行。只要定位到一个值的范围，就不必为还原它而解压其他记录。本次输出的两个页缓冲区分别为 457、22 字节。

这里有两项不同的长度判断。普通值没有选中字典且没有手动指定布局时，[最长值小于 256 字节](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L387-L425)倾向于 MiniBlock。变长值已经选择 FullZip 后，若最长值**超过 32 KiB**，且数据块至少 32 KiB，才会在默认路径上尝试逐值通用压缩。这份 PyLance 包支持 Zstd，[默认压缩器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/physical/block.rs#L710-L729)优先使用它。

旧读者处理有空值的 LZ4 FullZip 页有兼容性问题。`2.2` 的[逐值通用压缩](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/compression.rs#L1097-L1152)只接受显式请求的 Zstd。在上面这组大字符串上指定 `lz4`，会收到警告并使用默认压缩器。检查 `page.encoding` 里的 `scheme` 才能知道文件最终采用了什么。

## 浮点数的字节排列 {#floats}

传感器读数保留为 `float32`。温度从 10.0 变为 10.5 再变为 11.0，每个值都不同，但逐个字节观察会发现三行的最高字节都是 `41`（十六进制）。

```python
import struct

for value in (10.0, 10.5, 11.0):
    print(value, struct.pack("<f", value).hex(" "))
```

![三个小端 float32 按字节位置重排，形成四条长度为 3 的字节流，重排前后仍为 12 字节。](bss.excalidraw.svg)

把每个值的第一个字节排到一起，接着收集第二个字节，依次类推，这个变换叫 **Byte Stream Split**（BSS）。图右侧蓝色和绿色两行全是 `00`，紫色一行全是 `41`。重排保留全部 12 字节，接下来的 Zstd 可以利用这些重复片段。读取时先解开 Zstd，再把每个位置上的四个字节拼回浮点数。

### 连续变化的读数

用 8,192 条逐渐上升的读数对照 BSS 的效果。

```python
readings = [10 + i / 1000 for i in range(8192)]
for options in (
    {},
    {"lance-encoding:compression": "zstd", "lance-encoding:bss": "off"},
    {"lance-encoding:compression": "zstd", "lance-encoding:bss": "on"},
    {"lance-encoding:compression": "zstd"},
):
    page = measure(readings, pa.float32(), options)
    print("ByteStreamSplit" in page.encoding, "General" in page.encoding)
```

| 设置 | 写入顺序 | 页缓冲区字节数 |
|---|---|---:|
| 默认 | 位打包 | 31,904 |
| Zstd，关闭 BSS | 位打包后压缩 | 29,536 |
| Zstd，开启 BSS | 字节重排后压缩 | 3,056 |
| Zstd，自动判断 BSS | 本次选择字节重排后压缩 | 3,056 |

第一行也用了位打包。这些正数的 32 位表示里，符号位始终为 0。每组可以少存这一位，其他位原样保留。BSS 路径能进一步利用每个字节位置上的规律。所有配置都读回相同的 Arrow `float32` 数组。

在 `2.2` 的定宽 MiniBlock 路径里，BSS 要与通用压缩配合。只设 `bss=on` 而不设通用压缩，写入器会[跳过 BSS](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/compression.rs#L180-L198)。

对 32 位和 64 位值，`auto` 根据[各字节位置的熵](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/physical/byte_stream_split.rs#L765-L808)做决定。这里可以把熵理解成一个位置上的字节值有多难预测。取值越集中，重排后越有机会形成便于压缩的连续片段。

## 压缩粒度 {#granularity}

同样指定 `lance-encoding:compression=zstd`，读一行要解压的范围取决于被压缩的数据放在哪儿。

| 压缩对象 | 还原一个值所需的工作 |
|---|---|
| MiniBlock 内的值 | 先找到目标块，通用压缩按块解开，再按内部编码取值 |
| 页字典 | 编号按块读取，字典值单独编码。首次查字典时还要准备共享的字典内容 |
| FullZip 中单独压缩的变长值 | 找到值边界后，单独解压该值 |

`2.2` 的通用压缩还可能被跳过。把路径实验缩小到四行试一下。

```python
few = [f"cam-left-{i:05}/2025-06-25" for i in range(4)]
page = measure(few, pa.string(), {"lance-encoding:compression": "zstd"})
assert "General" not in page.encoding
```

[MiniBlock 的通用压缩器](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/physical/general.rs#L265-L345)先检查内部编码器生成的第一个数据缓冲区，把整页各块在其中所占的字节加起来。总长不到 4 KiB 就保留内部编码。达到门槛后，各块各自压缩，只处理每块在第一个缓冲区里的那一段。如果这些段在压缩后的总长度没有变小，同样保留原编码。这个门槛和上一节的逐值压缩门槛属于不同路径。

在真实数据上选参数时，可以固定输入的行次序、页大小、格式版本，每次只调整一项。先看 `page.encoding` 确认走到了目标路径，再比较列的缓冲区字节数和完整文件大小。最后按应用实际的取数方式计时。按设备长时间扫描、从许多设备各抽一条记录，对解压粒度的要求就不同。若为了增加游程长度而调整整表顺序，还要同时检查其他列的大小和查询的读取范围。

## 版本边界 {#versions}

- `2.0` 使用更早的编码描述。这里拆解的 MiniBlock 和 FullZip 属于 `2.1` 起的结构编码体系，本文按 `2.2` 的块目录和压缩策略计数。
- 在 Lance `v15.0.0` 中，`2.3` 仍是实验性文件格式。新的通用无符号整数块可以表达 `Range` 和 `Delta`，浮点数还可以使用 ALP 等编码。这里的 `2.2` 页字典和 `2.3` 的块字典属于不同层次。看到 `dictionary` 字段也不能直接判断文件是 `2.3`。
- 升级读写端时，核对[文件版本的兼容性说明](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/file/versioning.md)。如果需要复现实验，写入时固定 `version="2.2"`，同时保留 PyLance 版本和字段元数据。

## 源码与延伸阅读

- [Lance File 2.1: Smaller and Simpler](https://www.lancedb.com/blog/lance-file-2-1-smaller-and-simpler) 介绍结构编码和压缩分层的设计背景。
- [2.2 的压缩器选择顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/versions/v2_2/compression.rs#L42-L134)把 MiniBlock、逐值和整块三条路径放在同一个实现里。
- [块头与缓冲区写入](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L477-L591)和[列统计的计算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-file/src/reader.rs#L763-L785)可以逐项核对开头的 404 和 60 字节。
- [字典默认预算](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive.rs#L60-L66)、[字典与布局的选择顺序](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-encoding/src/encodings/logical/primitive/structural_encoder.rs#L2476-L2524)和 [FSST 选择门槛](https://github.com/lance-format/lance/blob/v15.0.0/rust/compression/fsst/src/fsst.rs#L17-L25)对应字符串的几个实验。
