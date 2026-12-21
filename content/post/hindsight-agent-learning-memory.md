---
title: "Hindsight：会学习的 Agent 记忆"
slug: hindsight-agent-learning-memory
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "记忆分事实、经历、观察、心智模型四类，支持写入、检索与反思三种操作，可自托管或接云端，内置 MCP 端点。"
categories: ["资源分享"]
tags: ["AI", "知识管理", "自托管"]
---

先说结论：Hindsight 是一套 Agent 记忆系统，README 的定位是让代理学会而不只是记住对话历史。记忆按类型分库存放，提供 retain 写入、recall 检索和 reflect 反思三种操作，可 Docker、pip 嵌入自托管，也可以接云端。

这篇按仓库说明整理它的记忆结构、检索方式和部署选择。仓库原名 vectorize-io/hindsight，公司更名后迁到 hindsightai/hindsight；README 里的基准排名由项目发布，其他系统分数多为厂商自测，阅读时注意口径。

## 主要内容

- 四类记忆：世界事实、代理自身经历、带证据计数的观察（去重后的信念）、由观察和事实综合出的心智模型；记忆放在隔离的 bank 里，不跨库串。
- 三种操作：retain 用 LLM 抽取事实、时间和实体后规范化入库；recall 并行走语义、关键词、图谱和时间四条策略，融合并重排；reflect 对已有记忆做更深分析，形成新关联。
- 后台整理：相关事实在后台沉淀成观察，新证据只会增强、削弱或扩展既有信念；心智模型是对固定问题的常驻答案，读取不触发检索和 LLM 调用。
- 接入面：Python、Node、Go、CLI 和 REST API；内置每个 bank 的 MCP 端点；带 LLM 包装器，包一层 OpenAI 或 Anthropic SDK 即可自动存取。
- 部署与模型：支持 Docker、pip 嵌入式、Helm 和云端；可接 25 家以上 LLM 提供方，包括 Ollama、LM Studio、llama.cpp 等本地后端。

## 使用前注意

- 自托管服务端需要 PostgreSQL 加 pgvector（或 Oracle AI Database），生产部署前先评估存储和备份。
- 内置的决策、重排和嵌入小模型可自行部署，也可走托管推理；选本地模型前先核对自己机器的显存和内存。

## 相关链接

- 项目地址：https://github.com/hindsightai/hindsight
- [LangChain：Agent 与 LLM 应用框架](/p/langchain-agent-llm-framework/)
- [LlamaIndex：RAG 与 Agent 框架](/p/llamaindex-rag-agent-framework/)
