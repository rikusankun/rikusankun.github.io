---
title: "Alt App Installer：绕过商店下载安装微软商店应用"
slug: alt-app-installer
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "按系统架构下载安装微软商店应用包，无需商店或 App Installer；现已被 Raven 取代。"
categories: ["技术实现"]
tags: ["Windows", "效率"]
---

Alt App Installer 是一个 Windows 下载安装工具：输入微软商店链接，直接解析出应用安装包，按系统架构下载并连带依赖一起安装，不需要打开 Microsoft Store 或 App Installer。

## 项目简介

流程是解析商店链接取产品 Key，经 Display Catalog API 取文件清单，按 x64/x32 选最新版本，优先 Appx、Msix、AppxBundle 这类免管理员格式；下载走多线程分片，支持断点续传，链接过期会自动换新地址。项目另有 CLI 版本。

## 主要功能

- 可下载 UWP 应用（appx、msix、eappx、appxbundle 等）和商店里的非 UWP 应用。
- 自动按系统架构选包，优先免管理员安装格式。
- 支持安装已经下载好的本地商店应用包。

## 使用前注意

- 项目说明已被 Raven 取代，Alt App Installer 会继续维护，但新用户推荐直接用 Raven。
- 下载的包来自官方分发服务，应用自身授权仍需遵守；商店地区和账号权限影响可下载范围。

## 相关链接

- [GitHub 仓库](https://github.com/mjishnu/alt-app-installer)
- [Raven](https://github.com/mjishnu/Raven)
