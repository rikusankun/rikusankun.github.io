---
title: "dbt：用软件工程方式转换数据的框架"
slug: dbt-data-transformation-framework
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "写 select 语句定义模型，框架生成数仓表视图、管理依赖并测试；main 分支已是 Rust 重写的 v2。"
categories: ["技术实现"]
tags: [资源, 效率, 性能]
---

dbt 让数据分析师和工程师用软件工程里的方式转换数据：写 select 语句定义模型，框架负责把这些语句变成数仓里的表和视图。

## 它是做什么的

模型之间经常互相构建，dbt 负责管理依赖关系、可视化模型 DAG，并通过测试保证转换质量。当前仓库 main 分支是 Apache 2.0 许可的 dbt v2.0，用 Rust 从头重写；v1 的 Python 实现在 1.latest 分支。

## 主要内容

- v2 性能：解析和编译速度相对 v1 大幅改善，尤其在大型项目上；语言规范更严格，解析期就强制正确性。
- 产物格式：v2 产出 Parquet 产物，可直接查询、关联分析；同时继续输出兼容旧流程的 JSON 产物。
- 分发形态：单二进制自包含，不再依赖 Python 运行时和依赖管理；本地文档体验整体重做。

## 使用前注意

v1 与 v2 分支不要混用文档。README 的操作系统支持表里 Windows 仅 x86-64 可用、ARM 尚未支持；实际数据库连接器支持情况以官方文档为准。

## 相关链接

- 项目地址：https://github.com/dbt-labs/dbt
