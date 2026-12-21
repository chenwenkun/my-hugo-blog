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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665YWNGORM%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T235354Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJIMEYCIQDQO6rvtkV2VuLxQuXJRtLPee%2FeOz1DNembK6iyPTbzwAIhAKneULDYrqZumOQGaFL5aMR5Jot77z%2BSEsQ4Afssn%2BTXKo4ECCAQABoMNjM3NDIzMTgzODA1Igwq6W28LsZql4TZIOQq6wN9oVmpzBDxuL3cnB1RNnS%2FGsE%2Bi%2Fh63gAU3Z86HogGh5uwf2fuv160%2FJgfv0pdE%2FH%2FXbfZIs5IGNBQgPpgQaDBpQFZhQomxCijRb6RU0cOHm5mAJdUZBo2zbIxQY0AG%2BocKufvFJOvG22lSAUIovRwyB0Mb3bGoVxRRUYwDVkFl%2FavUA6YFmS%2BSk4dxzYkPniz0gSWp%2FQ7WMNqO43wcPM1KwgMrrNSxVhpmQfnOtfUOFbMdi5q5RYN3kDTk7GzDBYRgdtOLWV85VkGnhLIWt6d8W3TJkCTrS8Ygz6QYRaUH%2Fbi90%2FkfS43wLwWBgFYegagTA44fUxxzPV1RpRLdrYoDGB2WwQA7c3%2FU4KTvyR7O2xFRZNGlBrpO1TzYeOYZCcfdTXE3zl3SSWcUrXhkdkNUdIO57oY7ByV%2BjJYkZt7NF9D6kQzVObcYLvllIpd2AdpxkFui6eqXhykFrH68xFRehV0ihyAXSc4ECezfrWQTDe4hiGDVp%2BzCpsV8niKHEoYDNccB5OIaE8WQ%2F4V60q%2FL%2FQgolG1BEVlMoSxwJp6cvusgj4X80iKT4ObKMte5yjTGnCG44TnKKjMDqd6ViBYy4c2nuUMauwynAlK%2Fc4dEurDy7qfQN0lAOzH6c5Suu5bAif4YegR4zGnvzDv5abZBjqVAbdYMM29%2Bejp%2FoDz7PhGIdcN0wgeoNPuMho5jTs%2BWEzR0JztGaOv7GazMA4F7vrOp%2BN2BKQdHBF3VJxaH5FfjI2KNWo2ZF8puVFvNA3JqgLKrnXDL4bhZ9KKoMa5Eg9ZWCHFsL%2B0JbC7uzZtXdBYRE2Q3m3NzBT3vyi4xxhHAcIzYStVeJq0uvWULs79ydUuQahZgB4K&X-Amz-Signature=7357704747b168b8bcef3cd552a0418377e8d8d6d2276e8542216b394301436c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3803d9b9240e07a4&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665YWNGORM%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T235354Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFcaCXVzLXdlc3QtMiJIMEYCIQDQO6rvtkV2VuLxQuXJRtLPee%2FeOz1DNembK6iyPTbzwAIhAKneULDYrqZumOQGaFL5aMR5Jot77z%2BSEsQ4Afssn%2BTXKo4ECCAQABoMNjM3NDIzMTgzODA1Igwq6W28LsZql4TZIOQq6wN9oVmpzBDxuL3cnB1RNnS%2FGsE%2Bi%2Fh63gAU3Z86HogGh5uwf2fuv160%2FJgfv0pdE%2FH%2FXbfZIs5IGNBQgPpgQaDBpQFZhQomxCijRb6RU0cOHm5mAJdUZBo2zbIxQY0AG%2BocKufvFJOvG22lSAUIovRwyB0Mb3bGoVxRRUYwDVkFl%2FavUA6YFmS%2BSk4dxzYkPniz0gSWp%2FQ7WMNqO43wcPM1KwgMrrNSxVhpmQfnOtfUOFbMdi5q5RYN3kDTk7GzDBYRgdtOLWV85VkGnhLIWt6d8W3TJkCTrS8Ygz6QYRaUH%2Fbi90%2FkfS43wLwWBgFYegagTA44fUxxzPV1RpRLdrYoDGB2WwQA7c3%2FU4KTvyR7O2xFRZNGlBrpO1TzYeOYZCcfdTXE3zl3SSWcUrXhkdkNUdIO57oY7ByV%2BjJYkZt7NF9D6kQzVObcYLvllIpd2AdpxkFui6eqXhykFrH68xFRehV0ihyAXSc4ECezfrWQTDe4hiGDVp%2BzCpsV8niKHEoYDNccB5OIaE8WQ%2F4V60q%2FL%2FQgolG1BEVlMoSxwJp6cvusgj4X80iKT4ObKMte5yjTGnCG44TnKKjMDqd6ViBYy4c2nuUMauwynAlK%2Fc4dEurDy7qfQN0lAOzH6c5Suu5bAif4YegR4zGnvzDv5abZBjqVAbdYMM29%2Bejp%2FoDz7PhGIdcN0wgeoNPuMho5jTs%2BWEzR0JztGaOv7GazMA4F7vrOp%2BN2BKQdHBF3VJxaH5FfjI2KNWo2ZF8puVFvNA3JqgLKrnXDL4bhZ9KKoMa5Eg9ZWCHFsL%2B0JbC7uzZtXdBYRE2Q3m3NzBT3vyi4xxhHAcIzYStVeJq0uvWULs79ydUuQahZgB4K&X-Amz-Signature=1f5801139980109adca7dd9702cf4e7cc5fc725d5605ed539fd84766f0c62db5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=39869de52f4b0a8c&x-notion-source=api)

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
