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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666KML3LP7%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T200242Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDY3E3KABn8bPsWrhMoyq07w9KRtSH0actXSxzkxz5q5AIgZr2JcoSfG6HHSYqKbbbibmuLlYvAYzsnUjtQJXqFofEqiAQIg%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDM27toV4MeOLbl%2FvYSrcAxKWbU2tls7LaAofttij25di%2BQ7PBUUNB5qWcGMclc%2BVgu6opJJ6metQJYWAhs45NMdOO5GL5yMT18xmleUcL8HrsTLhkVEXSmRXkm%2BGyyIHOpNBlosW1uOArQEqthNvA33DDsStC%2FPhZLT2fHUO0HtY4zAgExwp%2BFUOlx6ImA2MB%2BemcQl1sCPArpAEovsX1%2Fo0cI9yjj%2BOGIlXrVxgaDbNvdG3G1vlJjP8WOp4DxM3ocCTEjPIMusA8hTyA1%2FOhUkw%2F55%2F%2BmHB9jUQJtgEGuttKJFcBzz%2Bf4rdIWJe7y8vIGpBydWHUakREZLqXKczLVADM%2F9SZsg%2FqKwfuaSh3R%2B2oYAWBuhVLAlL3X%2BBr60q%2F%2BDW%2Ft51801NYT1YJ%2FmaufemJTHeZRc9UsrQcWmXeEVwFwrQ35T%2B1r3h7EVSNW%2FXSs65EhqDkReI1BNvJ4Kak1STVhvv%2FTBr9Ylg1TRLll1KX2O3Vav%2FdA68bKYkn7gcKsNYMfpi2mjOsH788RiEx1zVW9p4OWBe5ttd6hv0vfxaLwg3IfWZG38hQQe1rOCqO%2B59B8VVr%2BOg%2BHMrLoTINcuEoYkZFYzG77%2BCkxVUKf5x7qWikqQB%2F%2FLzcmO0zbjMNlrFQB932Insuo4iMKeMzNgGOqUBy7W6zTDXKd7qxgn8Be4Zy1WpUyZWwAPL3wudDkjbP0xL%2Fbl4N78s93tr6MTJWn1CmOotZUzw5D4SZZMonXnFD9zyIcONyKAYdKd0YPx6DYIoig3LhQtb2%2FYTISUcHFRPWDfpps1UjvEnr%2BtW8ixFI0bHxZhvfixFUA%2Fn6DJCmf7uSro5kVrnJ3Yqd11%2B5xN4FYEdoIflgpk57L3hS9EpzjoqxA25&X-Amz-Signature=49bb84083b898d19ae7cd4feebf42c89527cf51fae7ee56569a23d6276eac024&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666KML3LP7%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T200242Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDY3E3KABn8bPsWrhMoyq07w9KRtSH0actXSxzkxz5q5AIgZr2JcoSfG6HHSYqKbbbibmuLlYvAYzsnUjtQJXqFofEqiAQIg%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDM27toV4MeOLbl%2FvYSrcAxKWbU2tls7LaAofttij25di%2BQ7PBUUNB5qWcGMclc%2BVgu6opJJ6metQJYWAhs45NMdOO5GL5yMT18xmleUcL8HrsTLhkVEXSmRXkm%2BGyyIHOpNBlosW1uOArQEqthNvA33DDsStC%2FPhZLT2fHUO0HtY4zAgExwp%2BFUOlx6ImA2MB%2BemcQl1sCPArpAEovsX1%2Fo0cI9yjj%2BOGIlXrVxgaDbNvdG3G1vlJjP8WOp4DxM3ocCTEjPIMusA8hTyA1%2FOhUkw%2F55%2F%2BmHB9jUQJtgEGuttKJFcBzz%2Bf4rdIWJe7y8vIGpBydWHUakREZLqXKczLVADM%2F9SZsg%2FqKwfuaSh3R%2B2oYAWBuhVLAlL3X%2BBr60q%2F%2BDW%2Ft51801NYT1YJ%2FmaufemJTHeZRc9UsrQcWmXeEVwFwrQ35T%2B1r3h7EVSNW%2FXSs65EhqDkReI1BNvJ4Kak1STVhvv%2FTBr9Ylg1TRLll1KX2O3Vav%2FdA68bKYkn7gcKsNYMfpi2mjOsH788RiEx1zVW9p4OWBe5ttd6hv0vfxaLwg3IfWZG38hQQe1rOCqO%2B59B8VVr%2BOg%2BHMrLoTINcuEoYkZFYzG77%2BCkxVUKf5x7qWikqQB%2F%2FLzcmO0zbjMNlrFQB932Insuo4iMKeMzNgGOqUBy7W6zTDXKd7qxgn8Be4Zy1WpUyZWwAPL3wudDkjbP0xL%2Fbl4N78s93tr6MTJWn1CmOotZUzw5D4SZZMonXnFD9zyIcONyKAYdKd0YPx6DYIoig3LhQtb2%2FYTISUcHFRPWDfpps1UjvEnr%2BtW8ixFI0bHxZhvfixFUA%2Fn6DJCmf7uSro5kVrnJ3Yqd11%2B5xN4FYEdoIflgpk57L3hS9EpzjoqxA25&X-Amz-Signature=93983143bca60e261dce26dff7d06b97f80a3c4fb613379364ee73421e92659d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
