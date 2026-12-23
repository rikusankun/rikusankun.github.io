---
title: "context-baton：AI 编码会话的切窗接力工具"
slug: context-baton-session-handoff
date: 2026-12-23
lastmod: 2026-12-23
draft: false
description: "面向 Orca 与 T3 Code 的会话切窗接力 CLI：上下文膨胀前安全归档交接，零运行时依赖，数字为项目自测口径。"
categories: ["资源分享"]
tags: ["AI", "效率", "自托管"]
---

先说结论：context-baton 是一个给 AI 编码代理用的会话接力 CLI。长任务在同一个窗口里越聊越臃肿，它在上下文撑满之前把当前会话安全归档，生成一张交接卡，再在新窗口接着跑，尽量不丢上下文、约束和未提交改动。

这篇按仓库说明整理它的交接流程、支持宿主和安全边界。文中 token 节省和内存回收数字都是项目自测口径，来自仓库自带的估算脚本和 Windows 多窗口示例，不是长期线上统计。

## 主要内容

- 交接流程：先过会话状态门禁（IDLE/COMPLETED 才允许切窗），再做零 token 的 Git 快照，扫掉密钥和令牌，落成六段式交接卡；新窗口启动后做 PID 身份核验（进程名、启动时间、命令行三项比对），确认无误才安全回收旧窗口进程。
- 支持宿主：目前实测对接 Orca（stablyai/orca，多代理运行宿主）和 T3 Code，T3 Code 走 `adapters/t3-code` 适配器；换其他编码代理需要自己接适配器。
- 自带命令：`demo` 跑本地合成演示，`watch` 监测门禁与归档（默认 dry-run），`history` 看交接链，`dashboard` 生成静态 HTML 看板，`snapshot` 出 Git 快照，`check` 判定会话状态，`redact` 脱敏凭据，`bench` 复现节省估算。
- 安全边界：不读取也不修改 `auth.json` 和任何服务商凭据；运行过程不发外网请求；默认不杀活跃进程；自定义钩子走 safe-argv，不经过 shell 拼命令。
- 自测数据：仓库自带测试 106 项全部通过；60 轮合成任务的估算模型里，总输入 token 对比单窗口 -55.2%，主控规划验收配额 -96.8%，子代理执行 -47.6%；多窗口并行示例回收 18 个闲置 agy.exe 到 1 个、释放约 3.33GB，另清理 53 个闲置进程、提交内存降约 5.76GiB。

## 使用前注意

- 节省比例取决于实际任务长度、提示词缓存命中率和切窗阈值，估算模型给的是参考区间，不要直接当成自己机器上的实测收益。
- 工具只对接 Orca 和 T3 Code 两条线；它解决的是会话交接和窗口回收，不替代代理本身的记忆系统。
- 闲置回收面向多窗口并行开很多 worker 的场景；单会话使用一般累积不到闲置进程，这块能力用不上。

## 相关链接

- 项目地址：https://github.com/fatedawn/context-baton
- [AI 编码代理的实践规范](/p/claude-code-best-practice-guide/)
- [代理工作流的方法论文档](/p/superpowers-agent-methodology/)
- [Markdown 为真相的长记忆运行时](/p/agent-memory-markdown-runtime/)
