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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W5NN2VJR%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125448Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIAiFAQARISD0WpGyz9GQwfy%2F%2BqKLlrripYQK0IrogPVXAiEAoJ9eJa4sXWOEgCOiwKb9LeDhbjb2pWFLO37bvj56Wegq%2FwMIPBAAGgw2Mzc0MjMxODM4MDUiDHb%2B%2B%2FF8nozOmNngHyrcA4UcuVMvav2il8VJZ%2FKItLChnlJ9qvQsR%2FSIWU%2F52fXKuDUgXKt4ypJG7hhgQNWG8lxeiotF0n4SydoxXM1boGHvCEYsV9h0tzbABUhGY7I2UVFlUXGP0AJBqSZFDujLTe2gmX3C%2BJFr5SbHUv9NvNac%2B68KT4hciV5%2FoS0CPvclXxNzhBJ9RDpipuPHlVyCN2eXNuU1gN3IIhw242fAQY2yymRt5VVUUGDhQOHKcGV0GWpDw7vBCKu83Czh53A%2BMDt%2FCODrFbGlp%2BQSPa%2Fj%2BhMd2WT2w46E%2Bi5BdU0OuSAD3qki4D4ZF%2F7F%2FUXEdaxS85JnZFVUh%2FGs20ZxmcX67HOjd2rWlW7lb5TnCGxESiaZfEFUyhOh8HMT8kCRvfhJjL4kdpr8LzD8ftru9xMovPZPaEPkQqdKZUuhBtMbbs4YCojLKZXujWvZ9FOn2p%2FQDfgU8cTPHcOtMStmY1rPclaZ7hm8%2B5nCKDcLVqgr48KaRR90sxWHh1n7MXPmHNmK21f0B3asqCntMCC0TidarAJDMphhBYrB6c8Jnkvfj9O8x3gv8fMa0nAC%2FnVoF7bw%2Bvg4SkSfa8frFWd5NypY%2FIULebHukjGbQen92B7Tfor9wfvYcNtgizzW6ic0MPbm9NgGOqUBKrgl%2BfsYbm4N02YV2cLRNW7s6e73QLSSonXcG7YtE6%2B0X41tP9rZ9OC5rKvQkrL8tQp7i3V7ox7MEu%2F%2BczZfFlZw2tG4WsMO2yrSE94nXV3AdeyAgd7H9TBPiCTkz8UrOkTvAzzLOb0ND3XdR9zvEyJ5kuBS2B%2Fn0CflcWewNifRC%2FYs6Xig%2FR4MO37H%2BdExmzzHh05rjOyS7QvQm0idaTIXfb5G&X-Amz-Signature=11106c6771db9d1f91e0b33a443c0f692e6240d258d7a431887cac67e57cb1c8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f9380b4e61c3663b&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W5NN2VJR%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125448Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIAiFAQARISD0WpGyz9GQwfy%2F%2BqKLlrripYQK0IrogPVXAiEAoJ9eJa4sXWOEgCOiwKb9LeDhbjb2pWFLO37bvj56Wegq%2FwMIPBAAGgw2Mzc0MjMxODM4MDUiDHb%2B%2B%2FF8nozOmNngHyrcA4UcuVMvav2il8VJZ%2FKItLChnlJ9qvQsR%2FSIWU%2F52fXKuDUgXKt4ypJG7hhgQNWG8lxeiotF0n4SydoxXM1boGHvCEYsV9h0tzbABUhGY7I2UVFlUXGP0AJBqSZFDujLTe2gmX3C%2BJFr5SbHUv9NvNac%2B68KT4hciV5%2FoS0CPvclXxNzhBJ9RDpipuPHlVyCN2eXNuU1gN3IIhw242fAQY2yymRt5VVUUGDhQOHKcGV0GWpDw7vBCKu83Czh53A%2BMDt%2FCODrFbGlp%2BQSPa%2Fj%2BhMd2WT2w46E%2Bi5BdU0OuSAD3qki4D4ZF%2F7F%2FUXEdaxS85JnZFVUh%2FGs20ZxmcX67HOjd2rWlW7lb5TnCGxESiaZfEFUyhOh8HMT8kCRvfhJjL4kdpr8LzD8ftru9xMovPZPaEPkQqdKZUuhBtMbbs4YCojLKZXujWvZ9FOn2p%2FQDfgU8cTPHcOtMStmY1rPclaZ7hm8%2B5nCKDcLVqgr48KaRR90sxWHh1n7MXPmHNmK21f0B3asqCntMCC0TidarAJDMphhBYrB6c8Jnkvfj9O8x3gv8fMa0nAC%2FnVoF7bw%2Bvg4SkSfa8frFWd5NypY%2FIULebHukjGbQen92B7Tfor9wfvYcNtgizzW6ic0MPbm9NgGOqUBKrgl%2BfsYbm4N02YV2cLRNW7s6e73QLSSonXcG7YtE6%2B0X41tP9rZ9OC5rKvQkrL8tQp7i3V7ox7MEu%2F%2BczZfFlZw2tG4WsMO2yrSE94nXV3AdeyAgd7H9TBPiCTkz8UrOkTvAzzLOb0ND3XdR9zvEyJ5kuBS2B%2Fn0CflcWewNifRC%2FYs6Xig%2FR4MO37H%2BdExmzzHh05rjOyS7QvQm0idaTIXfb5G&X-Amz-Signature=a10cdef75066b8d4d4670973f3a96c23281a7566308a3669be5eb031d005a71b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=19ed95eddd603463&x-notion-source=api)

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
