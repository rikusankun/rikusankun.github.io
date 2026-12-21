---
title: SillyTavern 连上却不回复的排查顺序
slug: sillytavern-ollama-no-reply
date: 2026-12-21
lastmod: 2026-12-21
draft: false
description: 从 Ollama 自测、响应长度、思考模式、上下文和对话模板，定位 SillyTavern 空回复或卡住的原因。
categories: ["技术实现"]
tags: ["AI", "自托管", "SillyTavern", "Ollama"]
---

SillyTavern 显示已经连接模型，不代表这一轮对话真的生成成功。模型列表能刷新，只能说明接口地址和模型名基本可用；发送消息后没有正文，问题通常出在生成参数、上下文长度、思考模式或提示词模板上。

这篇接着 [SillyTavern 接入 Ollama 新手流程](/p/sillytavern-ollama-setup/)，按从简单到复杂的顺序排查。不要一上来重装软件，先把问题缩小到 Ollama、SillyTavern 还是当前角色卡。

## 一、先让 Ollama 自己回复一次

绕过 SillyTavern，在终端直接运行同一个模型：

```powershell
ollama run qwen3:8b
```

然后发送一句最简单的话：

```text
用一句话介绍你自己
```

如果命令行也不回复、报错或者立刻退出，问题在 Ollama、模型文件、显存/内存或模型本身，而不是 SillyTavern。

也可以用 PowerShell 直接请求原生接口。下面的例子关闭流式输出，并把思考字段单独返回：

```powershell
$body = @{
    model = "qwen3:8b"
    stream = $false
    think = $false
    messages = @(
        @{ role = "user"; content = "回复：测试成功" }
    )
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
    -Uri "http://127.0.0.1:11434/api/chat" `
    -Method Post `
    -ContentType "application/json; charset=utf-8" `
    -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

如果这个请求能在 `message.content` 里得到正文，说明 Ollama 的基础生成链路正常，再回到 SillyTavern 查参数。

## 二、看 SillyTavern 终端，而不是只看浏览器气泡

SillyTavern 是本地服务，真正的请求错误通常打印在启动它的黑色命令行窗口里。浏览器页面只显示一个空气泡或一直转圈时，终端里可能已经出现：

- `400 Bad Request`：请求参数、上下文长度或模型不接受的字段有问题；
- `404 Not Found`：接口路径或模型名不正确；
- `500`、`502`：Ollama 后端生成失败；
- 超时或连接重置：模型加载过慢、显存内存不足，或者 Ollama 进程退出。

如果错误只在某个角色卡、某个长对话或开启某个扩展后出现，先新建一个空白对话，使用内置角色测试。这样能区分是程序连接问题，还是当前聊天记录、世界书、摘要或第三方扩展把请求撑坏了。

## 三、空回复先查响应长度和思考模式

思考型模型会先产生推理内容，再输出正式回复。推理 token 和正文 token 通常共用本轮生成上限。如果 Response Length（响应长度）太小，模型可能还在“思考”就达到停止条件，最终正文为空。

典型特征是：

- 等待时间不短；
- 回复气泡为空，或者只有思考过程；
- Ollama 日志里出现达到 token 上限、`truncated` 或 `done_reason: length`；
- 提高响应长度后，正文才开始出现。

处理顺序如下：

1. 先把响应长度提高到 `1024` 或更高，确认不是几百 token 就被截断。
2. 如果只是日常聊天、短回复或格式转换，关闭不必要的深度思考。
3. 如果需要保留推理，就同时提高上下文和响应长度，不能只加其中一个。

Ollama 原生 `/api/chat` 和 `/api/generate` 请求支持 `think: false`；OpenAI 兼容接口的思考控制字段可能是 `reasoning_effort`，具体取值以当前 Ollama 版本文档和模型支持情况为准。SillyTavern 不同版本暴露的开关位置不同：有对应选项时直接使用；没有稳定选项时，优先换用非思考模型标签或更适合角色扮演的模型，而不是反复修改数据库里的聊天记录。

注意，“隐藏思考显示”不等于“关闭思考”。只在界面上把推理过程藏起来，模型仍然会生成这些 token，等待时间和上下文占用不会消失。

## 四、上下文长度不是越大越好

SillyTavern 里的 Context Size（上下文长度）决定它组装多少角色设定、历史消息、世界书和摘要；Ollama 启动模型时也有自己的 `num_ctx` 上限。两边设置不一致时，可能出现长对话被截断、请求报错，或者实际可用上下文比界面数字小。

先从保守值开始，例如 `4096` 或 `8192`，确认短对话稳定，再根据内存和显存逐步增加。上下文越大，提示词预处理越慢，占用的 KV Cache 内存也越多；机器内存或显存不足时，模型会向 CPU、系统内存甚至虚拟内存溢出，表现为发送第一条消息后长时间没有输出。

如果使用的是 OpenAI 兼容端点，上下文长度通常不能通过标准聊天请求直接设置。需要在 Ollama 侧通过 `Modelfile` 固定：

```text
FROM qwen3:8b
PARAMETER num_ctx 16384
```

然后创建一个带固定上下文的模型标签：

```powershell
ollama create qwen3-8b-16k -f .\Modelfile
```

再回到 SillyTavern 选择这个新标签。是否能跑到 `16384`，取决于模型大小、量化方式、显存和系统内存，不能只看模型官方支持的最大上下文。

## 五、回复串味、重复角色名时查模板

如果模型有输出，但内容是下面这些情况，问题通常不是连接，而是提示词模板：

- 自己扮演用户，替用户说话；
- 反复输出 `User:`、角色名或模板标记；
- 回答像说明书，而不是角色对话；
- 每轮结尾重复同一句话。

在 Advanced Formatting（高级格式）里选择与模型匹配的 Context Template 和 Instruct Template。不确定时先恢复默认模板，再只改模板，不要同时叠加一堆采样参数、正则脚本和角色卡预设。

采样参数也先回到模型推荐值。过高的重复惩罚、过短的停止字符串或错误的停止序列，都可能让回复在第一个换行或角色标记处被切断，看起来像“没有回复”。

## 六、生成慢和界面卡是两类问题

如果 Ollama 终端显示 token 在缓慢增加，说明请求已经成功，瓶颈主要在本地推理速度。常见原因包括：

- 模型参数或量化体积超过显存，大量层落在 CPU；
- 上下文和响应长度设置过大；
- 同时运行了其他占显存的模型、游戏或训练任务；
- 内存带宽不足，而不是显卡计算单元满载。

这种情况下应降低模型规模、上下文长度和并发，而不是连续点击重新生成。上一轮请求可能仍在后台运行，重复提交只会让排队和资源占用更严重。

如果模型 token 输出正常，但 SillyTavern 输入、滚动或动画明显卡顿，则更可能是浏览器扩展、主题特效或大量角色卡导致的前端性能问题。可以用无扩展的干净浏览器配置打开同一地址，再关闭模糊、动画和高刷新率流式显示进行对比。

## 七、按错误类型收尾

| 现象 | 优先处理 |
| --- | --- |
| `Connection refused` | Ollama 未启动、端口不对，或地址写成了模型网页地址 |
| `404`、模型列表为空 | 模型未下载、模型名拼错，或接口路径类型选错 |
| `400`、长对话才失败 | 上下文、响应长度或不支持的请求参数 |
| 等待后正文为空 | 思考 token 占满输出预算，或回复被停止字符串截断 |
| 回复包含大量模板标记 | Instruct/Context 模板不匹配 |
| 短对话正常、长对话极慢 | 上下文过大、内存溢出或模型规模不适合当前硬件 |

排查时每次只改一个变量：先用 Ollama 自测，再用空白角色和短消息测试，最后逐步加回长历史、世界书、摘要和扩展。这样即使某个设置导致失败，也能知道是哪一层引入的问题。

## 参考资料

- [Ollama Thinking 模式说明](https://docs.ollama.com/capabilities/thinking)
- [Ollama OpenAI 兼容接口](https://docs.ollama.com/api/openai-compatibility)
- [Ollama Generate API](https://docs.ollama.com/api/generate)
- [SillyTavern Advanced Formatting](https://docs.sillytavern.app/usage/core-concepts/advancedformatting/)

## 相关文章

- [SillyTavern 接入 Ollama 新手流程](/p/sillytavern-ollama-setup/)
