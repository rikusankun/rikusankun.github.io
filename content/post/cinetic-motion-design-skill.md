---
title: "Cinetic：给编码代理用的动态设计技能"
slug: cinetic-motion-design-skill
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "输入发布、演示或讲解 brief，代理写脚本、动画画面、配乐剪辑并检查导出，同时交付影片与可改代码。"
categories: ["技术实现"]
tags: [AI, 资源, 效率]
---

Cinetic v3 是一个给编码代理用的动态设计技能，输入一段产品发布、功能演示、版本更新或讲解视频的 brief，由代理完成脚本、动画、配乐剪辑和导出检查。

## 它是做什么的

配套的 Cinetic Studio 负责把任务拆开：写脚本、做画面动画、对齐音乐剪辑，最后检查导出结果。交付物不只是影片，还包括可以继续修改的代码工程。

## 主要内容

- 技能形式：独立技能可放进代理的技能目录，也能用 skills CLI 一键安装。
- 插件支持：提供 Codex CLI 与 Claude Code 插件，插件内含 Studio 与 Cinetic 2 Remotion 工具包。
- 示例可学：仓库带发布片与跳转演示等案例，可对照脚本、剪辑节奏和工程结构。

## 使用前注意

动态设计质量取决于提示 brief 的完整度，首次使用建议先拿短案例跑通导出流程。仓库媒体素材在独立 media 分支，安装技能时不需要拉取全部演示视频。

## 相关链接

- 项目地址：https://github.com/Leonxlnx/cinetic
