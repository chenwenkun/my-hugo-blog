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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666L7CCN6M%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T081428Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBOhnjtjrzVPWrf9re5TwBFcmOriFvEfPYNNRbGnlaZmAiBpzfnP2tKQf7X81PrQjKIr12ts%2Bhk9t%2FvdrCSQ2N3bmSqIBAiX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMEIdOMnAkcg5jCS4rKtwDvgV6xNwrfhH4i%2BrfSOfLmkcDsEVdNVB9XEBWKwCfRDC6JDFhqBIxceHFgjsyH12LbJR0qtBXjTB14xxvO%2BoQSSEDgEC%2BDW5nBSWKvyIz0TdQGTY%2BIS%2FWDS92nSfEbk3hh0HQeSVQWJde9y3wY3itrXRZkZFSu8%2FT2H3%2B288OgsQOoLuPS7tiZ%2Bbw7TddU4gva%2BHRTI6lAiN%2FzEsW69KLnI%2FDCgx%2FEdzFd8UfxfbZ8vdZ8r7qqdnOVzhv%2Blv4R6Y4ZU4zhE40ey5NK50ByogFPstTAXiw1QAqYIlpsn2KWsgpKsutNCIWOzc13BY%2BM7S8rCgOPjwsJhXgiqAOJQsrsz3mEBZRZxWBN8E%2BH2mb5UP2U6G3apGdANfv01gHuPF%2FlrPOoI2%2FYvaMEnfaO7vcX1%2FBywbfAKzvlzbmjtA%2Bge2gc4B301eEor1tBmnxQzIx0kKxneWmwLKy5GUCbv52ZRdPvxTzVmjBYx%2F%2FYo%2FNbtirfz2I28R0dmtQhawrta%2Fyh4iBNiIQYGiFrIMN%2BSzVp3xAzaI%2FaRV%2FN275ItzJ1LtbJ4g%2B%2Fpb9FQeRQzKqVHmPrGQO62uhXCLWiZj2DROaYPBLElJR6AvXrh18uFjb5%2FSvFAwfriz5fSKf3vcwtduI2QY6pgERJM6CBdo7HpTASR7wqm%2BjwZC9U5KEBIAZt%2Bzu688JrNYcxf1QmksTgaEQxCQ%2FG%2BrBSiXnbX%2B0IDk%2B1IIgu1SyZ1UaGslai%2B0r91iMmkhUj%2BKEqoAWHF19w3Pc0%2Flu9e0FsXghch7jwEDGviX3LI%2BmpHMVVZjrTG65DIdgrja3ufePEccCz16Q7ZO3xkp%2F0UKkZ97RrPtPInM1%2Ba0CfzjLqDkYkyDo&X-Amz-Signature=d3ce6ed380f5765b124aae45a500c5146c3b7d87e456f43da55bfdc73e8cbafc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c79ed221a52b6e4e&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666L7CCN6M%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T081428Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBOhnjtjrzVPWrf9re5TwBFcmOriFvEfPYNNRbGnlaZmAiBpzfnP2tKQf7X81PrQjKIr12ts%2Bhk9t%2FvdrCSQ2N3bmSqIBAiX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMEIdOMnAkcg5jCS4rKtwDvgV6xNwrfhH4i%2BrfSOfLmkcDsEVdNVB9XEBWKwCfRDC6JDFhqBIxceHFgjsyH12LbJR0qtBXjTB14xxvO%2BoQSSEDgEC%2BDW5nBSWKvyIz0TdQGTY%2BIS%2FWDS92nSfEbk3hh0HQeSVQWJde9y3wY3itrXRZkZFSu8%2FT2H3%2B288OgsQOoLuPS7tiZ%2Bbw7TddU4gva%2BHRTI6lAiN%2FzEsW69KLnI%2FDCgx%2FEdzFd8UfxfbZ8vdZ8r7qqdnOVzhv%2Blv4R6Y4ZU4zhE40ey5NK50ByogFPstTAXiw1QAqYIlpsn2KWsgpKsutNCIWOzc13BY%2BM7S8rCgOPjwsJhXgiqAOJQsrsz3mEBZRZxWBN8E%2BH2mb5UP2U6G3apGdANfv01gHuPF%2FlrPOoI2%2FYvaMEnfaO7vcX1%2FBywbfAKzvlzbmjtA%2Bge2gc4B301eEor1tBmnxQzIx0kKxneWmwLKy5GUCbv52ZRdPvxTzVmjBYx%2F%2FYo%2FNbtirfz2I28R0dmtQhawrta%2Fyh4iBNiIQYGiFrIMN%2BSzVp3xAzaI%2FaRV%2FN275ItzJ1LtbJ4g%2B%2Fpb9FQeRQzKqVHmPrGQO62uhXCLWiZj2DROaYPBLElJR6AvXrh18uFjb5%2FSvFAwfriz5fSKf3vcwtduI2QY6pgERJM6CBdo7HpTASR7wqm%2BjwZC9U5KEBIAZt%2Bzu688JrNYcxf1QmksTgaEQxCQ%2FG%2BrBSiXnbX%2B0IDk%2B1IIgu1SyZ1UaGslai%2B0r91iMmkhUj%2BKEqoAWHF19w3Pc0%2Flu9e0FsXghch7jwEDGviX3LI%2BmpHMVVZjrTG65DIdgrja3ufePEccCz16Q7ZO3xkp%2F0UKkZ97RrPtPInM1%2Ba0CfzjLqDkYkyDo&X-Amz-Signature=c966e26003df6812978b83eb998fafe4f0b2b7a5ac546ec5759b57059a294b46&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0b61ef48c6492e4e&x-notion-source=api)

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
