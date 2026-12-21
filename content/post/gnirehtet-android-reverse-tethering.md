---
title: 用 gnirehtet 让 Android 通过 USB 上网
slug: gnirehtet-android-reverse-tethering
date: 2026-12-22T00:03:00+08:00
lastmod: 2026-12-22T00:03:00+08:00
draft: false
description: 在 Windows 上配置 gnirehtet 和 adb，让 Android 手机通过 USB 使用电脑网络，并处理常见连接问题。
categories: ["技术实现"]
tags: ["Windows", "效率"]
---

普通 USB 共享网络是让电脑使用手机流量；gnirehtet 做的是反方向：Android 手机通过 USB 数据线使用电脑当前的网络。

它不需要 root，手机端会建立一个本地 VPN，把 TCP/UDP 流量经过 `adb` 转发到电脑。适合电脑有有线网络、手机 Wi-Fi 不稳定，或者临时需要让手机走电脑网络的场景。

先说明边界：gnirehtet 目前主要转发 IPv4 的 TCP 和 UDP，不支持 IPv6 和 ICMP。所以手机上 `ping` 不通并不代表网页打不开；验证时直接用浏览器或需要联网的 App 更准确。另外，手机会提示 VPN 连接请求，这意味着它会把网络流量交给 gnirehtet 处理，只建议使用官方发布包，并在你有权使用的电脑和网络上运行。

## 一、准备文件

需要准备两样东西：

1. gnirehtet Rust 版 Windows 压缩包；
2. 较新版本的 Android Platform Tools，也就是 `adb`。

gnirehtet 最新发布页：

```text
https://github.com/Genymobile/gnirehtet/releases/latest
```

选择类似下面的文件：

```text
gnirehtet-rust-win64-v2.5.1.zip
```

官方 README 给出的 SHA-256 为：

```text
7f5b1063e7895182aa60def1437e50363c3758144088dcd079037bb7c3c46a1c
```

下载后可以在 PowerShell 中核对：

```powershell
Get-FileHash .\gnirehtet-rust-win64-v2.5.1.zip -Algorithm SHA256
```

然后下载 Android Platform Tools：

```text
https://dl.google.com/android/repository/platform-tools-latest-windows.zip
```

把 Platform Tools 中的这三个文件复制到 gnirehtet 解压目录：

```text
adb.exe
AdbWinApi.dll
AdbWinUsbApi.dll
```

最终目录大致如下：

```text
gnirehtet/
├── gnirehtet.exe
├── gnirehtet.apk
├── gnirehtet-run.cmd
├── adb.exe
├── AdbWinApi.dll
└── AdbWinUsbApi.dll
```

如果电脑上已经安装 Android SDK、Android Studio 或其他自带 `adb` 的工具，也可以不复制文件，后面通过 `ADB` 环境变量指定 `adb.exe` 的位置。

## 二、打开手机的 USB 调试

在 Android 手机上操作：

1. 进入“设置 → 关于手机”。
2. 连续点击“版本号”七次，直到提示开发者选项已开启。
3. 返回设置，进入“开发者选项”。
4. 打开“USB 调试”。
5. 用数据线连接电脑，并在手机弹出的调试授权窗口中允许这台电脑。

数据线必须支持数据传输。有些线只能充电，连接后电脑不会出现 adb 设备。USB 连接模式可以先选择“文件传输 / MTP”，仅充电模式在部分手机上会限制调试连接。

在 gnirehtet 目录打开 PowerShell，检查设备：

```powershell
.\adb.exe devices
```

正常结果类似：

```text
List of devices attached
ABC123456    device
```

如果显示 `unauthorized`，看手机屏幕是否还没确认授权；如果列表为空，优先换数据线、USB 接口或检查手机驱动。

## 三、启动反向网络

确认设备状态是 `device` 后，运行：

```powershell
.\gnirehtet.exe run
```

也可以直接双击目录里的：

```text
gnirehtet-run.cmd
```

第一次运行时，gnirehtet 可能会安装手机端 APK。安装完成后，手机会弹出 VPN 连接请求，确认后状态栏会出现钥匙图标，表示反向网络已经建立。

这个命令行窗口需要保持打开。停止时在窗口中按 `Ctrl+C`，或者执行：

```powershell
.\gnirehtet.exe stop
```

如果自动安装 APK 失败，可以手动安装：

```powershell
.\adb.exe install -r .\gnirehtet.apk
```

部分国产 ROM 还要求在开发者选项中打开“USB 安装”或允许通过 USB 安装应用；这类选项可能要求登录厂商账号，按自己的系统提示处理即可。

## 四、多台设备和自定义 adb 路径

只有一台设备时，不需要指定序列号。连接了多台手机或模拟器时，先用下面的命令查看序列号：

```powershell
.\adb.exe devices
```

然后按 gnirehtet 的子命令分别启动 relay、安装和连接指定设备。多设备场景更适合拆开执行：

```powershell
.\gnirehtet.exe relay
.\gnirehtet.exe install <serial>
.\gnirehtet.exe start <serial>
```

如果 `adb.exe` 不在 gnirehtet 目录，可以在当前 PowerShell 窗口中临时指定路径：

```powershell
$env:ADB = "C:\Android\platform-tools\adb.exe"
.\gnirehtet.exe run
```

这个环境变量只对当前窗口有效，不会永久修改系统配置。

## 五、常见问题

### 1. 提示 `adb reverse` 不可用

gnirehtet 依赖 `adb reverse`，需要较新的 platform-tools。旧版 adb 可能没有这个能力，或者和手机上新系统不兼容。

处理方式是替换为 Google 官方最新 Platform Tools，再重新运行。不要只更新手机端 APK，电脑端 `adb.exe` 同样重要。

### 2. 手机显示已连接，但打不开网页

按顺序检查：

1. 电脑本身能否打开网页。
2. 电脑是否开启了系统代理、VPN、Clash、公司安全客户端或防火墙，尝试切换节点或临时关闭代理后重连。
3. 浏览器是否手动配置了已经失效的代理。
4. 公司网络是否需要网页认证；gnirehtet 不能代替你完成网络登录或权限申请。
5. 断开 USB 后重新连接，再执行 `Ctrl+C` 并重新 `run`。

如果电脑网络本身需要代理，Android 端通常还要配置对应的 HTTP 代理；gnirehtet 只负责建立转发通道，不会自动把电脑上的代理设置复制给手机。

### 3. 拔插数据线后无法恢复

手机重新插入后，旧的 adb reverse 隧道可能失效。可以先停止当前进程，再重新运行：

```powershell
.\gnirehtet.exe tunnel
```

如果 `tunnel` 没有恢复连接，直接关闭运行窗口并重新执行 `gnirehtet run` 更直接。

### 4. VPN 弹窗不出现或安装被拦截

先手动安装 APK，再检查：

- USB 调试是否仍然开启；
- 是否允许当前电脑的 RSA 调试授权；
- 开发者选项中的 USB 安装权限；
- 系统是否禁止安装来自电脑的应用；
- 工作资料、MDM 或家长控制是否限制 VPN 和侧载应用。

### 5. 某些 App 仍然无法联网

gnirehtet 不支持 IPv6，也不转发 ICMP。只使用 IPv6 的服务、依赖特殊局域网发现协议的应用，或者需要厂商专属网络能力的功能，可能无法正常工作。

此外，部分 App 会检测 VPN、代理或调试环境，这属于应用自身的网络策略，不是 gnirehtet 能统一绕过的问题。

## 六、停止和清理

不用时先停止 gnirehtet：

```powershell
.\gnirehtet.exe stop
```

然后关闭运行窗口并拔掉数据线。状态栏的钥匙图标消失，说明 VPN 已停止。

如果以后不再使用，可以在 Android 的应用管理中卸载 gnirehtet，再删除电脑上的解压目录。它没有安装系统服务，也不要求 root；真正需要保留的只有你自己的 adb 和 gnirehtet 文件。

gnirehtet 官方已经说明项目不再活跃维护，主要只修复构建等阻塞问题。v2.5.1 在不少设备上仍能工作，但遇到新 Android 版本的权限或兼容变化时，能查到的现成修复可能有限。使用前最好看一眼官方 issue 和当前系统版本的反馈。

## 参考资料

- [Gnirehtet GitHub 仓库](https://github.com/Genymobile/gnirehtet)
- [Gnirehtet v2.5.1 发布页](https://github.com/Genymobile/gnirehtet/releases/tag/v2.5.1)
- [Android Debug Bridge 文档](https://developer.android.com/tools/adb)
- [Android Platform Tools 下载](https://developer.android.com/tools/releases/platform-tools)
