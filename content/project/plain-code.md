---
title: "Plain-Code"
slug: plain-code
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-11-11"
draft: false
status: "已上线"
tagline: "给不写代码的人，一套管住 AI 的规矩"
tech: ["HTML", "Markdown", "GitHub Pages"]
repo: "https://github.com/rikusankun/Plain-Code"
---

## 现在长什么样

六份条款组成的编码规矩：必须做什么、禁止做什么，用中文写给非程序员看的。核心是管住 AI 三种毛病——不懂装懂、顺手改坏别的功能、改完不说明改了什么。

规矩文件收在 `rules/` 目录，另有一个展示页，挂在 GitHub Pages 上直接给人看。

## 变更记录

{{< step date="2026-11-10" type="起念" title="最初是一份英文准则" >}}
起点是给 AI 编辑器写的 `CLAUDE.mdc`，照搬英文社区的 coding guidelines。实际用下来发现，真正要约束的是"别自作主张",而原版条款讲的是代码风格。
{{< /step >}}

{{< step date="2026-11-11" type="推翻" title="英文准则换成中文规矩加展示页" >}}
整份换成中文的六条硬规矩，另做展示页方便发给别人看。用的人是照抄粘贴，不是读规范文档。
{{< /step >}}

{{< step date="2026-11-11" type="调整" title="文件收进 rules，接 Actions 发布" >}}
散在根目录的规矩文件收进 `rules/`，所有链接同步更新，发布交给 GitHub Actions。
{{< /step >}}

## 下一步

条款是死的，还没有按项目类型分版本（比如网页和脚本该守的规矩不一样）。
