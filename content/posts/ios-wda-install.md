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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QWI3ELBB%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T174322Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJIMEYCIQC%2BZ%2B8%2Fdl3cVE7OO4o9a0SANy3IvmM3k0fnkKsJAxjxFwIhAP6wPZoEuCHbMMQ20ABw7ketDOjwAAnItbePlJ3ag8tJKv8DCB8QABoMNjM3NDIzMTgzODA1IgzU%2FaKgMo9Y8yQhiQ8q3ANzGPoxrSlf%2B%2BGqu7OR8q%2FU3JhlF6uXpTgLZhk3FZpYw8mlNnHP1fAurU34CHyLfhS2nl0QGOluYwzLhn9zy2XjfFehb79ckOWOEJz6fECdZJn4PK2TRZD43AIEOvO0oDUkjH3tCeeu1prnjSIoJQmowHP0N82JcYZeLZcUeNbEbVPBOz6NnGht%2B9SzrnvVbBGMfkVxPtuKRtUQDFYgmiqo2%2BDbzPOVPaphKdWrvUGF9WbX1eUoAtLC4G8t8L4bpm%2BDlOwwMjTQ8StIoHyp4jC6LZ4m8Egtv6mV9Gn6RWHuZPs08nyNh4UCIlv4rKTQo9vQSZ%2FTjWzYKRu9pzVAthQpXm6JtXma9LRomZ2IeSxZC9pDDjJlNIENsvbvJ0rG6Ar8Hw2hDGinpM1IpiH9IWUpfkUayS0yg%2FBHr6R3ov3hVrRszA55JVBwZ3k4v1ZDVqtPxtS7EUskd7ngp2QwomnwavzcQQDGC2XfL83HeOdukRNme3GMF5KNJ01dK69vfey%2Fo7qFtZoa0u5vYvI5waic66ySLSSymLQoYr2GdscGXamzFxRVvGU6eczwXNcMk9Rw%2BwnDJEPR9A4ECfKnWBUebNKRTmYX1zQg%2BbvmXR6VT6hWCQfIKTyf5nF%2BRDDUnLbYBjqkAYUD2Dn7zbWY2fWhbknrcJy9nSBcNKmREfET9spfXNjfceXuLDA2lstBBocVzvRNGIAcy3X39OeyM006M7v6u%2F3%2FVs%2FHMoOjiimviP8piCbf9v3f%2BJv7gB5ywN12GDqD9qGU4DRk6MzPrkpsnRO07G0qylxm30GIv2cQABDKddURm1HNW0F7GH4618bPnX9735xVMz94A2aWKTSUND%2F5203uj6y%2F&X-Amz-Signature=753edcaafbb0fe7064875fbb79906571c918eed97ee162e4011bea7777704121&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QWI3ELBB%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T174322Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJIMEYCIQC%2BZ%2B8%2Fdl3cVE7OO4o9a0SANy3IvmM3k0fnkKsJAxjxFwIhAP6wPZoEuCHbMMQ20ABw7ketDOjwAAnItbePlJ3ag8tJKv8DCB8QABoMNjM3NDIzMTgzODA1IgzU%2FaKgMo9Y8yQhiQ8q3ANzGPoxrSlf%2B%2BGqu7OR8q%2FU3JhlF6uXpTgLZhk3FZpYw8mlNnHP1fAurU34CHyLfhS2nl0QGOluYwzLhn9zy2XjfFehb79ckOWOEJz6fECdZJn4PK2TRZD43AIEOvO0oDUkjH3tCeeu1prnjSIoJQmowHP0N82JcYZeLZcUeNbEbVPBOz6NnGht%2B9SzrnvVbBGMfkVxPtuKRtUQDFYgmiqo2%2BDbzPOVPaphKdWrvUGF9WbX1eUoAtLC4G8t8L4bpm%2BDlOwwMjTQ8StIoHyp4jC6LZ4m8Egtv6mV9Gn6RWHuZPs08nyNh4UCIlv4rKTQo9vQSZ%2FTjWzYKRu9pzVAthQpXm6JtXma9LRomZ2IeSxZC9pDDjJlNIENsvbvJ0rG6Ar8Hw2hDGinpM1IpiH9IWUpfkUayS0yg%2FBHr6R3ov3hVrRszA55JVBwZ3k4v1ZDVqtPxtS7EUskd7ngp2QwomnwavzcQQDGC2XfL83HeOdukRNme3GMF5KNJ01dK69vfey%2Fo7qFtZoa0u5vYvI5waic66ySLSSymLQoYr2GdscGXamzFxRVvGU6eczwXNcMk9Rw%2BwnDJEPR9A4ECfKnWBUebNKRTmYX1zQg%2BbvmXR6VT6hWCQfIKTyf5nF%2BRDDUnLbYBjqkAYUD2Dn7zbWY2fWhbknrcJy9nSBcNKmREfET9spfXNjfceXuLDA2lstBBocVzvRNGIAcy3X39OeyM006M7v6u%2F3%2FVs%2FHMoOjiimviP8piCbf9v3f%2BJv7gB5ywN12GDqD9qGU4DRk6MzPrkpsnRO07G0qylxm30GIv2cQABDKddURm1HNW0F7GH4618bPnX9735xVMz94A2aWKTSUND%2F5203uj6y%2F&X-Amz-Signature=3bb896bd67af9cfde7ada477106c93b20a1524e48a4344112e0a449bfe89990f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
