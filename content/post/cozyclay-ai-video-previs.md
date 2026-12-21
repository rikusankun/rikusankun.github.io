---
title: "CozyClay：浏览器里的 3D 分镜预演，再交给 AI 视频模型"
slug: cozyclay-ai-video-previs
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "开源预演工具，先在 3D 场景里摆位置、动作、机位和剪辑，再导出参考视频与提示词给 AI 视频模型。"
categories: ["技术实现"]
tags: ["AI", "效率"]
---

CozyClay 是一个免费开源的预演（previs）工具：先在浏览器的 3D 场景里把站位、动作、机位和剪辑定下来，改起来便宜，再把结果作为参考视频和提示词交给 AI 视频模型，让模型照着你的分镜走，而不是自己猜。

## 项目简介

仓库本身是开源 3D Studio，需要 Node.js 22.19 以上和一个 Chromium 浏览器，不需要 GPU、Python 或下载模型。终端跑 `npx cozyclay` 即可打开，地址是 `http://127.0.0.1:5180/app/`。

## 主要功能

- 流程分四步：Stage 搭场景和角色，Move 用一句话描述动作并检查脚部落点、手部握持，Shoot 安排机位、轨道和剪辑点，Export 交给视频模型。
- 导出三类内容：AI 视频参考（马赛克加模糊的参考视频和每镜头提示词打包 zip）、整条时间线的深度视频、整段 mp4。按住 Alt（Mac 为 Option）还能取关键帧包、深度和法线静帧、分镜表和 OTIO 剪辑表。
- 3.3 版本的参考导出会隐藏方块人，只保留机位、剪辑和走位，让模型用自然动作演同一场戏。
- 可以接 ChatGPT、Anthropic、OpenAI、Gemini、MiniMax、OpenRouter、CLIProxyAPI：视口旁的 Agent 面板用 Ctrl/Cmd+B 打开；也提供 MCP 服务 `npx -y cozyclay mcp`，供 Claude Desktop、Cursor 等 MCP 客户端调用；终端可用 `cclay live status --wait` 驱动正在运行的舞台。

## 使用前注意

- 仓库里的开源 Studio 不等于 CozyClay Desktop 桌面版，桌面版是另一个独立产品，相关问题要找它的官方渠道。
- 协议为 AGPL-3.0，二次使用前看清条款；AI 视频模型账号需要自行准备。

## 相关链接

- [GitHub 仓库](https://github.com/HaD0Yun/CozyClay)
- [官网](https://cozyclay.org)
