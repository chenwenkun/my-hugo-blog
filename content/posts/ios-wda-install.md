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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666VUPSIDN%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043410Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIFkaAInBSc6HxqfBlAJSLvgGqaZ6%2FDGt%2FL3i7%2BzJKgO2AiEA5Jn3REOTOWqLc%2F8WJQjqP9S1WpmcHIYpmmcLjLK7GcAqjgQIFBAAGgw2Mzc0MjMxODM4MDUiDIbjUiZSndQFwk%2B0TSrrA1pnDz1RkM609E2j0Hh0XyUJUGRvGH04td7J9hnf0aR5ucVJaF3fDx54wLhIa5wONPvOpQIlHYfZtZNWo3hUmFuYJ7LkfzA3uxr9jLXUdE%2Fl1p3VNzFspothKdY1BP%2F0REA5FnSaqGSF9mbsT%2Bkh73X4ePuK%2FpKOsfMKuwnrnudqt7EwHWtCLlk6g3Udy%2FSEi3JOOiYNZ4pmvrQYuoBXlYTLBCsR6nYtr69G6PIMCr%2Fw6IFsCZ9QZb5%2FSfOs4cyst600XQnC6KkXbUUQfMX7G%2BOu%2Fb%2B4CM2c2WjGDLFGAZjg6afCgIFF4FjOhfuX0RgzBsrcXSB1XcpKFtqH7DgmlZafErbWBpcMPOAbkRVeQRlG%2BhBChR6B2cg6Kt3dRKnpjdqbVYpY6Yrj1%2Bzpjk%2BAAnwbmBenqY3O9B4fLSwoh%2F9kRc7lERvay3Adyiu%2Bf8Lv4lypr9xq2d4kTk0YaxNctY%2FQ2rnGUJeE%2FNpG2nDRMK10bVrVHlh61N8zyzmsQuhUPyPwh4lpDByV9BI2AqNqz6zZWyg2knfCGm0xDBVS00UgSIsIqm3QmiDWBHfbUMco9t60twYqbRIimV7t9a%2FdMMUiLjRQP0%2Ft5IkQSHCF%2BJ1Pr5sTyOORMdXY2Am3EZTQKhaAmWbQi4Ooy7UkMI283NkGOpYBBmyt9F7k8Lzzi0BwQBCmE2qlqWTN7fqGwe6RkFKJtUepS4XOl0OVuV%2FzqrptBFR4p4Ip9M1XZ94XXYwQqqqB3V7T3o0IneM8SvK8CzXPLvA%2BtnzXkYBzVT1iazwG0VC4CYwXyd1ec8mctgGIJhGn8rGz7kTxgRDeC540%2FW5hQQr6mdHeWWWmSguSlmvTdor909urieWg&X-Amz-Signature=a4d9fec2cfe0a0b2aa8f23c2dff26a1d6fa53d99f379d2c6e1f3542ebfe81a9e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f49f64100ed48956&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666VUPSIDN%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043410Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIFkaAInBSc6HxqfBlAJSLvgGqaZ6%2FDGt%2FL3i7%2BzJKgO2AiEA5Jn3REOTOWqLc%2F8WJQjqP9S1WpmcHIYpmmcLjLK7GcAqjgQIFBAAGgw2Mzc0MjMxODM4MDUiDIbjUiZSndQFwk%2B0TSrrA1pnDz1RkM609E2j0Hh0XyUJUGRvGH04td7J9hnf0aR5ucVJaF3fDx54wLhIa5wONPvOpQIlHYfZtZNWo3hUmFuYJ7LkfzA3uxr9jLXUdE%2Fl1p3VNzFspothKdY1BP%2F0REA5FnSaqGSF9mbsT%2Bkh73X4ePuK%2FpKOsfMKuwnrnudqt7EwHWtCLlk6g3Udy%2FSEi3JOOiYNZ4pmvrQYuoBXlYTLBCsR6nYtr69G6PIMCr%2Fw6IFsCZ9QZb5%2FSfOs4cyst600XQnC6KkXbUUQfMX7G%2BOu%2Fb%2B4CM2c2WjGDLFGAZjg6afCgIFF4FjOhfuX0RgzBsrcXSB1XcpKFtqH7DgmlZafErbWBpcMPOAbkRVeQRlG%2BhBChR6B2cg6Kt3dRKnpjdqbVYpY6Yrj1%2Bzpjk%2BAAnwbmBenqY3O9B4fLSwoh%2F9kRc7lERvay3Adyiu%2Bf8Lv4lypr9xq2d4kTk0YaxNctY%2FQ2rnGUJeE%2FNpG2nDRMK10bVrVHlh61N8zyzmsQuhUPyPwh4lpDByV9BI2AqNqz6zZWyg2knfCGm0xDBVS00UgSIsIqm3QmiDWBHfbUMco9t60twYqbRIimV7t9a%2FdMMUiLjRQP0%2Ft5IkQSHCF%2BJ1Pr5sTyOORMdXY2Am3EZTQKhaAmWbQi4Ooy7UkMI283NkGOpYBBmyt9F7k8Lzzi0BwQBCmE2qlqWTN7fqGwe6RkFKJtUepS4XOl0OVuV%2FzqrptBFR4p4Ip9M1XZ94XXYwQqqqB3V7T3o0IneM8SvK8CzXPLvA%2BtnzXkYBzVT1iazwG0VC4CYwXyd1ec8mctgGIJhGn8rGz7kTxgRDeC540%2FW5hQQr6mdHeWWWmSguSlmvTdor909urieWg&X-Amz-Signature=33ab8b4c9bd1f4882dca6c19618e0a094d849c4169fe6f3b569a6352e62bd6c6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0a8ff2da0fcb93a5&x-notion-source=api)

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
