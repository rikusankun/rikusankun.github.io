---
title: "CoffeeFirst"
slug: coffeefirst
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-12-20"
draft: false
status: "已上线"
tagline: "打开浏览器第一眼看到的那一页"
tech: ["Vite", "TypeScript", "SCSS"]
repo: "https://github.com/rikusankun/CoffeeFirst"
---

## 现在长什么样

浏览器起始页：大时钟、多搜索引擎切换（带图标和 bang 快捷方式）、自定义书签。所有偏好存在 localStorage，换设备不带数据，也就没有账号和同步的麻烦。

在线地址挂在 GitHub Pages 上，提交即部署。

## 变更记录

{{< step date="2026-09-26" type="起念" title="先做一个干净的空白起始页" >}}
只要时钟和一个搜索框。第一版是单文件 HTML 加一个 style.css，没有构建步骤。
{{< /step >}}

{{< step date="2026-10-02" type="调整" title="加搜索引擎菜单和快捷键" >}}
搜索框支持切换引擎，每个引擎配图标和 bang 前缀，输入 `!g` 之类直接换源，不用点菜单。
{{< /step >}}

{{< step date="2026-10-10" type="推翻" title="推倒重来，迁到 Vite + TypeScript + Sass" >}}
单文件写到后面已经改不动了。整站迁到 Vite + TypeScript + SCSS，同时把 node_modules 和 dist 从版本库清出去，接 GitHub Actions 自动部署。
{{< /step >}}

{{< step date="2026-10-10" type="修正" title="修存储和搜索校验" >}}
迁移后暴露了两个问题：localStorage 写入失败会让整页白屏，搜索词没有做校验。加了降级处理和可访问性修复。
{{< /step >}}

{{< step date="2026-12-20" type="调整" title="换掉旧用户名的地址" >}}
README 和 Actions 链接里还写着旧账号名，统一改成 rikusankun，避免点进去 404。
{{< /step >}}

## 下一步

书签目前只能手动加，没有导入浏览器书签的入口。
