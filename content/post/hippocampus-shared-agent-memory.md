---
title: "Hippocampus：多 Agent 共享记忆库"
slug: hippocampus-shared-agent-memory
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "Obsidian 仓库当多 Agent 共享记忆，收件箱投见闻、整理层炼成正史，事实分四种状态。"
categories: ["资源分享"]
tags: ["AI", "知识管理", "自托管"]
---

先说结论：Hippocampus 把一个 Obsidian 仓库当成一队 Agent 的共享记忆，形式像一场桌面战役的 Wiki。Agent 不直接写记忆，先往收件箱投见闻，整理层再把它们合并成正史并连成实体图。

这篇按仓库说明整理它的写入流程、事实状态和权限设计。它面向多 Agent 共享知识库，单用户角色扮演场景里很多权限机制用不上。

## 主要内容

- 收件箱加睡眠整理：Agent 提交见闻到 inbox，整理员读取后合并成正史、连接实体；本地 CLI 或定时任务触发整理。
- 事实四态：每条事实标为 canon、rumor、disputed、retconned；本领域权限内 Agent 的话直接算正史，别处先算传闻等佐证。
- 来源优先级：人高于领域权限，高于交叉证实，高于时间新近；同级矛盾开争议条目，由人在面板拍板或写规则下次整理生效。
- 保密字段：秘密字段用 age 加密存放，笔记里只留引用，整理员能加密但不能解密；每次提交带署名，CI 可回查历史。
- 接入方式：本地 CLI 需要 Node 24 和 git；也有托管应用，登录 GitHub 账号并经管理员手动批准后使用。

## 使用前注意

- 仓库和记忆分离：工具仓库公开，记忆放在自己的私有仓库；代码仓本身不知道你的记忆库位置。
- 多 Agent 权限和争议裁决机制对单模型单用户偏重，照抄概念即可，不必照搬整套实现。

## 相关链接

- 项目地址：https://github.com/mehrad77/hippocampus
- [第二大脑的分层结构](/p/second-brain-architecture/)
