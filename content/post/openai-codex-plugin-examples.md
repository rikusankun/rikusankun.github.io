---
title: "OpenAI 官方 Codex 插件示例集"
slug: openai-codex-plugin-examples
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "Codex 插件示例集合，每个插件带清单与可选技能、MCP、命令、钩子，覆盖 Figma、Notion 与应用构建。"
categories: ["资源分享"]
tags: [AI, 资源, 效率]
---

这个仓库是 OpenAI 整理的 Codex 插件示例集合，用来展示一个合规插件需要哪些文件结构。

## 它是做什么的

每个插件放在 plugins/<名称>/ 目录下，必备 .codex-plugin/plugin.json 清单；可选配套包括 skills/、.app.json、.mcp.json、插件级 agents/、commands/、hooks.json 和 assets 等。默认市场清单指向标准 plugins 目录，API key 登录用户另有独立市场清单。

## 主要内容

- Figma 示例：接入 use_figma、Code to Canvas、Code Connect 与设计系统规则。
- Notion 示例：覆盖规划、调研、会议与知识记录。
- 应用构建示例：SwiftUI 的 iOS、macOS 工作流，以及 Web 应用部署、UI、支付与数据库流程；另有 Expo、Netlify、Remotion、Google Slides 等打包示例。

## 使用前注意

仓库定位是示例与参考实现，不是可直接上线的产品。照着写自己的插件时，应以当前 Codex 官方文档的清单字段为准；README 中列出的能力对应示例目录，不代表全部已在当前版本可用。

## 相关链接

- 项目地址：https://github.com/openai/plugins
