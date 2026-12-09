# lance-fieldnotes

关于 Lance 文件、表与索引实现的个人学习笔记。站点使用 Hugo 和 OINK 构建，发布到 [GitHub Pages](https://ddupg.github.io/lance-fieldnotes/)。

## 本地预览

安装 Hugo `0.170.1` 后，在仓库根目录运行：

```sh
git submodule update --init
hugo server
```

打开终端输出的本地地址。文章放在 `content/notes/` 对应栏目下；流程图可以直接写 Mermaid 代码块，Draw.io 图可以用 Markdown 引用内嵌图源的 `.drawio.svg` 文件。

## 笔记目录

目前只有 `Indices`（`content/notes/indices/`）。它收录具体索引的布局和查询方式（如全文索引），也收录多种索引共用的机制（如索引 Remap）。同一栏目下先平铺文章；等某组笔记需要独立导航时，再设子栏目。

有实际文章时，再按主题增加 `Tables` 和 `Files`：`Tables` 讲 fragment、行标识、版本和 compaction 等表级机制；`Files` 讲单个 Lance 文件的布局、页和编码。跨栏目的文章按它要回答的核心问题归档：例如 compaction 如何选取并重写 fragment 放在 `Tables`，重写后索引如何保持可用放在 `Indices`。共用背景由对应主题的笔记集中说明，其他文章按需链接。

## 构建与发布

`hugo --minify` 将站点生成到 `public/`。Pull request 会检查站点构建，合入 `main` 后由 GitHub Actions 发布。
