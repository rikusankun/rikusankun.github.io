---
title: "Open-Self（研究）"
slug: open-self
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-12-17"
draft: false
status: "参考"
origin: "他人开源 · 只读研究"
tagline: "别人的个人上下文层，拿来对记忆设计"
tech: ["TypeScript", "MCP"]
---

## 现在长什么样

Open-Self 是一套面向 AI 代理的个人上下文层：把决定、偏好、承诺、关系、事件和事实连同来源、时间、范围、置信度、敏感度一起存起来，再按任务编译成一份有边界、可解释的上下文包，通过 MCP、面板或 JS API 交给各个客户端。

我这边是只读研究，不改代码。看它是怎么给记忆打元数据、怎么做上下文编译和预算裁剪，用来对照自己在 zhuo 里的记忆设计。

## 变更记录

{{< step label="建档" type="起念" title="想知道成熟项目怎么标注记忆的置信度" >}}
zhuo 的记忆只有新鲜度三态。Open-Self 把来源、时间、范围、置信度、敏感度都做成字段，这套元数据设计值得抄思路，所以拉下来读。
{{< /step >}}

## 说明

上游项目：[Open-Self](https://github.com/Open-Self/Open-Self)（MIT）。本地这份是阅读用的副本，没有我的改动。
