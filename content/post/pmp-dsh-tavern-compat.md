---
title: "pmp-dsh-tavern：DSH 上的酒馆兼容插件"
slug: pmp-dsh-tavern-compat
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "保留 DSH 原生会话与执行权威，在公开扩展点上加一层可卸载的酒馆兼容框架，支持角色卡、周目、swipe 与变量。"
categories: ["资源分享"]
tags: ["SillyTavern", "AI", "游戏"]
---

先说结论：pmp-dsh-tavern 是架在 DSH（DeepSeek Harness）之上的酒馆兼容插件，MIT 许可。它不替换 DSH 界面、也不复制会话历史，而是在公开扩展点上提供一层可测试、可卸载的 RP 展示与资源框架。

这篇按仓库说明整理它的双模式设计、兼容范围和安全边界。它兼容的是酒馆人物卡等资产，不是酒馆插件体系。

## 主要内容

- 双模式：灵珠（DSH 原生模式）保留侧边栏、会话和插件生态；魔丸（RP 模式）按角色卡和周目重组侧栏，提供开场白、显示正则、swipe、分支和回退。
- 独立装配：提示词装配由独立的 dsh-prompt-assembler 承担，Tavern 不自带另一份；MVU 变量、提示词模板和 RP 渲染都在受限范围内实现。
- 周目与轨迹：周目归到指定 DSH 工作区，初次发送后才关联真实会话；Trace 记录每次请求的配置、世界书触发和段落来源，供只读排查。
- 角色卡兼容：导入 ST 的 V1/V2/V3 JSON 或 PNG 人物卡、预设和世界书；不宣称完整兼容酒馆助手 API。
- 安全叠加：RP 模式在 DSH 权限之上叠加只读和高风险工具限制，但这不是虚拟机或系统沙箱。

## 使用前注意

- 版本绑定严格：当前源码适配 DSH 0.2.2-rc.1 一段范围，升级前先备份数据，并按顺序更新 Assembler 和 Tavern。
- API 面向本机 loopback，不要把 DSH Web 或插件接口直接暴露到局域网或公网；只导入和启用你信任的角色卡、正则和模板。

## 相关链接

- 项目地址：https://github.com/Player-MINEPIG/dsh-tavern
- [另一套 DSH Tavern 方案](/p/dsh-tavern-agent-tavern/)
- [酒馆前端项目概览](/p/sillytavern-frontend-overview/)
