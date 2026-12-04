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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YOUODLNN%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T092218Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDRMbREEFFkonbM3szgbj%2Fjb60vzsqJ54ZSHtKJTyKDWQIhAIM4buA4Yil%2F%2FXZwTEkEaNh%2BMPqmaqeA8pruPhvquEb6Kv8DCHgQABoMNjM3NDIzMTgzODA1IgxS1mu6PjYFoE1T1jMq3ANTQ5%2BbjHcHAcVFGO8Xnuak7LPXSvK%2FaK9ywKSB6SAGAAT0iWqpwvo3xL8V6iRYH2o56m2hXCElpZxSJ8R%2B04B8gp1VRfc0aGR0FzvKOlJQQ260myiPDpGNJWjCRNUudA8rQEODgxm%2B4O8kFDvAwCeIpRCAvvY3A2KgIwFDQKoNO2qW%2FNdbadaLsL%2FlwAUQNg8x5Ou1Z%2FFc%2FHLbtQiqvEgs%2FUvPeUBFU2ytmdEPV68DeIHhyTsfIdJpq4mBdpqNlPXxeMAFxaSapD8WAhGQWoTkDZThwVc0AZ4MwLgFExBU1d8sM5Fo0a6qx3L%2FfFVih9TbWgD0%2BqLOU7EUZhtELrtuO5P8F1rNyerp2Nqeo94I53cFa8o7H12svjLj58lw%2FmslnEmNG8OQg1qlvUdjrp4BLcWybB%2F0tcfN%2B9ZPPRjTniGKWR3oUT9wXdczoHwRKJtdYd77y4liyIl8EMrPqcp49%2FfCZmw2AMj0A1NnZsiP2qlgmL7Wnme6Xdy2Q30Pah7YE7pjBkoQUZOUtwrFXebF0k%2BZRxazKXU7GUOaSEkB7S%2BgwEO4Va8Evku80c3h2hI6yK2tldbcabg%2BMYqyIZWSI3pzBVK3rtZLljay6AXRPVHMO%2BioHLaQYimytjC8zcnYBjqkAUilnHJD3cLrxeY2A2hVYlCtfWNu9TdH7G1UO2RN96RBuxfA503EEa4%2BjQaBD1Ee0J0D%2B3ZwmRAHr9RHRqVcbPFZ6i2xhU%2FOAR2b4i9zl56jj9NDSonTPMf6BnNFO%2BQkFqqxAra6ULkf2ZGBeQzj2ZJoE%2BC2RqrYhwPdCPeuA%2FZ1yBdjN4wJz4D5AyPCWZJl3OIbUzNExKjwMjediMeGG2m99njp&X-Amz-Signature=b212256d15c0d90259972d8de86b6c9a17f94f3cb5683a3cb20eb224f97b2591&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YOUODLNN%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T092218Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDRMbREEFFkonbM3szgbj%2Fjb60vzsqJ54ZSHtKJTyKDWQIhAIM4buA4Yil%2F%2FXZwTEkEaNh%2BMPqmaqeA8pruPhvquEb6Kv8DCHgQABoMNjM3NDIzMTgzODA1IgxS1mu6PjYFoE1T1jMq3ANTQ5%2BbjHcHAcVFGO8Xnuak7LPXSvK%2FaK9ywKSB6SAGAAT0iWqpwvo3xL8V6iRYH2o56m2hXCElpZxSJ8R%2B04B8gp1VRfc0aGR0FzvKOlJQQ260myiPDpGNJWjCRNUudA8rQEODgxm%2B4O8kFDvAwCeIpRCAvvY3A2KgIwFDQKoNO2qW%2FNdbadaLsL%2FlwAUQNg8x5Ou1Z%2FFc%2FHLbtQiqvEgs%2FUvPeUBFU2ytmdEPV68DeIHhyTsfIdJpq4mBdpqNlPXxeMAFxaSapD8WAhGQWoTkDZThwVc0AZ4MwLgFExBU1d8sM5Fo0a6qx3L%2FfFVih9TbWgD0%2BqLOU7EUZhtELrtuO5P8F1rNyerp2Nqeo94I53cFa8o7H12svjLj58lw%2FmslnEmNG8OQg1qlvUdjrp4BLcWybB%2F0tcfN%2B9ZPPRjTniGKWR3oUT9wXdczoHwRKJtdYd77y4liyIl8EMrPqcp49%2FfCZmw2AMj0A1NnZsiP2qlgmL7Wnme6Xdy2Q30Pah7YE7pjBkoQUZOUtwrFXebF0k%2BZRxazKXU7GUOaSEkB7S%2BgwEO4Va8Evku80c3h2hI6yK2tldbcabg%2BMYqyIZWSI3pzBVK3rtZLljay6AXRPVHMO%2BioHLaQYimytjC8zcnYBjqkAUilnHJD3cLrxeY2A2hVYlCtfWNu9TdH7G1UO2RN96RBuxfA503EEa4%2BjQaBD1Ee0J0D%2B3ZwmRAHr9RHRqVcbPFZ6i2xhU%2FOAR2b4i9zl56jj9NDSonTPMf6BnNFO%2BQkFqqxAra6ULkf2ZGBeQzj2ZJoE%2BC2RqrYhwPdCPeuA%2FZ1yBdjN4wJz4D5AyPCWZJl3OIbUzNExKjwMjediMeGG2m99njp&X-Amz-Signature=006d48a9f8bf1a925eb0f50afc3acf982d8c6c1b39af895e1e48c0b8146192b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
