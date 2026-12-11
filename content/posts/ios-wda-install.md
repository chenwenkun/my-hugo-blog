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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R4LYZM45%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T223736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQDfOKxPumxTbJIZVzzsTdloL5VsMiOP5%2B99xqWV9SW6EgIgOyYYHnGYawHkfTPSP0nfxZXCa9Abzbe8yPcF0Q7wncgq%2FwMILxAAGgw2Mzc0MjMxODM4MDUiDLTr2v9AWy0anFhm3ircA3n3snNZ6MiaMVHSBCaEMHbU06t5kDJtm9CwAuprq%2BMTSZX5m417uNLYRzvd4E3QTzyVXNuxzdZ432OGMV%2F0YM5l9i3ozc4NgqYYUhUDiZ5BmrU2%2BM8yy7bjsyGQ%2BoB2itMvyBXcEsyWUWEprii7MBXg7TwqgJ3ijeoQXI%2F77GzBkNgiDwiZ6i3zI%2Fqm0T1i%2BaS9C2LWDnujAQxxrciTMSoIj9p2pLTx8Zh7uQTIfMLzNhs599ItedvX2o8V3TvyL0dmEPWXFDwTXd%2B92Al7Zy%2FkFToeTxjOylchV5yNU6HxtgO%2FVbCZ3yKlIKPhGmkG7lI0%2B5KPOJJOJnStqbe0E05cYfsVc8VaUJQ1r1E5B%2FLsJLVAbMlkZQELVsH%2FpG%2FgyacsVZVcR5z9AUR%2B%2BoNy7CqS72N0%2BuSeVhzP7sTRraRW4u2OW4CbsoaXBHcRoRv%2B5awoXV6OxebjtzhgXPE86DlzZrbEHIQXfl7Fim7z%2BkfMZZVimMQPHO%2BqKPjZS7HYCH6yknwEjDQbvKYLSsTfWLmb5a5pAwc%2BB%2F4t9FjgB5Ii4LIvDFm9KRXaVWotkWDzNUQX3n5pwABgNch8fSmWAUPPnc7ye%2BAJ7PxwHoPvUeJnYuv1CV2Hsjw5mum%2FMMPa8dgGOqUBK8hGZggoWdGEkRt79yD7Yx%2FZOt3QQvDSUOqUWNZ5VFd%2FZTcwMNaMCHpGF17mOZn9o1TYQBrcfvN%2BqU%2BsYEEbWjwWsg%2B4VJiOjhulZGv1DVRbHAFATfSRBXgcAnu8r6Epk4ePu6gccIv9NJZwQfXbDu%2BL0ztdyZwWlGPEy6wbEFhjs5y2gr20kgN%2BrPZWOdmYoBFn39lPwjycpYJbeKZ4Ql%2FaAAhY&X-Amz-Signature=1276a67b6ac924bf8c9ae21db0ead9bb16e857b49e098e36d04e73da759f8351&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=84b19a70b14d36b5&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R4LYZM45%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T223736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQDfOKxPumxTbJIZVzzsTdloL5VsMiOP5%2B99xqWV9SW6EgIgOyYYHnGYawHkfTPSP0nfxZXCa9Abzbe8yPcF0Q7wncgq%2FwMILxAAGgw2Mzc0MjMxODM4MDUiDLTr2v9AWy0anFhm3ircA3n3snNZ6MiaMVHSBCaEMHbU06t5kDJtm9CwAuprq%2BMTSZX5m417uNLYRzvd4E3QTzyVXNuxzdZ432OGMV%2F0YM5l9i3ozc4NgqYYUhUDiZ5BmrU2%2BM8yy7bjsyGQ%2BoB2itMvyBXcEsyWUWEprii7MBXg7TwqgJ3ijeoQXI%2F77GzBkNgiDwiZ6i3zI%2Fqm0T1i%2BaS9C2LWDnujAQxxrciTMSoIj9p2pLTx8Zh7uQTIfMLzNhs599ItedvX2o8V3TvyL0dmEPWXFDwTXd%2B92Al7Zy%2FkFToeTxjOylchV5yNU6HxtgO%2FVbCZ3yKlIKPhGmkG7lI0%2B5KPOJJOJnStqbe0E05cYfsVc8VaUJQ1r1E5B%2FLsJLVAbMlkZQELVsH%2FpG%2FgyacsVZVcR5z9AUR%2B%2BoNy7CqS72N0%2BuSeVhzP7sTRraRW4u2OW4CbsoaXBHcRoRv%2B5awoXV6OxebjtzhgXPE86DlzZrbEHIQXfl7Fim7z%2BkfMZZVimMQPHO%2BqKPjZS7HYCH6yknwEjDQbvKYLSsTfWLmb5a5pAwc%2BB%2F4t9FjgB5Ii4LIvDFm9KRXaVWotkWDzNUQX3n5pwABgNch8fSmWAUPPnc7ye%2BAJ7PxwHoPvUeJnYuv1CV2Hsjw5mum%2FMMPa8dgGOqUBK8hGZggoWdGEkRt79yD7Yx%2FZOt3QQvDSUOqUWNZ5VFd%2FZTcwMNaMCHpGF17mOZn9o1TYQBrcfvN%2BqU%2BsYEEbWjwWsg%2B4VJiOjhulZGv1DVRbHAFATfSRBXgcAnu8r6Epk4ePu6gccIv9NJZwQfXbDu%2BL0ztdyZwWlGPEy6wbEFhjs5y2gr20kgN%2BrPZWOdmYoBFn39lPwjycpYJbeKZ4Ql%2FaAAhY&X-Amz-Signature=a04705c7a8448c2c188393b1ab659bb2eb585e88f0cceafa006a8e9b7120c1ab&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1b974ebc207878d8&x-notion-source=api)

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
