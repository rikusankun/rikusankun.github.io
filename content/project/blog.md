---
title: "陆间山舍（博客）"
slug: blog
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-12-24"
draft: false
status: "开发中"
tagline: "自己的站点，自己写的东西才有地方落"
tech: ["Hugo", "Stack", "SCSS", "GitHub Actions"]
repo: "https://github.com/rikusankun/rikusankun.github.io"
---

## 现在长什么样

Hugo + Stack 主题的静态博客，推 main 就自动构建部署到 GitHub Pages。首页有统计条（文章、分类、标签），导航分首页、项目、归档、分类、标签、搜索、关于，文章统一走 `/p/:slug/`，有独立的项目档案板块。

内容和样式都自己改：自托管 Noto Sans SC 字体、首屏图片和字体做了预加载、配色和卡片按 Vivia 风格重写。写作侧有一套本地规则库加 check.py 做红线自检，发文前跑一遍再提交。

## 变更记录

{{< step date="2026-10-15" type="起念" title="先有一个能发文章的地方" >}}
用 Hugo + Stack 起站，接 GitHub Pages。要求只有一条：写完 Markdown 推上去就能看，不碰服务器。
{{< /step >}}

{{< step date="2026-12-21" type="调整" title="一天补完字体、性能和大批文章" >}}
把 Noto Sans SC 字体自托管到站内，不再走外部 CDN；首屏图片和字体加预加载；同一天批量补了上百篇开源项目和 AI 工具的介绍，并统一了标签体系。
{{< /step >}}

{{< step date="2026-12-21" type="调整" title="首页加统计条" >}}
文章、分类、标签三个数字直接摆在首页，点进去对应归档和分类页。阅读量和这些数字无关，纯粹是让自己知道写了多少。
{{< /step >}}

{{< step date="2026-12-23" type="调整" title="开始写工具类长文" >}}
第一篇完整的产品向文章写的是 context-baton 会话切窗工具，核实过仓库再写，节省比例按项目自测口径标注，不写成实测收益。
{{< /step >}}

{{< step date="2026-12-24" type="调整" title="加项目档案板块" >}}
文章解决不了"同一个项目方案改了几次"这个问题，于是单开 `/project/` 板块，一项目一页，页内用时间线记变更。
{{< /step >}}

## 下一步

搜索索引目前只覆盖文章，项目页还搜不到。另外 Google Search Console 收录有异常，还没查。
