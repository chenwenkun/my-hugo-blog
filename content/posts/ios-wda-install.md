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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46653NVZWRR%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T121908Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEsZ4RmKTPBbADLoq%2BMyKSx75AZFdYXAk8TGI2f7wo13AiEA4bIm0G%2FysCrSMng0INT7ZfrvokbL3hvpjBs5FEd%2BCq4qlwQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJc%2FuJkmNbhsU4KhmSrrA9BazekoSAe%2FeAk66WhJlLvzjLfpmGMk%2FjOPl%2FjqGlDNAeNDjUb5rVBDEvkhOPd7QZmKgVc876zvjJcMImNedAPoyaLsdsv8gmahlRveDKhz6sCQYyn%2Ff40krQAxrmyHC8t5NeI3EFbEm%2F3WavXx8t8uYHLg%2Ftx%2F2vJFzX%2FZ5qff2U5Zfis39hNfeOpzqLQE%2F%2BXNYTMLdvVQK2rpD3aqPKhk1KQLhhIfSUsaMBs7QaVuihqabI9kTE%2BOGQIhrAbRQXQk5%2FkruRSbdngNXxNm0C069htottJpfpo51bajFZkWl2HafG5uoz%2FHSdTjtN5ogZ7jhk3W5GWNGSHSyVDfqoDRfjBrik9Yfn41pMaLcy6L2PUuzOx965Wg%2Fpuf4Y%2BMvuOwh7fp3%2BCzjlFTr0S7Dx18hmyZvTmy0aljtS0Zm06ldwdt%2B1%2BLLczmY51s6AVpjdz2RA5s6OZyP%2BGSci4Zt0YJuzHl90kzVD%2Bk%2FGl3ZgBhlLJVLWA8pEofowp1hWBUA%2Bit1ThJBfO01AIY%2BkwqLqNSMapIWMMdEBJLobXo3I0boDYw2RqiZ4gGAqqHzbkmPNe2h%2BHV5VfZg6ajhiS20VGIyeBMXmfu%2BaYu%2F3XFUfu5KM7HYdNVbyo8fRLyuvDJccq0FoLD7VSobxvxMMmqw9kGOpYBOlI9YEA%2F77Ari69YHrkr6rBkwOkhg2w%2BnAaB%2BAe7NWVJjvIFmeLQhpdnSOlz1BU4XxU5ujkso6itCpF1Tjg5657epkSdp7NyU7lUBFz7oFFPvH66R0f8mVUYT3L2OKOivaa6ueCfVLY3h6T4r7sQfnMGzNQOxuHTvjP2CxOhVRivjde712dBDhmxShiGlj0BZFeZkFMm&X-Amz-Signature=a8f9b3bee8cd78ddddc63860126f964ccbb14ee40e36fd717a970b6a0fcd8528&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=95ad7933e3c95536&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46653NVZWRR%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T121908Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEsZ4RmKTPBbADLoq%2BMyKSx75AZFdYXAk8TGI2f7wo13AiEA4bIm0G%2FysCrSMng0INT7ZfrvokbL3hvpjBs5FEd%2BCq4qlwQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJc%2FuJkmNbhsU4KhmSrrA9BazekoSAe%2FeAk66WhJlLvzjLfpmGMk%2FjOPl%2FjqGlDNAeNDjUb5rVBDEvkhOPd7QZmKgVc876zvjJcMImNedAPoyaLsdsv8gmahlRveDKhz6sCQYyn%2Ff40krQAxrmyHC8t5NeI3EFbEm%2F3WavXx8t8uYHLg%2Ftx%2F2vJFzX%2FZ5qff2U5Zfis39hNfeOpzqLQE%2F%2BXNYTMLdvVQK2rpD3aqPKhk1KQLhhIfSUsaMBs7QaVuihqabI9kTE%2BOGQIhrAbRQXQk5%2FkruRSbdngNXxNm0C069htottJpfpo51bajFZkWl2HafG5uoz%2FHSdTjtN5ogZ7jhk3W5GWNGSHSyVDfqoDRfjBrik9Yfn41pMaLcy6L2PUuzOx965Wg%2Fpuf4Y%2BMvuOwh7fp3%2BCzjlFTr0S7Dx18hmyZvTmy0aljtS0Zm06ldwdt%2B1%2BLLczmY51s6AVpjdz2RA5s6OZyP%2BGSci4Zt0YJuzHl90kzVD%2Bk%2FGl3ZgBhlLJVLWA8pEofowp1hWBUA%2Bit1ThJBfO01AIY%2BkwqLqNSMapIWMMdEBJLobXo3I0boDYw2RqiZ4gGAqqHzbkmPNe2h%2BHV5VfZg6ajhiS20VGIyeBMXmfu%2BaYu%2F3XFUfu5KM7HYdNVbyo8fRLyuvDJccq0FoLD7VSobxvxMMmqw9kGOpYBOlI9YEA%2F77Ari69YHrkr6rBkwOkhg2w%2BnAaB%2BAe7NWVJjvIFmeLQhpdnSOlz1BU4XxU5ujkso6itCpF1Tjg5657epkSdp7NyU7lUBFz7oFFPvH66R0f8mVUYT3L2OKOivaa6ueCfVLY3h6T4r7sQfnMGzNQOxuHTvjP2CxOhVRivjde712dBDhmxShiGlj0BZFeZkFMm&X-Amz-Signature=e0418f919b35a4841b53d51198fb3ae1bf5845758c20078ffbe765e82b2a8afd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f848c1d3865f19a0&x-notion-source=api)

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
