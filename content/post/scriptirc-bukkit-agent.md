---
title: "ScriptIrc：对话生成 Bukkit 服务器插件"
slug: scriptirc-bukkit-agent
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "网页里和 Agent 描述玩法需求，导出 sirc 项目，再由服务器端编译插件编译成可加载 JAR。"
categories: ["技术实现"]
tags: ["Minecraft", "效率"]
---

ScriptIrc 的思路是把设计和编码交给网页里的智能体，把编译和加载交给服务器端插件：你在网页对话里描述服务器类型、版本和玩法需求，Agent 生成完整 Bukkit 插件项目，导出后由服务器上的编译插件打成可加载的 JAR。

## 项目简介

网页端地址为 `https://scriptirc.io/chat`。本地不需要准备 IDE、构建工具或 JDK 项目模板，重点是把插件该做什么聊清楚。

## 主要功能

- 对话里说明服务器类型、版本、现有插件生态，以及玩法、规则、命令、配置、权限和玩家体验预期。
- Agent 规划 `plugin.yml`、命令、权限、依赖插件，生成核心逻辑代码和必要资源文件，目标始终是能在服务器上作为 Bukkit 插件运行。
- 满意后在网页导出 `.sirc` 项目文件；把文件交给服务器端 ScriptIrc 编译插件，编译成插件 JAR，支持动态加载或重载，不需要重启服务器。
- 后续要改行为，回到对话继续聊，导出新版本 `.sirc` 再编译即可。

## 使用前注意

- 生成的代码仍需在服务器上实测，插件要兼容服务端版本。
- 自动化生成不能替代安全审查，涉及权限和经济系统的改动要自己把关。

## 相关链接

- [GitHub 仓库](https://github.com/wkea/ScriptIrc)
- [网页端](https://scriptirc.io/chat)
