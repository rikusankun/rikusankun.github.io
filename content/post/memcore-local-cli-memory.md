---
title: "MemCore：本地 CLI 的代理记忆"
slug: memcore-local-cli-memory
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "Rust 编译的本地二进制加后台守护进程，记忆为 Markdown 文件，带图谱链接、加权召回和健康检查，无 Python 依赖。"
categories: ["资源分享"]
tags: ["AI", "知识管理", "自托管"]
---

先说结论：MemCore（仓库名 memcli）是给任何能跑命令行的 AI 代理用的本地记忆 CLI，Rust 编译，二进制加内置模型约 40MB，不依赖 Python、Docker 或外部服务。每条记忆是磁盘上的一个 Markdown 文件，可直接读写、备份或 Git 提交。

这篇按仓库 README 整理它的结构、召回方式和使用边界。README 里的 LoCoMo 准确率是项目自测结果，在本地二进制上跑出的口径，不要当成通用基准。

## 主要内容

- 架构：CLI 薄客户端解析参数后交给后台守护进程，图谱、向量索引和名字索引在内存中，空闲 30 分钟自动退出；断电靠 WAL 日志和原子写入保护。
- 记忆节点：Markdown 带 frontmatter，含一句话摘要、关联链接和置顶标记；系统记录创建、更新、访问次数和信任权重等字段。
- 加权召回：recall 把语义相似度和权重相乘，向量检索找种子节点，再沿图谱 BFS 拉邻居；代理可以用 boost 加分、penalize 扣分来显式调整信任。
- 图谱与维护：节点之间双向链接；inspect 找出重复、孤儿和低权重节点，gc 清理悬空链接；init、create、get、search、link、boost 等命令覆盖日常操作。
- 接入方式：随包带 setup.md、skill.md、sleep.md 三个技能文件；CLI 可被 Claude Code、Cursor 等代理调用，也提供 OpenClaw 插件替换内置记忆。

## 使用前注意

- README 的路线图里 macOS、Windows 构建和多代理共享记忆尚未完成，跨平台使用前先看 Release 支持情况。
- 语义检索需要嵌入模型；不带嵌入编译时只有图谱和名字检索。记忆文件是纯文本，敏感信息入库前自行判断。

## 相关链接

- 项目地址：https://github.com/Strawberry-Study-Group/memcli
- [Markdown 为真相的长记忆运行时](/p/agent-memory-markdown-runtime/)
- [第二大脑的分层结构](/p/second-brain-architecture/)
