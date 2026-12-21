---
title: '开启卓越性能'
slug: windows-ultimate-performance
aliases:
  - "/p/开启卓越性能/"
date: 2025-07-23T01:26:02+08:00
lastmod: 2025-12-08T17:55:00+08:00
draft: false
description: 用 powercfg 命令开启并切换到 Windows 的「卓越性能」电源计划。
categories: ['技术实现']
tags: ['Windows', '性能优化']
---

```bat
CMD管理员身份运行
"%SystemRoot%\System32\powercfg.exe" /list
[查看现有的电源计划]
"%SystemRoot%\System32\powercfg.exe" -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
[增加卓越性能电源计划]
"%SystemRoot%\System32\powercfg.exe" /setactive f9608da2-0692-4c54-8d53-eff3b6f8b3ba
[切换至卓越电源计划]
```
