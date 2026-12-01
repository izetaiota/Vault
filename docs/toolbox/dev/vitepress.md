---
title: VitePress
description: Vue 驱动的静态文档站点生成器，Markdown 直接成站，本知识库即用它搭建
---

# VitePress

[VitePress](https://vitepress.dev/zh/) 是 Vite + Vue 驱动的静态站点生成器，专为文档与知识库场景设计：写 Markdown 就出站，自带导航、侧边栏、本地搜索与代码高亮，构建产物是纯静态文件，随处可部署。**本知识库（Vault）就是用它搭建的**，基于 Vite 的开发服务器带即时热更新。

## 核心特点

- **Markdown 即路由**：`.md` 文件按路径生成页面，无需配置路由
- **默认主题开箱即用**：首页 hero、导航栏、多侧边栏、本地搜索、深色模式
- **代码高亮**：内置 Shiki，支持行高亮、行聚焦等扩展语法
- **容器语法**：`::: tip / info / warning / danger / details` 提示块
- **部署简单**：静态产物可发 GitHub Pages / Netlify / Vercel 等，官方提供 Actions 工作流模板

## 快速开始

前置：Node.js 22 及以上。

```bash
npm add -D vitepress@next   # 官方快速开始当前安装 2.0 预发布版（1.x 为稳定版）
npx vitepress init          # 运行安装向导，生成目录结构与配置
```

向导会在 `package.json` 注入脚本：

| 命令 | 说明 |
| --- | --- |
| `npm run docs:dev` | 开发服务器（默认 `localhost:5173`，热更新） |
| `npm run docs:build` | 生产构建，输出到 `docs/.vitepress/dist` |
| `npm run docs:preview` | 本地预览构建结果（默认 4173 端口） |

## 部署要点

- 部署在子路径（如 `user.github.io/repo/`）时，配置里必须设 `base: '/repo/'`，否则资源 404
- GitHub Pages 用官方 [deploy.yml 工作流模板](https://vitepress.dev/zh/guide/deploy)，仓库 Settings → Pages 的 Source 选 GitHub Actions
- `.vitepress/cache` 与 `.vitepress/dist` 记得进 `.gitignore`

## 使用提示

- VitePress 是**纯 ESM 包**：`package.json` 需 `"type": "module"`，或配置文件用 `.mjs`/`.mts` 后缀
- 站点配置在 `docs/.vitepress/config.ts`：导航、侧边栏、搜索、界面文案（中文界面可逐项定制）都在这里
- 新增页面后在 `sidebar` 登记才会出现在侧边栏

## 参考链接

- [快速开始（官方指南）](https://vitepress.dev/zh/guide/getting-started)
- [部署指南](https://vitepress.dev/zh/guide/deploy)
- [默认主题配置](https://vitepress.dev/zh/reference/default-theme-config)
