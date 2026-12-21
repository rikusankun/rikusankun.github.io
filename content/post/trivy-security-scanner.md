---
title: "Trivy：容器与代码库安全扫描器"
slug: trivy-security-scanner
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "综合安全扫描器，覆盖容器镜像、文件系统、Git 仓库、虚拟机镜像与 Kubernetes，查漏洞、配置错误、密钥与许可证。"
categories: ["技术实现"]
tags: [资源, 性能, 效率]
---

Trivy 是一款综合安全扫描器，把扫描对象和扫描能力分成两组：可以扫哪些目标，以及在目标上找哪些问题。

## 它是做什么的

扫描目标包括容器镜像、文件系统、远程 Git 仓库、虚拟机镜像和 Kubernetes。扫描内容覆盖操作系统包与依赖清单（SBOM）、已知漏洞 CVE、IaC 配置错误、敏感信息与密钥、软件许可证。

## 主要内容

- 多通道安装：brew 安装、Docker 镜像运行，或从 Releases 下载二进制。
- 平台集成：官方提供 GitHub Action 等集成方式，可接入 CI 流水线。
- 覆盖语言：支持主流编程语言、操作系统与平台，完整清单以官方覆盖页面为准。

## 使用前注意

扫描出的密钥与漏洞需要分级处理，仓库历史里的硬编码密钥即使移除也应轮换。把扫描接进 CI 时先设好基线，避免历史存量问题阻塞每一次提交。

## 相关链接

- 项目地址：https://github.com/aquasecurity/trivy
