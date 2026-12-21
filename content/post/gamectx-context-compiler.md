---
title: "gamectx：游戏 AI 的预算化上下文编译器"
slug: gamectx-context-compiler
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "零依赖 Rust 库加 CLI，把游戏状态和工具描述压成按 token 预算切好的上下文包，带认知隔离和确定性裁剪。"
categories: ["资源分享"]
tags: ["AI", "游戏", "性能"]
---

先说结论：gamectx 是一个零依赖的 Rust 库加命令行工具，面向 AI 驱动的游戏，把游戏状态和工具描述编译成按 token 预算切好的上下文包，再给 NPC 用。

这篇按仓库说明整理它要解决的问题、能力和成熟度。项目还是早期 alpha，星数很少，更适合当规格思路参考，不建议直接当成成熟依赖。

## 主要内容

- 无损压缩：用紧凑签名和列式表格替代重复 JSON 字段，项目称可在不丢信息的情况下压缩三到七成篇幅。
- 确定性预算：上下文包有字节和 token 上限，超预算时按优先级裁掉低优先段，并给出被丢弃内容的清单，而不是静默截断。
- 认知安全：设计上限制角色只能基于自己知道的信息说话，带词表匹配、提示注入防护、交易权限判断和自述固化等结构。
- 纯标准库实现：只用 Rust std，可嵌入游戏引擎、原生二进制、WebAssembly，或通过 C、Python、C#、TypeScript 绑定接入。
- 测试与参考实现：仓库带跨语言格式一致性用例、单元测试和对抗测试，另附一个可接 Ollama、llama.cpp 的离线参考实现。

## 使用前注意

- Theory of Mind、情绪动态这类概念工程量很大，项目仍在 0.4.0-alpha，生态基本为零。
- 压缩比例和效果是项目自测描述，实际接入要自己验证上下文是否够用。

## 相关链接

- 项目地址：https://github.com/pink-kitsune-420/gamectx
- [酒馆三层记忆总览](/p/st-memory-tiers-overview/)
