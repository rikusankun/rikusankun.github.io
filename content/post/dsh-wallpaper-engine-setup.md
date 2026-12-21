---
title: DSH 壁纸插件 dsh-wallpaper-engine 安装使用
slug: dsh-wallpaper-engine-setup
date: 2026-12-22T00:05:00+08:00
lastmod: 2026-12-22T00:05:00+08:00
draft: false
description: 在 Windows 上安装 dsh-wallpaper-engine，把 WE 动态壁纸搬进 DSH 界面并排查常见报错。
categories: ["技术实现"]
tags: ["Windows", "AI"]
---

dsh-wallpaper-engine 是一个 DSH（DeepSeek Harness）插件，作用是把本机 Wallpaper Engine 的壁纸渲染到 DSH 网页或桌面界面的背后。Scene 场景壁纸由内置的开源引擎实时渲染，Web 和视频壁纸直接播放，还能调整液态玻璃外观、上传自己的图片和视频。

先说清楚它的边界：这个插件不向 AI 注册工具、不注入提示词，不额外消耗模型 token；壁纸在本机读取和保存，但下载运行时资源和浏览创意工坊时会联网。它依赖 DSH 宿主，没有 DSH 就用不上；没有 Wallpaper Engine 也能用自定义上传功能。

安装插件等于在你机器上运行第三方代码，权限和你本人一样大。只建议从官方 npm 包或项目仓库安装，不用来路不明的打包版。

## 一、安装前的准备

官方 README 要求三项前置：

| 前置 | 说明 |
| --- | --- |
| DSH 内核 | 支持 0.1（自 `0.1.0-rc.2` 起）、0.2、0.3 线；以 `dsh --version` 为准 |
| Node.js | 至少 22.12.0，版本以插件 `package.json` 的 `engines.node` 为准 |
| pnpm | 插件安装命令实际转发给 pnpm 执行 |

注意两点容易踩坑的版本概念：桌面端应用显示的版本号和它内置的 DSH 内核版本不是一回事；判断能不能装插件，用 `dsh --version` 和插件声明的 `engines.dsh` 对比。

如果你在 Steam 里装了 Wallpaper Engine 并订阅了壁纸，插件会自动查找 Steam 库位置，不需要一直在后台运行 Wallpaper Engine。

安装前完全退出 DSH，包括托盘进程。

## 二、通过 npm 通道安装

官方推荐用 npm 包名安装，网页端和桌面端只是 profile 不同：

```powershell
# DSH 网页端（dsh web）
dsh plugin --profile web add dsh-plugin-wallpaper-engine

# DSH 桌面端
dsh plugin --profile desktop add dsh-plugin-wallpaper-engine
```

装完重启 DSH。然后打开：

```text
设置 → Wallpaper Engine → 壁纸库
```

在页内库视图点选缩略图即可生效，设置即时保存到宿主端。

### 为什么不用 github: 直装

搜索结果里常见 `dsh plugin --profile web add github:elysia395/dsh-wallpaper-engine` 这类命令。官方排错文档明确说明这条通道不受支持：客户端产物不入库，`github:` 直装拿不到客户端半边，还会触发 pnpm 的构建脚本拦截，报 `ERR_PNPM_GIT_DEP_PREPARE_NOT_ALLOWED`。

遇到这个报错，改回 npm 包名安装即可。npm 发布包在打包时已经构建好，安装时不需要编译。

## 三、安装报错对照

### `ERR_PNPM_UNEXPECTED_VIRTUAL_STORE`

这不是插件的问题，是那个 profile 目录的 pnpm 依赖状态失效了，常见于目录被移动、复制、云同步或备份恢复过。换装任何插件都会报同样的错。

处理方式（先退出 DSH 桌面端）：

```powershell
Remove-Item "$env:USERPROFILE\.dsh-desktop\profiles\web\node_modules" -Recurse -Force
dsh plugin --profile web add dsh-plugin-wallpaper-engine
```

只删依赖目录，配置和已装插件名不会丢。如果 `.dsh-desktop` 这类数据目录被 OneDrive 或迁移工具动过，建议加入同步排除，避免复发。

### `generation peer validation failed: ... does not resolve`

说明 DSH 内核低于插件支持下限。这不是网络或镜像问题，不要绕过安装门槛，先升级 DSH 宿主再装插件：

```powershell
dsh --version   # 确认版本落在插件 engines.dsh 范围内
```

桌面端直接把应用更新到最新即可，然后重新执行安装命令。

## 四、选择壁纸和调整外观

常用入口集中在设置里：

| 想做什么 | 入口 |
| --- | --- |
| 换壁纸 | 壁纸库 → 选择壁纸 |
| 上传图片 / 视频 | 壁纸库 → 自定义壁纸，支持 JPG / PNG / MP4 |
| 下载工坊壁纸 | 壁纸库 → 创意工坊，首次扫码登录 Steam |
| 自动轮播 | 轮播列表新建，至少选两张可播放壁纸 |
| 调玻璃、配色、字体 | 外观 |
| 调亮度、取景、倍速 | 播放 → 效果 |
| 移动缓存和上传目录 | 系统 → 存储与资源路径 |

几条实用建议：

- 文字看不清时，先调暗化、边框和玻璃底色，不要为了透明牺牲可读性。
- 液态玻璃和壁纸是两个独立组件，只要壁纸不要玻璃时，可以在组件列表里停用玻璃 UI；但它和同样改主题令牌的皮肤插件可能冲突，先看项目的共存说明。
- 清除当前壁纸不会删除原文件；隐藏库里的项目也可以恢复。

## 五、常见问题排查

### 壁纸库是空的

按顺序检查：

1. 库视图上方的内容分级和类型筛选，默认 Everyone，自上传内容也会被筛选影响。
2. Wallpaper Engine 是否装好并实际下载过壁纸。
3. 重启一次 DSH；刚下载完壁纸或刚改完设置，需要重启一次才刷新。
4. Steam 装在非默认位置时，用环境变量 `DSH_WE_STEAM_ROOT` 指向包含 `steamapps` 的 Steam 根目录，再重启宿主。

### 视频黑屏或不动

先看当前壁纸卡片上的提示。显示「播放」说明还没真正播放，点一次重试；提示无法解码时，把视频转成 H.264 编码的 MP4 再上传。帧率上限功能依赖 ffmpeg，拿不到时该功能自动关闭，不影响播放。

### Scene 壁纸只有一张静态图

Scene 默认由内置引擎实时渲染，需要浏览器支持 WebGL2 和可用的显卡驱动。先等首帧，大场景的资源包可能要传输一段时间；确认「播放 → 效果」里的「场景实时渲染」开关没被关掉，重开它会清空失败记忆并重试。实时渲染不可用时插件会按降级链显示内嵌 MP4 或预览图，并非每个创意工坊项目都和原版引擎完全兼容。

### 改了设置完全没作用

插件的宿主端代码只在 DSH 进程启动时加载一次，刷新页面只更新前端部分。改完设置或更新插件后，彻底重启 DSH（桌面端退出托盘进程再进）再观察。

### 桌面端更新失败，报「未能安全停止任务」

插件常驻的媒体源服务可能拖住宿主退出。先在「设置 → 插件管理」里禁用壁纸插件，执行更新，完成后再启用。

## 六、配置存哪里、怎么更新

一般设置保存在 `~/.dsh-wallpaper-engine/config.json`，缓存和上传默认也在这个数据目录。清理浏览器不影响这份配置，但缓存可以重建，自定义上传的壁纸要另行备份。

更新流程：完全退出 DSH，更新整个插件，重启宿主。用 npm 通道时重新执行一次安装命令即可升级到新发布版本。诊断日志在 `~/.dsh-wallpaper-engine/diag/` 下，向项目反馈问题时附上宿主和插件版本、系统、壁纸类型、复现步骤和脱敏日志。

## 参考资料

- [dsh-wallpaper-engine GitHub 仓库](https://github.com/elysia395/dsh-wallpaper-engine)
- [入门指南（源码部署）](https://github.com/elysia395/dsh-wallpaper-engine/blob/main/README.beginner.md)
- [故障排查文档](https://github.com/elysia395/dsh-wallpaper-engine/blob/main/docs/TROUBLESHOOTING.md)
