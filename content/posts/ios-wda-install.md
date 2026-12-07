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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662TJP2EVE%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T175023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAEaCXVzLXdlc3QtMiJIMEYCIQCWg6sO2SAeuFWNHpduYu%2F0MsCEQSusODrDolWh3xUpOQIhAJnVecT00jqI8uhmnSF5Skl9jA%2BJk1R8DHYmmZUQrmnkKogECMn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzLR%2F4ySsOrBwnyIFsq3APJoiADjxMVgHXze9BXU1EXEVV%2FAji3YUgKMrhUfQw8E2Hs1rPO938UyhtkpK30uDAgC%2FnZQ8GfC9L5qKuFu1LaeoNkYPPFyRS%2F2%2Bz2P3kR%2F%2B%2Bs4WMzTyBoH0qrtbm%2B3vuS3nYlIEqKPkxdV6gcJorOqLGPUiYfsa8HB%2BHQodrwRt1%2BZgZKzNaOGcqXT6MKt7VwY78sd9fCu4TV5QS71L1MWM8WwXt3V%2FJrVwAj48lv8o8ty3DD0tSGSZLGnLAsNjR0CdC6iIZqblSKAi7o69NX3Pnwvfns7eSc3IS6v6xWC3CO%2FZqR4%2B82KseN7XS%2FZ0rwb2ffGR23GQ0OZKSzbO8q43M%2FMA6pRCBaO9ahX7gJd5owBY3%2BYCm751Ps0r0ycA0VJdmAZc41ordfXr8pwH4GNFkW%2F1FFlhZk433FSOQbRxu8fjN84M7NjVy0B7Yahs1Uauk3Ho5EjShilE0D5UbKackSISwSS2E8hYIRfS1eY8hYCJOGcIUu8HXTxJJJ2P49VD%2Ffw6iSC5R2s4n4%2BMgdrLmo3AIpVLmk3hEXrcOa7gx9duUz%2F5H20NRfO7mzJqjxrJw2iHxoy96FhIfm%2BiohW5TNpxD9kNTBw9x0p3eFuo%2Bn4mY%2BIhVoIDt%2B2jDAudvYBjqkAdGPx9fGpTmiTwsoRapW287bQG60cYW53bDhj6PygcCMqrBDiCPp0RN1PZyxVZjm8Ay9xxMubzRQxtboGt7uLGRXMeQVlv1p%2FeSBMGfx8Re%2BOuyHdl9xUlVN6zs%2F1u8Q1KQlYjXJJIZOZI%2FeEC0F7LdQUhk5BIjl%2B8oLhLluMK5bPg68n77%2B6bDbwerZziZaKCY99XB%2BNTsmuR1N4LJZ7p8MYJB3&X-Amz-Signature=6f0a56331277b4b22bd711b2e3df622e03d32e21fc2cef9bcb8307c656c1ce38&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662TJP2EVE%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T175023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAEaCXVzLXdlc3QtMiJIMEYCIQCWg6sO2SAeuFWNHpduYu%2F0MsCEQSusODrDolWh3xUpOQIhAJnVecT00jqI8uhmnSF5Skl9jA%2BJk1R8DHYmmZUQrmnkKogECMn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzLR%2F4ySsOrBwnyIFsq3APJoiADjxMVgHXze9BXU1EXEVV%2FAji3YUgKMrhUfQw8E2Hs1rPO938UyhtkpK30uDAgC%2FnZQ8GfC9L5qKuFu1LaeoNkYPPFyRS%2F2%2Bz2P3kR%2F%2B%2Bs4WMzTyBoH0qrtbm%2B3vuS3nYlIEqKPkxdV6gcJorOqLGPUiYfsa8HB%2BHQodrwRt1%2BZgZKzNaOGcqXT6MKt7VwY78sd9fCu4TV5QS71L1MWM8WwXt3V%2FJrVwAj48lv8o8ty3DD0tSGSZLGnLAsNjR0CdC6iIZqblSKAi7o69NX3Pnwvfns7eSc3IS6v6xWC3CO%2FZqR4%2B82KseN7XS%2FZ0rwb2ffGR23GQ0OZKSzbO8q43M%2FMA6pRCBaO9ahX7gJd5owBY3%2BYCm751Ps0r0ycA0VJdmAZc41ordfXr8pwH4GNFkW%2F1FFlhZk433FSOQbRxu8fjN84M7NjVy0B7Yahs1Uauk3Ho5EjShilE0D5UbKackSISwSS2E8hYIRfS1eY8hYCJOGcIUu8HXTxJJJ2P49VD%2Ffw6iSC5R2s4n4%2BMgdrLmo3AIpVLmk3hEXrcOa7gx9duUz%2F5H20NRfO7mzJqjxrJw2iHxoy96FhIfm%2BiohW5TNpxD9kNTBw9x0p3eFuo%2Bn4mY%2BIhVoIDt%2B2jDAudvYBjqkAdGPx9fGpTmiTwsoRapW287bQG60cYW53bDhj6PygcCMqrBDiCPp0RN1PZyxVZjm8Ay9xxMubzRQxtboGt7uLGRXMeQVlv1p%2FeSBMGfx8Re%2BOuyHdl9xUlVN6zs%2F1u8Q1KQlYjXJJIZOZI%2FeEC0F7LdQUhk5BIjl%2B8oLhLluMK5bPg68n77%2B6bDbwerZziZaKCY99XB%2BNTsmuR1N4LJZ7p8MYJB3&X-Amz-Signature=8f56615987401a1106370eff677e5bc95701d11852889115bfd16d97578eb5ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
