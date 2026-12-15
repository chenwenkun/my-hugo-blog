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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662LRS3KRZ%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173243Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG19CRqMPqiLfUrZALRR9VAqU0ryvkkldjaUzJwp2B2UAiA5cLd52qlBtKgXXeDAWXDHbyyLaf%2FLt6NMXDTx%2FlUhciqIBAiI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM2hBBK6Ayf9ztIyYdKtwD2J1PhmvdgyvLG2VMHSmBJSJz0k3ur3V1gc3NaFDkI%2Fn18jVFQspQ2l1bMPJpdJOy2kAY3s1%2Ftg6IMCzIuSvt6KHymHqGWvltXvVgyFIz8bllmy%2FkTfH2MO2t6xgQIm1zOUjNxJ%2B2xz52kVh0GyznVvm1h3s%2B%2Ftoe4%2BIa5%2BwkmkCjseHUB1Sbse6qBkSh%2B%2Bu3tA5KD%2Bfiqlvm%2FNKvyqyvvkQSG9UjJerfUaHXcKQXTyLRPtAyH06q8WZ0Jd1tTiGR7nG7SIH4THDu%2BaTIAPsagOpfI2qXJAPp%2BDS7p4InsO3TXnKkEcwXX9NJc96RNlE%2BDmBH3A5dlCakxkSwP0nmowjHvoFP4qyQ%2FisKdoG7O%2FFxLmk5G5EGJDZyx9DXgq96BB85RH069GRdCdq3KrqiQ02cJQlwIEbw55%2FXUemFdu9GjWQUlhvKDRIkbJSb5ipxpjApfD9VkLl%2BS7jnqrJlI%2FBwaln4r6OXzDlH02eLGdAFI3c7Fr0hmF7wkF%2F0%2FGE4UgSO5z84ZK4EBfqlkz%2F9bYZkryRf1b9U0gW58weoRg39HxsjYbYyaWpA%2F5g2FnVzzjmk4hEfLrh5ppe5sG0MpiyOz%2FjTqH0v37ul4uOFfWjVkIh0Lho5PiMFkcYw28iF2QY6pgES4N2X%2FH9Q8vELHxEUs11yLIHog433gXw%2FM9ukvftSRhIzPpFHo3wSQlZ3IN3geKEwkcaIHyiPU2NuUCgmceAhDXJlqNkhbXvsw9DKpw4IwxkGJmpniqH2BLE%2BnBvq1sGsIft2yWJDFhIaX499%2BgvawNjKlzu9QyTcQ4ZWnoPW6lTXSUmnwnFKx9G%2BC8yeunH9OXzi82F7P7iKJEFmWggqSwZCZcWf&X-Amz-Signature=de22de489928ab8a4e35f84b18b1c801d24b03e50f7d5d90a0bd21ba7505ad34&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2c87c24f9fc86a0d&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662LRS3KRZ%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173243Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG19CRqMPqiLfUrZALRR9VAqU0ryvkkldjaUzJwp2B2UAiA5cLd52qlBtKgXXeDAWXDHbyyLaf%2FLt6NMXDTx%2FlUhciqIBAiI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM2hBBK6Ayf9ztIyYdKtwD2J1PhmvdgyvLG2VMHSmBJSJz0k3ur3V1gc3NaFDkI%2Fn18jVFQspQ2l1bMPJpdJOy2kAY3s1%2Ftg6IMCzIuSvt6KHymHqGWvltXvVgyFIz8bllmy%2FkTfH2MO2t6xgQIm1zOUjNxJ%2B2xz52kVh0GyznVvm1h3s%2B%2Ftoe4%2BIa5%2BwkmkCjseHUB1Sbse6qBkSh%2B%2Bu3tA5KD%2Bfiqlvm%2FNKvyqyvvkQSG9UjJerfUaHXcKQXTyLRPtAyH06q8WZ0Jd1tTiGR7nG7SIH4THDu%2BaTIAPsagOpfI2qXJAPp%2BDS7p4InsO3TXnKkEcwXX9NJc96RNlE%2BDmBH3A5dlCakxkSwP0nmowjHvoFP4qyQ%2FisKdoG7O%2FFxLmk5G5EGJDZyx9DXgq96BB85RH069GRdCdq3KrqiQ02cJQlwIEbw55%2FXUemFdu9GjWQUlhvKDRIkbJSb5ipxpjApfD9VkLl%2BS7jnqrJlI%2FBwaln4r6OXzDlH02eLGdAFI3c7Fr0hmF7wkF%2F0%2FGE4UgSO5z84ZK4EBfqlkz%2F9bYZkryRf1b9U0gW58weoRg39HxsjYbYyaWpA%2F5g2FnVzzjmk4hEfLrh5ppe5sG0MpiyOz%2FjTqH0v37ul4uOFfWjVkIh0Lho5PiMFkcYw28iF2QY6pgES4N2X%2FH9Q8vELHxEUs11yLIHog433gXw%2FM9ukvftSRhIzPpFHo3wSQlZ3IN3geKEwkcaIHyiPU2NuUCgmceAhDXJlqNkhbXvsw9DKpw4IwxkGJmpniqH2BLE%2BnBvq1sGsIft2yWJDFhIaX499%2BgvawNjKlzu9QyTcQ4ZWnoPW6lTXSUmnwnFKx9G%2BC8yeunH9OXzi82F7P7iKJEFmWggqSwZCZcWf&X-Amz-Signature=8bc57d91cd06341d2491b976b896bdfa9aec7c3de45da4978155eea46683fa92&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c3640a966b5627e9&x-notion-source=api)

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
