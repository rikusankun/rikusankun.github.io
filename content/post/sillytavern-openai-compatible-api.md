---
title: "SillyTavern 接第三方 OpenAI 兼容接口教程"
slug: sillytavern-openai-compatible-api
date: 2026-12-22T01:31:00+08:00
lastmod: 2026-12-22T01:31:00+08:00
draft: false
description: "Chat Completion 方式接入 OpenAI 兼容 API，填好 Base URL、模型名和密钥，流程与接 Ollama 相通。"
categories: ["技术实现"]
tags: ["SillyTavern", "AI"]
---

先说结论：酒馆前端不绑死某一家模型后端。只要对方提供 OpenAI 兼容的 Chat Completion 接口，就能在酒馆里接入，填法和本地接 Ollama 是同一套思路。

这篇讲通用接入流程：准备好渠道给的接口地址、模型 ID 和 API Key，在酒馆里选对接口类型，填完连接测试即可。本地 Ollama 是回环地址、不需要 Key，第三方渠道一般是公网地址、必须带 Key。

## 主要内容

- 准备材料：模型渠道提供的 Base URL、模型名称（模型 ID）、API Key；确认本机网络能访问该渠道。
- 在酒馆顶部插头图标打开接口面板，API 类型选 Chat Completion，Source 选 Custom（OpenAI Compatible）。
- 依次填写 Base URL、模型名和密钥，点连接测试；通过后在聊天框发一句短问题，确认有正常正文回复。
- 上下文长度、记忆和对话历史由酒馆侧管理；切换后端时角色卡和世界书不需要重配。

## 使用前注意

- 401 一般是密钥填错或失效；404 多为模型名拼写不对；回复很短或只有思考内容，检查上下文长度和思考开关。
- API Key 不要贴到公开截图或文档里；不同渠道的模型能力差别很大，角色扮演效果要自己测一轮。
- 本地接 Ollama 的基础流程见 [SillyTavern 接入 Ollama 新手流程](/p/sillytavern-ollama-setup/)，空回复排查见 [这篇](/p/sillytavern-ollama-no-reply/)。

## 相关链接

- [SillyTavern 前端项目概览](/p/sillytavern-frontend-overview/)
