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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TIFG237M%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T120441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDNtGfE5lrjhpAJh%2FidcHRBJLjY4n5OgtNG0zEXvP03GwIhAJmimDuIknDYuJkzNcaLMTl6%2B1muVZehDvjcEFeSQeC%2BKpcECIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwdzvjoxPzSbzKBKTIq6wPmbbiQkAcZwcdI6M6d679zrUoXJr75sy3aW8dgFQi4IAGb76v4Voa0aV5eLkz%2B8Tzc%2BQZ9nn8ZfrL2QHEMTp1aREQYSr9b9IpL7q2EAzayjDWQAXhk5NVTN5t69JV9uvtg0djUIcVm0iTj9vkVYhITZ2wQbaH9FFeAS4PYG9cVWMrt5NKeigKzb8B1FpVKJk76lKpX4GLmfYeEm8ra0ehnFm0RphIsM1nQpiXIQuZNGAqaHL9DAmDc4StA5OkmhK2OXopiippGMH1OB%2FVA260abZXHRBwbJ6DeFpY1ovBp3ElNcc%2BZuPHzvj97m1bg0I4ZGNkvI2vclDVyjERTYtHrGBbCdq2Q1J6R1en%2FpbQratJ%2B5zXE4%2BAkYGaM%2F3hKtSDQdQiSbHhukf8Xtjo%2BXjD7Yxhb0%2B8d1RNlAT7PsPkyRVvbSuOOc3nmA%2Bp27qG8EH7YHStGAy1%2BqzMSMQY619V8Paljhw81u%2BoGk2Vy969JrPZQ9OLULYR9Rrmm2bfZ%2BrvjnFElSiAzaxYl7708fcCXkJgyntxuMy8O6edZG4D5YIevHKqulbJ13bCUGy5yO86vGOW%2FlpBcHSCMTkXfR2HM0N921ctH6x7AaHNqS38ca3Xju8AcUiO%2BFKmLoSpOUcePxCulRjgr%2FOcYOTCLnL7ZBjqVActdxwtD0tCFR32HvzI8KUJ3%2FjoIrO0cnfMx5fH5dmmCV1a7xTnEXCUSlZA7NdMBr02Z1735wLFaPimqYm%2FVicWk%2FZ1jgUQIAthFMpfEmGfQdfdb6BXcZLMGauX%2Fcpeb82qubr%2F2H1%2Bzh0IofN5I8yBvi%2BmSjLaJg%2FSO7G4gyx8ICVb%2FBs%2ByYABZqt7gyVP%2BbzXKkMm0&X-Amz-Signature=609eaa7232c9babbed693ed529b9ea3529fb9ac1cf2ae4e528eb61902b2ddb02&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=79c831dcc62d5715&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TIFG237M%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T120441Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDNtGfE5lrjhpAJh%2FidcHRBJLjY4n5OgtNG0zEXvP03GwIhAJmimDuIknDYuJkzNcaLMTl6%2B1muVZehDvjcEFeSQeC%2BKpcECIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwdzvjoxPzSbzKBKTIq6wPmbbiQkAcZwcdI6M6d679zrUoXJr75sy3aW8dgFQi4IAGb76v4Voa0aV5eLkz%2B8Tzc%2BQZ9nn8ZfrL2QHEMTp1aREQYSr9b9IpL7q2EAzayjDWQAXhk5NVTN5t69JV9uvtg0djUIcVm0iTj9vkVYhITZ2wQbaH9FFeAS4PYG9cVWMrt5NKeigKzb8B1FpVKJk76lKpX4GLmfYeEm8ra0ehnFm0RphIsM1nQpiXIQuZNGAqaHL9DAmDc4StA5OkmhK2OXopiippGMH1OB%2FVA260abZXHRBwbJ6DeFpY1ovBp3ElNcc%2BZuPHzvj97m1bg0I4ZGNkvI2vclDVyjERTYtHrGBbCdq2Q1J6R1en%2FpbQratJ%2B5zXE4%2BAkYGaM%2F3hKtSDQdQiSbHhukf8Xtjo%2BXjD7Yxhb0%2B8d1RNlAT7PsPkyRVvbSuOOc3nmA%2Bp27qG8EH7YHStGAy1%2BqzMSMQY619V8Paljhw81u%2BoGk2Vy969JrPZQ9OLULYR9Rrmm2bfZ%2BrvjnFElSiAzaxYl7708fcCXkJgyntxuMy8O6edZG4D5YIevHKqulbJ13bCUGy5yO86vGOW%2FlpBcHSCMTkXfR2HM0N921ctH6x7AaHNqS38ca3Xju8AcUiO%2BFKmLoSpOUcePxCulRjgr%2FOcYOTCLnL7ZBjqVActdxwtD0tCFR32HvzI8KUJ3%2FjoIrO0cnfMx5fH5dmmCV1a7xTnEXCUSlZA7NdMBr02Z1735wLFaPimqYm%2FVicWk%2FZ1jgUQIAthFMpfEmGfQdfdb6BXcZLMGauX%2Fcpeb82qubr%2F2H1%2Bzh0IofN5I8yBvi%2BmSjLaJg%2FSO7G4gyx8ICVb%2FBs%2ByYABZqt7gyVP%2BbzXKkMm0&X-Amz-Signature=fa4231f874c30bc6fa4c92f04db10f9dfd4f0d94005298b0fa2b58640bd93379&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bc14f9892c3153d1&x-notion-source=api)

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
