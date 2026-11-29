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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4PFRPTC%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T232825Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIBr4ieMNgapkPzWK6rPIrcF%2Fo62CutH%2Fmayq2DrezAQZAiEA%2Fn%2BcDs88e7eDKJjOymu0JYC%2B1mRE8blO%2BYDuxvOSqMwq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDLN7F2tbMUpk0KeIjyrcA8sM2euEPNTi3nCnue934GlYjcH0QARoXaWFUPqgwo8Bsz0ilbG9PF7gsf1iFOM0LiQVJGexPHB2NeguRFoqXZvbXGMcUIs93vPZtnv%2FxKTP2M3YBUUubd6MkG6UlQUbTDimgSls7CdM9PozhwQ9nAMCzk68NzwyGeWq2VxtIhZPLgg7ZKo2qhgn7EYSwN9DGZVpnG%2B3J7rDaW1HXn5dXjw6%2FUrd2VHYJ9Ug%2BaSe04pUJFLnEp4UDUuChQrxTxwixpqLgxn5OdDiXubtdKZQqM0mTW4fTxf%2F%2BMzYv13R8LJxsKeNhqvDcZE6kgFciZWQI%2BAn%2FgmKaCLcnOQAwhrSDVkOekr1YZrR0v7P9YdlBshImk5ZTlV22bszuTEf9KKL0Fyu3vBTHuZhR66lq%2BPIz5aRwCZUHCj4dbp5XWEvxBWTe%2FW0B5ZjPZt1%2BbvQEx4euNxDO53%2FNl8UHhSj8rShMlIMMv4hMB%2BVnchkKTdfKCgeveydVVUmIhbVG1M%2BB%2FTc6yDWfVlPlnloGZehK1npGAWQyid7TycGjU2CVeF2lxti%2BD%2FLtGR3NnWXNvsDU1kvnh1BRME%2BvcKDxibY4SdxHdvA9jPFlxfX1ayqiAjgnllf31ggb80q5dqUwbvHMMvHsdgGOqUB9NTaMsWuEh3fmE1hiKvRSY5yaSSYJE%2FOPhhg0TWvDEJPJwBT5e6fAVSX1ootmSN9br9a5HX6qAJGBVcRkDI6psrA1scsjBHih8fUn4WPMzncmrwGGV5JPDYDC7csjiz4bJDmFljujDh7XNMx8Ng3LIP3%2BMJMxfvYx1hI%2FqKb3VHtAFvdRm%2FC3fybdLmkZQuJClZI9hXDizsvm%2Fdu%2Fm6E%2F4tlWLa%2F&X-Amz-Signature=5df485e394367c840a1075ef3289a6a9621eb68931203da457b5c2ecda476925&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X4PFRPTC%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T232826Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIBr4ieMNgapkPzWK6rPIrcF%2Fo62CutH%2Fmayq2DrezAQZAiEA%2Fn%2BcDs88e7eDKJjOymu0JYC%2B1mRE8blO%2BYDuxvOSqMwq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDLN7F2tbMUpk0KeIjyrcA8sM2euEPNTi3nCnue934GlYjcH0QARoXaWFUPqgwo8Bsz0ilbG9PF7gsf1iFOM0LiQVJGexPHB2NeguRFoqXZvbXGMcUIs93vPZtnv%2FxKTP2M3YBUUubd6MkG6UlQUbTDimgSls7CdM9PozhwQ9nAMCzk68NzwyGeWq2VxtIhZPLgg7ZKo2qhgn7EYSwN9DGZVpnG%2B3J7rDaW1HXn5dXjw6%2FUrd2VHYJ9Ug%2BaSe04pUJFLnEp4UDUuChQrxTxwixpqLgxn5OdDiXubtdKZQqM0mTW4fTxf%2F%2BMzYv13R8LJxsKeNhqvDcZE6kgFciZWQI%2BAn%2FgmKaCLcnOQAwhrSDVkOekr1YZrR0v7P9YdlBshImk5ZTlV22bszuTEf9KKL0Fyu3vBTHuZhR66lq%2BPIz5aRwCZUHCj4dbp5XWEvxBWTe%2FW0B5ZjPZt1%2BbvQEx4euNxDO53%2FNl8UHhSj8rShMlIMMv4hMB%2BVnchkKTdfKCgeveydVVUmIhbVG1M%2BB%2FTc6yDWfVlPlnloGZehK1npGAWQyid7TycGjU2CVeF2lxti%2BD%2FLtGR3NnWXNvsDU1kvnh1BRME%2BvcKDxibY4SdxHdvA9jPFlxfX1ayqiAjgnllf31ggb80q5dqUwbvHMMvHsdgGOqUB9NTaMsWuEh3fmE1hiKvRSY5yaSSYJE%2FOPhhg0TWvDEJPJwBT5e6fAVSX1ootmSN9br9a5HX6qAJGBVcRkDI6psrA1scsjBHih8fUn4WPMzncmrwGGV5JPDYDC7csjiz4bJDmFljujDh7XNMx8Ng3LIP3%2BMJMxfvYx1hI%2FqKb3VHtAFvdRm%2FC3fybdLmkZQuJClZI9hXDizsvm%2Fdu%2Fm6E%2F4tlWLa%2F&X-Amz-Signature=3b41c4cb58062014ae5d21124da0b62451d01f522ded1f15fdb79336802126f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
