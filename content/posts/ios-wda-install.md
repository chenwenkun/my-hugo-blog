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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663ZZURTIP%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T140824Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFIaCXVzLXdlc3QtMiJIMEYCIQCbITCxe1CYyrA2MhTyopWQB9b2Y3F0XkhZp6gg7KsRigIhAP9OdV0eTHHAM7t%2BDTME2tGhxVFXM9n3mRF8PShNZiDPKo4ECBoQABoMNjM3NDIzMTgzODA1IgxYgoqtW%2Bx8Q%2BIbYNIq6wObrmZltVJ%2FVpj1q%2BwhHCapoqttqivWxhMI2FFvch3dsBfLvb3AJNuqqBfUB2sU86YuEAqAor5zK9O6siEJpPhbFK3StM5NHL%2BWfhmL1KLujvc6N44rzFBYwi2NzlIpXbc8NgIa9Su1nvxMtO8LUA5VE64rtPMHSM0zXoP6OOIwnp0S0Rt7h5mF%2BL9AmeO2eFx1ZbG9cZFXbQE6Aj8eO6icq0rNNf1VR11ZX3WEVeUTTqH21MFZxZcnaHtEUhRRoNiudMM8j%2BNBjKOvv6eRVfytoHlpSRDic%2B9mCCy%2BlaCdK%2FuDuNqNk5Y2U7uAhlgMSnW0rG5MDRXAQ5NSiIjeHn2wMcI9cGVwnSn5zxNXXJKfq3x1%2BIPs7nkM9LdC2EAhZ1DawKNVoNZEo1HhIym0e4CEtowmLiKoaA1gI%2BHhY1mlBtcolfKpHHvp7TgXwZNrbD4NBIb3k8iuAkoKRAS8Hd62%2FRYqYKYSkabE2Vfxqpd4zdCtjzkjPsYTi1R5JPKFcMRSlUNZ6%2BQDMlOKNr5FB3WWJF4wpySxQ0La1mhOhkTkZCUtxYB3y%2FU367eI8WuqxBFuS8ex%2FDjoq9vtRkGCArfAP7gD7BLBculSLtK7H9CfnpB9yRyhWbOS373T9TlQGRjCTZNBRPqF8EAzaTCF793ZBjqVAfPRGvU0wvtcmrklY%2FTUr%2F15fdBGmIIpvE2np2CTXTdQAT5uWnIslIcfMAidCA6vHyb682WbTqxvL4UMXfO%2BdN4NXwz0tfwLU18jzw3ltw8CoMfuZSf8q6NJPmxWyxnrdrtUJUnWB6nUEqLNZ%2BBnYAHeaYDqVriruB4b7wHzp83suo5tPHq27%2FQmGkdfg1MlPOIzxQ5e&X-Amz-Signature=935747f819d639e73d12d37722c4116dddb5991dec88dcd09e617389fa05edb2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=509d1fd8b3a1fa1d&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663ZZURTIP%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T140824Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFIaCXVzLXdlc3QtMiJIMEYCIQCbITCxe1CYyrA2MhTyopWQB9b2Y3F0XkhZp6gg7KsRigIhAP9OdV0eTHHAM7t%2BDTME2tGhxVFXM9n3mRF8PShNZiDPKo4ECBoQABoMNjM3NDIzMTgzODA1IgxYgoqtW%2Bx8Q%2BIbYNIq6wObrmZltVJ%2FVpj1q%2BwhHCapoqttqivWxhMI2FFvch3dsBfLvb3AJNuqqBfUB2sU86YuEAqAor5zK9O6siEJpPhbFK3StM5NHL%2BWfhmL1KLujvc6N44rzFBYwi2NzlIpXbc8NgIa9Su1nvxMtO8LUA5VE64rtPMHSM0zXoP6OOIwnp0S0Rt7h5mF%2BL9AmeO2eFx1ZbG9cZFXbQE6Aj8eO6icq0rNNf1VR11ZX3WEVeUTTqH21MFZxZcnaHtEUhRRoNiudMM8j%2BNBjKOvv6eRVfytoHlpSRDic%2B9mCCy%2BlaCdK%2FuDuNqNk5Y2U7uAhlgMSnW0rG5MDRXAQ5NSiIjeHn2wMcI9cGVwnSn5zxNXXJKfq3x1%2BIPs7nkM9LdC2EAhZ1DawKNVoNZEo1HhIym0e4CEtowmLiKoaA1gI%2BHhY1mlBtcolfKpHHvp7TgXwZNrbD4NBIb3k8iuAkoKRAS8Hd62%2FRYqYKYSkabE2Vfxqpd4zdCtjzkjPsYTi1R5JPKFcMRSlUNZ6%2BQDMlOKNr5FB3WWJF4wpySxQ0La1mhOhkTkZCUtxYB3y%2FU367eI8WuqxBFuS8ex%2FDjoq9vtRkGCArfAP7gD7BLBculSLtK7H9CfnpB9yRyhWbOS373T9TlQGRjCTZNBRPqF8EAzaTCF793ZBjqVAfPRGvU0wvtcmrklY%2FTUr%2F15fdBGmIIpvE2np2CTXTdQAT5uWnIslIcfMAidCA6vHyb682WbTqxvL4UMXfO%2BdN4NXwz0tfwLU18jzw3ltw8CoMfuZSf8q6NJPmxWyxnrdrtUJUnWB6nUEqLNZ%2BBnYAHeaYDqVriruB4b7wHzp83suo5tPHq27%2FQmGkdfg1MlPOIzxQ5e&X-Amz-Signature=a3edfb6606ba58890874c8c2d4cc8dce413e32a172653763eacd8034efedeca3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ae1ccdda01a1d055&x-notion-source=api)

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
