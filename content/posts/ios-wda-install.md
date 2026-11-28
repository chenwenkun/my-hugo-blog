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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJNZAF4I%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T144310Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJHMEUCIHI22BGFT585NkFB2Rk8WNb3c3sZTeEuttwfIF8ebGYEAiEAsvOdapi9GS56B6p3%2BTs%2BSfzFmaDhxo8AxatWldXy00MqiAQI7v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDC5e%2FRMAnGdhTWgr0yrcA7IgDUF%2FYCgjXdi5wnxzEJcjJSncI%2BlDvngQRl0ghSk1Gb1Y7G9d%2BsTgDa1Z181nVR5z1iFoXHmtRBVadvjU%2B0oTGQvP0tfvxlp%2FyLohabL4xkm6Q9SJh3F6ZkgKUsFe1Fliyn7Hm5UEIMAArayMcgDvTADz9Qv9LpKiKUFrFQmLcDNlIIe%2B8KM60TzR0vQU6SpyRxANARee4Fe20PxEwajh0V13rezwKGti2qhUkKqQJH4yPOl%2BUw9M6d2Ch8KdebODBA1stVF%2Bemrsl5bPRBI6sQ4td%2FX0xnxtYWMPt7w4Hv7AYfJ37o%2F%2FXNXoGZ3JKp%2FuwDvP0ZrnwkuIjJ0VFab47zdy0BgEWInoM1ebNQzZt09ziZfHCG9YG%2B9fcJzhdVeLeacvdGjb4dRyHZevYjhOUx2d1XlosWx4XGsiTlByUIrs8nPvTDkoKbzOBB3skd3bGqtFzSEWnlIl%2BUNwk7BrO5sCbkqcbI0xWcHKtevtqgpc6hagMV6ZVjuNCMsJrnOuy085Mmzx%2B%2BMsTfupYNLqxsOF%2BOnbbQVOKrb05tpdisSA8JQflrZhDkGgWFMF8jpOprENFV%2BF2YBOqP9%2FsO2OnQEl7ZHCTxX5Y7Nll834r099m2aKwAhWt2uWMN%2Bnq9gGOqUBUlHSaMgWcch8NnkHu%2FbkHg7zc3JVNy6U9VmKlCXdIOGg5MeclgLpiSVLDzdqJ0ql6NCIiVcmkk8BzaDW27hgbIwYQiRogeNsSh%2FVmxqHVG2Kk4rBiDtnBCvP%2FEvCGk6tlq%2F9VsqQnPB%2Fu80u%2B6AaBqIC%2F%2FPDYdoCh1Cr%2B0aRt0CJH%2F%2F%2F83KlbTF5Tjz3j5DP9BseWqpTtmRZT62yAX4cFwWYqIm7&X-Amz-Signature=0708f20fba5179f88fe38531dd2c1317f04041463f843d1bae966cea123b891d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJNZAF4I%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T144310Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJHMEUCIHI22BGFT585NkFB2Rk8WNb3c3sZTeEuttwfIF8ebGYEAiEAsvOdapi9GS56B6p3%2BTs%2BSfzFmaDhxo8AxatWldXy00MqiAQI7v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDC5e%2FRMAnGdhTWgr0yrcA7IgDUF%2FYCgjXdi5wnxzEJcjJSncI%2BlDvngQRl0ghSk1Gb1Y7G9d%2BsTgDa1Z181nVR5z1iFoXHmtRBVadvjU%2B0oTGQvP0tfvxlp%2FyLohabL4xkm6Q9SJh3F6ZkgKUsFe1Fliyn7Hm5UEIMAArayMcgDvTADz9Qv9LpKiKUFrFQmLcDNlIIe%2B8KM60TzR0vQU6SpyRxANARee4Fe20PxEwajh0V13rezwKGti2qhUkKqQJH4yPOl%2BUw9M6d2Ch8KdebODBA1stVF%2Bemrsl5bPRBI6sQ4td%2FX0xnxtYWMPt7w4Hv7AYfJ37o%2F%2FXNXoGZ3JKp%2FuwDvP0ZrnwkuIjJ0VFab47zdy0BgEWInoM1ebNQzZt09ziZfHCG9YG%2B9fcJzhdVeLeacvdGjb4dRyHZevYjhOUx2d1XlosWx4XGsiTlByUIrs8nPvTDkoKbzOBB3skd3bGqtFzSEWnlIl%2BUNwk7BrO5sCbkqcbI0xWcHKtevtqgpc6hagMV6ZVjuNCMsJrnOuy085Mmzx%2B%2BMsTfupYNLqxsOF%2BOnbbQVOKrb05tpdisSA8JQflrZhDkGgWFMF8jpOprENFV%2BF2YBOqP9%2FsO2OnQEl7ZHCTxX5Y7Nll834r099m2aKwAhWt2uWMN%2Bnq9gGOqUBUlHSaMgWcch8NnkHu%2FbkHg7zc3JVNy6U9VmKlCXdIOGg5MeclgLpiSVLDzdqJ0ql6NCIiVcmkk8BzaDW27hgbIwYQiRogeNsSh%2FVmxqHVG2Kk4rBiDtnBCvP%2FEvCGk6tlq%2F9VsqQnPB%2Fu80u%2B6AaBqIC%2F%2FPDYdoCh1Cr%2B0aRt0CJH%2F%2F%2F83KlbTF5Tjz3j5DP9BseWqpTtmRZT62yAX4cFwWYqIm7&X-Amz-Signature=9d6f972a732d61e4d211b41e94ad49a58c8a727f0e9e764791710c4b8e65de51&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
