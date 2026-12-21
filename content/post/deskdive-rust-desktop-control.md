---
title: "DeskDive：Rust 写的跨平台桌面控制层"
slug: deskdive-rust-desktop-control
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "原生 Rust 桌面观察与键鼠控制，无 Electron 外壳，风险动作需本地确认，适配多种编码代理。"
categories: ["技术实现"]
tags: [AI, 效率, Windows]
---

DeskDive 是一套原生 Rust 编写的桌面控制层，面向 Linux、macOS 和 Windows，给任意模型或现有编码代理提供屏幕观察和键鼠控制能力。

## 它是做什么的

它不带 Electron 外壳，也不强制要求 CUDA，单个二进制约十到十四 MB。除了截屏观察和指针键盘操作，还支持点击穿透的悬浮层；演示里可以看到 HUD 悬浮框不计入画面帧，画布重置这类破坏性动作要等本地确认按钮，外部 MCP 客户端无法代批或绕过。

## 主要内容

- 物理鼠标或键盘输入一旦发生，执行会立刻暂停，避免代理和人同时操作。
- 高危动作走本地 Confirm 闸门，确认与取消都有毫秒级回执。
- 自带技能文件，可接入 Claude Code、Codex、OpenCode、Cursor 等编码代理，配合诊断命令 doctor 检查环境。

## 使用前注意

项目当前为 0.4.x 阶段，README 提供了从 0.3 升级的架构说明。桌面控制类工具会直接读写界面，接入前应先在隔离环境里跑通诊断，再放开对真实文件和账号的操作。许可为 MIT OR Apache-2.0。

## 相关链接

- 项目地址：https://github.com/lymvista/DeskDive
