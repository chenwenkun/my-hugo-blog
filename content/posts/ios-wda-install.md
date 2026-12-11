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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663CY4KOQK%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T051750Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJIMEYCIQDg9gxe7Iq29tPIhnnCm2VrZcqjkRzMm9RMCJB6hBE6bAIhAJXIJk5oxKuSq35KNTPnzPTCqbbrzqZ2m1yAj7qog0azKv8DCBkQABoMNjM3NDIzMTgzODA1IgzdBKEXCgLPXkya3i8q3AMJInW%2B2H3QVSUUMolxZ5LNBKIBQBSFfD5exfXfBHu84GagNVqyZ7PdS2qIbhpHVa08QvVZ7nDrA1Ovdy5uT%2FxLOvAFyesai3cWSvVwz7ptTDuGzbOPq%2BGDljh1%2Fg7Xis2pYT71xZoHFHS0r3t5F5A4he6JKjaxc0Af%2FE1dawnhICxEyTBgaa1h%2FiMnC9wYEX55Vfo3hqMC8ovxEip410T9xNbg3ABxvyvj0WppcS2SJ3D1J8owDlOPLVoHzPqhgvtkZagjKn%2FAoMCHCdhqjWFAv%2B7ysO4B3qKCuwM35GMNCK3ycz5cGeZHk%2BFC09xTGVMXErJCc3zsijPCSv%2FJSlXYPYMOFZKp61ngk5nC%2Bb6FwfJVNH8yx%2FyKE4JRsFUi4r%2Fz58P1dNNdU2PfY495ghUqxsycz9H%2BGdGdb1SNKY6SOy3c20tittnzpv%2BjQpJF3cHUDr9wYb3acZslnqEZ%2F%2Foiij%2BaiC5Gn5rFwgexnJamjV5EbeP4kx130ZboQ%2FQwXbykFdeTGddqqsCN2eFuCJNKl9qDYe%2B9aUs6mgNqTa9FXkaAi%2FshCd1PebmNbQlKuhdIdlrCkdpCZ00%2BClo0GZcn3QEUqOI42P3zaitw193WFXumdUI7JOVOzG88QjDdlu3YBjqkAeYA0F69tv4Sic15HzX50yV84Wp5fMwj0b3e%2BMDHoUHxpk3tVdLBgFZHsaI2sFooBnxOZoZltYwq62CymwS4yMSfrTOcgKNMdCbYAHn5A8wwLJK%2BxVmj0wbfSqQcJaiea07hDVDUSEOWMTBG%2B31%2F0j9Dr5feqVm%2Bs0kO6aBCw9di9cG%2BvUw2ck5f6gYev9EKUBLm4vaZ4oRZT6Q8W9ZgAaL1V8zw&X-Amz-Signature=62a61d5955cc1c10e7468c958192b065801ba71ef0af03fb467d410ce6681a28&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663CY4KOQK%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T051750Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFEaCXVzLXdlc3QtMiJIMEYCIQDg9gxe7Iq29tPIhnnCm2VrZcqjkRzMm9RMCJB6hBE6bAIhAJXIJk5oxKuSq35KNTPnzPTCqbbrzqZ2m1yAj7qog0azKv8DCBkQABoMNjM3NDIzMTgzODA1IgzdBKEXCgLPXkya3i8q3AMJInW%2B2H3QVSUUMolxZ5LNBKIBQBSFfD5exfXfBHu84GagNVqyZ7PdS2qIbhpHVa08QvVZ7nDrA1Ovdy5uT%2FxLOvAFyesai3cWSvVwz7ptTDuGzbOPq%2BGDljh1%2Fg7Xis2pYT71xZoHFHS0r3t5F5A4he6JKjaxc0Af%2FE1dawnhICxEyTBgaa1h%2FiMnC9wYEX55Vfo3hqMC8ovxEip410T9xNbg3ABxvyvj0WppcS2SJ3D1J8owDlOPLVoHzPqhgvtkZagjKn%2FAoMCHCdhqjWFAv%2B7ysO4B3qKCuwM35GMNCK3ycz5cGeZHk%2BFC09xTGVMXErJCc3zsijPCSv%2FJSlXYPYMOFZKp61ngk5nC%2Bb6FwfJVNH8yx%2FyKE4JRsFUi4r%2Fz58P1dNNdU2PfY495ghUqxsycz9H%2BGdGdb1SNKY6SOy3c20tittnzpv%2BjQpJF3cHUDr9wYb3acZslnqEZ%2F%2Foiij%2BaiC5Gn5rFwgexnJamjV5EbeP4kx130ZboQ%2FQwXbykFdeTGddqqsCN2eFuCJNKl9qDYe%2B9aUs6mgNqTa9FXkaAi%2FshCd1PebmNbQlKuhdIdlrCkdpCZ00%2BClo0GZcn3QEUqOI42P3zaitw193WFXumdUI7JOVOzG88QjDdlu3YBjqkAeYA0F69tv4Sic15HzX50yV84Wp5fMwj0b3e%2BMDHoUHxpk3tVdLBgFZHsaI2sFooBnxOZoZltYwq62CymwS4yMSfrTOcgKNMdCbYAHn5A8wwLJK%2BxVmj0wbfSqQcJaiea07hDVDUSEOWMTBG%2B31%2F0j9Dr5feqVm%2Bs0kO6aBCw9di9cG%2BvUw2ck5f6gYev9EKUBLm4vaZ4oRZT6Q8W9ZgAaL1V8zw&X-Amz-Signature=2fd3e37d5a71feeba7f0bb44c22418b6b6ea0a1b52130c554168400018f4f94b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
