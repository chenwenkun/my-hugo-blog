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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VPA5BAEJ%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T111237Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIEv8xfER83Ok1%2B8e3SoShzao%2F%2BFWDRTTyDuP1shVDu8NAiEA%2FTT6lx6vg62jpf8obfik1wa9iYRE0NF1X7SoDZGpH3QqlwQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL8A7QO87ndvBksvpCrrA%2BHRIeGiCYybBckbgb5%2B98h%2FmlODUwTuIxHIbvVib6Afjb0lPRX%2BHJVnWZdDwo1jD8XtJt4wF4L3LF3iYaYIYhqzlLaBYfonDTtfS3oCo9GpJ4CGnvNc82g%2Fqk8D9pIk4faAmRo86tShqhVJv5vL36kp0%2FaJTJci9aO5G%2BLsjKcazFM1U4fsNnh4wWkNIFum9T0nEA2oEUkD0V5rW0W1Yv5dasNzsM3PGzZX7UcHOz2IJf6XzcJyOmo08dWmVJkAwzAmf3oa%2BbodmFnPbw6caRUri6K%2F3uWVSRBwMpR9bcpDKLH8P70bv7vd1AYUyPSx4fmwmfp%2B9JsZLHJPegovnyuzWkBsf8OqfQfcugpdE%2BjAcWdezyneWyhmdYx3GfVLfb1%2BbIcKO4194Z4Aw%2Fj3Et5KRpXgI9FNnz2DpAVwN0si%2BfgZKcKLqHcjLe213qTC5bpT3LbzPrxtOYSxen2Hy%2FrhV%2FfJTwjspbrEtmfMmrC0MzQpFyU1D0aazUgskEYkeuMWhZE1CNIiAV7glpHitRDtmlGpQF8d%2BuRQTh0ZaxihQWOOPNwm1uK%2FG7Imo%2BXK1XYd0XQa%2BgniwAmNvhRQ6oiNe0J85DhGAhBfUp4a2zOv%2B3CQjmpBOA%2FAFea1k6%2F4v3z8W0EGmc2vZX8TMOarmdkGOpYB5acOzTxzC0qlHOxMped8T1TMf45BLyN8Ma%2FgkCg2rmF6BQy8%2BYr7Jv1cXd85S%2FXgp1WRr8qfM%2BXfi8lu7TAE9wrOgcna%2FrBKblpP11FY7YLgfXw%2FXjVJFrWyLiSRnv10LkPPuG6iiVgKK6oSrEo9jI3h9b9t7nOOSxnmPCGVUtggF6nQuFhIdBmVB3ZhFOdodIIJMFvv&X-Amz-Signature=e7bec6eb42d8c9df51e3a26fb166e44e8d73cc2d3fb7436973d9bdc373a3780a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=08c8ff371f681f76&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VPA5BAEJ%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T111237Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIEv8xfER83Ok1%2B8e3SoShzao%2F%2BFWDRTTyDuP1shVDu8NAiEA%2FTT6lx6vg62jpf8obfik1wa9iYRE0NF1X7SoDZGpH3QqlwQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL8A7QO87ndvBksvpCrrA%2BHRIeGiCYybBckbgb5%2B98h%2FmlODUwTuIxHIbvVib6Afjb0lPRX%2BHJVnWZdDwo1jD8XtJt4wF4L3LF3iYaYIYhqzlLaBYfonDTtfS3oCo9GpJ4CGnvNc82g%2Fqk8D9pIk4faAmRo86tShqhVJv5vL36kp0%2FaJTJci9aO5G%2BLsjKcazFM1U4fsNnh4wWkNIFum9T0nEA2oEUkD0V5rW0W1Yv5dasNzsM3PGzZX7UcHOz2IJf6XzcJyOmo08dWmVJkAwzAmf3oa%2BbodmFnPbw6caRUri6K%2F3uWVSRBwMpR9bcpDKLH8P70bv7vd1AYUyPSx4fmwmfp%2B9JsZLHJPegovnyuzWkBsf8OqfQfcugpdE%2BjAcWdezyneWyhmdYx3GfVLfb1%2BbIcKO4194Z4Aw%2Fj3Et5KRpXgI9FNnz2DpAVwN0si%2BfgZKcKLqHcjLe213qTC5bpT3LbzPrxtOYSxen2Hy%2FrhV%2FfJTwjspbrEtmfMmrC0MzQpFyU1D0aazUgskEYkeuMWhZE1CNIiAV7glpHitRDtmlGpQF8d%2BuRQTh0ZaxihQWOOPNwm1uK%2FG7Imo%2BXK1XYd0XQa%2BgniwAmNvhRQ6oiNe0J85DhGAhBfUp4a2zOv%2B3CQjmpBOA%2FAFea1k6%2F4v3z8W0EGmc2vZX8TMOarmdkGOpYB5acOzTxzC0qlHOxMped8T1TMf45BLyN8Ma%2FgkCg2rmF6BQy8%2BYr7Jv1cXd85S%2FXgp1WRr8qfM%2BXfi8lu7TAE9wrOgcna%2FrBKblpP11FY7YLgfXw%2FXjVJFrWyLiSRnv10LkPPuG6iiVgKK6oSrEo9jI3h9b9t7nOOSxnmPCGVUtggF6nQuFhIdBmVB3ZhFOdodIIJMFvv&X-Amz-Signature=62ba232f1b1bc27452abdf14f17556ba967a8d65f112400015a624ed54500257&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2b21876fa22cf98f&x-notion-source=api)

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
