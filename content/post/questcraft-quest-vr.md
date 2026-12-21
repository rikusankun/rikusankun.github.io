---
title: "QuestCraft：Minecraft VR 移植方案"
slug: questcraft-quest-vr
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "基于 Vivecraft 与 Pojlib 的移植，让 Quest、Pico 一体机运行 Java 版 Minecraft 并支持 VR。"
categories: ["技术实现"]
tags: ["Minecraft", "游戏"]
---

QuestCraft 利用 Vivecraft 和 Pojlib，把 Java 版 Minecraft 移植到多款 VR 一体机上，让你在头显里用房间尺度的方式玩 Java 版，而不是手机版。

## 项目简介

项目由三位主开发和十一位第三方开发者维护，提供独立启动器：可以切换版本、自动更新已装模组和其他 MC 组件，并用 Mod Manager 从头显里下载模组、整合包和资源包。渲染器与 PojavLauncherTeam 合作开发，是一套轻量兼容包装层。

## 主要功能

- 支持房间尺度 VR，Quest 2、Quest 3 原生运行，兼容 Pico Neo 3、4、4u 等其他头显。
- 完整多人联机，通过 Vivecraft 提供沉浸式操作。
- 支持 1.19.2/4、1.20.1/4/6、1.21.1/4/5 等多个 Java 版本。

## 使用前注意

- 初始安装需要联网；必须拥有合法正版的 Java 版 Minecraft 才能游玩。
- APK 通过 SideQuest 等方式装到头显；首次下载文件约 10 分钟，速度取决于网络，过程中不要摘头显，避免文件传输中断。

## 相关链接

- [GitHub 仓库](https://github.com/QuestCraftPlusPlus/QuestCraft)
- [Releases](https://github.com/QuestCraftPlusPlus/QuestCraft/releases/latest)
