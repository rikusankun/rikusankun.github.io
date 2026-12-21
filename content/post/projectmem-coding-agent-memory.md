---
title: "projectmem：编码代理的本地事件记忆"
slug: projectmem-coding-agent-memory
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "把 issue、尝试、修复和决策记成仓库内纯文本事件日志，编辑前预检已有失败路径，一个 MCP 服务器服务所有项目，完全本地。"
categories: ["资源分享"]
tags: ["AI", "知识管理", "自托管"]
---

先说结论：projectmem 是面向 AI 编码代理的本地优先记忆与判断层。它把项目里的问题、失败和半成品尝试、修复、决策记成仓库内的纯文本事件日志，开会话时给代理一份简短摘要，编辑或提交前再提醒这条路已经走过的弯路。

这篇按仓库说明整理它的记录方式、预检机制和接入边界。会话启动的 token 区间是项目在九个真实项目上测的，属于项目自测口径。

## 主要内容

- 类型化事件：issue、hypothesis、attempt、fix、decision、note 分开记录，日志只追加不覆盖；被取代的决策标注后继事件，不删除历史。
- 文件级预检：编辑目标文件前，返回该文件的未决问题、失败与半成品尝试、改动次数；提交前钩子再做一次检查，提示高改动和可能过时的记忆。
- MCP 接入：一个 MCP 服务器带 19 个工具，`pjm init --agent <客户端>` 接入 Claude Code、Codex、Cursor、Antigravity、Claude Desktop；也可导出到 CLAUDE.md 或 rules 文件。
- 本地优先：记忆放在仓库 `.projectmem/` 目录，无云、无账号、无 API Key、无遥测；全局目录跨项目沉淀同一类库的踩坑记录。
- 可导入：支持从 agentmemory 或 mem0 的导出文件导入已有决策和教训；带本地可视化面板，数据不上传。

## 使用前注意

- 事件日志靠代理和 CLI 写回，记录质量取决于实际使用；没有事件的文件不会产生提醒。
- 编码代理记忆和聊天角色扮演记忆不是一回事，它服务的是工程决策和踩坑复盘。

## 相关链接

- 项目地址：https://github.com/riponcm/projectmem
- [第二大脑的分层结构](/p/second-brain-architecture/)
- [Markdown 为真相的长记忆运行时](/p/agent-memory-markdown-runtime/)
