---
title: "Gnirehtet 一键全自动版"
slug: gnirehtet-win64
date: 2026-12-24
lastmod: 2026-12-24
active: "2026-12-20"
draft: false
status: "已上线"
origin: "二开 · 基于 Genymobile/gnirehtet"
tagline: "双击一下，电脑网络就共享给手机了"
tech: ["PowerShell", "WinForms", "ADB"]
---

## 现在长什么样

gnirehtet 的 Windows 一键包：双击 `gnirehtet-run.cmd` 弹出中文图形界面，自动检测手机、装 APK、建反向映射、启动客户端，还有看门狗保活。断了会自动重连、自动重启客户端，报错翻译成中文。

和原版的差别集中在用得上的地方：内置 adb 三件套不用配 PATH、中文提示、原生 WinForms 窗口没有黑框、圆角卡片和状态圆点。原版主干 `gnirehtet.exe` 和 APK 一行没改。

## 变更记录

{{< step date="2026-12-20" type="起念" title="原版能跑，但对普通用户门槛太高" >}}
原版要自己装 adb、配 PATH、手敲几条命令，中途报错还是英文。做成双击即用，把这几步全包进去。
{{< /step >}}

{{< step date="2026-12-20" type="调整" title="加看门狗和目标验证" >}}
命令行窗口一关连接就断，原版断了要手动重跑。加看门狗定期检查，断了自动重连并重启客户端。
{{< /step >}}

## 下一步

只在原版更新或安卓新版本适配出问题时维护。上游已经停止积极维护，长期靠这个包自己兜。
