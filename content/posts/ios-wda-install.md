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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667Q3SIHWM%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T221851Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDbf0INAsDwJbDZuq1V6YKspDwPvqqeSlsMN90Q%2B63S0AIhAJGfVKk4JDd%2BbsqSjMOQ%2F3%2F70yIYdWcc8GABc%2BEjr80vKo4ECGYQABoMNjM3NDIzMTgzODA1IgypiqDYTN0ROHaq%2F2kq6wPL3RKOlyyRcRl8evZIp2uG1wtqLdey9ogXTxM%2F1V8ryH%2FYoz%2BtuMGYN28JgUbub1TWkgIdaLePm2XjotBAnVJl0yfj8R%2BG9kNbVOMz%2BlIzPtCLr1OZ5nozkQWJndU3VvquLgbmW8lzj%2FjmybOxjxGyIfriCpsyOt5GtQp%2FohWPR6ccCTErRVXGXwmm8JX70OFidH6mwOgS%2FFP%2FfdGl6E9q6%2BVwCcEs%2FhwxZoCIwpY6vwGkacV84%2FXdtuwTkLnucDQ1Dtc7Ob8i47zuXOVdwqjdCOmEcL%2F1exklITwO9uIpkQ%2F5xajNowzbnyp7wCcMYwSoh5tH%2BAQXYYpD6Yx1AXVcuT%2BARQ7z8qX65ycLl%2ByIKckGkmez7vzOVRneCOjsKRllFN1%2FcG1CUBOOxNBEXWDfVzbl9oc8tYbSBJ5NJlo6M8B5KAt0OKnOekaBZCegj9awT3CNL17dykPnojLLT7ysLQAYehHGTDEouTztctlSlx1i5F6UupHyZRwVOgkZbpVeWicCZdOqs%2BaqYxQm2ZOJcLjykk1oVa%2BxF4Og3AHfckmdAJcXLPevaNGJ4BbKKL1EQvytUzh%2FpfS15B1aleuu1lTR3Exvx6%2FFUWaQmqBRhMTrLQDDiwiT2oVBaA7wrJ1DO47lpQiFlt5r%2BDCKmbbZBjqVAR55SjegrByOvIpfETpOBz8pqOSt7yvBcJn7sJB%2FQ511EwXmIcoHqo%2F9NzxTmsCSQHco62lNSO3t0vuuNMim5VS0F4%2B36IuqD32%2FaACsogFknpuqaB95sUyJjsBPO%2B54Cfx%2FAJJ0HOq21rx%2BEziNKzoyuPUVEFV8uzjke8A2%2FWNvcnlVBAI9X8JfGibZ7AXLxDxE0wes&X-Amz-Signature=abf6559417a600cee82ed05537fb99bb7a0d9f3bf4b2a7d92c1798aba1b54420&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6c847b76f79de9e3&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667Q3SIHWM%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T221851Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDbf0INAsDwJbDZuq1V6YKspDwPvqqeSlsMN90Q%2B63S0AIhAJGfVKk4JDd%2BbsqSjMOQ%2F3%2F70yIYdWcc8GABc%2BEjr80vKo4ECGYQABoMNjM3NDIzMTgzODA1IgypiqDYTN0ROHaq%2F2kq6wPL3RKOlyyRcRl8evZIp2uG1wtqLdey9ogXTxM%2F1V8ryH%2FYoz%2BtuMGYN28JgUbub1TWkgIdaLePm2XjotBAnVJl0yfj8R%2BG9kNbVOMz%2BlIzPtCLr1OZ5nozkQWJndU3VvquLgbmW8lzj%2FjmybOxjxGyIfriCpsyOt5GtQp%2FohWPR6ccCTErRVXGXwmm8JX70OFidH6mwOgS%2FFP%2FfdGl6E9q6%2BVwCcEs%2FhwxZoCIwpY6vwGkacV84%2FXdtuwTkLnucDQ1Dtc7Ob8i47zuXOVdwqjdCOmEcL%2F1exklITwO9uIpkQ%2F5xajNowzbnyp7wCcMYwSoh5tH%2BAQXYYpD6Yx1AXVcuT%2BARQ7z8qX65ycLl%2ByIKckGkmez7vzOVRneCOjsKRllFN1%2FcG1CUBOOxNBEXWDfVzbl9oc8tYbSBJ5NJlo6M8B5KAt0OKnOekaBZCegj9awT3CNL17dykPnojLLT7ysLQAYehHGTDEouTztctlSlx1i5F6UupHyZRwVOgkZbpVeWicCZdOqs%2BaqYxQm2ZOJcLjykk1oVa%2BxF4Og3AHfckmdAJcXLPevaNGJ4BbKKL1EQvytUzh%2FpfS15B1aleuu1lTR3Exvx6%2FFUWaQmqBRhMTrLQDDiwiT2oVBaA7wrJ1DO47lpQiFlt5r%2BDCKmbbZBjqVAR55SjegrByOvIpfETpOBz8pqOSt7yvBcJn7sJB%2FQ511EwXmIcoHqo%2F9NzxTmsCSQHco62lNSO3t0vuuNMim5VS0F4%2B36IuqD32%2FaACsogFknpuqaB95sUyJjsBPO%2B54Cfx%2FAJJ0HOq21rx%2BEziNKzoyuPUVEFV8uzjke8A2%2FWNvcnlVBAI9X8JfGibZ7AXLxDxE0wes&X-Amz-Signature=2b50a3dffda94bb4aceae8be214b65f1f1bc4c709beb4383e2cf41ed885b86ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bb23f62642b3ac1d&x-notion-source=api)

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
