---
title: "OpenSky Network 航班数据客户端"
slug: opensky-network-api-client
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "OpenSky 开放网络的 Python 与 Java 客户端及文档，2026 年 3 月起改用 OAuth2，Java 版已停维。"
categories: ["资源分享"]
tags: [资源, 效率]
---

这个仓库是 OpenSky Network 开放网络的 API 客户端实现，包含 Python、Java 两版以及官方文档站点的源码。

## 它是做什么的

Python 实现需要 Python 3.10 及以上，依赖 requests 库；可以从 GitHub 子目录直接安装，也可以克隆后本地开发模式安装。匿名访问有更低的速率限制，创建 API 客户端并填入凭据文件后才能走认证访问。

## 主要内容

- OAuth2 认证：自 2026 年 3 月 18 日起，用户名密码的基础认证不再支持，改用 OAuth2 客户端凭据流程。
- Java 版状态：README 明确 Java 实现不再主动维护，主要作为示例保留。
- 数据工具索引：README 指向官方 Data Tools 页面，汇总第三方与社区维护的活跃库。

## 使用前注意

使用 OpenSky API 即同意其使用条款；README 提示出于大规模滥用，可能封锁 AWS 等大厂云厂商 IP。批量抓取前先看条款和速率限制，避免把云服务器出口 IP 直接打满。

## 相关链接

- 项目地址：https://github.com/openskynetwork/opensky-api
