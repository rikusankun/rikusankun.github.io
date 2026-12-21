---
title: "Freefall：可接任意模型的语音屏幕代理"
slug: freefall-voice-screen-agent
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "流式屏幕与语音，边说边动手，快速判断交给轻量模型，支持多家厂商与本机模型，跨平台预览中。"
categories: ["技术实现"]
tags: [AI, 效率, Windows]
---

Freefall 是一个语音加屏幕操作的代理，支持 Mac、Windows 和 Linux，README 把自己定位成 OpenAI Skydive 的开源替代。

## 它是做什么的

它把屏幕画面和语音流式传给模型，人还在说话时代理就可以开始动作。设计上做了快慢分工：快速判断交给轻量决策模型，大模型只负责规划，避免每一步都走最贵的模型链路。

## 主要内容

- 模型无关：可接 OpenAI、Anthropic、Google Gemini、OpenRouter，也可以跑本机兼容模型。
- 跨平台：macOS 14 及以上 Apple 芯片可用；Windows 与 Linux 处于预览阶段，提供未签名的 MSI 与 AppImage。
- 交互方式：语音下达指令，伴随层飞到屏幕对应位置执行操作。

## 使用前注意

Intel 芯片 Mac 不受支持；Windows、Linux 预览版签名与权限提示可能较多。屏幕代理会看到桌面内容，接入前应关闭敏感窗口，模型选择涉及的密钥按本机代理工具的安全约定存放。许可为 MIT。

## 相关链接

- 项目地址：https://github.com/walidboulanouar/freefall
