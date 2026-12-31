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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666FWL6JWU%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T133844Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQDvZQkbtm%2Bra1kL8JFVKeeBCSH%2BqUkUl3rhBXsaoW6zjAIhAMdJ3DrqCwRK%2F3dMfYje4yTw4EsuaQzOZrqCqCB9377NKo4ECAMQABoMNjM3NDIzMTgzODA1Igzh03Esh2fhht9bBvsq6wOaL4aTV5R6tYTd0S%2FscE87MZq3Y1PsB1hf%2FOGa2aQzHBafRd9eDLgt03vEri1IJimF45xW3aDLGuA3kxzl2h8b7VPSxsyynX9VOyPcwiPuM9LG9ZB5caKg2ba5TI8BBN%2FeHrZ%2F580pUF97jZAtVIlc84MFNssn1A54fJ1gAZYewdA7tA%2FibK7hKfBBQwXxkeHAz%2Bl%2FRWPyVbG62Jg41PlAhURPAEkzUszYrvV2apWBbnEZ4%2Fw7E2DJD5ooi%2BXIZaKfflBbDphOCTb%2FomJH2m4KOmwxt%2F5ehJtP4EAPGGdbsY714mYNA6vlFBo9CTKmqw3gOvm2My6kc3Znhh9tvNguyjPdTYL5iBS4%2FMfqNAo2rwvrYeTd%2F%2F%2Bi0RFt1yF5wuxkvPw49PbNV4fl9xMOUo%2FfGeIrVb1DrDHK8g6HTyZWFUxcF8kit4xRQ%2FJGyPLJDSlV6%2FoHKENuwDmp3Q6MZwyjuCLmkZPVGJ5Aecf76ofc8B%2FxAJP5h3WVr4yimT4k8Cro2coJirSBv9tImGNCMh5gB%2BtvYcjtXfnZWI3eeqFabQiPmW1JbVmyhESAJiOI9xpKyKfHc14ZOuACCs%2Fw2zVUT6kyRTEW4ki3NsWYBAFSxMcMq5tcSRpQsRdBhPmb8r1vl3JGgfiKGJmJejCW6djZBjqVAZud1iq%2FaAN%2FiYu21uua%2FO8Rnqq3%2B549qLHjmKljrbjMaf%2Fzx%2F617WlK8KULzLG1rRSo4hytoAP09JAseQFnIE8%2B%2FlX8CHa8%2FTPhrBrYJgfpGF9ClOOQNd5Fo13I%2FYOSj16cB7oPOedAeiV7ynx7lRdmAB6wVy2IECyHOkxpaxOQIMwuDEMeSzEAPuM7nkYmboqMSv%2FL&X-Amz-Signature=fa08a47ca6df5b556347ebb29760c5e7969394e7ac8ff7d3de6010022d3dfe8b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=90f047f4d093d742&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666FWL6JWU%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T133844Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQDvZQkbtm%2Bra1kL8JFVKeeBCSH%2BqUkUl3rhBXsaoW6zjAIhAMdJ3DrqCwRK%2F3dMfYje4yTw4EsuaQzOZrqCqCB9377NKo4ECAMQABoMNjM3NDIzMTgzODA1Igzh03Esh2fhht9bBvsq6wOaL4aTV5R6tYTd0S%2FscE87MZq3Y1PsB1hf%2FOGa2aQzHBafRd9eDLgt03vEri1IJimF45xW3aDLGuA3kxzl2h8b7VPSxsyynX9VOyPcwiPuM9LG9ZB5caKg2ba5TI8BBN%2FeHrZ%2F580pUF97jZAtVIlc84MFNssn1A54fJ1gAZYewdA7tA%2FibK7hKfBBQwXxkeHAz%2Bl%2FRWPyVbG62Jg41PlAhURPAEkzUszYrvV2apWBbnEZ4%2Fw7E2DJD5ooi%2BXIZaKfflBbDphOCTb%2FomJH2m4KOmwxt%2F5ehJtP4EAPGGdbsY714mYNA6vlFBo9CTKmqw3gOvm2My6kc3Znhh9tvNguyjPdTYL5iBS4%2FMfqNAo2rwvrYeTd%2F%2F%2Bi0RFt1yF5wuxkvPw49PbNV4fl9xMOUo%2FfGeIrVb1DrDHK8g6HTyZWFUxcF8kit4xRQ%2FJGyPLJDSlV6%2FoHKENuwDmp3Q6MZwyjuCLmkZPVGJ5Aecf76ofc8B%2FxAJP5h3WVr4yimT4k8Cro2coJirSBv9tImGNCMh5gB%2BtvYcjtXfnZWI3eeqFabQiPmW1JbVmyhESAJiOI9xpKyKfHc14ZOuACCs%2Fw2zVUT6kyRTEW4ki3NsWYBAFSxMcMq5tcSRpQsRdBhPmb8r1vl3JGgfiKGJmJejCW6djZBjqVAZud1iq%2FaAN%2FiYu21uua%2FO8Rnqq3%2B549qLHjmKljrbjMaf%2Fzx%2F617WlK8KULzLG1rRSo4hytoAP09JAseQFnIE8%2B%2FlX8CHa8%2FTPhrBrYJgfpGF9ClOOQNd5Fo13I%2FYOSj16cB7oPOedAeiV7ynx7lRdmAB6wVy2IECyHOkxpaxOQIMwuDEMeSzEAPuM7nkYmboqMSv%2FL&X-Amz-Signature=a81ac145594455fb0516caf442d89b436498a93cefef65e21d13354bc49b1b15&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4a0bdbc006dad40a&x-notion-source=api)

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
