---
title: "OpenSpeedy：开源 Windows 游戏变速控制器"
slug: openspeedy-game-speed
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "面向单机游戏的进程级变速工具，Ring-3 层 Hook 系统时间函数，不修改系统内核。"
categories: ["技术实现"]
tags: ["Windows", "游戏"]
---

OpenSpeedy 是一个开源的 Windows 游戏变速工具，选中游戏进程后调整倍率，立刻作用到该进程上，用来给单机游戏加速或减速观察。

## 项目简介

界面用 Tauri 加 Rust 开发，支持 Windows 10 及以上的 x86 和 x64 进程。安装方式有三种：Winget、Releases 手动下载、Steam 版本。Winget 命令为 `winget install --id Game1024.OpenSpeedy --exact --source winget`；Releases 里文件名不带 arm64 是 x64 版，带 arm64 是 Windows ARM 版。

## 主要功能

- Ring-3 层 Hook，不改系统内核，挂接 Sleep、SetTimer、timeGetTime、GetTickCount、GetTickCount64、QueryPerformanceCounter、GetSystemTimeAsFileTime、GetSystemTimePreciseAsFileTime、SetWaitableTimer 等 Windows 时间函数。
- 现代界面，选进程后调速即时生效，支持 32 位和 64 位进程。
- 协议为 GPLv3，源码可查。

## 使用前注意

- 工具定位教育和研究用途；联网游戏带反作弊，使用可能导致封号，不建议用于竞技网游。
- 变速过高可能让游戏物理引擎出错或崩溃；开源未签名软件可能被杀软误报，需要自行判断。

## 相关链接

- [GitHub 仓库](https://github.com/game1024/OpenSpeedy)
- [Releases](https://github.com/game1024/OpenSpeedy/releases)
