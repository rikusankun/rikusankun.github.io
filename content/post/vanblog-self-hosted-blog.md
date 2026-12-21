---
title: "VanBlog：开源自托管的 AI 原生博客与无头 CMS"
slug: vanblog-self-hosted-blog
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "可自部署的博客系统，支持草稿内 AI 编辑对比、对话式管理文章标签与评论，并能接 MCP 工具。"
categories: ["技术实现"]
tags: ["自托管", "效率"]
---

VanBlog 是一个开源、可自托管的 AI 原生博客和无头 CMS：草稿里可以直接选段让 AI 改写并逐行对比，也能用对话让内置代理找旧文、整理标签、管理评论。

## 项目简介

协议 GPLv3，提供 Docker 镜像 `mereith/van-blog`，有中文和英文文档、主题市场、插件市场和演示站（演示账号 demo/demo）。

## 主要功能

- 就地编辑：选中一段缩短或翻译，改动逐行对比后再保存；按 Ctrl+J 或 Cmd+J 打开 VanBlog Agent 讨论下一处修改。
- 对话式管理：可以问哪些文章还缺标签，由代理逐篇建议；默认在编辑、发布、审核评论前先询问。
- 可通过 MCP 接 Codex 或 Claude Code，把一组提交整理成 VanBlog 草稿；内置代理也能访问自己的知识库。
- 公开文章提供索引和 Markdown 版本，方便兼容的 AI 工具检索和读取原文。

## 使用前注意

- 自托管需要自己的服务器和部署能力；AI 功能接入自己的模型渠道。
- 数据由自己保管，备份和安全策略要自己负责。

## 相关链接

- [GitHub 仓库](https://github.com/Mereithhh/vanblog)
- [中文文档](https://vanblog.mereith.com)
- [在线演示](https://blog-demo.mereith.com)
