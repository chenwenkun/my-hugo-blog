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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VBFBNBGO%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T132151Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJIMEYCIQC%2FY4qVQvpeXKgKeAfjx5JjzbMQ3WMvXtFX%2BmqnpUOIQwIhAMH0UA5lpepe7sn5or%2BXOfXgUH9vFvqY8cs69TKzfTZXKpcECO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzVxU%2BU2bJZGaGZGroq6wM2F0k2V2rX1MW4whisf%2FCAUYLl%2FBR7ZhfEpWKyrti1Sz5b1hbXI6WtDaDYki%2By8feq4XeEc5s2aSBzeXG0HIsN6LMGaG5OZxbU9ll5oahI9rwGJAVC3VCQcNSJJnw3yuDOxV9RCTnrA2oRl%2BtcgKLRBMiYRtxoKoGDhRBlsUAhAydvZfM5iIifWQ1YzAgv3JMlSPWjQf45UBjlBlqjDXrSwlJwIkSDKZWTBJxwcUOcOcMQyRYHQmdyXRQy1fGSPM1wyMsgK66RPlqOzfO4wtIHX2kHr0WsODdP%2F1ANnD2SpUBzkmzWCR8JncodbJs1iF2WJUrwrFX%2F2KrIm2g1OBoQV36CfVJ3USzEMFVnUICalmpJjPtl95yQWPwHey8sK%2Fuuas7krqFWVK0IhNKW7cTqX%2BOmajOpcOQbiO0bAkw5N%2BHPfWtcmKIXWLEU%2F4kqdJrA5xqDJuWcI2kww0IMAppnzRu1aXqFI269Bmxn2RhyHRWYoMwmoQfR6yEAYvVb3M860EyeRhfkXdRDx2a%2Fqx7Nn1feG6qnW4X4e3724ggh0Qd2Cn%2FjrKLOcUQW1Ydvzw17c%2BV8xKz4rn2Eu%2FSJ%2B%2FC2AUgjekJpv6KLCX%2BJhVyJQR%2BTa756pYhngJlSOcNaElj%2FBJyaxzfzJBQq5TDQ39PZBjqVATbiUpuSjcnL1ZSg%2Bpx6dVZUtTHbX%2B%2FqQMYIuDPq08J%2B20G84Jt27AfMIwHJ7Sbf20svcZF7l%2BH9EBx2WYy4rUEzaszxts4ey051Qegrtnrsd0cQCSKbZKY6jxt2rxhVqLKxpfe%2B%2F4NGtDljAmaPO0mBv5vQhBYl8MGx%2F%2BlE7fUwTgtf44S7xCcHWsyHByQH1i1uxIGP&X-Amz-Signature=907fd1d3c8894aa0a3ea1c5eb3b27a00a97f6eaa73a7328435365b908176ead1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=dcad7dd86ee4b0a9&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VBFBNBGO%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T132151Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJIMEYCIQC%2FY4qVQvpeXKgKeAfjx5JjzbMQ3WMvXtFX%2BmqnpUOIQwIhAMH0UA5lpepe7sn5or%2BXOfXgUH9vFvqY8cs69TKzfTZXKpcECO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzVxU%2BU2bJZGaGZGroq6wM2F0k2V2rX1MW4whisf%2FCAUYLl%2FBR7ZhfEpWKyrti1Sz5b1hbXI6WtDaDYki%2By8feq4XeEc5s2aSBzeXG0HIsN6LMGaG5OZxbU9ll5oahI9rwGJAVC3VCQcNSJJnw3yuDOxV9RCTnrA2oRl%2BtcgKLRBMiYRtxoKoGDhRBlsUAhAydvZfM5iIifWQ1YzAgv3JMlSPWjQf45UBjlBlqjDXrSwlJwIkSDKZWTBJxwcUOcOcMQyRYHQmdyXRQy1fGSPM1wyMsgK66RPlqOzfO4wtIHX2kHr0WsODdP%2F1ANnD2SpUBzkmzWCR8JncodbJs1iF2WJUrwrFX%2F2KrIm2g1OBoQV36CfVJ3USzEMFVnUICalmpJjPtl95yQWPwHey8sK%2Fuuas7krqFWVK0IhNKW7cTqX%2BOmajOpcOQbiO0bAkw5N%2BHPfWtcmKIXWLEU%2F4kqdJrA5xqDJuWcI2kww0IMAppnzRu1aXqFI269Bmxn2RhyHRWYoMwmoQfR6yEAYvVb3M860EyeRhfkXdRDx2a%2Fqx7Nn1feG6qnW4X4e3724ggh0Qd2Cn%2FjrKLOcUQW1Ydvzw17c%2BV8xKz4rn2Eu%2FSJ%2B%2FC2AUgjekJpv6KLCX%2BJhVyJQR%2BTa756pYhngJlSOcNaElj%2FBJyaxzfzJBQq5TDQ39PZBjqVATbiUpuSjcnL1ZSg%2Bpx6dVZUtTHbX%2B%2FqQMYIuDPq08J%2B20G84Jt27AfMIwHJ7Sbf20svcZF7l%2BH9EBx2WYy4rUEzaszxts4ey051Qegrtnrsd0cQCSKbZKY6jxt2rxhVqLKxpfe%2B%2F4NGtDljAmaPO0mBv5vQhBYl8MGx%2F%2BlE7fUwTgtf44S7xCcHWsyHByQH1i1uxIGP&X-Amz-Signature=efac8427b8b61a53da4c08a7ce5e3e035879216c8445b780705086cea8cc4d1a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3d2004880a801f9f&x-notion-source=api)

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
