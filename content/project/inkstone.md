---
title: "Inkstone"
slug: inkstone
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-11-09"
draft: false
status: "开发中"
tagline: "能自己部署的付费阅读平台"
tech: ["Next.js", "TypeScript", "Prisma", "PostgreSQL"]
repo: "https://github.com/rikusankun/Inkstone"
---

## 现在长什么样

Next.js 14 全栈的付费阅读平台：Markdown 写作、免费试读若干段落、单篇解锁、会员体系、后台管理都在一个项目里。个人使用免费，商业用途需要授权。

在线演示挂在 Vercel 上，数据库走 PostgreSQL，Prisma 管模型和迁移。定位是给个人作者一个不依赖平台抽成的自托管方案。

## 变更记录

{{< step date="2026-11-08" type="起念" title="骨架和后台先做出来" >}}
一天之内把核心骨架、文章模型和后台面板做出来，先确认整条链路能跑通：写稿、发布、试读、解锁。
{{< /step >}}

{{< step date="2026-11-09" type="调整" title="定价改成可自定义，渲染补 Markdown" >}}
原来价格写死在代码里，改成后台能自定义单篇和会员价格。同时补上 Markdown 渲染和删除前的二次确认——误删文章是这类平台最容易出的事故。
{{< /step >}}

{{< step date="2026-11-09" type="调整" title="结算改成兑换码，不接第三方支付" >}}
接支付需要商户资质和回调维护，对个人自托管来说太重。改成兑换码体系：作者线下收款、后台发码、读者兑换解锁，结算逻辑全在自己手里。
{{< /step >}}

## 下一步

章节级的付费粒度还没做，现在是整篇解锁。另外后台缺少文章数据的导出。
