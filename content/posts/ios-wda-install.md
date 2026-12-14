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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TK25YVPD%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T235045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCVcMMylQDejBQj9Qhvg3jIGCyMboZ07QjJJp6FcMssTQIgHmM13yOM2EgCa7zQfdIdyfrRVqwhRHYQrx4Tp0NSeDkq%2FwMIdxAAGgw2Mzc0MjMxODM4MDUiDHDyj7Qc7LYWP9nEkyrcA2OdhiziUdMuBFEv5FmqGOtAqIbAXOmTgChTyfc0t8WegiOVNIsGBXVF4zsoH435wc7oi7NxL10zTIvh%2FzEN3A4gwEQ21LAux4wdZ9d7%2FvcskYV2O2dRwoNwI%2Bjc1rOpxDpmkaHqELhsB%2BfzEGbn7TtEhaIg6uk%2FzLT7Kuida9Rx8PeRtIpxbVYBQ1ONqI4hutbSACs8C6N4Pw05JBe5%2Br8mlzbBg6ZLBidTFGGNnpKQWF2d%2BtPC9ETy4Ho2TctV8vlA%2FyTHN3idjxu%2BHnpb%2BMvYOGYNH8twcY2Cwy6ug5IBPZcDVOGP5WB5UoJuuxdCJTT8M0t4QJossFQZtjB5O8F1ogueX81Ku7FeiXDjjTYN1j5om4JbIhpD6Efqr7MvDQJHODNjjpYykx30PgBKZmQq%2B0x7aEHCJRqfK%2Bkgnpx1rPCFoem8iFZvnFwRA0OZQCsl%2Ftteye%2Bz4l%2FEj0LExdBeruNz1SFxexJj%2BCtdfXJ5V9J8zvamJtl9vLg3Mm%2Br3xVKA7UtMAK8wkXZAebCZH9lxucfHcHjlJqGxoq0wZxJ18JEtSDQr8sXjP2PEJiOs4NjEvG6GPSuGZK%2FHdP2DzfdxIPPoZZR20desjQqZcfFgWZ9vYHLMj4xXPdmMIjagdkGOqUBP3iaS4XjJQ6hCqmRAkA9xPJbHTrqI19nVeeQNXDsDibPM0s7JWMTBtsBhAjsl6cU3zhFlfbYh91r51ZJiKoDbtd6oVJz8t3Ig3aRy40G8u1L8uBXuj9dXs%2FuGI7EGaWbrSqJU5XVGIs2XJthuSwxeKQ3Ypi2qzZRKPDaMUpU04yfdoTnoYNV0Xe7vx70VpQHu7yJDYTp0Dgrt0MbRn%2FiVkX18qoq&X-Amz-Signature=1dfe5e692f3d67c860ad9211f4d2136a24fa1db1b957a2d6daf6d8cb2b8434ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=596a8d66ade319e3&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TK25YVPD%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T235045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCVcMMylQDejBQj9Qhvg3jIGCyMboZ07QjJJp6FcMssTQIgHmM13yOM2EgCa7zQfdIdyfrRVqwhRHYQrx4Tp0NSeDkq%2FwMIdxAAGgw2Mzc0MjMxODM4MDUiDHDyj7Qc7LYWP9nEkyrcA2OdhiziUdMuBFEv5FmqGOtAqIbAXOmTgChTyfc0t8WegiOVNIsGBXVF4zsoH435wc7oi7NxL10zTIvh%2FzEN3A4gwEQ21LAux4wdZ9d7%2FvcskYV2O2dRwoNwI%2Bjc1rOpxDpmkaHqELhsB%2BfzEGbn7TtEhaIg6uk%2FzLT7Kuida9Rx8PeRtIpxbVYBQ1ONqI4hutbSACs8C6N4Pw05JBe5%2Br8mlzbBg6ZLBidTFGGNnpKQWF2d%2BtPC9ETy4Ho2TctV8vlA%2FyTHN3idjxu%2BHnpb%2BMvYOGYNH8twcY2Cwy6ug5IBPZcDVOGP5WB5UoJuuxdCJTT8M0t4QJossFQZtjB5O8F1ogueX81Ku7FeiXDjjTYN1j5om4JbIhpD6Efqr7MvDQJHODNjjpYykx30PgBKZmQq%2B0x7aEHCJRqfK%2Bkgnpx1rPCFoem8iFZvnFwRA0OZQCsl%2Ftteye%2Bz4l%2FEj0LExdBeruNz1SFxexJj%2BCtdfXJ5V9J8zvamJtl9vLg3Mm%2Br3xVKA7UtMAK8wkXZAebCZH9lxucfHcHjlJqGxoq0wZxJ18JEtSDQr8sXjP2PEJiOs4NjEvG6GPSuGZK%2FHdP2DzfdxIPPoZZR20desjQqZcfFgWZ9vYHLMj4xXPdmMIjagdkGOqUBP3iaS4XjJQ6hCqmRAkA9xPJbHTrqI19nVeeQNXDsDibPM0s7JWMTBtsBhAjsl6cU3zhFlfbYh91r51ZJiKoDbtd6oVJz8t3Ig3aRy40G8u1L8uBXuj9dXs%2FuGI7EGaWbrSqJU5XVGIs2XJthuSwxeKQ3Ypi2qzZRKPDaMUpU04yfdoTnoYNV0Xe7vx70VpQHu7yJDYTp0Dgrt0MbRn%2FiVkX18qoq&X-Amz-Signature=e90ded8650732b9233b0ad369d72e9e6ff89e20bc2012f28be19b0866ef90366&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0d1e58e15cb1ffad&x-notion-source=api)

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
