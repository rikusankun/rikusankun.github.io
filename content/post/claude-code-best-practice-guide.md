---
title: "Claude Code 最佳实践整理指南"
slug: claude-code-best-practice-guide
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "按概念梳理 Claude Code 的子代理、命令、技能、钩子、MCP、记忆与设置，每条配实践说明与可落地实现。"
categories: ["资源分享"]
tags: [AI, 效率, 资源]
---

这是一个社区整理的 Claude Code 实践仓库，把常用概念拆成子代理、命令、技能、工作流、钩子、MCP 服务器、插件、设置、记忆、会话与上下文窗口等条目。

## 它是做什么的

每个概念基本配两份材料：一份讲最佳实践怎么写，一份给可照抄的实现示例。条目直接对应仓库里的目录约定，例如子代理放在 .claude/agents/，命令放在 .claude/commands/，技能放在 .claude/skills/<名称>/SKILL.md。

## 主要内容

- 记忆相关：覆盖 CLAUDE.md、AGENTS.md、.claude/rules/ 与项目级记忆目录的组织方式。
- 执行与编排：子代理、命令、技能、钩子、MCP 服务器和插件各自的职责边界。
- 会话与上下文：检查点、会话恢复、/compact、/clear、/context 以及 CLI 启动参数的用法说明。

## 使用前注意

这是社区整理内容，不是 Anthropic 官方文档；具体字段和行为以 Claude Code 官方文档为准。仓库内部分链接指向外部赞助与第三方页面，取用实践建议时先核对版本是否仍兼容当前 CLI。

## 相关链接

- 项目地址：https://github.com/shanraisshan/claude-code-best-practice
