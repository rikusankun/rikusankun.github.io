---
title: "PhoneFilter-Engine"
slug: phonefilter-engine
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-11-28"
draft: false
status: "维护中"
tagline: "号码清洗、分类和打分，一条流水线跑完"
tech: ["Python", "SQLite", "Web"]
repo: "https://github.com/rikusankun/PhoneFilter-Engine"
---

## 现在长什么样

线索号码的清洗与打分工具：批量导入原始号码，去重、识别号码类型（手机、座机、虚拟号段），按可接通性打分，最后导出干净的清单。带一个 Web 管理后台，不用命令行也能操作。

数据存 SQLite，导入、合并、导出都有独立脚本，原始的底料大文件不进版本库。

## 变更记录

{{< step date="2026-11-12" type="起念" title="先把脏数据挡在版本库外面" >}}
第一版就把 .gitignore 写死，底料大文件和带敏感信息的环境配置一律排除。这类工具一旦把号码库提交上去，删都删不干净。
{{< /step >}}

{{< step date="2026-11-28" type="调整" title="补齐导入导出、评分和后台" >}}
从脚本集合补成完整工具：批量导入导出、评分规则、号码类型判定，加一个 Web 后台做可视化操作。
{{< /step >}}

## 下一步

评分规则目前是固定权重，还没做成可配置。
