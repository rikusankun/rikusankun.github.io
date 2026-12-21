---
title: "LlamaIndex：文档解析与 RAG 应用框架"
slug: llamaindex-rag-agent-framework
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "开源 RAG 与代理应用工具集，核心加三百多个集成包对接模型、嵌入与向量库，官方重心已转向文档解析产品。"
categories: ["技术实现"]
tags: [AI, 知识管理, 资源]
---

LlamaIndex 是一个构建代理应用的开源框架，早期以 RAG 工具集为人熟知，仓库现在把文档解析与抽取作为重点方向。

## 它是做什么的

Python 侧有两种起步方式：llama-index 起步包带核心与一批集成；或装 llama-index-core，再按需挑选对应集成包。核心与集成包的导入命名空间有明确区分，带 core 的是核心子模块，不带 core 的是集成包。

## 主要内容

- 三百多集成：可对接偏好的 LLM、嵌入模型和向量库提供方。
- 解析产品：LlamaParse 是企业级 OCR、解析、抽取与索引平台；LiteParse 是官方主推的免费轻量解析器方向。
- 公开基准：ParseBench 与 ExtractBench 用于解析和抽取能力的公开对比。

## 使用前注意

README 明确公司重心已转向解析产品，开源框架仍可使用但演进节奏需要关注。选型时先确认所需能力在开源核心还是企业平台提供，避免把商业服务能力误记进开源清单。

## 相关链接

- 项目地址：https://github.com/run-llama/llama_index
- 站内相关：[知识库与 RAG 的组织思路](/p/second-brain-architecture/)
