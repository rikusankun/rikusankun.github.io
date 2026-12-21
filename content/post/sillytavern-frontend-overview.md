---
title: "SillyTavern 前端项目概览：本地角色扮演聊天界面"
slug: sillytavern-frontend-overview
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "开源网页前端，用来对接本地或第三方大模型做对话、角色扮演和群聊，支持扩展插件与角色卡。"
categories: ["技术实现"]
tags: ["SillyTavern", "AI"]
---

SillyTavern 是一个本地运行的网页前端，本身不提供模型，作用是对接各种大模型后端，把角色卡、世界书、聊天记录和扩展功能组织成一套对话界面，适合角色扮演、剧情对话和群聊。

## 项目简介

前端在本机启动后通过浏览器访问，可以接 OpenAI 兼容接口、本地 Ollama 等多种后端；聊天记录、角色设定和配置都留在自己机器上。

## 主要功能

- 角色卡和世界书管理，支持导入社区角色设定，按自己的需求调整提示词结构。
- 插件、主题和扩展生态丰富，可按需要接入表情、立绘、语音等功能。
- 多后端适配，同一个前端可以切换不同模型渠道使用。

## 使用前注意

- 前端不自带模型，必须另配本地或第三方模型后端；模型和角色内容的授权各自遵守。
- 接 Ollama 的基础流程可以看之前写的 [SillyTavern 接入 Ollama 新手流程](/p/sillytavern-ollama-setup/)，空回复排查见 [这篇](/p/sillytavern-ollama-no-reply/)。

## 相关链接

- [GitHub 仓库](https://github.com/SillyTavern/SillyTavern)
