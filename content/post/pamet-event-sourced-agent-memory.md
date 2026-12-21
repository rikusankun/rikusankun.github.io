---
title: "Pamet：事件溯源的本地 Agent 记忆层"
slug: pamet-event-sourced-agent-memory
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "Rust 单二进制加 SQLite 的本地记忆层，事件日志只增不改，实时库是可重建的物化视图，运行时离线可用。"
categories: ["资源分享"]
tags: ["AI", "自托管", "知识管理"]
---

先说结论：Pamet 是一个本地优先的 Agent 记忆层，用 Rust 单二进制加单个 SQLite 文件运行。它的核心思路是事件日志为真相，可查询的数据库只是从日志折出来的物化视图，可以整库重建。

这篇按仓库 README 整理项目定位、结构和注意事项。项目很新，仓库星数很少，下面的性能数字都是项目在自己记忆库上测的，不代表通用基准。

## 主要内容

- 事件溯源：每一次写入决定、检索、整理和结果都追加到只增不改的事件日志里；记忆、向量、墓碑和摘要都能从日志逐字节重建。
- 确定的写入策略：写入走 store、merge、supersede、skip、review 五种结局并全部留痕，不是让模型自由发挥。
- 混合检索：sqlite-vec 向量语义搜索加 SQLite FTS5 全文，用 RRF 融合；嵌入用本地冻结的 ONNX 模型，运行时零网络调用，只有首次拉模型联网。
- 交付形态：CLI 不是常驻守护进程，每次命令操作挂载的数据文件；可选编译 MCP 标准服务器和 Postgres 后端。

## 使用前注意

- 项目处于早期，没有独立第三方验证；默认嵌入模型偏英文语料，中文召回质量要自己实测。
- supersede 判定靠规则和阈值，长对话里存在误判可能；把它当结构参考，别直接当成品用。

## 相关链接

- 项目地址：https://github.com/thewulf7/pamet
- [第二大脑的分层结构](/p/second-brain-architecture/)
- [酒馆三层记忆总览](/p/st-memory-tiers-overview/)
