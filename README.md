# lance-fieldnotes

关于 Lance 文件、表与索引实现的个人学习笔记。站点使用 Hugo 和 OINK 构建，发布到 [GitHub Pages](https://ddupg.github.io/lance-fieldnotes/)。

## 本地预览

安装 Hugo `0.171.0` 后，在仓库根目录运行：

```sh
git submodule update --init
hugo server
```

打开终端输出的本地地址。文章放在 `content/notes/` 对应栏目下；流程图可以直接写 Mermaid 代码块，Draw.io 图可以用 Markdown 引用内嵌图源的 `.drawio.svg` 文件。

## 构建与发布

`hugo --minify` 将站点生成到 `public/`。Pull request 会检查站点构建，合入 `main` 后由 GitHub Actions 发布。
