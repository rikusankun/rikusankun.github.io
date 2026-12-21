---
title: "WEngine-Plus：WE 工坊壁纸下载工具"
slug: wengine-plus
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "在 Wallpaper Engine 内浏览工坊合集、按链接或 ID 下载、解包场景素材的第三方工具。"
categories: ["技术实现"]
tags: ["Windows", "资源"]
---

WEngine-Plus 是 Wallpaper Engine 的第三方辅助工具，可以在工坊里浏览合集、按链接或数字 ID 下载壁纸，并把场景包解包出来编辑。

## 项目简介

协议 MIT，目标版本为 Wallpaper Engine 2.9.23，其他版本部分控件可能失效。需要先在 Steam 装好 Wallpaper Engine。下载 Setup exe 标准安装，或解压便携 zip 到固定的可写目录运行；Overview 页检查 Wallpaper Engine 路径，缺失时手动选择含 `ui\dist\scripts\scripts.js` 的文件夹，运行时组件缺失可按提示安装。

## 主要功能

- 下载页粘贴工坊链接或数字 ID，空格、逗号、换行分隔，单批最多 200 个，同时下载三个；下载完成的文件在 WE 目录 `projects\myprojects\作品ID 目录` 下。
- 启用补丁后可以在 Wallpaper Engine 界面内直接浏览工坊，搜索支持 Steam 表达式，例如 `anime AND girl`、`(anime OR car) AND night -girl`。
- Updates 页检查新版本，可自动更新；Overview 的 Fix patch 修复损坏的集成；禁用工具会恢复界面、停止服务并取消开机自启。
- 设置和账号数据保存在 `%LOCALAPPDATA%\WEngine-Plus`。

## 使用前注意

- 这是修改 Wallpaper Engine 文件的独立项目，风险自担，只下载自己信任的内容。
- 不要分享数据目录或安装的 `wengine-plus.js`；下载权限和内容使用遵循 Steam 条款。

## 相关链接

- [GitHub 仓库](https://github.com/psyattack/WEngine-Plus)
