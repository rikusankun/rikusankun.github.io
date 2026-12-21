---
title: "LanceDB：面向 AI 的多模态嵌入式数据库"
slug: lancedb-multimodal-lakehouse
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "基于开源 Lance 格式，把图片、视频、音频、文本与嵌入存在版本化表里，支持向量、全文与混合检索，核心用 Rust 编写。"
categories: ["技术实现"]
tags: [AI, 知识管理, 性能]
---

LanceDB 是面向 AI 的多模态湖仓，用来存储、生成特征、检索和整理训练模型所用的数据，底层基于开源 Lance 格式。

## 它是做什么的

图片、视频、音频、文本和嵌入向量与元数据存在同一张版本化表里；加特征列不需要重写已有数据，可以跑向量检索、全文检索和混合检索并叠加 SQL 过滤，还能把打乱顺序的批次流式送进 PyTorch。

## 主要内容

- 嵌入式形态：开源 Embedded 版像 SQLite 一样跑在应用内部，数据落在本地磁盘或对象存储。
- Rust 核心：核心用 Rust 编写，提供 Python、TypeScript、Rust 三个 SDK。
- 企业版扩展：Enterprise 提供分布式索引、检索与任务、SQL、计算列和近似重复检测等生产级能力。

## 使用前注意

开源 Embedded 与企业版能力边界不同，大规模部署前对照官方 Embedded vs Enterprise 说明。版本化表适合实验追溯，但存储占用和数据生命周期仍要自行规划；许可为 Apache 2.0。

## 相关链接

- 项目地址：https://github.com/lancedb/lancedb
