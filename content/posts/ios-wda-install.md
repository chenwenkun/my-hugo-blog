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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SUNTOBFK%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T050656Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDSELHV0uk3D12ytbBWuCBySZfag%2BjWBur31tYy8efFsgIhAJ2YAYEkqyMicvmczWvamp9%2By8Ry3X7NVyHQYyovy%2F99KogECI3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwIMH5TkiGt6Bgh1rAq3APK6TfDVADEApm48ognwPcLHKifNABZr%2BMdIcmCYNzX%2FgMzq4I0SGocBek8fww7l2s3aTYP08FK7Almja0Rh3rce5K9wouiaKsq%2BIf6jrGRdOyXZPFNPaxLV2QpOuSDxhneLWYnFxevsGPPvnST0WyMSkaU9z2E6HEiR6m1fkphCkPZeleKtwFu9LnOtn0tddlz8Cwzl5iV3LcP2WqdQQ4CYjBHKO5H%2BMuo2RmWERuET6Hv8KenRpyKAkG0ed%2FNdDnU2KLdCBslnS2INrt1AluMFp4DbAOk%2FVUZdBh%2FHhJnHrV0zGbBZyllFfW7r3GqhiB88D9azKhsb3C8YzRrCiiDyaNdbp2R%2FPZK4C5D0wvRgZhWDIMTCsJ7Hb%2B0zvL5fEMHt6FgpUfIUhjvhpNs2DdBhacrITxhbTh9wqAh4FUx9j2gD12LW6rXlcIpwsTrXBxUMGj8BuG2TZnArA9CJXekg0Km2ZDcj%2B6%2BYYNwqvhGjgtd6AgjcI5iNX1uBhUSWiNNamJvVsrUf7LXvq15ve76LacT7elEFiLRRHHzC8GXxfKoRfjAiN2Zvwvs64%2F6GCmjqeWnhyZXMDn%2Ff3%2BaE%2FAptPPiFpmOPde1%2FPdUHI4JoJ5N28rk94zKBMQxsTCbrs7YBjqkAVeIXGlXna97s1v48F4sPU5Ho74Cdqnz4Pr%2FNIQkot3W3wMATzPI487aJJJcAfaQNCb9NntdFOYyH6101aX8fNupmB1WlsYNmC3BkTM%2FS0g56GGd0xgjNQ%2FC8U9IkIB39D8tbsdPUowt0pW97L3x7MHSFQ3Za0kne%2BJy45qyc3nookz2%2FcDS8jHk7mi2ltqPxkGAYltJz4fKCk3uc9VRiHZ9cR5B&X-Amz-Signature=3c507ffa97d0907ece14ee3a9c6253ddc678de4f4e309272407d509bb9f405dd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SUNTOBFK%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T050656Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDSELHV0uk3D12ytbBWuCBySZfag%2BjWBur31tYy8efFsgIhAJ2YAYEkqyMicvmczWvamp9%2By8Ry3X7NVyHQYyovy%2F99KogECI3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwIMH5TkiGt6Bgh1rAq3APK6TfDVADEApm48ognwPcLHKifNABZr%2BMdIcmCYNzX%2FgMzq4I0SGocBek8fww7l2s3aTYP08FK7Almja0Rh3rce5K9wouiaKsq%2BIf6jrGRdOyXZPFNPaxLV2QpOuSDxhneLWYnFxevsGPPvnST0WyMSkaU9z2E6HEiR6m1fkphCkPZeleKtwFu9LnOtn0tddlz8Cwzl5iV3LcP2WqdQQ4CYjBHKO5H%2BMuo2RmWERuET6Hv8KenRpyKAkG0ed%2FNdDnU2KLdCBslnS2INrt1AluMFp4DbAOk%2FVUZdBh%2FHhJnHrV0zGbBZyllFfW7r3GqhiB88D9azKhsb3C8YzRrCiiDyaNdbp2R%2FPZK4C5D0wvRgZhWDIMTCsJ7Hb%2B0zvL5fEMHt6FgpUfIUhjvhpNs2DdBhacrITxhbTh9wqAh4FUx9j2gD12LW6rXlcIpwsTrXBxUMGj8BuG2TZnArA9CJXekg0Km2ZDcj%2B6%2BYYNwqvhGjgtd6AgjcI5iNX1uBhUSWiNNamJvVsrUf7LXvq15ve76LacT7elEFiLRRHHzC8GXxfKoRfjAiN2Zvwvs64%2F6GCmjqeWnhyZXMDn%2Ff3%2BaE%2FAptPPiFpmOPde1%2FPdUHI4JoJ5N28rk94zKBMQxsTCbrs7YBjqkAVeIXGlXna97s1v48F4sPU5Ho74Cdqnz4Pr%2FNIQkot3W3wMATzPI487aJJJcAfaQNCb9NntdFOYyH6101aX8fNupmB1WlsYNmC3BkTM%2FS0g56GGd0xgjNQ%2FC8U9IkIB39D8tbsdPUowt0pW97L3x7MHSFQ3Za0kne%2BJy45qyc3nookz2%2FcDS8jHk7mi2ltqPxkGAYltJz4fKCk3uc9VRiHZ9cR5B&X-Amz-Signature=f78a7a50c9b2f824ac274685a18e07c02e7ea8a26b9e0934a4dc12afb6879695&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
