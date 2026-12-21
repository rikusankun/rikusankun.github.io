---
title: '修复 Edge WebView2 Runtime 异常'
slug: fix-webview2
date: 2025-09-14T02:14:00+08:00
lastmod: 2026-12-21T00:00:00+09:00
draft: false
description: 当依赖 WebView2 的应用无法启动时，按重装、清理残留和系统文件修复的顺序排查。
categories: ['技术实现']
tags: ['Windows', 'PowerShell']
---

Teams、小组件、部分桌面应用和安装器都可能依赖 Microsoft Edge WebView2 Runtime。如果运行时缺失、更新中断或本地状态损坏，对应应用可能白屏、闪退，或者提示找不到 WebView2。

处理顺序建议从简单到彻底：先直接覆盖安装运行时；无效时再卸载并清理残留；最后使用 SFC 和 DISM 修复 Windows 系统文件。下面的脚本包含卸载、删除残留目录和注册表项等操作，适合在个人电脑上作为最后手段使用。执行前建议创建系统还原点，并确认这不是公司统一管控的设备。

## 先尝试直接重装

大多数情况下，直接安装微软官方 Evergreen Runtime 就能修复：

1. 打开 WebView2 下载页：<https://developer.microsoft.com/microsoft-edge/webview2/>
2. 下载 x64 或对应架构的 Evergreen Standalone Installer。
3. 右键安装包，以管理员身份运行。
4. 安装完成后重启电脑，再打开依赖 WebView2 的应用。

如果安装器提示已经安装但应用仍报错，再考虑下面的清理流程。

## 完整清理脚本

以管理员身份打开 PowerShell。如果系统禁止运行脚本，可以先在当前进程放宽执行策略：

```powershell
Set-ExecutionPolicy -Scope Process Bypass
```

下面的脚本会尝试通过 `winget` 或注册表卸载 WebView2，清理明确相关的目录和注册表项，然后运行系统修复并重新安装。它不会删除普通文档，但会修改已安装程序和系统配置，执行前请保存工作。

```powershell
$ErrorActionPreference = 'Continue'

Write-Host '===== WebView2 修复流程开始 =====' -ForegroundColor Yellow

# 1. 关闭可能占用 WebView2 的进程
$processNames = @('msedgewebview2', 'msedge', 'Teams')
foreach ($name in $processNames) {
    Get-Process -Name $name -ErrorAction SilentlyContinue |
        Stop-Process -Force -ErrorAction SilentlyContinue
}

# 2. 尝试通过 winget 卸载
Write-Host '尝试卸载 WebView2 Runtime...' -ForegroundColor Cyan
winget uninstall --id Microsoft.EdgeWebView2Runtime --silent --accept-source-agreements

if ($LASTEXITCODE -ne 0) {
    Write-Host 'winget 卸载未成功，尝试读取注册表卸载项。' -ForegroundColor Yellow

    $uninstallKeys = @(
        'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
        'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
    )

    $app = Get-ItemProperty $uninstallKeys -ErrorAction SilentlyContinue |
        Where-Object { $_.DisplayName -like '*Microsoft Edge WebView2 Runtime*' } |
        Select-Object -First 1

    if ($app -and $app.UninstallString) {
        $uninstall = $app.UninstallString.Trim('"')
        Start-Process -FilePath 'cmd.exe' -ArgumentList "/c `"$uninstall`" /quiet /norestart" -Wait
    }
}

# 3. 清理用户级残留目录
$userPaths = @(
    "$env:LOCALAPPDATA\Microsoft\EdgeWebView"
)

foreach ($path in $userPaths) {
    if (Test-Path $path) {
        Write-Host "删除用户目录：$path" -ForegroundColor Cyan
        Remove-Item -Path $path -Recurse -Force -ErrorAction SilentlyContinue
    }
}

# 4. 清理 WebView2 注册表项
$registryPaths = @(
    'HKCU:\Software\Microsoft\EdgeWebView',
    'HKLM:\SOFTWARE\Microsoft\EdgeWebView',
    'HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeWebView'
)

foreach ($regPath in $registryPaths) {
    if (Test-Path $regPath) {
        Write-Host "删除注册表项：$regPath" -ForegroundColor Cyan
        Remove-Item -Path $regPath -Recurse -Force -ErrorAction SilentlyContinue
    }
}

# 5. 修复 Windows 系统文件
Write-Host '运行 SFC...' -ForegroundColor Cyan
sfc /scannow

Write-Host '运行 DISM...' -ForegroundColor Cyan
DISM /Online /Cleanup-Image /RestoreHealth

# 6. 重新下载安装 WebView2
$installer = "$env:TEMP\MicrosoftEdgeWebView2RuntimeInstaller.exe"
$url = 'https://go.microsoft.com/fwlink/p/?LinkId=2124703'

Write-Host '下载 WebView2 安装器...' -ForegroundColor Cyan
Invoke-WebRequest -Uri $url -OutFile $installer

Start-Process -FilePath $installer -ArgumentList '/silent /install' -Wait

Write-Host '===== 流程结束，请重启电脑后验证 =====' -ForegroundColor Yellow
```

`Program Files` 下的系统级 WebView2 目录通常由安装器和 Windows 更新维护，不建议在脚本里强制删除。如果卸载后仍有文件占用，优先重启后再安装，而不是反复强删系统目录。

## 安装后验证

重启后先不要打开太多程序，直接启动之前报错的应用。也可以在“设置 → 应用 → 已安装的应用”里确认 Microsoft Edge WebView2 Runtime 已存在。

如果仍然失败，记录应用给出的错误码，并检查：

- Windows 是否有待完成的更新或重启；
- 安全软件是否拦截了 WebView2 安装目录；
- 当前账号是否有安装系统组件的管理员权限；
- 公司设备是否通过组策略或终端管理软件限制了运行时安装。

## 相关文章

- [重置 OneDrive 同步状态](/p/fix-onedrive-sync/)
- [开启 Windows 卓越性能电源计划](/p/windows-ultimate-performance/)
