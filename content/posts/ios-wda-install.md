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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UTPPCFWR%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034602Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD0a5nm%2BZZjizsZymq0eXFlj%2FW%2FGREU%2FuLSOnZJVrGV4AIhAOsPMr62IQCsMSS4hSWSbASQRIPKfPHQgLOE2fmiUj71Ko4ECH4QABoMNjM3NDIzMTgzODA1IgyuHuGWD8YQhCDjPA4q6wOjD5645gIBHTBCieW5%2BPidyFvW3BU7ay2%2BT3jsrNSdxtAyQZ7a8%2Fx%2F8E6bdGc9bd3ipo9AujEGJ1V075gPpbh%2F4j3tn0DoYR4F5Dll49krBaJhdP%2BNlYrAf%2BWodOMhskb9cmpzR1%2BBb2Awep1%2FQsDQu9Lgp9VUniZYVIVVmhvvm%2BnGbPV1cKYeOsCyEDsWd9xngG5NUpYmRN65CcfLvQFTxNGL0LBA2qKve7TRTqDT88JYOVri2%2BXNCWJ06tI%2BBH39%2Ft60Q3G4duF1VwO79D7Kfo5dYj9fWnOCoaoJkzzoxc78vsmyLf%2FM25sc5yh2hOthUdW%2F35cL65bFBd%2FNuDytwKBOcJL9gVt14ufY%2BVMEiVKwCwv0pkcUmWP%2FF5CIDSTZuhKhllPQEY3KNVEYaDPN0IchYvaBBsDjg%2B7WVL5yLgyqoskt7qncJJxB1oUhYlIgYkibGkC1PAQ7L%2FqANuh2GXQEbhw76mVAjP%2FkDlJ%2BwpGS2rSxWioraYmd40fak6JULyYTBIT4eLoePF6wLsUfcXUmdVrCluS3QZk6Me1KRmR%2FGU2XGOSBvom319X3X258OLpfhM619Au1q3%2FNuTXQrAa14JuDYfCNQsPwAfSD76%2F2S7fkNcK7ijXgXLR%2FXm%2F1Xc1Mld%2FuNI6WhDCgzrvZBjqVAVxht5Jtvm8Eqn4HnM%2BjysHfZ9Q%2BX7sJcfqfeeVL1LRfBYczchOcA224IKu9JcsryHFI7cfcBUdxLsvdFBkq3KzRZP1ybmBublZMg2h5Mk4xuwSKL2ksl6MQLkyoWYO2hFApRIl84TQH%2BpJfSEfE27gSlD6pN6GVjTALowV3ycnkLG6Mk5hR%2FNOm1empObZEFelc5eoX&X-Amz-Signature=866b687d19966a772c2096320c23ec85d882e66803f86764b369aaf1dafb6e30&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=77f6237fc135d52d&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UTPPCFWR%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034602Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD0a5nm%2BZZjizsZymq0eXFlj%2FW%2FGREU%2FuLSOnZJVrGV4AIhAOsPMr62IQCsMSS4hSWSbASQRIPKfPHQgLOE2fmiUj71Ko4ECH4QABoMNjM3NDIzMTgzODA1IgyuHuGWD8YQhCDjPA4q6wOjD5645gIBHTBCieW5%2BPidyFvW3BU7ay2%2BT3jsrNSdxtAyQZ7a8%2Fx%2F8E6bdGc9bd3ipo9AujEGJ1V075gPpbh%2F4j3tn0DoYR4F5Dll49krBaJhdP%2BNlYrAf%2BWodOMhskb9cmpzR1%2BBb2Awep1%2FQsDQu9Lgp9VUniZYVIVVmhvvm%2BnGbPV1cKYeOsCyEDsWd9xngG5NUpYmRN65CcfLvQFTxNGL0LBA2qKve7TRTqDT88JYOVri2%2BXNCWJ06tI%2BBH39%2Ft60Q3G4duF1VwO79D7Kfo5dYj9fWnOCoaoJkzzoxc78vsmyLf%2FM25sc5yh2hOthUdW%2F35cL65bFBd%2FNuDytwKBOcJL9gVt14ufY%2BVMEiVKwCwv0pkcUmWP%2FF5CIDSTZuhKhllPQEY3KNVEYaDPN0IchYvaBBsDjg%2B7WVL5yLgyqoskt7qncJJxB1oUhYlIgYkibGkC1PAQ7L%2FqANuh2GXQEbhw76mVAjP%2FkDlJ%2BwpGS2rSxWioraYmd40fak6JULyYTBIT4eLoePF6wLsUfcXUmdVrCluS3QZk6Me1KRmR%2FGU2XGOSBvom319X3X258OLpfhM619Au1q3%2FNuTXQrAa14JuDYfCNQsPwAfSD76%2F2S7fkNcK7ijXgXLR%2FXm%2F1Xc1Mld%2FuNI6WhDCgzrvZBjqVAVxht5Jtvm8Eqn4HnM%2BjysHfZ9Q%2BX7sJcfqfeeVL1LRfBYczchOcA224IKu9JcsryHFI7cfcBUdxLsvdFBkq3KzRZP1ybmBublZMg2h5Mk4xuwSKL2ksl6MQLkyoWYO2hFApRIl84TQH%2BpJfSEfE27gSlD6pN6GVjTALowV3ycnkLG6Mk5hR%2FNOm1empObZEFelc5eoX&X-Amz-Signature=d49163e5803ad324881776f98ac6975aff4d916400e1dc4bb41e30e9840f099f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2ad253439fba1bd9&x-notion-source=api)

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
