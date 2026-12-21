---
title: "HexStrike AI：MCP 渗透测试框架"
slug: hexstrike-ai-mcp-framework
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "多代理架构的 AI 安全测试框架，集成上百安全工具与多个自主代理，仅限授权环境下的安全研究与演练使用。"
categories: ["技术实现"]
tags: [AI, 资源]
---

HexStrike AI 是一套基于 MCP 的网络安全自动化平台，采用多代理架构，README 把它描述为 AI 驱动的渗透测试框架。

## 它是做什么的

框架把安全工具和自主代理组合在一起：代理负责决策与编排，工具执行具体侦察、扫描与分析动作。README 标注集成了上百个安全工具和十余个自主代理，这些数字以仓库当前版本为准。

## 主要内容

- 多代理协作：代理之间按职责分工完成安全测试流程。
- MCP 接入：通过 MCP 方式对接工具与代理能力。
- Python 实现：要求 Python 3.8 以上，许可为 MIT，项目由 OTT Cybersecurity LLC 开发。

## 使用前注意

渗透测试工具只能在授权范围内使用：自己的实验环境、靶场，或获得书面授权的客户系统。未经许可扫描、攻击第三方系统属于违规甚至违法行为。工具链输出需要人工复核，不要把代理结论直接当成漏洞定论。

## 相关链接

- 项目地址：https://github.com/0x4m4/hexstrike-ai
