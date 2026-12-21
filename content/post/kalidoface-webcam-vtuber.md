---
title: "Kalidoface：摄像头驱动虚拟形象"
slug: kalidoface-webcam-vtuber
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "基于 KalidoKit 与 Mediapipe 的网页面部、身体和手部追踪方案，摄像头捕捉动作实时驱动虚拟形象。"
categories: ["技术实现"]
tags: ["AI", "资源"]
---

Kalidoface 是一套只用摄像头在浏览器里驱动虚拟形象的方案：捕捉面部表情、身体和手部动作，实时映射到 Live2D 或 3D 模型上，适合轻量直播、聊天和录视频。

## 项目简介

核心库 KalidoKit 是面向 VTuber 网页应用的 blendshape 和运动学求解器，兼容 Mediapipe/TensorFlow.js 的 Facemesh、Blazepose、Handpose、Holistic 模型，把预测出的三维关键点计算成欧拉角和面部 blendshape 值，专门适配 VRM 3D 模型和 Live2D 形象。

## 主要功能

- VRM Glitch 模板：Mediapipe Holistic 做全身追踪，Three.js 加 Three-VRM 渲染模型，三百多行 JavaScript 内完成。
- Live2D Glitch 模板：FaceMesh 做面部追踪，PixiJS 加 pixi-live2d-display 渲染模型。
- lab.kalidoface.com 是在线实验台；可以上传自己的 Live2D 模型、自定义背景和可缩放贴纸，并支持 OBS 接入。

## 使用前注意

- 追踪计算在浏览器本地完成，但模型文件授权要遵守 Live2D 免费素材协议。
- 摄像头权限需自己同意；追踪效果受光照和摄像头画质影响。

## 相关链接

- [在线实验台](https://lab.kalidoface.com/)
- [Kalidokit 仓库](https://github.com/yeemachine/kalidokit)
