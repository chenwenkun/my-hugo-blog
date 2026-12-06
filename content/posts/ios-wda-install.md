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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TKHHFMQI%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T145125Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCkWCseHJ0v4RVGMPqfxa2xlSIgWlTNroYpcCxRlA1CPQIhANHWJ859%2B8dCamQye7ZMwgzHDukyLwaCNqknKMPPhuLnKogECK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxzPBVpAuNyLkfh40wq3AOtItKALqtvYuOicixINCx3ZswnoxSnPKHkmUunsBP3ItD%2FntGx18jVpFxk5hyckhw4hcbDHKBg6cd8L3%2Bo2AM6KEvqVOMu5PZDqfMphCdq%2B5FPNj4SOT%2BLbai66CA%2BOl9zNcKpcuCrTml%2FSrATYCCfO6YnbBp2IDl2npSAG6bNFVuVPXr%2BOe3BSzQn3tXznP9euIkL6ZQqQbDJ9jZvh5znEMv%2BhHRKI4aUMcyW9XfILUVyxMfcl8e1CSxI4vAjJq695fpL16GTJa32zJ%2BMl8i2Agh7OaHtMtjgvnmuiS7koSB1rEwHX7%2BbqdgdARjir0tYzT3qEZFzIMRFLqIJ4A4OitsnXvPZ4kLiWSdfbrdwpT%2BbBqBR39gZ%2FHEIzewQHuhDll6n%2FVU0a7Lne%2BppSmDepl1B5iAmUNKxsEcYq%2BuaDaCgRjvGfZ9FfByGnOO5Z%2Fwh9jX5ZJFdwCyWcGzsfir8T3zPgAJeRutzr0ply%2BIFiILR5fVi1ee3qS%2FfWhQCT1m1p5DmQgMifS2znYvm4VVVBqFLfvkEp1Z%2FkIaY%2FVQbCRoQGpqSV25u%2FHKbEc0D79LLZsLtJuIJgwbirc8nkSNYz%2F7NK8MALoruILqPh8tBINfeGTzwOaAYjiZu6DCPpNXYBjqkAV0%2F0R%2FtEs6s7pXaWdIDX9X%2F1q1vrLfIoAdX1E9gkjRG9xCSTu6oMKetmXDFEWUatGWZ1RMXPsu0%2FWIA1HaOwQ%2B%2FMVzkRkq4USOVSIoDamgGkvUCSdiIC7kwqkLpasCpqVegg4I7K3ovtOW%2FoQsXUAiBkySXSwjHNoR2piqayPHfErRgAk72x%2BEzRXzwVcYvavVC6RJu0Lix2rirMu5KcvgAPCKu&X-Amz-Signature=8e7d6790b812a4842a76fbf86801d2e30729703c650a3add5965e7e05daed7fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TKHHFMQI%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T145125Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCkWCseHJ0v4RVGMPqfxa2xlSIgWlTNroYpcCxRlA1CPQIhANHWJ859%2B8dCamQye7ZMwgzHDukyLwaCNqknKMPPhuLnKogECK3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxzPBVpAuNyLkfh40wq3AOtItKALqtvYuOicixINCx3ZswnoxSnPKHkmUunsBP3ItD%2FntGx18jVpFxk5hyckhw4hcbDHKBg6cd8L3%2Bo2AM6KEvqVOMu5PZDqfMphCdq%2B5FPNj4SOT%2BLbai66CA%2BOl9zNcKpcuCrTml%2FSrATYCCfO6YnbBp2IDl2npSAG6bNFVuVPXr%2BOe3BSzQn3tXznP9euIkL6ZQqQbDJ9jZvh5znEMv%2BhHRKI4aUMcyW9XfILUVyxMfcl8e1CSxI4vAjJq695fpL16GTJa32zJ%2BMl8i2Agh7OaHtMtjgvnmuiS7koSB1rEwHX7%2BbqdgdARjir0tYzT3qEZFzIMRFLqIJ4A4OitsnXvPZ4kLiWSdfbrdwpT%2BbBqBR39gZ%2FHEIzewQHuhDll6n%2FVU0a7Lne%2BppSmDepl1B5iAmUNKxsEcYq%2BuaDaCgRjvGfZ9FfByGnOO5Z%2Fwh9jX5ZJFdwCyWcGzsfir8T3zPgAJeRutzr0ply%2BIFiILR5fVi1ee3qS%2FfWhQCT1m1p5DmQgMifS2znYvm4VVVBqFLfvkEp1Z%2FkIaY%2FVQbCRoQGpqSV25u%2FHKbEc0D79LLZsLtJuIJgwbirc8nkSNYz%2F7NK8MALoruILqPh8tBINfeGTzwOaAYjiZu6DCPpNXYBjqkAV0%2F0R%2FtEs6s7pXaWdIDX9X%2F1q1vrLfIoAdX1E9gkjRG9xCSTu6oMKetmXDFEWUatGWZ1RMXPsu0%2FWIA1HaOwQ%2B%2FMVzkRkq4USOVSIoDamgGkvUCSdiIC7kwqkLpasCpqVegg4I7K3ovtOW%2FoQsXUAiBkySXSwjHNoR2piqayPHfErRgAk72x%2BEzRXzwVcYvavVC6RJu0Lix2rirMu5KcvgAPCKu&X-Amz-Signature=ac8a2e95873a507863984796b09c68bba2add315853db4a7b5fcfdb121f5c0c2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
