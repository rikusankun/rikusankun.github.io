---
title: "Shinsekai：AI 桌面伴侣与视觉小说演出平台"
slug: shinsekai-ai-companion
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "面向 Galgame、乙女和剧情 RPG 的本地优先 AI 伴侣平台，支持多格式立绘、语音、记忆与插件扩展。"
categories: ["技术实现"]
tags: ["AI", "资源"]
---

Shinsekai 是一个源码可见的 AI 桌面伴侣和互动视觉小说舞台平台，定位是给 Galgame、乙女游戏和剧情 RPG 做对话与演出，把大模型对话、立绘动作、语音和长期记忆放在同一套界面里。

## 项目简介

界面是 Material 3 风格的 React/Tauri 设置中心，提供英文、简体中文、日文。内置五步引导，接好模型、语音和角色就能开始用；数据本地优先，存在 data 目录下。

## 主要功能

- 立绘支持静态图、MP4/WebM 透明动图、内置 MMD（PMX）模型和实验性 Live2D，带呼吸、飘动、视线跟随和动作，支持服装组按剧情自动切换。
- 语音侧带本地语音克隆、TTS 和唇形同步；便携包内嵌 Python 运行时、Qwen3-TTS 0.6B GGUF、Sherpa-ONNX 流式 ASR、Qwen3-VL-2B GGUF 加 RapidOCR 屏幕识别和本地 ONNX 记忆嵌入。
- 对话用结构化 XML 切换背景和 BGM、弹出分支选项、改好感与数值、触发音效特效，也可以接 ComfyUI 当场生成自定义 CG。
- 记忆是 SQLite + FTS5 + ONNX 混合引擎，带遗忘曲线衰减、按次保存隔离、角色关系图和世界观书 RAG；另有内置桌面 Agent 可以查资料、起草人设、准备语音素材。
- 提供安卓 arm64-v8a APK，支持 Iroh P2P 或局域网扫码远程连 PC 端；可以把聊天记录导出成离线可玩的 VN 包，或录制带音频 BGM 的 MP4/WebM。
- 扩展侧有插件 SDK 和 MCP（SSE / stdio），TTS 支持 Qwen3-TTS、GPT-SoVITS、Genie TTS、CosyVoice，ASR 支持 Sherpa-ONNX、Vosk、Whisper。

## 使用前注意

- 便携包自带的是本地语音、识别和嵌入组件，对话用的大语言模型仍然需要自己填 API Key。
- 模型、声音和立绘素材各自遵守授权，不要把他人素材拿去商用。

## 相关链接

- [GitHub 仓库](https://github.com/RachelForster/Shinsekai)
- [项目主页](https://rachelforster.github.io/Shinsekai/)
