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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XJIFLM7B%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T204116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECMaCXVzLXdlc3QtMiJIMEYCIQDA%2B0X4Nck7YJrnkm33GS2948RVFXs1MN628fld7BFN%2BQIhALhtFJCMxUu7%2FswmLOJDfEBFOsjrIPoKDRcsIGlw6cbZKpcECOz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzRu37rCvh%2Fk5vvEQAq6wO7LL38YDLUp3q7JJD8mHrO3WSoNYykLLnVN8v%2FNe1M9KpdAIfhuLs9HjIp8xxXyPEq5Fl%2B9A5EjqhW2euiFFgw655zCbvamn8VQz%2F03%2BU4ae8yuphMN6X%2FvT0ynMQCJgOjf2Ruwii7QSucZRGIn2MYJpOAhOFZjQ2rKQEEFxkTSCy7lniN2cDY0hW8%2Bb%2FgfDrKNrUthxZnCKXmLO%2B6ZHrsS2Sky8AKaLBP9%2BBTllVZmct5JHui5tjWrqyMfhAyjhBf2CKmC0TNOuGfrY2DutSrinBBi7FcpMKT2EnApswpgYZLkQGHST96NclRb6nGXQAMMl5xl4Wf%2FhhbU2kqaU4zzkp9a7LBQOAcMPx56zRwdvW7w6phRhHywa%2Fr4C5h0eP8GYZG2C3X1IYhbbGlACENZn80%2FHJH8vHNotPoHpES%2Fc%2BNnIToE6wrHz%2BVxoAPjm3teSh2RmGKe8tn1PYrHYsEm4Z9q%2FtTQ%2FH8Av8G70EpQ3IUCKt%2FJRCOvTW6jBX9en7aV7K15Mmtq1oRFKgOhD%2B0%2Fc1OgR%2FXKDdYQVTDVM%2BvtAI%2BNexS43rJ8Q5sFyVCYz0Zd7nRa9MDHh3TbCfVEpQArTn6R9W%2BgzPYhu69Q1YOr3P7C73TfQVO2zCJFnhidG7djmMbwLbF6%2Bsw2DCaoZvZBjqVAWGNbDvacZFhOUsZhUOo8vyoEApNYQr6PfESGrkCVF1f%2B2f0oDPSWhuC%2B3BwhmV%2FYe6gxOXDHwr85NVUjfHQFADMJHu3AwdKNf6aY%2B%2FmHQY9DdZiAlaDj1TgryGCKxFAC62elfvssF78Tv2gQUBNGDAfb%2B4ZJtMwer0JdgxD1%2Fpp%2BHCjHyn0HiCjMJLSlOvLMOodpfmG&X-Amz-Signature=72cecc5caf4ef6ab979d9d28c85e2e6a420c6597b8ee4a3223e2f8fa73319552&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4b2e1bfb2a79b2ad&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XJIFLM7B%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T204116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECMaCXVzLXdlc3QtMiJIMEYCIQDA%2B0X4Nck7YJrnkm33GS2948RVFXs1MN628fld7BFN%2BQIhALhtFJCMxUu7%2FswmLOJDfEBFOsjrIPoKDRcsIGlw6cbZKpcECOz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzRu37rCvh%2Fk5vvEQAq6wO7LL38YDLUp3q7JJD8mHrO3WSoNYykLLnVN8v%2FNe1M9KpdAIfhuLs9HjIp8xxXyPEq5Fl%2B9A5EjqhW2euiFFgw655zCbvamn8VQz%2F03%2BU4ae8yuphMN6X%2FvT0ynMQCJgOjf2Ruwii7QSucZRGIn2MYJpOAhOFZjQ2rKQEEFxkTSCy7lniN2cDY0hW8%2Bb%2FgfDrKNrUthxZnCKXmLO%2B6ZHrsS2Sky8AKaLBP9%2BBTllVZmct5JHui5tjWrqyMfhAyjhBf2CKmC0TNOuGfrY2DutSrinBBi7FcpMKT2EnApswpgYZLkQGHST96NclRb6nGXQAMMl5xl4Wf%2FhhbU2kqaU4zzkp9a7LBQOAcMPx56zRwdvW7w6phRhHywa%2Fr4C5h0eP8GYZG2C3X1IYhbbGlACENZn80%2FHJH8vHNotPoHpES%2Fc%2BNnIToE6wrHz%2BVxoAPjm3teSh2RmGKe8tn1PYrHYsEm4Z9q%2FtTQ%2FH8Av8G70EpQ3IUCKt%2FJRCOvTW6jBX9en7aV7K15Mmtq1oRFKgOhD%2B0%2Fc1OgR%2FXKDdYQVTDVM%2BvtAI%2BNexS43rJ8Q5sFyVCYz0Zd7nRa9MDHh3TbCfVEpQArTn6R9W%2BgzPYhu69Q1YOr3P7C73TfQVO2zCJFnhidG7djmMbwLbF6%2Bsw2DCaoZvZBjqVAWGNbDvacZFhOUsZhUOo8vyoEApNYQr6PfESGrkCVF1f%2B2f0oDPSWhuC%2B3BwhmV%2FYe6gxOXDHwr85NVUjfHQFADMJHu3AwdKNf6aY%2B%2FmHQY9DdZiAlaDj1TgryGCKxFAC62elfvssF78Tv2gQUBNGDAfb%2B4ZJtMwer0JdgxD1%2Fpp%2BHCjHyn0HiCjMJLSlOvLMOodpfmG&X-Amz-Signature=afd218c918fdab6c321569ef43ae018cba3953f46b0ed32e9e17341917556f35&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e0bcdfd666613270&x-notion-source=api)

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
