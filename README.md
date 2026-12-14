# 词间 · CET 词汇学习

一个面向大学英语四六级备考的单文件词汇学习网页，支持文章阅读、点词查询、生词收藏、复习测验和词表导入等功能。

## 在线访问

- GitHub Pages：<https://lii-dev.github.io/cet-vocab-learning/>
- Gitee 源码仓库：<https://gitee.com/jinchenglili/cet-vocab-learning>

> Gitee Pages 服务目前已下线，因此 Gitee 仓库仅作为源码托管；网页演示请使用 GitHub Pages。

## 功能特点

- **单文件部署**：所有 HTML、CSS 和 JavaScript 都集中在 `index.html` 中，无需构建工具和后端服务。
- **阅读与查词**：在阅读页面点击单词即可查看释义、例句等信息。
- **生词管理**：可收藏单词，并在词表中集中查看和管理。
- **复习测验**：提供复习卡片和选择题等练习形式。
- **本地保存**：学习记录保存在浏览器 `localStorage` 中，刷新页面后仍可保留。
- **响应式界面**：适配桌面端和移动端浏览。

## 本地运行

直接用浏览器打开 `index.html` 即可。

如果浏览器对本地文件的某些能力有限制，也可以在当前目录启动一个静态服务器：

```bash
python -m http.server 8000
```

然后访问：

```text
http://localhost:8000
```

## 部署说明

### GitHub Pages

1. 将 `index.html` 推送到仓库的 `main` 分支。
2. 进入仓库 **Settings → Pages**。
3. 将 Source 设置为 `Deploy from a branch`。
4. 选择 `main` 分支和 `/ (root)` 目录并保存。
5. 等待 GitHub Pages 构建完成。

### Gitee

Gitee 仓库用于保存源码。由于 Gitee Pages 已停止服务，当前不能直接通过 Gitee Pages 生成在线访问地址；可将 `index.html` 部署到 GitHub Pages、Vercel、Cloudflare Pages、对象存储或其他静态托管平台。

## 技术栈

- 原生 HTML
- 原生 CSS
- 原生 JavaScript
- PDF.js（通过 CDN 加载，用于 PDF 阅读相关功能）
