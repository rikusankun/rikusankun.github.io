---
title: "实时语音克隆：SV2TTS 学术实现"
slug: real-time-voice-cloning
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "基于 SV2TTS 论文的三阶段语音克隆实现，学术价值高，但作者已提示项目偏旧，建议看新方案。"
categories: ["资源分享"]
tags: ["AI", "资源"]
---

Real-Time Voice Cloning 是 CorentinJ 基于硕士论文做的 SV2TTS 三阶段语音克隆实现：几秒音频先抽出声纹表示，再用这个表示合成任意文本的语音，声码器支持实时工作。

## 项目简介

仓库实现了三篇论文对应的模块：GE2E 编码器、Tacotron 合成器、WaveRNN 声码器，附带可运行的工具箱演示。支持 Windows 和 Linux，运行前先装 ffmpeg，Python 包用 uv 管理。

## 主要功能

- 编码器从短音频生成说话人数字表示。
- 合成器和波形 vocoder 依据该表示生成语音。
- 代码结构按三个研究阶段拆分，适合学习语音克隆原理。

## 使用前注意

- README 明确提示：项目已有些年头，现在不少付费 SaaS 的音质更好；想要较新的开源语音克隆方案，可看 Chatterbox。
- 声音克隆涉及肖像和声音权，只能克隆自己或已获得明确授权的声音，不要用他人声音做未经许可的内容。

## 相关链接

- [GitHub 仓库](https://github.com/CorentinJ/Real-Time-Voice-Cloning)
- [SV2TTS 论文](https://arxiv.org/pdf/1806.04558.pdf)
- [Chatterbox](https://github.com/resemble-ai/chatterbox)
