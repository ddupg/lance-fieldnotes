---
title: Blob
description: 用九个字节演示如何定位一张照片、只读其中一段，再比较外部引用和导入副本，理解改写、合并、清理后哪些字节还能读到。
weight: 25
---

本文基于 Lance `v15.0.0`。Blob v2 用于图片、音频、视频等二进制大对象，需要 Lance 文件格式 2.2 或更高版本。

一张照片表有两列，`id` 标识记录，`photo` 存照片。统计哪几行缺照片，只需判断 `photo` 是否为 NULL。预览时可以[只读文件头](#ranges)，送进模型时才需要整张图片。

Lance 把**定位照片的信息**和**照片的字节**分开，前者叫描述符（descriptor）。每次提交都会生成一个可独立读取的版本，叫作快照。描述符随快照保存。照片本身可以[导入表中或留在外部文件里](#ingest)。这一选择会影响读取旧快照时看到的内容，也决定了[谁负责清理文件](#ownership)。

## 示例表与外部引用 {#example}

用 `python -m pip install pylance==15.0.0 pyarrow` 安装依赖。下面用短单词代替图片，方便逐字节核对。保留管理临时目录的 `root`，在同一 Python 会话中运行示例。

外部文件 `photos.bin` 存着 `pearapple`。为 `id = 20` 的照片指定一段范围，从文件偏移 4 开始的 5 个字节就是 `apple`。

```python
import tempfile
from pathlib import Path

import lance
import pyarrow as pa

root = tempfile.TemporaryDirectory()
folder = Path(root.name).resolve()
source = folder / "photos.bin"
source.write_bytes(b"pearapple")

photo = lance.blob_field("photo", inline_size_threshold=4)
values = lance.blob_array([
    b"pear",
    lance.Blob.from_uri(source.as_uri(), position=4, size=5),
    b"",
    None,
])
data = pa.table({"id": [10, 20, 30, 40]}).append_column(photo, values)
ds = lance.write_dataset(
    data, folder / "ref.lance", data_storage_version="2.2",
    allow_external_blob_outside_bases=True,
)
rows = ds.to_table(columns=["id", "photo"]).to_pylist()
apple = rows[1]["photo"]
assert (apple["kind"], apple["position"], apple["size"]) == (3, 4, 5)
```

对每个非空值，写入端接收字节 `data` 或地址 `uri`，二者只能填一个。指定外部区间时，起点 `position` 和长度 `size` 要一起给，长度必须大于零。

对于输入的 URI，默认的 `reference` 模式只记录外部引用。通常 URI 要落在表已登记的存储根路径下。这个例子只为引用自建的临时文件设置了 `allow_external_blob_outside_bases=True`，允许记录登记范围以外的路径。

### 描述符与空值

普通扫描 `ds.to_table()` 默认返回描述符。上面四行分别是以下情况。

| id | 写入值 | 默认读到的 `photo` | 读取完整内容 |
|---:|---|---|---|
| 10 | 4 个字节 | `kind=0`，`size=4` | `b"pear"` |
| 20 | 外部文件的一段 | `kind=3`，`position=4`，`size=5` | `b"apple"` |
| 30 | 长度为零的字节串 | `kind=0`，`size=0` | `b""` |
| 40 | 缺少照片 | `None` | `None` |

每个描述符有五个字段。`kind` 决定如何用 `blob_id`、`blob_uri` 和所属数据文件找到对象，随后用 `position` 和 `size` 定位其中一段。**判断空值不能只看长度。** 例如写入整个外部文件的 URI，省略区间后也会记下 `size=0`，读者此时要查询对象的实际长度。

## 按需读取 {#ranges}

### 范围读取

取 apple 内部从偏移 1 开始的 3 个字节。请求里的三个数字依次表示选哪行、从这个 Blob 的哪里开始读、读多少字节。

```python
result = ds.read_blob_ranges("photo", [(1, 1, 3)], selector="indices")
assert result == [(0, 1, b"ppl")]
```

`selector="indices"` 时，第一个 1 指当前表里从 0 开始数的第二行，业务 `id` 是 20。第二个 1 要从这行的 Blob 开头算起。

![photos.bin 中 apple 的起点是偏移 4，Blob 内偏移 1、2、3 对应文件偏移 5、6、7](blob-range.excalidraw.svg)

图中上下两排数字分别是文件偏移和 Blob 内偏移。加上描述符的 `position=4`，Blob 内的区间 `[1, 4)` 就对应文件里的 `[5, 8)`，正好是绿色的三个字节 `ppl`。返回值 `(0, 1, b"ppl")` 依次给出请求序号、物理行地址和读出的字节。请求不能超过这个 Blob 的边界，即便原文件里还有其他字节。

### 整批读取与文件句柄

要整批读完整图片可以用 `read_blobs`，它返回一组行地址与字节的配对。解码器需要文件句柄时用 `take_blobs`，把一段 Blob 当成独立文件按需读取。

```python
payloads = ds.read_blobs("photo", indices=[0, 1, 2, 3], preserve_order=True)
assert [value for _, value in payloads] == [b"pear", b"apple", b"", None]

with ds.take_blobs("photo", indices=[1])[0] as handle:
    handle.seek(1)
    assert handle.read(3) == b"ppl"
```

这两个接口都需要指定一种选行方式。`read_blob_ranges` 用 `selector` 表达同样的选择。

| 方式 | 数字的含义 |
|---|---|
| `indices` | 当前快照中的可见行序号，从 0 开始，跳过已删除行 |
| `addresses` | 物理行地址 `_rowaddr`，由行分组编号和组内偏移组成 |
| `ids` | 行 ID `_rowid`。默认等于物理地址，启用稳定行 ID 后可在行移动后保持不变 |

三者都不能直接填业务列 `id`。本例只有一个行分组，第二行的三种标识恰好都是 1，业务 `id` 却是 20。

## 引用与导入 {#ingest}

用同一批输入再写一张表。这次用 `ingest` 把那 5 个字节复制到 Lance 管理的存储中。两张表都停在版本 1，只把外部文件中的 `apple` 换成同样长的 `mango`。

```python
copied = lance.write_dataset(
    data, folder / "copy.lance", data_storage_version="2.2",
    external_blob_mode="ingest",
)
desc = copied.to_table(columns=["photo"])["photo"][1].as_py()
assert (desc["kind"], desc["position"], desc["size"]) == (1, 0, 5)

source.write_bytes(b"pearmango")
assert ds.version == copied.version == 1
assert ds.read_blobs("photo", indices=[1])[0][1] == b"mango"
assert copied.read_blobs("photo", indices=[1])[0][1] == b"apple"
```

![改写 photos.bin 后，ref.lance 读到 mango，copy.lance 从 sidecar 读到 apple](blob-copy.excalidraw.svg)

图中两张表最初读到的都是 apple。写入时把内联上限调成 4 字节，恰好 4 字节的 pear 留在数据文件内。导入的 5 字节 apple 存在单独的附属文件（sidecar）开头，所以 `copy.lance` 里这行的 `position` 变成 0。之后每次读它，都只需访问这个副本。

外部引用固定了 URI 和区间，描述符里没有内容哈希或对象版本。**固定表版本也无法冻结外部对象的内容。** 做可复现训练时，可以引用承诺不变且保留足够久的对象，或者导入副本并保留训练用的表版本。

## 对象归属与清理 {#ownership}

### 六种存储位置

每个版本用一份快照清单（manifest）记录数据文件和可用的存储根路径（`base_paths`）。没有开启 Managed 存储时，对于直接写入或从外部导入的字节，写入端按大小在前三种位置中选择。下表列出默认阈值，示例将内联上限改成了 4 字节。

| `kind` | 含义 | 字节所在位置 |
|---|---|---|
| 0 · Inline | 不超过 64 KiB | 所属数据文件内，`position` 为文件内偏移 |
| 1 · Packed | 超过 64 KiB，至多 4 MiB | 多个值可共用一个 sidecar，`blob_id` 在所属数据文件内标识它 |
| 2 · Dedicated | 超过 4 MiB | 一个值独占一个 sidecar，从偏移 0 开始 |
| 3 · External | 外部引用 | 绝对 URI，或注册路径加相对路径，保留与删除由外部决定 |
| 4 · Managed | Lance 管理，继承存储位置 | 相对于所属数据文件采用的存储根路径 |
| 5 · ManagedWithBase | Lance 管理，显式选择存储位置 | `blob_id` 指向 manifest 中的 `base_paths` 条目 |

### 合并文件时的引用

假设旧数据文件是 `data/A.lance`，Packed 值所在的 sidecar 放在 `data/A/` 下。把描述符照抄进 `data/B.lance`，相同的 `blob_id` 就会指向 B 名下的文件。重写时如何保留原来的字节？

在表的列定义（schema）元数据中启用 `lance.blob.managed=true` 后，合并小文件（compaction）时可以把旧 sidecar 的相对路径和区间直接写进 Managed 描述符。

![A.lance 的 Packed 描述符和 B.lance 的 Managed 描述符指向同一个 sidecar](blob-managed.excalidraw.svg)

图中 A 和 B 共用同一个存储根路径。A 靠文件名和 `blob_id` 找到 sidecar，B 通过 `blob_uri` 直接指向 `data/A/` 下的原文件。两者都从 `[0, 5)` 读到 apple，重写时无需复制照片。

清理历史版本时，需要先找出仍被保留的快照所引用的对象。之后即便清理了 `A.lance`，只要还有受保护的快照引用这个对象中的一段，整个对象都要保留。新建的 Managed 对象通常在 `_blobs/` 下，接管的旧对象可以留在 `data/A/` 下。

## 兼容性

旧式 Blob 列是带 `lance-encoding:blob` 标记的二进制列。能否保留原文件、只让新数据使用 Blob v2，取决于原表的文件格式。

| 原文件格式 | 迁移方式 |
|---|---|
| 2.0、2.1 | 追加时显式选择 `data_storage_version="2.2"`，新旧文件可以共存，表的默认文件版本不变 |
| 0.1 | 不能混写 0.1 和 2.x 文件。需要读出原数据，重写成使用 2.2 或更高版本的新表 |

例如 pear 的照片在旧的 2.1 文件里，apple 的照片写进新追加的 2.2 文件。同一列首次提交 Blob v2 文件后，新快照对两行都返回五字段描述符。pear 会显示为 Inline，仍指向旧文件里的原字节。读旧快照时，schema 仍保持原样。依赖描述符字段顺序的程序要检查这个差异。

Managed 需要读写两组功能标记都包含 `FLAG_MANAGED_BLOBS`（16384）。启用后撤销配置或恢复旧快照，后续版本仍保留标记。启用前要先升级或停止旧清理任务。已打开的旧句柄可能仍按 A 的生命周期删除 sidecar，造成 B 引用的内容丢失。

## 源码与规范

- 读写路径见 [BlobKind](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-core/src/datatypes.rs#L609-L637)、[默认阈值](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/blob/thresholds.rs#L13-L15)、[写入分流](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/blob/write.rs#L1366-L1454)、[对象定位](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/blob/locate.rs#L380-L420)和 [Python 读取接口](https://github.com/lance-format/lance/blob/v15.0.0/python/python/lance/dataset.py#L1819-L2009)。
- 保留与升级见[快照保留规则](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/format/table/blob.md#snapshot-lifetime)、[追加时的文件版本检查](https://github.com/lance-format/lance/blob/v15.0.0/rust/lance-table-runtime/src/write/insert.rs#L410-L431)和[新旧 Blob 混读规则](https://github.com/lance-format/lance/blob/v15.0.0/docs/src/guide/blob.md#L160-L181)。
