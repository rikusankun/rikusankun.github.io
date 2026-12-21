---
title: "Ollama：本地运行开源大模型的工具"
slug: ollama-local-model-runner
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "本机拉取运行开源大模型，提供命令行、HTTP 服务与 Python、JS 库，覆盖 macOS、Windows、Linux。"
categories: ["技术实现"]
tags: [AI, 自托管, Ollama]
---

Ollama 用来在本地拉取并运行开源大模型，README 的定位是用开放模型开始搭建应用，本地或云端运行都保持隐私可控。

## 它是做什么的

安装后通过命令行拉模型、起服务，对外提供 HTTP 接口；官方维护 Python 与 JavaScript 两个调用库。安装脚本覆盖 macOS、Windows、Linux，Docker Hub 上也有官方镜像 ollama/ollama。

## 主要内容

- 多平台安装：macOS 与 Linux 走安装脚本，Windows 提供 PowerShell 脚本与手动安装包，另有 Docker 镜像。
- 调用库：ollama-python 与 ollama-js 方便在程序里接入本地模型。
- 社区入口：仓库附 Discord、X 与 Reddit 社区链接。

## 使用前注意

本机能不能跑、跑哪一档量化，取决于显存、内存和内存带宽；大 MoE 模型经常卡在内存带宽而不是显存。结合本机配置选模型可参考下面的站内文章。

## 相关链接

- 项目地址：https://github.com/ollama/ollama
- 站内相关：[32GB 内存 6GB 显存的模型选择](/p/local-model-choice-32gb-6gb/)
- 站内相关：[本地大模型从哪里找](/p/local-llm-model-sources/)
- 站内相关：[SillyTavern 对接 Ollama](/p/sillytavern-ollama-setup/)
