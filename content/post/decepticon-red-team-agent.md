---
title: "Decepticon：自主红队测试代理"
slug: decepticon-red-team-agent
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "面向授权安全测试的自主攻击代理，提供终端 CLI 与 Docker Compose，仅可用于自己拥有或已授权的目标。"
categories: ["技术实现"]
tags: [AI, 资源]
---

Decepticon 是一个自主红队（Red Team）代理，README 开头就反问：又一个 AI 黑客，是不是只会跑 nmap 然后写报告。

## 它是做什么的

当前开源发布版提供终端 CLI 和 Docker Compose 栈；Rust 运行时是可选的源码预览，桌面应用尚未发布，也没有手机版。仓库把可安装的部分和预览部分做了明确区分。

## 主要内容

- 终端 CLI 加 Docker Compose 的部署形态，便于在演练环境里拉起整套服务。
- 代理自主完成侦察、决策与后续动作编排，README 把这套架构作为核心卖点。
- 发布边界清晰：预览运行时、桌面应用和移动端都不在当前开源安装包内。

## 使用前注意

这类工具只能用于自己拥有、或获得书面授权的测试目标，未经许可扫描、探测他人系统属于违规行为。红队工具链变化快，部署前应隔离网络、核对授权范围，并阅读仓库里的许可与使用说明。许可为 Apache-2.0。

## 相关链接

- 项目地址：https://github.com/BitterSecurity/Decepticon
