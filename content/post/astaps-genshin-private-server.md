---
title: "AstaPS：Grasscutter 原神私服研究项目"
slug: astaps-genshin-private-server
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "研究与存档用途的原神私服服务端，基于 Grasscutter 改造，仅用于学习研究，不代表官方立场。"
categories: ["资源分享"]
tags: ["游戏", "资源"]
---

AstaPS 是一个面向原神 7.3.0 客户端的私服服务端，基于 Grasscutter 改造，定位是研究和存档项目，与米哈游/HoYoverse 没有关联，也不用于商业用途。

## 项目简介

服务端用 Java 编写，构建和运行都需要 JDK 21，依赖 MongoDB 先启动；7.3.0 的资源包解压到 resources 目录。默认调度服监听 8088，游戏服监听 22101。客户端需要配套补丁才能连到本地服，仓库同时提供 Docker Compose 方案，把 Java 21、Gradle 和 MongoDB 打包进容器。

## 主要功能

- 游戏内命令以 `/` 开头，服务器控制台省略斜杠，`help` 可列命令，支持 Tab 补全。
- 提供命令 API 和插件开发接口，便于在服务端上扩展玩法。
- 仓库内附协议生成说明、Docker 指南和命令迁移文档，排错信息需要按文档附上完整控制台输出。

## 使用前注意

- 私服和客户端补丁可能违反游戏用户协议，存在账号与法律风险，仅限本地学习研究，不要对公网开放或用于商用。
- 7.3.0 支持目前仍在测试，部分协议映射未经完整验证，遇到问题以仓库文档为准。

## 相关链接

- [GitHub 仓库](https://github.com/MeChen618/AstaPS)
