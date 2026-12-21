---
title: "Rusty Teams：Rust 原生 Teams 客户端"
slug: rusty-teams-native-client
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "非官方 Teams 原生客户端，Rust 编写，支持 Windows、Linux、macOS，复用网页接口，接口可能变动。"
categories: ["技术实现"]
tags: [效率, Windows, 资源]
---

Rusty Teams 是一个用 Rust 编写的非官方 Microsoft Teams 客户端，跑在 Windows、Linux 和 macOS 上，登录工作账号即可使用。

## 它是做什么的

它不是官方应用，也不隶属微软；底层复用 Teams 网页版相同的 Web API。这类非官方客户端的前提是网页接口保持稳定，一旦官方改动接口，客户端需要跟进适配。

## 主要内容

- 聊天与频道：置顶顺序、聊天文件夹、隐藏团队、静音与会议聊天分区；频道帖子卡片、内联回复、主题帖、频道标签与按频道通知。
- 状态与回执：已读回执、正在输入、在线状态、个人状态与状态消息。
- 多平台安装：Linux/macOS 提供安装脚本，macOS 有 Homebrew cask，Windows 从 Releases 安装包安装。

## 使用前注意

macOS 版本尚未公证，首次启动会被系统拦截，需要在隐私与安全设置里手动允许。公司租户能否使用取决于企业策略，接入前先确认单位是否允许第三方客户端；许可为 MIT。

## 相关链接

- 项目地址：https://github.com/danieldaeschle/rusty-teams
