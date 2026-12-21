---
title: "ACE Music v1 Flash：本地文生歌曲模型"
slug: ace-music-v1-flash-local-song
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "面向本地推理的文生歌曲模型，一条提示生成整首歌，支持 Apple Silicon、NVIDIA、AMD 与 CPU。"
categories: ["技术实现"]
tags: [AI, 自托管, 资源]
---

ACE Music v1 Flash 是 ACE Music v1 面向本地推理改造的版本，定位是在自己电脑上流式生成整首歌，速度快于歌曲播放本身。

## 它是做什么的

模型基于改造为循环结构的语言模型，加音频扩散与解码器组成。桌面应用在同一工作区里支持歌曲、语音和音效模型；README 标注可在 Apple Silicon、NVIDIA、AMD、Vulkan 或 CPU 上运行，低至八 GB 显存的笔记本 GPU 可以尝试。

## 主要内容

- 整首歌生成：一段提示加可选歌词，生成最长十分钟、48 kHz 立体声的演唱或纯音乐，覆盖多种语言。
- 乐谱可改：先生成 ABC 记谱法的旋律与和弦，跟随修改调整，也可以翻唱给定曲目、移动人声八度或整体移调。
- 多端安装：提供 macOS/Linux 安装脚本与 Windows PowerShell 安装脚本，另有在线体验入口。

## 使用前注意

开源的是 Flash 版本，不是 v1 原版；模型权重另有独立的社区许可，商用前需要单独核对权重许可。README 给出的生成速度是特定硬件上的自测数据，普通机器应以实际加载与出音频时间为准。

## 相关链接

- 项目地址：https://github.com/ACE-Music/ACE-Music-V1-Flash
- 站内相关：[32GB 内存 6GB 显存怎么选模型](/p/local-model-choice-32gb-6gb/)
