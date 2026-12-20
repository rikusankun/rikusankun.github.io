+++
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
slug = '{{ .File.ContentBaseName }}'
date = '{{ .Date }}'
lastmod = '{{ .Date }}'
draft = true
description = ''
categories = []
tags = []
+++

<!--
写作提示（提交前请删除本注释块）：
  - slug 默认取英文文件名，决定最终 URL
  - 首段用一两句话说明本文解决什么问题
  - 小节标题使用 ## / ###，不要跳级
  - 图片放 static/images/，用 ![说明](/images/xxx.webp) 引用
  - 完稿后把 draft 改为 false
-->
