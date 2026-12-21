---
title: "GNM：Google 三维参数化人体模型"
slug: google-gnm-3d-human-model
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "Google 开源参数化三维人体模型与感知栈，含头部模型与单目视频拟合套件，Apache 2.0 许可。"
categories: ["资源分享"]
tags: [AI, 资源]
---

GNM 是 Google 发布的参数化人体模型与配套生态，名称读作 genome，目标是做准确、完整的三维参数化人体模型。

## 它是做什么的

首批开源包含两部分：GNM Head 是高保真的统计三维头脸几何模型，可以解耦控制身份、表情和头部姿态，模型内部包含眼球、牙齿、舌头等解剖结构；GNM Prediction 是单目推断与拟合套件，把无约束 RGB 图像和单目视频转成带表情的三维头部网格。

## 主要内容

- 多框架后端：Head 模型提供 NumPy、JAX、PyTorch、TensorFlow 后端与语义参数采样。
- 感知栈：Prediction 覆盖 landmark 推断、模型拟合与 OpenXR 角色衔接流程。
- 许可宽松：Apache 2.0，README 注明可用于非商业与商业应用。

## 使用前注意

生态仍在按路线图扩充，当前公开包以头部模型和推断套件为主，全身模型需等待后续发布。研究与工程落地前建议阅读技术报告和各包 README，核对安装依赖与模型输入要求。

## 相关链接

- 项目地址：https://github.com/google/GNM
