---
title: SillyTavern 接入 Ollama 新手流程
slug: sillytavern-ollama-setup
date: 2026-12-21
lastmod: 2026-12-21
draft: false
description: 从安装 Node.js、Ollama 到 SillyTavern 连接本地模型，整理一套可分步验证的搭建流程。
categories: ["技术实现"]
tags: ["AI", "自托管", "SillyTavern", "Ollama"]
---

SillyTavern 本身只是聊天界面，不负责运行模型；Ollama 才是本地模型服务。新手最容易绕晕的地方，是把这两个程序当成一个软件，或者在模型还没跑通时就去调角色卡。

这篇按 Windows 本地环境整理。不同版本的菜单文字可能略有变化，但顺序不变：先让 Ollama 在命令行里回复，再让 SillyTavern 连接 `127.0.0.1:11434`，最后再调上下文和角色模板。

## 一、先准备运行环境

需要安装两个基础工具：

- Node.js 20 或更新的 LTS 版本；
- Git for Windows。

安装后重新打开终端，检查版本：

```powershell
node -v
git --version
```

两条命令都能输出版本号，再继续下一步。如果提示找不到命令，通常是安装后没有重开终端，或者安装时没有加入 PATH。

SillyTavern 不要放进 `Program Files`、`System32` 这类受系统管控的目录，也不建议用管理员身份运行 `Start.bat`。放在自己的用户目录或磁盘根目录下的普通文件夹里更省事，例如：

```text
D:\Apps\SillyTavern
```

## 二、下载并启动 SillyTavern

在准备放 SillyTavern 的文件夹地址栏输入 `cmd`，然后执行：

```bat
git clone https://github.com/SillyTavern/SillyTavern -b release
```

这里使用的是 `release` 稳定分支。`staging` 分支更新更快，但配置和界面可能随时变化，不适合第一次搭建时使用。

克隆完成后进入 `SillyTavern` 文件夹，双击 `Start.bat`。第一次启动会安装依赖，需要等几分钟。启动成功后，浏览器通常会自动打开：

```text
http://127.0.0.1:8000
```

如果没有自动打开，可以手动在浏览器访问这个地址。运行期间不要关闭那个黑色命令行窗口；关闭窗口通常会同时停止 SillyTavern 服务。

## 三、先让 Ollama 独立跑通

从 Ollama 官网下载 Windows 安装包并安装。安装完成后，在终端检查：

```powershell
ollama --version
```

然后下载一个模型。下面的模型名只是示例，实际可用标签以 Ollama 模型库和你机器的显存、内存为准：

```powershell
ollama pull qwen3:8b
```

下载完成后，先直接运行一次：

```powershell
ollama run qwen3:8b
```

在终端里发一句简单消息，例如“用一句话介绍你自己”。如果模型能在命令行正常回复，说明模型文件、Ollama 服务和本机推理链路基本没问题。

也可以访问下面的地址确认 Ollama API 是否在监听：

```text
http://127.0.0.1:11434/
```

正常情况下会看到 Ollama 正在运行之类的提示。这个 `11434` 端口，就是后面要填给 SillyTavern 的服务地址。

## 四、在 SillyTavern 中选择 Ollama

回到 SillyTavern，打开顶部的 API Connections（API 连接）页面。

核心配置如下：

| 配置项 | 常见选择 |
| --- | --- |
| 主 API 类型 | Text Completion（文本补全） |
| API Type / 后端类型 | Ollama |
| API URL | `http://127.0.0.1:11434` |
| 模型 | 下拉选择已经下载的模型，或手动填写完整模型名 |

不同 SillyTavern 版本的层级可能不同。如果只看到 Chat Completion，先切换主 API 类型，再在文本补全分类里找 Ollama，而不是把 Ollama 的网页地址填到浏览器地址栏。

填写后点击 Connect。模型列表能刷新出来，或者发送测试消息后有回复，才算连接成功。如果下拉列表为空，先回到终端执行：

```powershell
ollama list
```

确认模型确实已经下载，并且模型名和 SillyTavern 中填写的一致。

## 五、第一次聊天前只调几个关键项

刚接通时不建议直接把上下文、回复长度和角色设定全部拉满。可以先从较小的上下文开始，例如 `4096` 或 `8192`，确认回复速度和内存占用能接受，再逐步增加。

如果出现下面这些现象，优先检查对应设置：

- **回复里反复出现角色名、模板标记或串台**：通常是 Instruct/Context 模板和模型不匹配，先在 Advanced Formatting 里选择与模型对应的模板。
- **模型一直在“思考”，正文为空**：部分带推理过程的模型会把内容放在思考字段里。可以换用非思考版本、调整 SillyTavern 对推理字段的处理，或使用模型支持的关闭思考参数。
- **回复很慢、硬盘频繁读写**：可能是模型超出显存后大量使用内存或虚拟内存。先降低模型规模、上下文长度和并发，不要一开始就追求大参数模型。
- **长对话后面内容被截断**：上下文窗口不足或提示词占用过高。角色卡、世界书、摘要和历史消息都会占用 token，不是只有聊天记录本身。

## 六、CORS 和局域网访问不要乱开

如果 SillyTavern 和 Ollama 都在同一台电脑上，并且使用的是默认的 `127.0.0.1` 地址，通常不需要先配置跨域环境变量。只有浏览器控制台明确出现 CORS 或 origin 相关错误时，再考虑设置 `OLLAMA_ORIGINS`。

如果 Ollama 跑在另一台机器上，需要让它监听局域网地址，并放行对应防火墙端口。Windows 上可以为 Ollama 设置：

```text
OLLAMA_HOST=0.0.0.0:11434
```

设置后要完全退出并重新启动 Ollama。局域网地址应替换成运行 Ollama 那台电脑的内网 IP，例如：

```text
http://192.168.1.20:11434
```

Ollama 默认没有访问密码，不要把 `11434` 端口直接转发到公网。需要从外网访问时，优先使用 Tailscale、WireGuard 一类私有网络，或者在带认证的反向代理后面暴露服务。

## 七、备份和更新

SillyTavern 的角色卡、聊天记录和配置通常都在安装目录的数据文件夹里。升级前先备份 `data` 目录和 `config.yaml`，避免更新或切换分支后找不到旧配置。

使用 Git 安装时，更新流程一般是先停止服务，再在 SillyTavern 目录执行：

```powershell
git pull
```

如果更新后依赖发生变化，重新运行一次 `Start.bat`。遇到配置结构变化，先看官方发行说明，不要直接用旧版本配置文件覆盖新版本。

到这里，最小可用链路就完成了：Ollama 能在终端回复，SillyTavern 能选到模型，发送消息后能得到正文。角色卡、世界书、TTS 和生图扩展都可以等基础聊天稳定后再逐项添加。

参考文档：

- [SillyTavern Windows 安装文档](https://docs.sillytavern.app/installation/windows/)
- [SillyTavern API Connections](https://docs.sillytavern.app/usage/api-connections/)
- [SillyTavern 高级格式设置](https://docs.sillytavern.app/usage/core-concepts/advancedformatting/)
- [Ollama GitHub](https://github.com/ollama/ollama)
