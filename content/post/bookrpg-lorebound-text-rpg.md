---
title: "BookRPG Lorebound：AI 主持人的桌面文字 RPG"
slug: bookrpg-lorebound-text-rpg
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "原生桌面窗口跑的 AI 文字 RPG，SQLite 加纯 md 存档，FTS5 加关系图谱检索，NPC 只能基于自己见过的内容行动。"
categories: ["资源分享"]
tags: ["游戏", "AI"]
---

先说结论：BookRPG Lorebound 是一个跑在原生桌面窗口里的文字 RPG，AI 主持人负责叙述、掷骰和扮演其他角色。它的记忆用 SQLite 加纯 Markdown 存档，检索靠 FTS5 关键词和一个小型关系图谱。

这篇按仓库说明整理玩法、记忆结构和许可边界。它是 RPG 跑团，不是角色扮演聊天，节奏和人设深度跟酒馆那套不同。

## 主要内容

- 桌面形态：菜单栏、工具栏和可停靠面板，故事以对话气泡呈现，带像素画场景条；同一套布局分别用 Python 和 Rust 各实现一遍。
- 存档记忆：每回合存进战役 SQLite，同时落一份纯 md 副本；数据库负责查询，md 负责可读保存。
- 认知隔离：角色只能基于自己真正见过的内容行动，可查看某个 NPC 是知道、怀疑还是从没见过某件事。
- 本地模型：支持 Ollama、llama.cpp 等本地后端；骰子结果由代码在讲故事前锁定，进可复核的账本。

## 使用前注意

- 许可为 source-available 的个人非商用类型，不是 OSI 开源；代码可读，但不能拿去做付费业务。
- 目前主要面向 Windows，Linux 仍在计划中；它是 RPG 跑团，和酒馆式 RP 不是同一种用法。

## 相关链接

- 项目地址：https://github.com/Bandalaro/BookRPG-Lorebound
- [Minecraft 服务器搭建指南](/p/minecraft-server-guide/)
