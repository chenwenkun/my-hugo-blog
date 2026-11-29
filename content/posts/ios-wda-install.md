---
title: iOS WDA作为App独立运行
date: '2025-09-25'
tags:
  - 技术
draft: false
author: chenwenkun
toc: true
show_reading_time: true
---
## 目标

把 WebDriverAgent（WDA）**打包成可独立安装运行的 iOS App（.ipa）**，用于：

- 不依赖 Xcode 直接在真机上启动 WDA
- 远程/自动化环境更方便地拉起 WDA 服务
- iOS 17+ 也可用（按你的记录验证）
---

## 已验证情况（来自原始记录）

- iOS 16.6：运行闪退
- iOS 18.3 / 18.4：可正常安装运行
---

## 背景：WDA 与维护者

- WDA 最早来自 Facebook（现已不活跃）
- 当前常用维护版本由 Appium 维护（建议优先使用 Appium 维护分支）
（下方保留原始对象/链接块）

---

## 步骤 1：下载代码 & Xcode 首次构建

1. 下载/拉取 WebDriverAgent 代码
1. 用 Xcode 打开工程并先构建一次（确保依赖齐全）
1. 修改 `Bundle Identifier`
1. 选择并勾选你自己的 Apple ID（签名用）
（下方保留原图）

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663CMUYL4S%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T144325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIQC6brW%2B9drcgtDiocPT06ZUn3nthbHOUhUGfhdEbdoBswIgY4bpnp4YqYdIT9jGYJE5HTijD%2B8xYgGxmcExNh%2BCwu4q%2FwMIBRAAGgw2Mzc0MjMxODM4MDUiDIoHM6SyTQzVaQ6KhyrcA5AMssrel6P5pIxPjLGUe9SBRjFHGbPX%2B5H%2FvPhRwHqFTriaaRS3xxVJAW%2Bx0apk9R6ypR8JojqdIrfxBqq20EIF0yj%2BRaJIjzPMwbPI23YNHo1UpfCHPAStE7k%2B5FBnrhY1EStWq6%2B8x3n9T%2Fvqg4uG7zJx86%2FmzgcD8DoqSR4uKvviwALHvNoGKr%2Fmzjp7X9%2Bz4g7cvkzeX4BPmFviMBen7Wgd%2B5Bqpw%2Fq9YizGXKHgcmxAniUneyJF5ehAGjtZyPF%2F%2B478%2BQg7%2FUtXo%2Fk4%2FJF8vVhN%2BCqFPVoZuztjHB7XqyF%2F7JZ3txtBaW6OAXBslBwr5dr%2FVrsnexEVyuYVgQrBAdhRPj61In5zLBvljNYZhTlJcYanm4p7zuMiV614hNzT5W1BzdMzRoE%2BwxKfZyPnf4XVXJhC%2Bb49%2F6rw%2BSQ543MrmHmco%2FYg1G%2FuftDK6ieIyJGApjNKYvKNoQ0ooQVUy2r%2FS3%2FP7%2BlfUfVtVOD6TwVElHy8SIs6cgHpt3dM%2FNua5bD5eB4cRoGVPM7xnuMmMOJfmG0YqvK3Zcm%2FcA2Epto0MUsRXc4zc40hWB9nk9GGkAXKNtKZyXUiuquRMbt512on%2BG5ty6Z4MEyglpSIDOSpOeJMZXM%2FVWVMOqgsNgGOqUB%2Fp%2FwaaQ4bufoAsYUxSH%2BA7DF6kugsHIAfEwRzZW21xZUE0IKRMY%2FXnfe%2BXZOP52kOmbC8my7dX%2BgHkjt%2FjjkoWo94YqjSRiWh9T%2B63Ssk1XwiCrPTY%2F9wKbuPNbv3lB2UuAai0V1TajDMzoO3m8%2Fl6%2BsBLiFMgPUfvPg7HCeLcQ9gYoqNGokbFu9DHIJ7pvMhPwPzeuKwn4gRZRWM4oRxRK%2BTDuc&X-Amz-Signature=c57fb075615ae20465a0f9effc857b615490135f65d78f44eec1e5309996910b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 步骤 2：用 xcodebuild 产出可用于打包的构建产物

```bash
cd /Users/chenwenkun/Downloads/androidandios/iosui/WebDriverAgent/WebDriverAgent

# 使用 xcodebuild 构建 WebDriverAgentRunner 用于测试
xcodebuild build-for-testing \
  -scheme WebDriverAgentRunner \
  -sdk iphoneos \
  -configuration Release \
  -derivedDataPath /tmp/derivedDataPath

# Apple Silicon（可选）显式指定 arm64
xcodebuild build-for-testing \
  -scheme WebDriverAgentRunner \
  -sdk iphoneos \
  -configuration Release \
  -derivedDataPath /tmp/derivedDataPath \
  -arch arm64
```

---

## 步骤 3：组装 Payload 并打包 ipa

```bash
cd /tmp/derivedDataPath
cd Build/Products/Release-iphoneos

# 创建 Payload 并复制 .app
mkdir Payload && cp -r *.app Payload

# 打包 ipa
zip -r WDA.ipa Payload
```

---

## 步骤 4：清理 Frameworks（关键）

进入：

`WebDriverAgentRunner-Runner.app/Frameworks`

把 **XC 开头的文件全部删掉**（按你原记录的踩坑经验）

（下方保留原图）

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663CMUYL4S%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T144325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIQC6brW%2B9drcgtDiocPT06ZUn3nthbHOUhUGfhdEbdoBswIgY4bpnp4YqYdIT9jGYJE5HTijD%2B8xYgGxmcExNh%2BCwu4q%2FwMIBRAAGgw2Mzc0MjMxODM4MDUiDIoHM6SyTQzVaQ6KhyrcA5AMssrel6P5pIxPjLGUe9SBRjFHGbPX%2B5H%2FvPhRwHqFTriaaRS3xxVJAW%2Bx0apk9R6ypR8JojqdIrfxBqq20EIF0yj%2BRaJIjzPMwbPI23YNHo1UpfCHPAStE7k%2B5FBnrhY1EStWq6%2B8x3n9T%2Fvqg4uG7zJx86%2FmzgcD8DoqSR4uKvviwALHvNoGKr%2Fmzjp7X9%2Bz4g7cvkzeX4BPmFviMBen7Wgd%2B5Bqpw%2Fq9YizGXKHgcmxAniUneyJF5ehAGjtZyPF%2F%2B478%2BQg7%2FUtXo%2Fk4%2FJF8vVhN%2BCqFPVoZuztjHB7XqyF%2F7JZ3txtBaW6OAXBslBwr5dr%2FVrsnexEVyuYVgQrBAdhRPj61In5zLBvljNYZhTlJcYanm4p7zuMiV614hNzT5W1BzdMzRoE%2BwxKfZyPnf4XVXJhC%2Bb49%2F6rw%2BSQ543MrmHmco%2FYg1G%2FuftDK6ieIyJGApjNKYvKNoQ0ooQVUy2r%2FS3%2FP7%2BlfUfVtVOD6TwVElHy8SIs6cgHpt3dM%2FNua5bD5eB4cRoGVPM7xnuMmMOJfmG0YqvK3Zcm%2FcA2Epto0MUsRXc4zc40hWB9nk9GGkAXKNtKZyXUiuquRMbt512on%2BG5ty6Z4MEyglpSIDOSpOeJMZXM%2FVWVMOqgsNgGOqUB%2Fp%2FwaaQ4bufoAsYUxSH%2BA7DF6kugsHIAfEwRzZW21xZUE0IKRMY%2FXnfe%2BXZOP52kOmbC8my7dX%2BgHkjt%2FjjkoWo94YqjSRiWh9T%2B63Ssk1XwiCrPTY%2F9wKbuPNbv3lB2UuAai0V1TajDMzoO3m8%2Fl6%2BsBLiFMgPUfvPg7HCeLcQ9gYoqNGokbFu9DHIJ7pvMhPwPzeuKwn4gRZRWM4oRxRK%2BTDuc&X-Amz-Signature=a7c7a0d0abf545d6640cc19c01433c47e0442e347fb863ceca8624b521704eda&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 步骤 5：重签名（Re-sign）

使用工具进行重签名：

- iOS App Signer / App Resigner
- 你原文参考链接（保留）：  
产物：保存为 `WDA2.ipa`

（你记录里提到：个人开发者证书可用）

---

## 步骤 6：安装到真机（tidevice）

```bash
pip install tidevice

tidevice install WDA2.ipa
```

---

## 步骤 7：启动与验证

1. 手机上点击 WDA 图标启动
1. 浏览器打开：
- http://localhost:8100/status
出现一段 JSON 即正常。

---

## 附件（保留）

---

## 国内环境补充（你的原始备注整理）

如果需要把端口映射到电脑端进行访问/调试：

```bash
brew install --HEAD libimobiledevice
iproxy 8100 8100
```

然后在电脑端访问 `http://localhost:8100/status`。
