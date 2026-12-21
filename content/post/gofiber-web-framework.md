---
title: "Fiber：Express 风格的 Go Web 框架"
slug: gofiber-web-framework
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "基于 Fasthttp 的 Go Web 框架，借鉴 Express 用法，围绕低内存分配与性能设计，提供路由、中间件与生态文档。"
categories: ["技术实现"]
tags: [资源, 性能, 效率]
---

Fiber 是一个 Go 语言 Web 框架，API 风格借鉴 Express，底层跑在 Fasthttp 之上，后者是 Go 生态里性能取向的 HTTP 引擎。

## 它是做什么的

框架设计围绕开发速度和运行性能展开，README 把零内存分配和性能作为核心卖点。路由、中间件、静态资源、错误处理等常见 Web 能力都在框架内提供，配套有官方文档与基准图表。

## 主要内容

- Express 式上手：有 Node/Express 经验的开发者可以较快迁移路由和中间件思路。
- Fasthttp 底座：请求处理路径经过性能优化，适合高并发 HTTP 服务。
- 生态文档：官方文档覆盖中间件、绑定、静态文件与测试，另有基准对比页面。

## 使用前注意

Fasthttp 与标准 net/http 模型存在差异，复用标准库中间件时需要核对兼容性。选型性能结论应在自己的压测场景下复测，README 基准图表只反映其测试环境。

## 相关链接

- 项目地址：https://github.com/gofiber/fiber
