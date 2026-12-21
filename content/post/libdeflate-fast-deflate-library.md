---
title: "libdeflate：高速 DEFLATE 压缩库"
slug: libdeflate-fast-deflate-library
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "整缓冲 DEFLATE 压缩解压库，支持 raw、zlib 与 gzip，x86 与 ARM 优化，另附命令行与基准程序。"
categories: ["技术实现"]
tags: [性能, 资源]
---

libdeflate 是一个高速整缓冲 DEFLATE 压缩与解压库，支持 raw DEFLATE、zlib 包装和 gzip 包装三种格式。

## 它是做什么的

库在 x86 和 ARM 处理器上都做了深度优化，README 自述压缩和解压都明显快于 zlib；还提供可选的高压缩档位，压缩比可以超过 zlib 的 level 9。

## 主要内容

- 三种格式：raw DEFLATE、zlib、gzip 统一在同一套 API 下处理。
- 命令行工具：libdeflate-gzip 可在部分场景作为 gzip 替代；另有 benchmark 往返压缩解压测速程序和 checksum 校验程序。
- 构建方式：支持 CMake 构建，也可以直接把库源码集成进项目，README 列出了支持的编译器与其他语言绑定。

## 使用前注意

libdeflate-gzip 只是便利工具，不是主用途：处理大文件需要较多内存，且省略了 GNU gzip 的部分冷门选项。整缓冲接口和流式 gzip 工具不同，接入前先核对数据流形状；许可为 MIT。

## 相关链接

- 项目地址：https://github.com/ebiggers/libdeflate
