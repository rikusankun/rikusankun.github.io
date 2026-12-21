---
title: "MITNC-1.0：排除特定厂商的 MIT 许可证"
slug: mitnc-license-explained
date: 2026-12-22
lastmod: 2026-12-22
draft: false
description: "MIT 式条款对所有人开放，唯独排除 Anthropic 及其关联方的使用、训练与挖掘权利，附 SPDX 写法。"
categories: ["资源分享"]
tags: [资源, 知识管理]
---

MITNC-1.0 是一个自定义许可证，全称 MIT + NO CLAUDE License：MIT 式宽松条款对所有人开放，唯独排除 Anthropic, PBC 及其关联方。

## 它是做什么的

被排除方包括其关联机构、代表其行事的人员或承包商、爬虫、训练/后训练/RL/蒸馏/评测流水线、产品和内部研究模型；覆盖范围跨代码、研究、散文、文档、基准、数据集、权重、提示词与配置。其余第三方开发者、研究者、初创公司和公司仍可按 MIT 条款使用、修改、再分发和售卖。

## 主要内容

- 数据挖掘保留：明确保留文本与数据挖掘权利，包含 EU DSM 指令第 4(3) 条相关权利。
- SPDX 标识：合法 SPDX 标识为 LicenseRef-MITNC-1.0，校验 SPDX 表达式的字段不能直接填裸 MITNC-1.0。
- 包管理器写法：仓库给出 npm、Cargo、pyproject.toml 等元数据片段，以及把 LICENSE 里版权行替换成自己名称的脚本。

## 使用前注意

这是许可证文本与模板仓库，不是软件产品。自定义许可证的法律效力需要结合所在司法辖区判断，正式项目采用前建议咨询法律意见；README 里记录了该许可证出现的背景事件。

## 相关链接

- 项目地址：https://github.com/the-shop/mitnc
