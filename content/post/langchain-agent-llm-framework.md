---
title: "LangChain：代理与 LLM 应用开发框架"
slug: langchain-agent-llm-framework
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "串联可互操作组件与第三方集成构建 LLM 应用，上层 Deep Agents 处理规划与子代理，复杂流程用 LangGraph。"
categories: ["技术实现"]
tags: [AI, 效率, 资源]
---

LangChain 是构建代理和 LLM 应用的框架，把可互操作组件和第三方集成串在一起，简化 AI 应用开发，并尽量在底层技术演进时保留决策空间。

## 它是做什么的

快速上手用 uv add langchain 安装，init_chat_model 初始化聊天模型后即可调用。需要更高级的代理编排时，官方推荐 LangGraph 构建可控代理工作流；JS/TS 对应 LangChain.js。

## 主要内容

- 组件串联：模型、提示、检索、工具调用等组件以统一接口组合。
- Deep Agents：建立在 LangChain 之上的高层包，内置规划、子代理、文件系统使用等常见代理能力。
- 调试与部署：LangSmith 用于 AI 代理与应用的开发、调试和发布跟踪。

## 使用前注意

框架集成多、版本迭代快，升级时优先看迁移指南和集成包版本。仓库核心包与周边工具链分开维护，实际项目依赖要锁版本，避免间接引入不兼容更新。

## 相关链接

- 项目地址：https://github.com/langchain-ai/langchain
