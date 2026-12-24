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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VX5UJ2PB%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T125553Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDDGxPYCrN%2BL00cpPFD4NFzMNx1tTl3XWvefio59kNvxgIhANroM5595PLfRwdAF853TA3oKlH6YLw79gQk65xgYJg8Ko4ECFsQABoMNjM3NDIzMTgzODA1IgxVItCVf%2FWtO3d%2BjMsq6wPzFSPdj8Oxe8QqIVFN5tsKydBImYDSEFGWsNWY%2FI9yl8RFO4Z9oE2tNnTLWRtUyyAWwo0YGqPnoJjMFM%2BDWRdKF6smEFYBOVdCf79%2FcsnaPosZH5%2B3wd8o%2BODb4Xg0MaynSVxwZlOS02SNTNfTlG3TC8VVvTz72O2N6NPAXPzrk3CNuZS04FWgldgb%2F%2FnNhyHzUB3HFvP%2B6qGBrQ2ZtJQF6QMYgdgDlEy85nT7s%2FmV4xmPZvwcWH4%2BuA0kqJ0xNqZYAvwRDt%2Fux7%2BCg2JIIcLIzQZxadaQTGOZMRwJhw22i3Z304jsveVmRWHzbepGVwQVrgdEAIo24hLSsOSRe4zylfNpHPV%2BRx8GOdcYzabynDMMSXlJLLd9Dv1jYEzHKQ2%2BAKmKwn1xvZy27ZsDIiSaLBqsW6wqYEHrLEGNkO2ouGpg7V084WiF7HBt%2FX0yeVQ4lcAZDI3xSbZwUp7ybsIuB%2BBIXnSUXLhVv5SAl%2BfIxojMaizMIa8klwaRP1dXl0vOFbtttztNG%2BIQWS%2Fy7jKdZnvgs9xlCrxFySt1q2gFxuiB6H5MN6g2ANEUNzNA23XzipBTiBMDC1v1NkE%2FoK5gASQtS0OHXIk96yHJGV6wgF3gm%2Bqdz%2BnpTQnh%2FlWJ9cRndhUeUm7qD%2Fl8tzCg1rPZBjqVAUp84hz7keL%2BmYFDX2veo7N%2B9YbSqy7N6hCqhni1mtws4buuMlxdg5W9qnltd9fUfFNu3agXyr4qwf%2FjQ2aAlsoYu3ThcI0TBdsca9Gd%2Fg4BbouHc0kTwiz%2FIsTm%2BVJfu7VhDeeR%2BmCFCgSD6itJ343vRK%2BRGnkv8OODIwFgqXO5z%2B01nunCZNuylW1Z5lkzcSdRp2pv&X-Amz-Signature=6014b4ae51b6bc13d725766fc92462cfcbf5d06e1f91fea39e79452b6022e000&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1d7971cc55c1462e&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VX5UJ2PB%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T125553Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDDGxPYCrN%2BL00cpPFD4NFzMNx1tTl3XWvefio59kNvxgIhANroM5595PLfRwdAF853TA3oKlH6YLw79gQk65xgYJg8Ko4ECFsQABoMNjM3NDIzMTgzODA1IgxVItCVf%2FWtO3d%2BjMsq6wPzFSPdj8Oxe8QqIVFN5tsKydBImYDSEFGWsNWY%2FI9yl8RFO4Z9oE2tNnTLWRtUyyAWwo0YGqPnoJjMFM%2BDWRdKF6smEFYBOVdCf79%2FcsnaPosZH5%2B3wd8o%2BODb4Xg0MaynSVxwZlOS02SNTNfTlG3TC8VVvTz72O2N6NPAXPzrk3CNuZS04FWgldgb%2F%2FnNhyHzUB3HFvP%2B6qGBrQ2ZtJQF6QMYgdgDlEy85nT7s%2FmV4xmPZvwcWH4%2BuA0kqJ0xNqZYAvwRDt%2Fux7%2BCg2JIIcLIzQZxadaQTGOZMRwJhw22i3Z304jsveVmRWHzbepGVwQVrgdEAIo24hLSsOSRe4zylfNpHPV%2BRx8GOdcYzabynDMMSXlJLLd9Dv1jYEzHKQ2%2BAKmKwn1xvZy27ZsDIiSaLBqsW6wqYEHrLEGNkO2ouGpg7V084WiF7HBt%2FX0yeVQ4lcAZDI3xSbZwUp7ybsIuB%2BBIXnSUXLhVv5SAl%2BfIxojMaizMIa8klwaRP1dXl0vOFbtttztNG%2BIQWS%2Fy7jKdZnvgs9xlCrxFySt1q2gFxuiB6H5MN6g2ANEUNzNA23XzipBTiBMDC1v1NkE%2FoK5gASQtS0OHXIk96yHJGV6wgF3gm%2Bqdz%2BnpTQnh%2FlWJ9cRndhUeUm7qD%2Fl8tzCg1rPZBjqVAUp84hz7keL%2BmYFDX2veo7N%2B9YbSqy7N6hCqhni1mtws4buuMlxdg5W9qnltd9fUfFNu3agXyr4qwf%2FjQ2aAlsoYu3ThcI0TBdsca9Gd%2Fg4BbouHc0kTwiz%2FIsTm%2BVJfu7VhDeeR%2BmCFCgSD6itJ343vRK%2BRGnkv8OODIwFgqXO5z%2B01nunCZNuylW1Z5lkzcSdRp2pv&X-Amz-Signature=76d181036b3bedf351939a7b43a4b4001323fa7874eb14bcf6cd6560759288a3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c3fcb11374d2039e&x-notion-source=api)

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
