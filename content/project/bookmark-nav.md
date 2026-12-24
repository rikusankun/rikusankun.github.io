---
title: "bookmark-nav"
slug: bookmark-nav
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-12-20"
draft: false
status: "开发中"
origin: "二开 · 基于 Pintree"
tagline: "自己的导航站，书签分组和图标自己抓"
tech: ["Next.js", "React", "Prisma", "Tailwind CSS"]
repo: "https://github.com/rikusankun/bookmark-nav"
---

## 现在长什么样

个人导航与书签收藏站，基于 Pintree 二次开发。书签分组整理、聚合导航、起始页在一套界面里，点一个链接自动抓标题、描述和图标，抓回来存库，不用手填。

技术栈 Next.js + Prisma + Tailwind，数据库走 PostgreSQL，用 Vercel 部署并自动跑迁移。

## 变更记录

{{< step date="2026-08-24" type="起念" title="从 fork 出来的静态页开始" >}}
起点是一个静态 index.html，同一天做了一轮现代化重构。这个阶段还在摸索要做什么形态。
{{< /step >}}

{{< step date="2026-10-15" type="推翻" title="清空重来，换成完整应用" >}}
静态页撑不住书签管理，把仓库内容清空，按 Next.js + Prisma 的完整应用重写。
{{< /step >}}

{{< step date="2026-10-20" type="修正" title="一次性修掉安全和部署问题" >}}
这天集中补了六处：抓取接口加 SSRF 校验和请求长度限制、去掉写死的兜底密钥、数据库不可达时页面降级、Prisma 迁移基线化、后台强制动态渲染。
{{< /step >}}

{{< step date="2026-12-20" type="调整" title="README 拆中英双份，修构建" >}}
README 拆成中英两版带切换，同时给构建补了占位的 DATABASE_URL，避免 CI 里没数据库就构建失败。
{{< /step >}}

## 下一步

图标抓取对反爬站点还会失败，没有重试队列。
