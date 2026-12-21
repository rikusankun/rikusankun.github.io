---
title: "z-waif：完全本地的开源 AI 伴侣前端"
slug: z-waif-local-waifu
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "串起 Oobabooga、RVC、Whisper 的本地 AI 伴侣，支持 VTS、Discord、Minecraft 与记忆库。"
categories: ["技术实现"]
tags: ["AI", "自托管"]
---

z-waif 是一个完全本地、开源的 AI 伴侣框架，本身更像把多个本地 AI 程序串起来的前端：语言模型走 Oobabooga，声音走 RVC，语音识别走 Whisper，再把对话、立绘、记忆和模块接到一起。

## 项目简介

项目提供 WebUI 和热键快捷键。设计目标不是做一个一刀切的全包，而是给你工具和知识，搭出属于自己的 AI 伴侣。

## 主要功能

- 语音对话：Whisper 做语音识别，RVC 可配置伴侣声音，带大量体验微调。
- VTube Studio 接入：兼容可用模型，按动作发送表情，待机和说话有对应动画。
- 长期记忆：Lorebook 条目加自定义 RAG，让伴侣记得旧对话；可导入旧日志，从其他软件迁移过来。
- 模块化扩展：内置 Discord、视觉多模态等模块。

## 使用前注意

- 推荐 Windows 10/11 加 NVIDIA CUDA 显卡 16GB 以上显存；现已支持 Mac 和 Linux，其他品牌显卡 8GB 显存起步。
- 依赖多个本地组件，部署门槛不低；模型和声音素材遵守授权，本地数据注意备份。

## 相关链接

- [GitHub 仓库](https://github.com/SugarcaneDefender/z-waif)
