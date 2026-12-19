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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664Q3O55DC%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBMaCXVzLXdlc3QtMiJIMEYCIQCmxa0yJXu4Z1U%2BUF6DVLgHx%2Bu0CJREy8RBqIg6rKV%2BrwIhAIOm%2FGlHUEF7TVyfxyaPp7l%2F%2FngW5NVahA4kVnpiSW%2FOKpcECNv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxEItVj5jXteXjk05Yq6wPD3TUhjjefgOC%2BPm3xM%2FePxHm1ql0AjirQJn6URSBQK6YvCZbkBd6poMyP5NnkhK82PS6RhUhDumvbyNH1bYLaQ939PnpLTnNY0%2BzkuFgoXKYGSY%2FSvqCDpT04avfarOn4Sq2aWDnsifIafei9is2PprvVYT5Pb6OLAIf9yCwnSd1p%2BHsvzzIMg8gmygX845ZCzrDxnPGNZbOljxJpf8jiMBBxYzXHDS6g3Z9bi3rZez3OWZOHLorvS%2FVBH2hhDvoKhP6QBMy4U1qGXGwk%2BYl4dU%2Fmu3luKNZWszVkUSVdVOB2TQ5Om7t3odWl7mXn8EetrkATdZdjY%2BClbDRbni0HWuxbAIvq8lG6Wd0ZbwsZ01WTRTgWgF9dOlRrNk5DSo691EdT7g5sC1LILd5PB7zpEW%2BuptlUOf3HCl6gPtVnJ5vEn4TBPRxLqrkNJ5FkU45BuZsby%2F73EcwnK3%2B1R76f%2FPmjP3tmaCDyiadmqmeeO16cI7urd1%2BHDWtM%2FhZjrZ3GjVkaNoLoOpB%2Bz6CI%2FKw6cHPYgozFHiwdtHrnMYyGplYbWByoUf1ke%2F0qlz4A2%2BHjY8eSfXTLiBfXOGzxhoUAZL2QSfpT0BWPVWch%2B9iRO1w6BAUmjQIvxmn%2FBdoSgNBFvFPo1tOR%2FmbDszCf2pfZBjqVAX92nkkFGnoVJpv1n5Cz8kifKZ3ooDjiBrc7sOrfEjtqJZ1KkJ%2BBqSrnyH%2FA1Jii2tJSrgkHeF%2FVgNyKjwDxSioMCPKjEm3mXbBjjec4iXiqKc2oQXygd4uzGi6Hf1Xo5wq2kHlsqfgOscTJlXYRMls9gVMojhsZAU7%2BnlxR0s3y%2BskhLowSOTU6s2wZq3iccVV1V2CY&X-Amz-Signature=a9ff9f9ff7c2481f7837018050ee2d49670444072de3dac53f22a13e6535d470&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0174efc7c4742e1e&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664Q3O55DC%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030039Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBMaCXVzLXdlc3QtMiJIMEYCIQCmxa0yJXu4Z1U%2BUF6DVLgHx%2Bu0CJREy8RBqIg6rKV%2BrwIhAIOm%2FGlHUEF7TVyfxyaPp7l%2F%2FngW5NVahA4kVnpiSW%2FOKpcECNv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxEItVj5jXteXjk05Yq6wPD3TUhjjefgOC%2BPm3xM%2FePxHm1ql0AjirQJn6URSBQK6YvCZbkBd6poMyP5NnkhK82PS6RhUhDumvbyNH1bYLaQ939PnpLTnNY0%2BzkuFgoXKYGSY%2FSvqCDpT04avfarOn4Sq2aWDnsifIafei9is2PprvVYT5Pb6OLAIf9yCwnSd1p%2BHsvzzIMg8gmygX845ZCzrDxnPGNZbOljxJpf8jiMBBxYzXHDS6g3Z9bi3rZez3OWZOHLorvS%2FVBH2hhDvoKhP6QBMy4U1qGXGwk%2BYl4dU%2Fmu3luKNZWszVkUSVdVOB2TQ5Om7t3odWl7mXn8EetrkATdZdjY%2BClbDRbni0HWuxbAIvq8lG6Wd0ZbwsZ01WTRTgWgF9dOlRrNk5DSo691EdT7g5sC1LILd5PB7zpEW%2BuptlUOf3HCl6gPtVnJ5vEn4TBPRxLqrkNJ5FkU45BuZsby%2F73EcwnK3%2B1R76f%2FPmjP3tmaCDyiadmqmeeO16cI7urd1%2BHDWtM%2FhZjrZ3GjVkaNoLoOpB%2Bz6CI%2FKw6cHPYgozFHiwdtHrnMYyGplYbWByoUf1ke%2F0qlz4A2%2BHjY8eSfXTLiBfXOGzxhoUAZL2QSfpT0BWPVWch%2B9iRO1w6BAUmjQIvxmn%2FBdoSgNBFvFPo1tOR%2FmbDszCf2pfZBjqVAX92nkkFGnoVJpv1n5Cz8kifKZ3ooDjiBrc7sOrfEjtqJZ1KkJ%2BBqSrnyH%2FA1Jii2tJSrgkHeF%2FVgNyKjwDxSioMCPKjEm3mXbBjjec4iXiqKc2oQXygd4uzGi6Hf1Xo5wq2kHlsqfgOscTJlXYRMls9gVMojhsZAU7%2BnlxR0s3y%2BskhLowSOTU6s2wZq3iccVV1V2CY&X-Amz-Signature=1cdf405345035b140cf6c4283634a98bc0fb8bca4d4cdf99a464f1772cd1b203&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=acc1a2b26bb354be&x-notion-source=api)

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
