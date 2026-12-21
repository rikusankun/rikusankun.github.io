---
title: '微软 Edge WebView2 问题处理一条龙脚本'
slug: fix-webview2
date: 2025-09-14T02:14:00+08:00
lastmod: 2025-09-14T02:14:00+08:00
draft: false
description: 当 Teams 等应用提示缺少或损坏 Microsoft Edge WebView2 Runtime 时，用这份 PowerShell 脚本一条龙完成停止服务、卸载、清理残留、修复系统文件与重装。
categories: ['技术实现']
tags: ['Windows', 'PowerShell']
---

部分应用（如 Microsoft Teams）依赖 Microsoft Edge WebView2 Runtime，一旦组件缺失或损坏就会打不开。这份脚本把处理流程串成了一条龙：停止相关服务 → 卸载旧运行时 → 清理残留文件与注册表 → SFC / DISM 修复系统文件 → 下载安装最新版运行时。

> 以管理员身份运行 PowerShell 后执行此脚本。

```powershell
# 微软 Edge WebView2 问题处理一条龙脚本
# 以管理员身份运行 PowerShell 后执行此脚本

Write-Host "===== 开始处理 Microsoft Edge WebView2 相关问题 =====" -ForegroundColor Yellow

# 1. 停止相关服务（如果有）
Write-Host "停止可能相关的服务..." -ForegroundColor Cyan
try {
    $services = Get-Service | Where-Object { $_.Name -like "*WebView2*" -or $_.Name -like "*Edge*" }
    foreach ($service in $services) {
        if ($service.Status -eq "Running") {
            Stop-Service -Name $service.Name -Force -ErrorAction SilentlyContinue
            Write-Host "已停止服务: $($service.Name)" -ForegroundColor Green
        }
    }
} catch {
    Write-Host "停止服务时出错: $_" -ForegroundColor Red
}

# 2. 卸载已安装的 Microsoft Edge WebView2 Runtime
Write-Host "尝试卸载 Microsoft Edge WebView2 Runtime..." -ForegroundColor Cyan
try {
    # 通过 winget 卸载（需系统安装有 winget，Win10 及以上较新版本通常自带）
    $wingetResult = winget uninstall --id Microsoft.EdgeWebView2Runtime --silent --accept-source-agreements
    if ($LASTEXITCODE -eq 0) {
        Write-Host "通过 winget 卸载成功" -ForegroundColor Green
    } else {
        # 尝试通过注册表查找卸载命令（备用方式）
        Write-Host "winget 卸载失败，尝试通过注册表查找卸载程序..." -ForegroundColor Yellow
        $uninstallKeys = @(
            "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall",
            "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall"
        )
        $found = $false
        foreach ($key in $uninstallKeys) {
            $subKeys = Get-ChildItem -Path $key -ErrorAction SilentlyContinue
            foreach ($subKey in $subKeys) {
                $displayName = (Get-ItemProperty -Path $subKey.PSPath -Name "DisplayName" -ErrorAction SilentlyContinue).DisplayName
                if ($displayName -like "*Microsoft Edge WebView2 Runtime*") {
                    $uninstallString = (Get-ItemProperty -Path $subKey.PSPath -Name "UninstallString" -ErrorAction SilentlyContinue).UninstallString
                    if ($uninstallString) {
                        # 处理卸载命令，通常需要添加 /quiet 等静默参数
                        $uninstallString = $uninstallString -replace '"', ''
                        $uninstallString += " /quiet /norestart"
                        Start-Process -FilePath "cmd.exe" -ArgumentList "/c $uninstallString" -Wait -NoNewWindow
                        Write-Host "通过注册表对应卸载程序卸载成功" -ForegroundColor Green
                        $found = $true
                        break
                    }
                }
            }
            if ($found) { break }
        }
        if (-not $found) {
            Write-Host "未找到可执行的卸载程序，可能已无残留或需手动处理" -ForegroundColor Yellow
        }
    }
} catch {
    Write-Host "卸载过程出错: $_" -ForegroundColor Red
}

# 3. 清理残留文件和文件夹
Write-Host "清理残留文件和文件夹..." -ForegroundColor Cyan
try {
    $pathsToClean = @(
        "$env:LOCALAPPDATA\Microsoft\EdgeWebView",
        "${env:ProgramFiles(x86)}\Microsoft\EdgeWebView",
        "$env:ProgramFiles\Microsoft\EdgeWebView"
    )
    foreach ($path in $pathsToClean) {
        if (Test-Path -Path $path) {
            Remove-Item -Path $path -Recurse -Force -ErrorAction SilentlyContinue
            Write-Host "已清理路径: $path" -ForegroundColor Green
        }
    }
} catch {
    Write-Host "清理文件时出错: $_" -ForegroundColor Red
}

# 4. 清理相关注册表项（谨慎操作，这里仅清理明确相关的项）
Write-Host "清理相关注册表项..." -ForegroundColor Cyan
try {
    $registryPaths = @(
        "HKCU:\Software\Microsoft\EdgeWebView",
        "HKLM:\SOFTWARE\Microsoft\EdgeWebView",
        "HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeWebView"
    )
    foreach ($regPath in $registryPaths) {
        if (Test-Path -Path $regPath) {
            Remove-Item -Path $regPath -Recurse -Force -ErrorAction SilentlyContinue
            Write-Host "已清理注册表路径: $regPath" -ForegroundColor Green
        }
    }
} catch {
    Write-Host "清理注册表时出错: $_" -ForegroundColor Red
}

# 5. 修复系统文件（使用 SFC 和 DISM）
Write-Host "开始修复系统文件（SFC）..." -ForegroundColor Cyan
try {
    sfc /scannow
    Write-Host "SFC 扫描完成，查看上述输出确认结果" -ForegroundColor Green
} catch {
    Write-Host "SFC 执行出错: $_" -ForegroundColor Red
}

Write-Host "开始修复系统映像（DISM）..." -ForegroundColor Cyan
try {
    DISM /Online /Cleanup-Image /CheckHealth
    DISM /Online /Cleanup-Image /ScanHealth
    DISM /Online /Cleanup-Image /RestoreHealth
    Write-Host "DISM 修复完成" -ForegroundColor Green
} catch {
    Write-Host "DISM 执行出错: $_" -ForegroundColor Red
}

# 6. 下载并安装最新版 Microsoft Edge WebView2 Runtime
Write-Host "开始下载并安装最新版 Microsoft Edge WebView2 Runtime..." -ForegroundColor Cyan
try {
    $webview2Url = "https://go.microsoft.com/fwlink/p/?LinkId=2124703"
    $tempInstaller = "$env:TEMP\MicrosoftEdgeWebView2RuntimeInstaller.exe"
    Invoke-WebRequest -Uri $webview2Url -OutFile $tempInstaller -ErrorAction Stop
    Write-Host "已下载安装程序到: $tempInstaller" -ForegroundColor Green
    Start-Process -FilePath $tempInstaller -ArgumentList "/silent /install" -Wait -NoNewWindow
    Write-Host "Microsoft Edge WebView2 Runtime 安装完成" -ForegroundColor Green
} catch {
    Write-Host "下载或安装时出错: $_" -ForegroundColor Red
    Write-Host "你也可以手动从 https://developer.microsoft.com/en-us/microsoft-edge/webview2/ 下载安装" -ForegroundColor Yellow
}

Write-Host "===== Microsoft Edge WebView2 相关问题处理流程结束 =====" -ForegroundColor Yellow
Write-Host "建议重启电脑后，再尝试打开需要 WebView2 的应用（如 Teams）" -ForegroundColor Magenta
```

脚本跑完后重启电脑，再打开需要 WebView2 的应用（如 Teams）验证。

## 相关文章

- [一键重置 OneDrive 同步状态](/p/fix-onedrive-sync/)
- [开启 Windows 卓越性能电源计划](/p/windows-ultimate-performance/)
