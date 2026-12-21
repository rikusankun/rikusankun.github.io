---
title: "Unity Catalog：开放的数据与 AI 资产目录"
slug: unitycatalog-open-catalog
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "统一治理表格数据、文件、函数、模型与代理资产，开源 API 与实现，兼容 Hive 与 Iceberg 目录接口。"
categories: ["资源分享"]
tags: [资源, 知识管理, 效率]
---

Unity Catalog 是一个开放的多模态目录，用来统一治理数据、AI 与上下文中的各类资产，提供 OpenAPI 规范和开源实现。

## 它是做什么的

同一个接口下可以管理表格数据、非结构化文件、函数、AI 模型、代理和 MCP 资产。实现兼容 Apache Hive 的 Metastore API，也兼容 Apache Iceberg 的 REST 目录 API，底层格式覆盖 Delta Lake、Iceberg、Hudi、Parquet、JSON、CSV 等。

## 主要内容

- 统一目录：把数据表、文件、函数、模型和代理放进同一套治理、审计与权限体系。
- 多引擎开放：目录里的数据可以被主流计算引擎读取，不绑定单一存储或计算栈。
- 本体层原型：README 提到 Unity Ontology 作为面向代理与人的治理上下文层，包含业务定义、外部知识片段、领域划分与内置 MCP 端点，目前处于原型阶段。

## 使用前注意

项目是 LF AI and Data Foundation 下的沙箱项目，Apache 2.0 许可。生态合作方包括云厂商、数据栈与 RAG 框架，但本体相关能力仍在路线图推进中，正式选型前需要对照官方文档核对当前版本支持范围。

## 相关链接

- 项目地址：https://github.com/unitycatalog/unitycatalog
