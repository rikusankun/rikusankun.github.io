---
title: "SimplePost"
slug: simplepost
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-12-20"
draft: false
status: "维护中"
tagline: "只服务长文和微笔记的极简 WordPress 主题"
tech: ["PHP", "WordPress"]
repo: "https://github.com/rikusankun/SimplePost"
---

## 现在长什么样

一个 WordPress 主题，只做长文和微笔记两种体裁：长文按书页排版，微笔记短、密、直接列。刻意不做页面构建器、不做侧栏堆件，代码结构按模块拆，配 PHPCS 检查。

中英双份 README，带语言切换。

## 变更记录

{{< step date="2026-04-01" type="起念" title="先要一个不臃肿的主题底座" >}}
从主题骨架开始，只保留文章和微笔记两条线，其余能删的都删掉。目标是装上去不装插件也能用。
{{< /step >}}

{{< step date="2026-04-02" type="调整" title="性能和安全的第一次收紧" >}}
一轮性能和安全的优化，把查询和转义处理收干净，同时清掉历史版本记录里多余的署名信息。
{{< /step >}}

{{< step date="2026-12-20" type="调整" title="补中英双份说明" >}}
README 重写成英文主版本并加中文版，两版之间可切换，方便非中文用户看。
{{< /step >}}

## 下一步

只在 WordPress 大版本更新后做兼容性维护。
