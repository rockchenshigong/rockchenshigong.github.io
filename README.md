# Rock Chen 的文章站

线上地址：<https://rockchenshigong.github.io/>

这里放的是我的文章、产品拆解和读书笔记。站点用 [VuePress 2](https://v2.vuepress.vuejs.org/)（vuepress-theme-hope）生成，本仓库只存放**构建后的静态文件**，由 GitHub Pages 直接从 `main` 分支根目录发布。

![作品集](https://github.com/user-attachments/assets/70f63286-fc1c-4f58-b727-8bea81637093)

## 相关站点

- 个人主页（Profile）：<https://personal-invictus.github.io/voice-helper-portfolio/>
- 作品发布站：筹备中，上线后链接放在这里，并加到 VuePress 源码的导航栏
- 社交媒体：Threads · Instagram · 小红书（链接待补）

## 目录说明

| 路径 | 内容 |
| --- | --- |
| `index.html`、`About me.html`、`Chen Hou Hsuan Resume.html`、`My Table of Content.html` | 首页、自我介绍、简历、目录 |
| `posts/` | 文章（`core/` 产品拆解，`all_art/` 其他文章） |
| `Medium专栏筹备/` | Medium 专栏草稿 |
| `article/` `category/` `tag/` `timeline/` | VuePress 自动生成的文章列表、分类、标签、时间线 |
| `backup/` | 旧版首页的备份页面 |
| `assets/` | VuePress 构建产物（JS/CSS，文件名带哈希） |
| `images/` `logo.*` `favicon.ico` | 图片资源 |
| `custom/` `index/` `framer/` `wix/` `spline/` | 早期试验用的独立页面 / 网站镜像 |
| `javascript/` | 页面用到的第三方脚本 |

## 如何更新

1. 在 VuePress 源码项目里写文章或修改配置。
2. 执行构建（例如 `pnpm docs:build`），得到 `dist` 目录。
3. **先清空本仓库里除 `.git`、`README.md`、`.nojekyll`、`.gitignore` 之外的旧构建文件**，再把 `dist` 里的内容复制进来。这样旧的哈希文件不会越积越多。
4. 提交并推送到 `main`，GitHub Pages 会在一两分钟内自动发布。

`.nojekyll` 用来关闭 GitHub Pages 的 Jekyll 处理，否则以下划线开头的文件（如 `spline/.../_assets`）不会被发布，请保留。
