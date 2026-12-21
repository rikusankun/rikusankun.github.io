---
title: '开启 Windows 卓越性能电源计划'
slug: windows-ultimate-performance
date: 2025-07-23T01:26:02+08:00
lastmod: 2026-12-21T00:00:00+09:00
draft: false
description: 用 powercfg 解锁并切换到 Windows 的“卓越性能”电源计划。
categories: ['技术实现']
tags: ['Windows', '性能']
---

Windows 工作站版本里通常带有“卓越性能”电源计划，普通版系统也可以尝试通过 `powercfg` 解锁。它更适合插电使用的台式机或高性能工作站；笔记本开启后可能增加耗电和发热，续航会变短。

用管理员身份打开终端或 CMD，先查看当前电源计划：

```bat
powercfg /list
```

解锁卓越性能方案：

```bat
powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
```

命令执行后会返回一个新的电源计划 GUID。复制这个 GUID，再执行切换：

```bat
powercfg /setactive <上一步生成的GUID>
```

也可以再次运行 `powercfg /list`，找到“卓越性能”对应的 GUID 后切换。不同机器上复制出来的 GUID 不一定相同，所以不建议直接照搬固定 GUID。

如果想恢复平衡模式，可以在“控制面板 → 硬件和声音 → 电源选项”里手动切换，或者执行：

```bat
powercfg /setactive 381b4222-f694-41f0-9685-ff5bb260df2e
```

## 相关文章

- [重置 OneDrive 同步状态](/p/fix-onedrive-sync/)
- [修复 Edge WebView2 运行时异常](/p/fix-webview2/)
