---
title: "Anarlog：本地优先的开源会议笔记"
slug: anarlog-local-meeting-notes
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "不派机器人入会，只监听本机音频转写，笔记存本地 SQLite，开源替代 Granola，目前支持 macOS 15 及以上。"
categories: ["技术实现"]
tags: [AI, 知识管理, 自托管]
---

Anarlog 是本地优先的开源会议笔记工具，定位是 Granola 的开源替代：不让机器人账号加入会议，而是监听本机音频完成转写。

## 它是做什么的

它直接读取设备上的音频，转写可以在本机完成，笔记保存在本地 SQLite 数据库里，不依赖把会议内容先上传到外部服务。README 演示了会议议程、实时转写和自动摘要同屏的工作方式。

## 主要内容

- 本地存储：笔记以本地 SQLite 文件保存，不强制走云端数据库。
- 本地转写：转写在本机进行，音频不主动送出设备。
- 安装简单：macOS 15 及以上可以通过 Homebrew cask 安装，官网另提供下载与文档入口。

## 使用前注意

项目当前面向 macOS 15 及以上系统，其他平台情况以官方下载页为准。会议音频涉及隐私，即使本地转写，也应确认参会人知情并遵守所在团队的录音约定；许可为 MIT。

## 相关链接

- 项目地址：https://github.com/fastrepl/anarlog
- 站内相关：[个人第二大脑的整理思路](/p/second-brain-architecture/)
