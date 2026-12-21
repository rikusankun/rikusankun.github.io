---
title: "Mirabase：Agent 的版本化上下文系统"
slug: mirabase-context-system
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "文件、知识库和长期记忆共用同一份数据，上下文编译器按 token 预算返回带出处的上下文包，可自托管或用云服务。"
categories: ["资源分享"]
tags: ["AI", "自托管", "知识管理"]
---

先说结论：Mirabase 是面向 AI Agent 的开源上下文系统，把版本化文件系统、知识库和长期记忆建在同一份数据上，再由上下文编译器按 token 预算返回带出处的上下文包。

这篇按仓库说明整理分层结构、接入方式和部署取舍。性能数据是项目在 LoCoMo 上的自测结果，换小模型不一定成立。

## 主要内容

- 文件层：每次变更生成不可变版本，可对比和回滚，支持主干和分支；文件和对话通过 REST 或 MCP 接入。
- 知识库：主干文本下一轮即可按词检索，后台再解析索引各文件版本，提供全文和语义搜索。
- 长期记忆：从文件和对话提炼的记忆标注来源版本和句子，文件变更时跟随更新；被取代的事实留在历史里。
- 上下文编译器：一次调用返回当前任务需要的出处段落和记忆，控制在 token 预算内；项目自测在 LoCoMo 上输入 token 比整段对话平均少八成左右。
- 接入：支持 Claude Code、Codex 等 MCP 客户端，也有 REST API、SDK 和 CLI；自托管用 Docker，云服务有免费额度。

## 使用前注意

- 自托管偏重，需要 Docker 约 6GiB 内存和 12GB 空闲磁盘，依赖 Postgres，不是能塞进桌面端的轻量形态。
- 记忆提炼需要接语言模型；云服务免费档有存储和写入额度，具体以官方定价页为准。

## 相关链接

- 项目地址：https://github.com/mirabase/mirabase
- [第二大脑的分层结构](/p/second-brain-architecture/)
