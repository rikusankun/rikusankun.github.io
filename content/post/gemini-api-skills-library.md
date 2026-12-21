---
title: "Gemini API 官方技能库"
slug: gemini-api-skills-library
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "为 Gemini API、SDK 与模型交互准备的技能集合，覆盖文本对话、函数调用、结构化输出、RAG 与实时音视频等场景。"
categories: ["资源分享"]
tags: [AI, 资源]
---

这个仓库是 Google 官方提供的 Gemini API 技能库，用来给代理补充与 Gemini API、SDK 和模型交互相关的最新上下文。

## 它是做什么的

技能存在的背景是：模型训练知识有截止时间，而软件开发框架和 SDK 迭代很快，模型自身不一定知道最新用法。技能作为轻量上下文，把相关约定补进代理的提示里。

## 主要内容

- API 开发技能：覆盖文本生成、多轮对话、流式输出、函数调用、结构化输出、图像生成编辑、音乐与音频转录、语音合成等，含 Python 与 TypeScript SDK。
- CLI 技能：通过命令行调用文本与媒体生成、文件和 YouTube 分析、转录、Deep Research 等能力。
- RAG 与实时场景：嵌入检索、File Search、元数据过滤与引用；Live API 的双向音视频流式、语音活动检测、断线重连与实时翻译。

## 使用前注意

README 给出的正确率提升是项目自测数据，随模型版本变化，不能当成通用结论。部分技能已迁移到 google/skills 主仓库，使用前以仓库内表格标注的位置为准。

## 相关链接

- 项目地址：https://github.com/google-gemini/gemini-skills
