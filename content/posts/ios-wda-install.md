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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466U4AFC2P4%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T233533Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCOX1dD83DtHh%2Fc0%2F4e%2BcO5hpZ%2FEDCBkRkkS2FmtK4ZigIhANcSgTX7BQGh1c%2Bq1ipPmuVZleN0EH%2BL128bAsO8i9bWKogECKH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzIgcwdEuxhQdS9n8Mq3AMPMY6b9l9caKy0%2BWICUfPrmSlMpyVqfoUhsE%2FfxlsACol3RyhWg%2FDT3IBDUi85h88LL3xDJbjqxUX8JBsOKHAl9vSvm4YXjReij0mVW4snC4tNCjauBK%2FckyjrBAqk7pUTPL4r06bunGLLEGAxDV0jeEvuZOaX%2Bx2or0psWkIhJa2DDmHIk1CA%2BFk7t1DEFIBG6LURs14R4L8I3OJaOcO71KWPrC2wONysljTD5oIaibVKTSWbn6%2B1%2Bl8lgcp1rdXRR9ob2tFYiYQXTrCCnAJMVr%2BbwLjzAiBfNbw5iVmWwGrkt5FJXyq3nfnpNZETE%2F0vICU%2FrVwzZJfPP1n5eEXlOXz59fTkynM5s74t2r3GFg%2BxSrz54xEojLuMDw9%2BXhcJn2XgRe1siKpnz%2FJCErib7BvACbjHXO7pVYZ61enJYpSoJd63VlRWsqTHudE%2By%2BqvD8qIZYBzWlJa5QwVI96UncEbbDlh%2FUlSMxRXDLVw1ahB2CAsRRLCNRy3HkLAmj2ek32wVkjVdUugZoNUwBs045UWJI5hlZ0LQGlnP4kQ8eGpAsMzpGQ%2B%2FLYMk%2FFGuLPtM6leh9EhQMIujZAEz4BNxO7MovA%2BM7nX2395QsOEnZ24rJkddPgTxH%2B6QjCDvdLYBjqkAZehhqKotmLqWVHKaUDZMKkGMe%2FTWJYM6E1eIy%2FB3zN204t7haftpLZKofzQZ%2B9mLm3xv9NWHWN%2FHySWh0utbriGVpMmcESMHpnnDq%2FUPu%2FNOQRlhrn2zwfh3m9yHIhoNUrZis0Kd3AIimvo6XOVkbwBYHxpquUo%2F9ctRn4Lk%2Bp23kSgNkBrLmsdH8rjTuzSgLq%2BcD58mnrOQ9h87jTX4hQEDBeQ&X-Amz-Signature=0b64b6a973b21df8d2afb63b9d938e4b2f9beda7f52c8daebced8480a6641723&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466U4AFC2P4%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T233533Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCOX1dD83DtHh%2Fc0%2F4e%2BcO5hpZ%2FEDCBkRkkS2FmtK4ZigIhANcSgTX7BQGh1c%2Bq1ipPmuVZleN0EH%2BL128bAsO8i9bWKogECKH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzIgcwdEuxhQdS9n8Mq3AMPMY6b9l9caKy0%2BWICUfPrmSlMpyVqfoUhsE%2FfxlsACol3RyhWg%2FDT3IBDUi85h88LL3xDJbjqxUX8JBsOKHAl9vSvm4YXjReij0mVW4snC4tNCjauBK%2FckyjrBAqk7pUTPL4r06bunGLLEGAxDV0jeEvuZOaX%2Bx2or0psWkIhJa2DDmHIk1CA%2BFk7t1DEFIBG6LURs14R4L8I3OJaOcO71KWPrC2wONysljTD5oIaibVKTSWbn6%2B1%2Bl8lgcp1rdXRR9ob2tFYiYQXTrCCnAJMVr%2BbwLjzAiBfNbw5iVmWwGrkt5FJXyq3nfnpNZETE%2F0vICU%2FrVwzZJfPP1n5eEXlOXz59fTkynM5s74t2r3GFg%2BxSrz54xEojLuMDw9%2BXhcJn2XgRe1siKpnz%2FJCErib7BvACbjHXO7pVYZ61enJYpSoJd63VlRWsqTHudE%2By%2BqvD8qIZYBzWlJa5QwVI96UncEbbDlh%2FUlSMxRXDLVw1ahB2CAsRRLCNRy3HkLAmj2ek32wVkjVdUugZoNUwBs045UWJI5hlZ0LQGlnP4kQ8eGpAsMzpGQ%2B%2FLYMk%2FFGuLPtM6leh9EhQMIujZAEz4BNxO7MovA%2BM7nX2395QsOEnZ24rJkddPgTxH%2B6QjCDvdLYBjqkAZehhqKotmLqWVHKaUDZMKkGMe%2FTWJYM6E1eIy%2FB3zN204t7haftpLZKofzQZ%2B9mLm3xv9NWHWN%2FHySWh0utbriGVpMmcESMHpnnDq%2FUPu%2FNOQRlhrn2zwfh3m9yHIhoNUrZis0Kd3AIimvo6XOVkbwBYHxpquUo%2F9ctRn4Lk%2Bp23kSgNkBrLmsdH8rjTuzSgLq%2BcD58mnrOQ9h87jTX4hQEDBeQ&X-Amz-Signature=9c1f6fe3cdc3972b3b2cae69ee48adfe5a26f9893989d1d508cec32751c0173d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
