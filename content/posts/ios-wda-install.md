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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TNO52JDH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T071106Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHoscZW6fMbbwbVX5fEMNjTwB04ai86uPGSMt3qFAtbyAiB%2BtJHKCc29oMvWlo2BdBEVh3917JIumJqvUJKIP2vrRSr%2FAwhLEAAaDDYzNzQyMzE4MzgwNSIM%2FtY3lqM68yNbbBvdKtwDWLm5cMbptqnprCijQa43B2wHxMSOccC70g5k8MbES9g71IId0FYSd%2BS1NlWb0k2hJCKXNGrakHhuVNrg5SZgLbJjib7FQ3tgla4MlhwU9eb4qeqtdSqxfFFTR0gX4I2yaWH6bhpWl7TQRA4tnrTcjspZbhqFtTv5GL%2B9FJBIx%2BC6fT1UWSJr4Tbf2fjoJqGXcsYWDTy39R1wcutURFjUW%2Fu9O3C4IAYnB%2FX05DUJxhPJttqsEbIq76oi717iIOQbvmE1KzcLbESyaSs6E5QV5FOSbPQTv5912tdx7iIY7EFX3XxqtW6SfrzePseVRNzjtwARGRnAm8jN2zyqHRzxQH822Mw6NYCwb%2FyOPzTsrXWkOtN0FkJ%2BXRpyYLEw3IXh5t5xTmCCvAxYrtb20TvSKz7uELxA9quQMQt9UaJJhH99vdziAy3%2BfrWwL%2FaYOH4o%2B7M%2ByeQgWXLlK2UYVzQ36Okcl0Yg0oM2tx7LI%2F24guhA6CTZxrCtsyJCHLxcbZAuOSGBH9E%2BE0hAe%2BQdBjb505SswZ2%2FwKycR%2B8HlGqOZOrD9Xk4dIiYWdI4Q7CF7cO7EM7l578BXI%2BnvBxpB1EhgMO6IRa6ESZ3JVFe%2F%2BNwtlsL60qAYnu8p4R1D78wn4j42AY6pgFdFnQcPozOIHOdbA1URd08sVpFDhGX8nCBz5HsktEQeF2Ksr2Hpo02%2Bijx8nSS3OX2i%2F2xB7CetXEoGnesovifjRRrI9FkBoZgHHGe3TMMQ0BLoyxEyuIc1LMMKRuYQgnbtVDX4avztqbTE720rt9Kl26RNkBBKQUXdTzfB3bvranDtJAp8CoyU8S36uXf46%2BZmHn4IUPME0vMNmasubNtsL%2F2sPIn&X-Amz-Signature=87dd0e8c60d7fd86f28919e3947a2f0d35de47a70bd02fba12d36f62769009b0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6e7d72146f5be6d2&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TNO52JDH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T071106Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHoscZW6fMbbwbVX5fEMNjTwB04ai86uPGSMt3qFAtbyAiB%2BtJHKCc29oMvWlo2BdBEVh3917JIumJqvUJKIP2vrRSr%2FAwhLEAAaDDYzNzQyMzE4MzgwNSIM%2FtY3lqM68yNbbBvdKtwDWLm5cMbptqnprCijQa43B2wHxMSOccC70g5k8MbES9g71IId0FYSd%2BS1NlWb0k2hJCKXNGrakHhuVNrg5SZgLbJjib7FQ3tgla4MlhwU9eb4qeqtdSqxfFFTR0gX4I2yaWH6bhpWl7TQRA4tnrTcjspZbhqFtTv5GL%2B9FJBIx%2BC6fT1UWSJr4Tbf2fjoJqGXcsYWDTy39R1wcutURFjUW%2Fu9O3C4IAYnB%2FX05DUJxhPJttqsEbIq76oi717iIOQbvmE1KzcLbESyaSs6E5QV5FOSbPQTv5912tdx7iIY7EFX3XxqtW6SfrzePseVRNzjtwARGRnAm8jN2zyqHRzxQH822Mw6NYCwb%2FyOPzTsrXWkOtN0FkJ%2BXRpyYLEw3IXh5t5xTmCCvAxYrtb20TvSKz7uELxA9quQMQt9UaJJhH99vdziAy3%2BfrWwL%2FaYOH4o%2B7M%2ByeQgWXLlK2UYVzQ36Okcl0Yg0oM2tx7LI%2F24guhA6CTZxrCtsyJCHLxcbZAuOSGBH9E%2BE0hAe%2BQdBjb505SswZ2%2FwKycR%2B8HlGqOZOrD9Xk4dIiYWdI4Q7CF7cO7EM7l578BXI%2BnvBxpB1EhgMO6IRa6ESZ3JVFe%2F%2BNwtlsL60qAYnu8p4R1D78wn4j42AY6pgFdFnQcPozOIHOdbA1URd08sVpFDhGX8nCBz5HsktEQeF2Ksr2Hpo02%2Bijx8nSS3OX2i%2F2xB7CetXEoGnesovifjRRrI9FkBoZgHHGe3TMMQ0BLoyxEyuIc1LMMKRuYQgnbtVDX4avztqbTE720rt9Kl26RNkBBKQUXdTzfB3bvranDtJAp8CoyU8S36uXf46%2BZmHn4IUPME0vMNmasubNtsL%2F2sPIn&X-Amz-Signature=f1f752355eafcdc7e9b7073553d4c3b0f49cd1266b268a6a76d51ee1105d17b5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fee0175df263f40a&x-notion-source=api)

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
