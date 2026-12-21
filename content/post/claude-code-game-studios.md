---
title: "AI 生成浏览器小游戏：Claude Code 模板"
slug: claude-code-game-studios
date: 2026-12-22T00:49:00+08:00
lastmod: 2026-12-22T00:49:00+08:00
draft: false
description: "配合 Claude Code 的项目模板，先问问题、写一页设计简报，再生成可双击打开的浏览器原型并自检。"
categories: ["技术实现"]
tags: ["AI", "游戏"]
---

Claude Code Game Studios 是一个配合 Claude Code 使用的项目模板：你描述想做的游戏，它先反问几个关键问题，整理成一页设计简报，确认后生成一个能双击打开的浏览器原型，再做一轮脚本自检。

## 项目简介

协议 MIT。在克隆下来的仓库里打开 Claude Code，用 `/prototype` 加玩法描述即可启动流程。

## 主要功能

- 第一轮提问按题材挑选影响游戏的选择：手感、画面、难度、目标；模糊想法会先给两三个一句话方案挑。
- 生成 `design/game-brief.md` 一页简报，保留你原话，写明外观、第一分钟、挑战、功能和留待后面做的部分，确认后再开工。
- 首版原型在 `prototypes/项目名/`，双击即可打开；图形全部手绘，不用 emoji 凑美术，也不照搬其他游戏，难度不会低到没意思。
- 无头浏览器里跑一轮脚本按键检查：能否正常打开、文字是否过小或重叠出屏、界面是否卡死；交接卡片标注哪些通过、哪些仍破损、哪些是猜测，结尾写明尚未真人试玩。

## 使用前注意

- 需要自己准备 Claude Code 环境；模板是工作流骨架，不是成品游戏。
- 生成的原型仍要自己实际试玩验收，自检通过不等于体验合格。

## 相关链接

- [GitHub 仓库](https://github.com/Donchitos/Claude-Code-Game-Studios)
