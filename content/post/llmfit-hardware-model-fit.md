---
title: "llmfit：一条命令判断硬件能跑哪些模型"
slug: llmfit-hardware-model-fit
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "读取 CPU、内存、显卡和显存，按参数和量化档位推荐能加载的模型，带 TUI、CLI 和 REST 接口，支持 MoE 识别。"
categories: ["资源分享"]
tags: ["AI", "性能", "资源"]
---

先说结论：llmfit 是一个 Rust 写的命令行工具，读取你的 CPU、系统内存、显卡和显存，结合模型参数和量化格式，推荐这台机器能跑的模型和档位。

这篇按仓库功能整理检测范围、输出形态和适用边界。它给的是估算，不是实测速度，能加载不等于跑得好。

## 主要内容

- 硬件检测：识别 CPU 核心、内存、独显和集显、显存，以及统一内存架构，支持 NVIDIA、Apple Silicon、AMD、Intel 等后端。
- 兼容判断：分析参数量、上下文长度和量化格式（GGUF、AWQ、GPTQ、EXL2），估算内存占用和速度区间。
- MoE 识别：混合专家模型只算激活的专家，不会只按模型文件大小判定跑不动；量化从高位往低位试，只报真能加载的档位。
- 多种入口：轻量终端 TUI、经典 CLI，还有 HTTP JSON 接口供编排工具接入；支持多 GPU 和本地运行后端。
- 集群模式：可面向 Kubernetes、Ray 或手写配置规划多卡模型部署；也支持把本机实测 tok/s 反馈回项目。

## 使用前注意

- 速度估算基于内存带宽等公式，对 MoE 容易偏乐观；最终能不能跑顺，仍要以自己机器实测为准。
- 工具选的是能加载，不代表体验最好；模型搭配思路可参考 [32GB 内存 6GB 显存怎么选本地模型](/p/local-model-choice-32gb-6gb/)。

## 相关链接

- 项目地址：https://github.com/AlexsJones/llmfit
- [本地模型去哪下载](/p/local-llm-model-sources/)
