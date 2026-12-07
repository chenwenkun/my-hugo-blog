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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667MWYBVZC%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050525Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBt3E29yyKMXu3wUfOu1oPOuh3cQbjgifS1FzzGC%2BTzOAiEA%2BIYdtrCrlwJ%2BmHIKY9h8bSuMZ%2FpyhW2aX%2BamHW4Pyo4qiAQIvP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNInVCu9JHmOOp0ErSrcA9eT18kCd6e7MJEZLJ3YotMXReRPh9VlddGMKz6ERVNkPj49Yrk0cZfujM8cbZ8cuvXugOxErOdJ3numEnfGD%2FAHovD3ZPtzYIIB8Isr6erE4Dzx8hHGapYZuJKqwi%2BUBoTS3WqiU2j3T7K1rN6LS9LHXa23ngkZQGRzZeVY3iyFnTEPM7WFVlXJtiVFPAcefX2RhO0Go1CYXQ%2FlxqHCpxe9FLFbYQl1uA3JlHuwcHAhmJfobP9zJV9SjLnQNYeUMBhD66a%2FJ5lCmwCkVKmXJxgLxyCcUxTFiJ2nFuJ9lWojGD%2BrkqOy0WCyCbTYfSa6zQlpMszY%2BAopdaEyIkFltK7yIOr5LOtFD0JbeR2qYUfve%2BNI5NWLV4WabMmwOAOKBHs0KfOiTTCbuaB7zo7wZRrXHyAScRIy3jCHaCWK6qK5o%2FFqfBGScPrccT2W7iavlnOmyqTAfyuqNP1JU8U9ogbBXV0an0J1Cm%2FhHXWi%2FmFSTERa3Rzfnc%2B%2Bxz1zHuGDWR9SDnl39GLcbJXSNawm2LLgaYSDAyRF3r6WGfTLzgad4Ru3WM%2FuSUBad03rKMfS5GFi3r3wN%2B3JyrVmUvsx4TSKcAoVQDrH22TvmWWiR4%2Bkdlmmc5dskiEk3SrIMJO%2F2NgGOqUBft7%2FVOSDA0HeOVoHyU1tdvnaufb6Tkcv4MVZ0dxFYhbtH9slX6Wd60%2Bz%2FxTx8MnebGzzYhMuiDRF%2Bu%2BCLyG6avBP1jdWv8YazXIJimaLhplPdxU2Kjs%2FQI5qzigkRht4WnD1vpyEqR%2F6DZ9qJmS4Yle%2FjVBKXznVznMcr3tELEL5MVmT5GZy9Wi1wsx%2Fd10AqrXWvOiR8sRbxuby3xjJFEzfW39F&X-Amz-Signature=49f31f9e4961313412d4490cb7d07835daecbf2172da45cd7678d7e7d0730e37&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667MWYBVZC%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050525Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBt3E29yyKMXu3wUfOu1oPOuh3cQbjgifS1FzzGC%2BTzOAiEA%2BIYdtrCrlwJ%2BmHIKY9h8bSuMZ%2FpyhW2aX%2BamHW4Pyo4qiAQIvP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNInVCu9JHmOOp0ErSrcA9eT18kCd6e7MJEZLJ3YotMXReRPh9VlddGMKz6ERVNkPj49Yrk0cZfujM8cbZ8cuvXugOxErOdJ3numEnfGD%2FAHovD3ZPtzYIIB8Isr6erE4Dzx8hHGapYZuJKqwi%2BUBoTS3WqiU2j3T7K1rN6LS9LHXa23ngkZQGRzZeVY3iyFnTEPM7WFVlXJtiVFPAcefX2RhO0Go1CYXQ%2FlxqHCpxe9FLFbYQl1uA3JlHuwcHAhmJfobP9zJV9SjLnQNYeUMBhD66a%2FJ5lCmwCkVKmXJxgLxyCcUxTFiJ2nFuJ9lWojGD%2BrkqOy0WCyCbTYfSa6zQlpMszY%2BAopdaEyIkFltK7yIOr5LOtFD0JbeR2qYUfve%2BNI5NWLV4WabMmwOAOKBHs0KfOiTTCbuaB7zo7wZRrXHyAScRIy3jCHaCWK6qK5o%2FFqfBGScPrccT2W7iavlnOmyqTAfyuqNP1JU8U9ogbBXV0an0J1Cm%2FhHXWi%2FmFSTERa3Rzfnc%2B%2Bxz1zHuGDWR9SDnl39GLcbJXSNawm2LLgaYSDAyRF3r6WGfTLzgad4Ru3WM%2FuSUBad03rKMfS5GFi3r3wN%2B3JyrVmUvsx4TSKcAoVQDrH22TvmWWiR4%2Bkdlmmc5dskiEk3SrIMJO%2F2NgGOqUBft7%2FVOSDA0HeOVoHyU1tdvnaufb6Tkcv4MVZ0dxFYhbtH9slX6Wd60%2Bz%2FxTx8MnebGzzYhMuiDRF%2Bu%2BCLyG6avBP1jdWv8YazXIJimaLhplPdxU2Kjs%2FQI5qzigkRht4WnD1vpyEqR%2F6DZ9qJmS4Yle%2FjVBKXznVznMcr3tELEL5MVmT5GZy9Wi1wsx%2Fd10AqrXWvOiR8sRbxuby3xjJFEzfW39F&X-Amz-Signature=429c1ba276ea2d5ee2967728c7de471b7330a271c62fccf06b747a922610ea43&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
