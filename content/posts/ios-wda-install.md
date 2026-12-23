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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XY5FQHRQ%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T125130Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHwaCXVzLXdlc3QtMiJGMEQCIFB7VLihsi7%2BdxQndOb8fGfOF%2BT2Ct8rEdpjjoANcUiJAiBKr0emheCRDduNzsKtc5F5gOOs3eH%2By6C4bVyK2NF0piqOBAhFEAAaDDYzNzQyMzE4MzgwNSIMzm%2FHR73C7UH46XxXKusDcFYcndrTvKFAbzcuPJqml6VXybR0uMbHlTfaWz3pPtM2RYKoTZ8QgAoSET5eOM%2BK2ylxKwAZHg1xX2dmf5TrM2RzMtS6czWk8DjAD3yjiAsAGy5fx6Es29IxScQvXM1T01jwLxHon2DihJFQe%2BIezqwEB7BbIIuW1dT%2F%2Fjb16OCeuJsWWxrAa25GUCOsluZCQgsFM%2BhtUmzsqOGS2Kpz1s8Gwdu2OPSLVCYMbEgobasLPoO7Bia%2FExFzTklmnp8AFz947bfek536uw4uHbskO%2B9LXOvSY%2FfAuZ9ZbEYaS%2FgTBSpWa0wfaAaqw%2F8g2Eeuojpjq57EsAZjzXg7d0RaWwchFrP5YwFHaV46%2BFF21B8HYX8MyrCUfRG%2FqeQHZq1qyCbNvl6tIvedTRHpoQA76S1mGc76dVRDh1uFHlf4hkoKl7JecrDbf6IXhZxv8CF1YOOSh1Abayp6efjIS4Q2%2Fwi4rzJMUlrVhhkdK%2FjHpA%2BrUyZhP9xxNy5bBCsSyGKtOGrgMGyCWx0tZ3nRLMObWXJ%2FGpYgRDCIDaUwNaShrRhu57sxv4ZT80oFxwYS7HDShj6iJ2HpuN4QSi7aSBEUwJ27OzX4HBO9HYlMMLjoCc3m6bNRbOSWVZi4zRhiBBr69VDY7aRSC84JBmMwxO2u2QY6lwEM98Pz%2Fmj%2BaBC7orX7Hgu0WsC1Vc74U7xsCv8QcAoCUtum%2BuaUHDr1fy01rkk2hWezOcLH73yPQrryTZ%2FMgO4F6kDVYh1JLLAlWs69y6OLHtnu3eHF6tEzY3NAMLVeZkEEouILivtWChOhbQDLtyPy08W43ptjSUDyxn9BwrrEGuAIiAYyyUTHh98cmNbNJe4HRiILj%2BwR&X-Amz-Signature=0c63d41a489e6e8273d5014cb095a214fa5102e9345292687e2a42bd39580125&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d1f2b64b99021555&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XY5FQHRQ%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T125130Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHwaCXVzLXdlc3QtMiJGMEQCIFB7VLihsi7%2BdxQndOb8fGfOF%2BT2Ct8rEdpjjoANcUiJAiBKr0emheCRDduNzsKtc5F5gOOs3eH%2By6C4bVyK2NF0piqOBAhFEAAaDDYzNzQyMzE4MzgwNSIMzm%2FHR73C7UH46XxXKusDcFYcndrTvKFAbzcuPJqml6VXybR0uMbHlTfaWz3pPtM2RYKoTZ8QgAoSET5eOM%2BK2ylxKwAZHg1xX2dmf5TrM2RzMtS6czWk8DjAD3yjiAsAGy5fx6Es29IxScQvXM1T01jwLxHon2DihJFQe%2BIezqwEB7BbIIuW1dT%2F%2Fjb16OCeuJsWWxrAa25GUCOsluZCQgsFM%2BhtUmzsqOGS2Kpz1s8Gwdu2OPSLVCYMbEgobasLPoO7Bia%2FExFzTklmnp8AFz947bfek536uw4uHbskO%2B9LXOvSY%2FfAuZ9ZbEYaS%2FgTBSpWa0wfaAaqw%2F8g2Eeuojpjq57EsAZjzXg7d0RaWwchFrP5YwFHaV46%2BFF21B8HYX8MyrCUfRG%2FqeQHZq1qyCbNvl6tIvedTRHpoQA76S1mGc76dVRDh1uFHlf4hkoKl7JecrDbf6IXhZxv8CF1YOOSh1Abayp6efjIS4Q2%2Fwi4rzJMUlrVhhkdK%2FjHpA%2BrUyZhP9xxNy5bBCsSyGKtOGrgMGyCWx0tZ3nRLMObWXJ%2FGpYgRDCIDaUwNaShrRhu57sxv4ZT80oFxwYS7HDShj6iJ2HpuN4QSi7aSBEUwJ27OzX4HBO9HYlMMLjoCc3m6bNRbOSWVZi4zRhiBBr69VDY7aRSC84JBmMwxO2u2QY6lwEM98Pz%2Fmj%2BaBC7orX7Hgu0WsC1Vc74U7xsCv8QcAoCUtum%2BuaUHDr1fy01rkk2hWezOcLH73yPQrryTZ%2FMgO4F6kDVYh1JLLAlWs69y6OLHtnu3eHF6tEzY3NAMLVeZkEEouILivtWChOhbQDLtyPy08W43ptjSUDyxn9BwrrEGuAIiAYyyUTHh98cmNbNJe4HRiILj%2BwR&X-Amz-Signature=735a868e1602d8bb6f4dccff51d4a3bfc45f8f02b8220a1e02602cb4614f8fa9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1e1c617a7eab2375&x-notion-source=api)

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
