---
title: "Mem0：AI Agent 的记忆层"
slug: mem0-agent-memory-layer
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "给 Agent 提供用户、会话与代理三级记忆，支持 Python/Node SDK、自托管或云端部署，检索融合语义与关键词。"
categories: ["资源分享"]
tags: ["AI", "知识管理", "自托管"]
---

先说结论：Mem0 是一套给 AI 助手和 Agent 用的记忆层，开源部分用 Python 或 Node SDK 接入，也可以自托管服务端或使用云端平台。它负责把用户偏好、会话状态和 Agent 信息存下来，下次对话前检索相关记忆。

这篇按仓库说明整理它的分层、接入方式和检索口径。README 里的基准分数是项目在自家生产模型栈上自测，托管平台含开源 SDK 没有的专有优化，数字不能直接套到自建部署。

## 主要内容

- 三级记忆：按用户、会话和 Agent 状态分别留存，检索时可按 user_id 等条件过滤。
- 提取与检索：单次调用提取事实，Agent 确认过的动作信息同等入库；实体做跨记忆链接；召回同时走语义、BM25 关键词和实体匹配，再融合排序。
- 三种部署：库模式直接 pip 或 npm 安装做原型；Docker 或自托管服务端带仪表盘；云端平台免运维。
- 多语言与 CLI：提供 Python、Node SDK 和命令行工具；Agent Skills 可给编码助手补充集成知识。
- 模型依赖：运行需要一个 LLM 和嵌入模型，默认接 OpenAI，也可换其他支持的模型与嵌入后端。

## 使用前注意

- 开源 SDK 与托管平台的能力、检索口径不完全一致，看到的高分基准要区分是哪一侧跑出来的。
- 自托管要自己管理向量存储、备份和密钥；记忆内容是否外发取决于你选的部署方式。

## 相关链接

- 项目地址：https://github.com/mem0ai/mem0
- [第二大脑的分层结构](/p/second-brain-architecture/)
- [LangChain：Agent 与 LLM 应用框架](/p/langchain-agent-llm-framework/)
