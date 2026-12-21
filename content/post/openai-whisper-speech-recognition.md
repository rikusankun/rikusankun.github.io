---
title: "Whisper：通用多语言语音识别模型"
slug: openai-whisper-speech-recognition
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "OpenAI 的通用语音识别模型，同一模型完成多语言转写、语音翻译、语言识别与语音活动检测，提供命令行与 Python 接口。"
categories: ["资源分享"]
tags: [AI, 资源, 效率]
---

Whisper 是 OpenAI 开源的通用语音识别模型，用大规模多样化音频训练，一个模型承担多种语音处理任务。

## 它是做什么的

它是 Transformer 序列到序列模型，训练任务包括多语言语音识别、语音翻译、口语语言识别和语音活动检测。这些任务通过特殊标记表示任务类型或分类目标，用同一套解码器输出。

## 主要内容

- 命令行与库接口：pip 安装 openai-whisper 后可用 CLI，也能在 Python 里调用。
- 模型档位：共六个模型尺寸，其中四个有纯英文版本，在速度和准确率之间取舍。
- 环境依赖：需要系统安装 ffmpeg；README 给出 Ubuntu、Arch、macOS、Windows 各包管理器安装方式。

## 使用前注意

代码兼容 Python 3.8 到 3.11 与近期 PyTorch；部分平台缺少 tiktoken 预编译 wheel 时需要 Rust 工具链。识别准确率受口音、背景噪声和录音质量影响，正式转写建议先抽样核对。许可为 MIT。

## 相关链接

- 项目地址：https://github.com/openai/whisper
