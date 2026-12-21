---
title: Magnitude 本地推理引擎安装与上手体验
slug: magnitude-local-inference-engine
date: 2026-12-22T00:20:00+08:00
lastmod: 2026-12-22T00:30:00+08:00
draft: false
description: 在 Windows 上安装 Magnitude 本地推理引擎，查看硬件画像与模型推荐，并通过 OpenAI 兼容接口接入其他客户端。
categories: ["技术实现"]
tags: ["Windows", "AI", "自托管"]
---

先说结论：Magnitude 是一个开源的本地大模型推理引擎（Apache-2.0），主打把稀疏 MoE 模型的专家分层放到显存、内存和 SSD 上，让普通 PC 也能试着跑大模型。这篇按 Windows 环境整理安装、选模型和接入其他客户端的过程，并附上我这台机器（i7-11700F、32GB 内存、RTX 3050 6GB）上的实际感受。本机实测版本 0.3.38，具体功能以你下载到的版本为准。

## 一、它和 Ollama 这类本地运行工具差在哪

同样是本地跑模型、同样提供 OpenAI 兼容接口，但 Magnitude 的做法有几点不一样：

- **按模型族写专用内核**：不是所有架构都走一套通用代码，官方为每个支持的模型族单独优化内核，并在本机芯片上编译调优；新模型族要等官方适配。
- **模型分层存放**：显存放共享层和常用专家，内存放次常用专家，剩下的在 SSD 上，按 token 预测并提前预取。官方说明流式读权重是只读操作，不会磨损闪存；空闲时还会动态压缩 KV 缓存，保持系统响应。
- **先画像再推荐模型**：启动前先跑一遍本机硬件配置，推荐适合这台机器的模型和量化档，而不是让用户自己凭感觉挑。
- **本地隐私**：模型下载到本机后，提示词、文件和模型不离开电脑，本地运行不按 token 收费。

我本机命令行里列出的支持模型族包括 Qwen 3.5–4、Gemma 4、LFM 2.5/3、Nemotron 3/3.5、Muse Glimmer、Inkling 2、DeepSeek V4.1、GLM-5.3 Flash、Amazon Ergo。不在列表里的架构，要等官方补内核。

## 二、安装：桌面端和命令行两种方式

### 桌面端

在官网下载页选 Windows x64（或 ARM）安装包，按提示安装后启动，托盘驻留。桌面端打开时会占用服务，手动命令行启动的服务会等在一边，同一时间只有一个 Magnitude 在提供推理。

### 只装命令行（CLI）

不需要管理员权限，PowerShell 执行：

```powershell
irm https://magnitude.dev/install.ps1 | iex
```

安装位置在用户目录下（`%LOCALAPPDATA%\Programs\Magnitude CLI`）。装完新开一个终端，检查版本并启动服务：

```powershell
magnitude --version
magnitude serve
```

`serve` 在前台运行，关闭终端即停止。另开一个终端用下面命令看状态：

```powershell
magnitude status
```

浏览器访问 `http://127.0.0.1:10100` 打开网页端，或者执行：

```powershell
magnitude app open
```

## 三、看硬件画像和模型推荐

服务起来后，常用三条命令：

```powershell
magnitude hardware
magnitude models recommend
magnitude models list
```

- `hardware`：显示 CPU、内存、显卡和显存情况；
- `recommend`：按本机配置列出推荐模型、量化档、预计速度和放置位置（进显存、内存流式或读磁盘）；
- `list`：列出本机已有 GGUF，包括从 Ollama、LM Studio、llama.cpp 等目录识别到的文件，也可以在设置里添加其他文件夹。

我这台机器的实测画像：

| 项目 | 本机配置 |
| --- | --- |
| CPU | i7-11700F，8 核 16 线程 |
| 内存 | 32GB |
| 显卡 | RTX 3050，5.9GB 显存 |

推荐结果里，35B-A3B 一档只能靠内存和磁盘流式，2-bit 量化估算约 21 tok/s；4B、2B 这一档能放进显存，是这台机器上更跟手的选择。注意这些速度是 CLI 给出的长对话估算，跨工具对比要同机同模型自己测，不要直接拿官方榜单数字套用。

## 四、实际跑一次对话

先用模型 ID 加载模型，ID 从 `models list` 或网页端复制：

```powershell
magnitude models load "模型 ID"
```

加载完成后，走 OpenAI 兼容接口发请求。PowerShell 示例：

```powershell
$body = @{
  model = "模型 ID"
  messages = @(@{ role = "user"; content = "你的问题" })
  stream = $false
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Uri "http://127.0.0.1:10100/inference/v1/chat/completions" `
  -Method Post -Body $body -ContentType "application/json"
```

本机测试用的是 Qwen3.8-2B Q4_K_M（1.31GB）：26 个提示词 token、101 个补全 token，全程 1.38 秒，包含首字延迟和提示词处理；回答里任务管理器快捷键 Ctrl+Shift+Esc 是对的。小模型自报型号偶尔会漂，这次它自称 Qwen3.5，这是小模型常见现象，不代表接错了模型。

接口地址：

- 模型列表：`http://127.0.0.1:10100/inference/v1/models`
- OpenAI 兼容对话：`http://127.0.0.1:10100/inference/v1/chat/completions`
- 另有 Anthropic 兼容端点：`/inference/anthropic`

本机回环访问默认不需要 API key。要让局域网其他设备连接，在网页端 Settings → Network 打开 Network access，生成 API key，并在防火墙放行 10100 端口。

## 五、接入其他客户端

Magnitude 自带对 Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Cline 的一键连接，用下面命令查看安装和连接状态：

```powershell
magnitude connections list
```

不在列表里的客户端，走 OpenAI 兼容接口即可。以 SillyTavern 为例：

- API 类型选 Chat Completion（OpenAI 兼容）；
- Base URL 填 `http://127.0.0.1:10100/inference/v1`；
- 模型填模型 ID；本地免 key，密钥栏随便填或留空。

SillyTavern 接本地模型的基础流程见另一篇：[SillyTavern 接入 Ollama 新手流程](/p/sillytavern-ollama-setup/)。

## 六、使用中的边界和注意事项

- **模型族有上限**：只有官方写了内核的架构有优化；其他人的微调、去审查版只要在支持族内也能跑，新架构要等官方适配。
- **大模型瓶颈在内存带宽**：32GB 内存跑 35B-A3B 这类 MoE，专家要在内存和磁盘之间来回取，速度上不去是正常的；显存装得下的小模型反而更跟手。
- **不要直接暴露公网**：先在局域网或 Tailscale 这类私有网络里开网络访问；公网暴露前要配好认证和反向代理，不要把 10100 端口直接转发到公网。
- **桌面端和 CLI 不要同时抢服务**：桌面端优先，手动 `magnitude serve` 会等待，退出桌面端后才会接管。
- **模型目录可以改到大盘**：默认模型存在用户目录下，体积大的 MoE 建议在设置里把模型目录指到空间宽裕的磁盘，避免占满系统盘。

## 七、适不适合你

- 适合：想在普通 PC 上试本地 MoE 大模型、愿意按硬件推荐选模型，或者需要一个 OpenAI 兼容后端接酒馆、编码助手的人。
- 暂时观望：你常用的模型架构还没进支持列表，或者机器内存只有 16GB 还想跑 30B 以上模型——这种情况下先选显存装得下的小模型更实际。

参考文档：

- [Magnitude GitHub 仓库](https://github.com/magnitudedev/magnitude)
- [Magnitude 官网](https://magnitude.dev/)
- [Magnitude 文档](https://docs.magnitude.dev/)
- [推荐模型列表](https://magnitude.dev/models)
