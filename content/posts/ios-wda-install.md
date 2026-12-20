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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RWNRRDWH%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024627Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJHMEUCIQCo9tNm3SqHSa9GnCdM1jwuFpT10GfOtAFJ6QJ90aQ1EAIgQOtv3ShqeVUa%2F%2B8Wv2q%2BiP5DnU%2FPvQn%2FOjsN75xvew0qlwQI8v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDC6IEOhUfJPhdN763yrrA1%2BWuf986tpMle5DRY5R3DqPuknK%2FzUL9LyJ9SZBngd0YM1Ec9zYTaGDgKW%2FH8QCa86chlN0RUrfhmFEG0Ln9Ekg3%2FvYTcf2eadEozMg%2FxFT%2BrB70iBoN0ZZLJnIv7f0NH%2BRSqRDBkFJJRyJpNM2hHgVwpsZCtzYiSiErYtzm6LkKhNE%2Bhw%2B1eFiVY6g8lsmT0k5XwOd21tuJXTG3vcwFZUvE3zAThWc%2BjCaF4Ft2gBnel8OZOsUd%2BcKp6ftUs11CWJl%2BitKqVyr4Vz%2FzsQnnp2ycL8BrsfPdyZX053N1T%2BQLEvVeOFByC9JiSRx3kBNJfzVS9eD6SVZae40XEKahYAzov9xNqOoK36z%2FD%2FTkML2epcUUuhmW8QdXo%2FQRCvuCt2PG%2FvW%2Bagb9dk58n5veION6KOslS5x9ylDyteZSIuVdqQ3pVRRXhnGH79r1fqxJRvmBKU7EhgX6j6%2F7VBKPskmxkaTm3%2BJue7%2FV%2F%2Bte5WSlJdutKmqREci%2FZZiQly2Q5eluYigUfxCECOoRkRdPwXSI0TZ4PDT3zHOU%2BUrV9%2BUb0QypYISe78IswycnXPBVZh7sH0BEBQc6xgNzP3b97Xmo%2F8%2FZXXbVRV7qKCIs9CMpJNeEZS2jwhOzqZ%2FX4Vw%2BWq%2F%2BacXcmFpsD3RMLrcnNkGOpYBJelBEbFn8zdZji4xEeXPRTBvStEcMLld6wmCOtAq0O9zrC2Dv%2BAeur4qcGyH9Bfz0rMqfWZ2dwhxXVHIoMEHL9PgFetGKBd20fZiDsBuMOnyHirO3Rv2PZk%2F8sQhw6FR5ifJRt6PxFpbu0A0uxkOpfakeZJURy6ha36nxLuMRQ%2FOE9lTY%2BUkNmRGron8Ng%2Fe2cO2xtHS&X-Amz-Signature=fe833ec9ffe6b0786d6adcdf78cd2e4f4da8e5c5cf52f64b2da6aaad0d9e8bba&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c40c0f0724f554bc&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RWNRRDWH%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024627Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJHMEUCIQCo9tNm3SqHSa9GnCdM1jwuFpT10GfOtAFJ6QJ90aQ1EAIgQOtv3ShqeVUa%2F%2B8Wv2q%2BiP5DnU%2FPvQn%2FOjsN75xvew0qlwQI8v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDC6IEOhUfJPhdN763yrrA1%2BWuf986tpMle5DRY5R3DqPuknK%2FzUL9LyJ9SZBngd0YM1Ec9zYTaGDgKW%2FH8QCa86chlN0RUrfhmFEG0Ln9Ekg3%2FvYTcf2eadEozMg%2FxFT%2BrB70iBoN0ZZLJnIv7f0NH%2BRSqRDBkFJJRyJpNM2hHgVwpsZCtzYiSiErYtzm6LkKhNE%2Bhw%2B1eFiVY6g8lsmT0k5XwOd21tuJXTG3vcwFZUvE3zAThWc%2BjCaF4Ft2gBnel8OZOsUd%2BcKp6ftUs11CWJl%2BitKqVyr4Vz%2FzsQnnp2ycL8BrsfPdyZX053N1T%2BQLEvVeOFByC9JiSRx3kBNJfzVS9eD6SVZae40XEKahYAzov9xNqOoK36z%2FD%2FTkML2epcUUuhmW8QdXo%2FQRCvuCt2PG%2FvW%2Bagb9dk58n5veION6KOslS5x9ylDyteZSIuVdqQ3pVRRXhnGH79r1fqxJRvmBKU7EhgX6j6%2F7VBKPskmxkaTm3%2BJue7%2FV%2F%2Bte5WSlJdutKmqREci%2FZZiQly2Q5eluYigUfxCECOoRkRdPwXSI0TZ4PDT3zHOU%2BUrV9%2BUb0QypYISe78IswycnXPBVZh7sH0BEBQc6xgNzP3b97Xmo%2F8%2FZXXbVRV7qKCIs9CMpJNeEZS2jwhOzqZ%2FX4Vw%2BWq%2F%2BacXcmFpsD3RMLrcnNkGOpYBJelBEbFn8zdZji4xEeXPRTBvStEcMLld6wmCOtAq0O9zrC2Dv%2BAeur4qcGyH9Bfz0rMqfWZ2dwhxXVHIoMEHL9PgFetGKBd20fZiDsBuMOnyHirO3Rv2PZk%2F8sQhw6FR5ifJRt6PxFpbu0A0uxkOpfakeZJURy6ha36nxLuMRQ%2FOE9lTY%2BUkNmRGron8Ng%2Fe2cO2xtHS&X-Amz-Signature=64e646da8fbe7e86e697ef0183f4140fe8b724d36616d21d0acf325b5a283ea9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5bcf7f2ca30dbf53&x-notion-source=api)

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
