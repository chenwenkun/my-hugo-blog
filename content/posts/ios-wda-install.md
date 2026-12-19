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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662OMSMXDF%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T161327Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB4aCXVzLXdlc3QtMiJIMEYCIQCu7oEKOEMCmAFBTAmuIaG04GOUNzYH2uqyDqNVIo64awIhAONJUaF%2BdkJlBnFZlbHyVTcKFvk7wayHJiEr5UeUy0Y1KpcECOf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyMv5fXHMIBCv%2FI%2FrIq6wMGz3v3doQiwPWZ0djGCPjDEatituMQzf6A9n4BvpXIkfwcXhXmdmJcyp5hPhJmyqdxnQxnFp7JtQZ63sODqNkoDOyCEvsxU%2Bn%2F8JdNbBsz7Z6FXA1CbrVphnHmDsQ1WwApPS9O7TDUOAl1jy5GvhnwTGmNwSQjqDLlPEgstQebYLj1KHQXJ8kCmKl0srpTOzfpho%2BVRc6FjPiDk5CxuA7YzOxdXjX5czFNWhUOjlnOS5f0x3A3wDJ8nKEKJ00wY2ls9PREqmLN%2F39Rwb7ohfLqV4cj2%2BPp3yiHTc0U9JVBIbIkgEaTk6B58ejZ8ncjOJwqp1EU6J5PFxnbABjesn5voLq%2BSyqzUbavk4nTmxSPoG6mXLL%2BcJpijVtnAI9FtpZioqFtuAzJT6ugBwzUJEAEl5%2BOaisd7SljxyCJdhd%2BHfB1YM%2FS9heqX61bNr1ximBjnEZGiEQCo9pNcxHoi4zGyEicKv6dE%2B8Vsg0nbN2SojE8o3bcolNfovjBqwEj70raJLAbTDltVmHsgoeavte8nId8ILfcDZaUDJ3FpxpaE2mdQ4IbLKWtHFTxKtxxfDWIrIFJw3v%2FuZi9fSJIrRrMELP7y8NMKGsnANdIBw%2FC1C8Sv%2FtBdvIibmO3Thj7Qqlv4HkOHo7iJhf6vTCEpJrZBjqVATzb5VQSWNdqmZr2D%2FNICZIEd3r0IwYvJYEcKSHcOqiIICaQ1aFSSfggbZYcyZ37TKUAzloY%2FH2c6oVVfLnCcQHsCCzu0556JXgaHV%2BoC%2FjY5ceXr2Xc3EiI3uG%2FYxT8Iwf8SR8wJu4yqRvdoZsiDYg%2FIAtWRtauAewzlqrTDWNhVGhQkUaU5Gvbzj7N62czjH%2BbYWuj&X-Amz-Signature=81f57b609af4e343f0205b8d1d1bfa6aac8907aaba4c8cf9707eabd236b0beb4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0323778aa809f630&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662OMSMXDF%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T161327Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB4aCXVzLXdlc3QtMiJIMEYCIQCu7oEKOEMCmAFBTAmuIaG04GOUNzYH2uqyDqNVIo64awIhAONJUaF%2BdkJlBnFZlbHyVTcKFvk7wayHJiEr5UeUy0Y1KpcECOf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyMv5fXHMIBCv%2FI%2FrIq6wMGz3v3doQiwPWZ0djGCPjDEatituMQzf6A9n4BvpXIkfwcXhXmdmJcyp5hPhJmyqdxnQxnFp7JtQZ63sODqNkoDOyCEvsxU%2Bn%2F8JdNbBsz7Z6FXA1CbrVphnHmDsQ1WwApPS9O7TDUOAl1jy5GvhnwTGmNwSQjqDLlPEgstQebYLj1KHQXJ8kCmKl0srpTOzfpho%2BVRc6FjPiDk5CxuA7YzOxdXjX5czFNWhUOjlnOS5f0x3A3wDJ8nKEKJ00wY2ls9PREqmLN%2F39Rwb7ohfLqV4cj2%2BPp3yiHTc0U9JVBIbIkgEaTk6B58ejZ8ncjOJwqp1EU6J5PFxnbABjesn5voLq%2BSyqzUbavk4nTmxSPoG6mXLL%2BcJpijVtnAI9FtpZioqFtuAzJT6ugBwzUJEAEl5%2BOaisd7SljxyCJdhd%2BHfB1YM%2FS9heqX61bNr1ximBjnEZGiEQCo9pNcxHoi4zGyEicKv6dE%2B8Vsg0nbN2SojE8o3bcolNfovjBqwEj70raJLAbTDltVmHsgoeavte8nId8ILfcDZaUDJ3FpxpaE2mdQ4IbLKWtHFTxKtxxfDWIrIFJw3v%2FuZi9fSJIrRrMELP7y8NMKGsnANdIBw%2FC1C8Sv%2FtBdvIibmO3Thj7Qqlv4HkOHo7iJhf6vTCEpJrZBjqVATzb5VQSWNdqmZr2D%2FNICZIEd3r0IwYvJYEcKSHcOqiIICaQ1aFSSfggbZYcyZ37TKUAzloY%2FH2c6oVVfLnCcQHsCCzu0556JXgaHV%2BoC%2FjY5ceXr2Xc3EiI3uG%2FYxT8Iwf8SR8wJu4yqRvdoZsiDYg%2FIAtWRtauAewzlqrTDWNhVGhQkUaU5Gvbzj7N62czjH%2BbYWuj&X-Amz-Signature=3019f86d0a5947d6dd4d14278eb3efb7ede30f8d545567a4a6ae07124ec091ce&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5987246541df6a4d&x-notion-source=api)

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
