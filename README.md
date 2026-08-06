# dandandd7.github.io

我的技术博客，基于 **Hugo + GitHub Pages** 构建。

## 技术栈

- [Hugo](https://gohugo.io/) 静态站点生成器
- [GitHub Pages](https://pages.github.com/) 托管
- GitHub Actions 自动构建部署

## 发布流程

1. 新文章放到 [`content/posts/`](content/posts/) 下，Markdown 格式
2. frontmatter 包含四个字段：

   ```yaml
   ---
   title: "文章标题"
   date: 2026-08-06
   tags: ["tag1", "tag2"]
   author: "dandandd7"
   ---
   ```

3. 提交 PR → 合并到 `main` 分支后自动部署

## 本地预览

```bash
hugo server -D
```

访问 http://localhost:1313
