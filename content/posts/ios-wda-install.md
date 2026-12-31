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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666GNVFUMW%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T225556Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEYaCXVzLXdlc3QtMiJGMEQCIQCR2c4%2Flah379hs%2FL%2FGjXB5JkniQHKgMTEc2TvKRyErdwIfeZovlpXEyPo2gxfF0tyRC1gIUHDO2Pal3cUuFBB6nyqOBAgPEAAaDDYzNzQyMzE4MzgwNSIMGPDZHYhSPIFX1Wv1KusDYd36lrQurAXnf9id6%2FF2vfw93ZHZBpRHFrNUpbJcPU7iGFSfFHD91UJshq85UB6K%2BLRJtokbtNh8WSxrhVDVWSRAQrE9%2FJsNhAqwlzHmyLnPudCaqrgf6qq%2BFBcrAgAhnVJ40okcPaVXxge5sdbdIAg3%2FLf4k1BkwVYEGh0mrg9UkPsMvl6ExiXDN3J0%2Blr64003QOE%2FKftu3437p0D6Wxsr%2BMvPAmbOcemDYuFn4s1Pr6eVvQ7fDmDDyam1EdqRbget9G9urHxUrtRk9z5sk%2BQEaRcEKXOJYMdsYu9MHMbN8V3okZBt2PK4lvn0nlvT0SUrazdn8dFKLcpQeeSGN1MVDo5ywgbOyHRw%2FqaSxz5YNgs2cPcl4Nw1f39RGdqvujJw2DNgYxtvl9euBQ4S%2FhYmkF%2B4Se0%2FpxbmxdWL9r4A3XQLfa8XhmTVA680k383YNaot8MrsMvnb1DDI7dDLUuq1mJfMU6gpCM%2FD%2FoZu5IiPKBKyp83zu4D7ZNOizwmlMJsmhew%2Fy1nkdTvHeSQJ3t5Qn4MVkKmt6dDsY7nIhbuAsm%2FrGdabQTgPoQqI4ayOzdMxB8esdeW2PpmwPJv7ttchnOkeK%2FOHmhi3%2BmMVBNEPxnA5dl%2FWuwVNXvzBzONdmOsYLhI5jDu68EwyJ3b2QY6lwHxPsCT3nQ8CISFhlJwjq0xwIkGyHIsSFFeheyD1nblfzpwZlV9M%2FzEOKDisiiePYo3hzGwmU0gm5PEu7gmmFJP8o8AJcNotpB%2BYEsjwMAWQj%2B%2BLD1hJWfRr2IymK6gdp7TVSn38w90yBNxmyrLg76qYND63mYuX3%2FJkvRHPGVEsRkxjsvGpLY0z5C4lF00y2kpJi9Ylxu7&X-Amz-Signature=58edde846b7f5b057267975ce7eebc455efbfb5b5a8963d4df04a804462b29ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=40fe253222f13076&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666GNVFUMW%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T225556Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEYaCXVzLXdlc3QtMiJGMEQCIQCR2c4%2Flah379hs%2FL%2FGjXB5JkniQHKgMTEc2TvKRyErdwIfeZovlpXEyPo2gxfF0tyRC1gIUHDO2Pal3cUuFBB6nyqOBAgPEAAaDDYzNzQyMzE4MzgwNSIMGPDZHYhSPIFX1Wv1KusDYd36lrQurAXnf9id6%2FF2vfw93ZHZBpRHFrNUpbJcPU7iGFSfFHD91UJshq85UB6K%2BLRJtokbtNh8WSxrhVDVWSRAQrE9%2FJsNhAqwlzHmyLnPudCaqrgf6qq%2BFBcrAgAhnVJ40okcPaVXxge5sdbdIAg3%2FLf4k1BkwVYEGh0mrg9UkPsMvl6ExiXDN3J0%2Blr64003QOE%2FKftu3437p0D6Wxsr%2BMvPAmbOcemDYuFn4s1Pr6eVvQ7fDmDDyam1EdqRbget9G9urHxUrtRk9z5sk%2BQEaRcEKXOJYMdsYu9MHMbN8V3okZBt2PK4lvn0nlvT0SUrazdn8dFKLcpQeeSGN1MVDo5ywgbOyHRw%2FqaSxz5YNgs2cPcl4Nw1f39RGdqvujJw2DNgYxtvl9euBQ4S%2FhYmkF%2B4Se0%2FpxbmxdWL9r4A3XQLfa8XhmTVA680k383YNaot8MrsMvnb1DDI7dDLUuq1mJfMU6gpCM%2FD%2FoZu5IiPKBKyp83zu4D7ZNOizwmlMJsmhew%2Fy1nkdTvHeSQJ3t5Qn4MVkKmt6dDsY7nIhbuAsm%2FrGdabQTgPoQqI4ayOzdMxB8esdeW2PpmwPJv7ttchnOkeK%2FOHmhi3%2BmMVBNEPxnA5dl%2FWuwVNXvzBzONdmOsYLhI5jDu68EwyJ3b2QY6lwHxPsCT3nQ8CISFhlJwjq0xwIkGyHIsSFFeheyD1nblfzpwZlV9M%2FzEOKDisiiePYo3hzGwmU0gm5PEu7gmmFJP8o8AJcNotpB%2BYEsjwMAWQj%2B%2BLD1hJWfRr2IymK6gdp7TVSn38w90yBNxmyrLg76qYND63mYuX3%2FJkvRHPGVEsRkxjsvGpLY0z5C4lF00y2kpJi9Ylxu7&X-Amz-Signature=de06926f3bc09c765eb70fc38cf9bc82bfa4eb280dda9751457f44dc0270b021&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c2e4b8a0666ab627&x-notion-source=api)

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
