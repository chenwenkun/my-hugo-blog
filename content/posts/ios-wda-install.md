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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ULVJ5XGA%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T140424Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDBGYFQw2vLA7qiOosYGF%2B9ZGDuWSKs7lIhlB0Q4%2BuyUAIgdp4FFNGJZgM5HvOZsxImvSqC5n8H1fynB2jQq%2B7qrBMq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDFonYCAy0rjXiEUK5yrcAxid%2BjolH8IMyGJHH23m4nK3Z%2BBjhgPd2q5A2r0tcdktAJmv05sRcBHI1RBklT3JAQrGXb4aGyP5Xb0TtO%2F2YiB8uW8cGh3sTF0rXhe1YoP1ke68ZvzgcE4CpWlDRfj3dn46PeakeWZHmwnKykf7uIzz194NI4ok0Q7b2Z%2F1Z7JX07JDgQaMarOnsS%2FZz%2BoEBpTKBH4g7hy0EaEB846NlkCpg1HEb8tZR%2Bmh73jfvGF3Bgcow2sXNNX08zwA6NjszZdzigPve2ZsOvFi5FCql2Wx6UU9fndSQSauPj7wP4z%2BNHr1jxfAXjYYVKDHNuSlM1mkKgI3OUsM0CvhJ9hycdyIKiGYsj%2FeuqhwBrgjM4gN%2FjA9l2enB%2FtwU9VS48JMZ5U1nKDQT2i3kWxeh0W%2FRvD%2BmEyqO3Q55Lya8Yzav27U%2FjPsPyhA%2BHRqzKVwT3JfFt6MhfJqwRtTF2gY856CLe1%2F5WgTsP62cYt%2F6hOQ07flDSvANeMEPgIUMbR3ui7FMM2bZyCbv2JcbbtSUxuF5sa7lprzJgd3dvKutBurDQRB%2FlPN1lV994QyZfUje6XvYBSGyG6PdUkI3%2B%2FABCEqxlsoOMmo2vT9YijQkl%2FBlbqo2STt53nU3pKR5w2mMOPWxdgGOqUBC7fzJErhj6A9WyXxgzB%2F2h9hHwWxleuLEi1XOkxpaWrucCaCCRYOUfQIN%2Bhk0QotgkhTT0hR7vMFVK6qxSTFRGxr8DI1t266OVkcmxDQH58qYi%2By7reG1Q9%2FogVu6KyZHOWAYSZ7GyEimXFgDLxHwmuN%2BSZeRgYLQr%2BZ1pl3yVmh0j%2Fo%2FXsNpV0X3Lulf6T6DhIAbuAMhdUTbCIVQ%2BtFP0NZ%2F8Nj&X-Amz-Signature=d01be9802a3fe1223d170287dc57749640fb6280fd25d72b482cae9cc7ee1edd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ULVJ5XGA%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T140424Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDBGYFQw2vLA7qiOosYGF%2B9ZGDuWSKs7lIhlB0Q4%2BuyUAIgdp4FFNGJZgM5HvOZsxImvSqC5n8H1fynB2jQq%2B7qrBMq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDFonYCAy0rjXiEUK5yrcAxid%2BjolH8IMyGJHH23m4nK3Z%2BBjhgPd2q5A2r0tcdktAJmv05sRcBHI1RBklT3JAQrGXb4aGyP5Xb0TtO%2F2YiB8uW8cGh3sTF0rXhe1YoP1ke68ZvzgcE4CpWlDRfj3dn46PeakeWZHmwnKykf7uIzz194NI4ok0Q7b2Z%2F1Z7JX07JDgQaMarOnsS%2FZz%2BoEBpTKBH4g7hy0EaEB846NlkCpg1HEb8tZR%2Bmh73jfvGF3Bgcow2sXNNX08zwA6NjszZdzigPve2ZsOvFi5FCql2Wx6UU9fndSQSauPj7wP4z%2BNHr1jxfAXjYYVKDHNuSlM1mkKgI3OUsM0CvhJ9hycdyIKiGYsj%2FeuqhwBrgjM4gN%2FjA9l2enB%2FtwU9VS48JMZ5U1nKDQT2i3kWxeh0W%2FRvD%2BmEyqO3Q55Lya8Yzav27U%2FjPsPyhA%2BHRqzKVwT3JfFt6MhfJqwRtTF2gY856CLe1%2F5WgTsP62cYt%2F6hOQ07flDSvANeMEPgIUMbR3ui7FMM2bZyCbv2JcbbtSUxuF5sa7lprzJgd3dvKutBurDQRB%2FlPN1lV994QyZfUje6XvYBSGyG6PdUkI3%2B%2FABCEqxlsoOMmo2vT9YijQkl%2FBlbqo2STt53nU3pKR5w2mMOPWxdgGOqUBC7fzJErhj6A9WyXxgzB%2F2h9hHwWxleuLEi1XOkxpaWrucCaCCRYOUfQIN%2Bhk0QotgkhTT0hR7vMFVK6qxSTFRGxr8DI1t266OVkcmxDQH58qYi%2By7reG1Q9%2FogVu6KyZHOWAYSZ7GyEimXFgDLxHwmuN%2BSZeRgYLQr%2BZ1pl3yVmh0j%2Fo%2FXsNpV0X3Lulf6T6DhIAbuAMhdUTbCIVQ%2BtFP0NZ%2F8Nj&X-Amz-Signature=27c67729c5d0b4151b229d7002f4f475497e4f28108a6731bd4ff3535b413bc6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
