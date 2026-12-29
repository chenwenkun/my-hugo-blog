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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUQYN5UV%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T141119Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAwaCXVzLXdlc3QtMiJHMEUCIBB%2BxUWnoahNGH1KZgQOd0kACver7m%2FO03wRNEebpOApAiEAncVMIVWDo5z2BoDHpVfeSSpKOEHXTyGrhBzjwjOkvMoqlwQI1P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEE917FbjdUbDIVrUSrrAyeIRs2%2BJhR4mZdHq0g71zfn9J4V6txaYVnMzlezq1YrmphiW9wrj9vZNzHWTrOeITyTmnqGW7%2F2Omh%2FII7z76w%2FXv0tB2VrteMnCj4R2z24h2UKjRWGpbvmVkRjFujtzpZS%2FOQafZ1ODdtQ4VdjxSTfmlMv5eJDR1bVAL%2Br%2FUvISxwlIfyxzqfKG1NdvBKKy0%2BzT8SWFROt6%2BNN32neM7DPhejqW09z4A2jVk0uxuUfGXeQZFy0s1pcfwovMSN5K%2BglTWtmvNDCxtCcb%2B8WNFWIR3wwViEH2nYMwoGRBRIrCRKZiZWpP3451YzE5PCROvqogEysYNkiAYNHu41pV5h%2FV4nnk4u5grio4W4n0%2Foi9fZktOMscY2%2FLZJXyJEF417t5cp1iizhX8pyeE62i%2BVnwDaGaZISDnssoexFuuUpnvU83mJmA1CMn4hvr%2Fi%2FB4hS4hhM0k%2F5YBCcQ4cFNfG6haoWO5D2%2FFMd5tMNnk6ewps9KtFGaUeQ%2FQtCouaMlK%2BMnqmIMjIcgpJ7H7duv8GdTIXSCm%2BZz%2BTyZXNa9pu7kzb8QybIzgbkHE3TRB0G8IhRGyjafOdF%2FYcK9uIG5Hfe6qwPZQzA%2B1vRxAmSzK%2BIkVMg0qBLNSlxU%2FWgZFX6mfrFQdSX7T8TjRwHMIWuztkGOpYBysTiG3qREkuPvxgtOn3l9qEmMgow9p966w2VpvMB2tzoi7edbFxtP%2FEEnHmKyVSMDWYQ4XXTBoDA9V79I1ba%2F7ni1LiB2PSGDIWN1xvxKX8CXKVxnRMngdo5aMJjjrey7iFgvH8HPsgvE5ms46Nqo5R1mjcebh159NXtL4MIBX35iqHG746hI7pL1VPPSRuzGewkuX5D&X-Amz-Signature=b7c250df8a13d0fa121506b1b7349ee668ceca511b537ceeb54d306d2fd3d0f1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a2f109b9821c5150&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUQYN5UV%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T141119Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAwaCXVzLXdlc3QtMiJHMEUCIBB%2BxUWnoahNGH1KZgQOd0kACver7m%2FO03wRNEebpOApAiEAncVMIVWDo5z2BoDHpVfeSSpKOEHXTyGrhBzjwjOkvMoqlwQI1P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEE917FbjdUbDIVrUSrrAyeIRs2%2BJhR4mZdHq0g71zfn9J4V6txaYVnMzlezq1YrmphiW9wrj9vZNzHWTrOeITyTmnqGW7%2F2Omh%2FII7z76w%2FXv0tB2VrteMnCj4R2z24h2UKjRWGpbvmVkRjFujtzpZS%2FOQafZ1ODdtQ4VdjxSTfmlMv5eJDR1bVAL%2Br%2FUvISxwlIfyxzqfKG1NdvBKKy0%2BzT8SWFROt6%2BNN32neM7DPhejqW09z4A2jVk0uxuUfGXeQZFy0s1pcfwovMSN5K%2BglTWtmvNDCxtCcb%2B8WNFWIR3wwViEH2nYMwoGRBRIrCRKZiZWpP3451YzE5PCROvqogEysYNkiAYNHu41pV5h%2FV4nnk4u5grio4W4n0%2Foi9fZktOMscY2%2FLZJXyJEF417t5cp1iizhX8pyeE62i%2BVnwDaGaZISDnssoexFuuUpnvU83mJmA1CMn4hvr%2Fi%2FB4hS4hhM0k%2F5YBCcQ4cFNfG6haoWO5D2%2FFMd5tMNnk6ewps9KtFGaUeQ%2FQtCouaMlK%2BMnqmIMjIcgpJ7H7duv8GdTIXSCm%2BZz%2BTyZXNa9pu7kzb8QybIzgbkHE3TRB0G8IhRGyjafOdF%2FYcK9uIG5Hfe6qwPZQzA%2B1vRxAmSzK%2BIkVMg0qBLNSlxU%2FWgZFX6mfrFQdSX7T8TjRwHMIWuztkGOpYBysTiG3qREkuPvxgtOn3l9qEmMgow9p966w2VpvMB2tzoi7edbFxtP%2FEEnHmKyVSMDWYQ4XXTBoDA9V79I1ba%2F7ni1LiB2PSGDIWN1xvxKX8CXKVxnRMngdo5aMJjjrey7iFgvH8HPsgvE5ms46Nqo5R1mjcebh159NXtL4MIBX35iqHG746hI7pL1VPPSRuzGewkuX5D&X-Amz-Signature=e26745ca07c941e7a6e67e7b891c87ce52c7e96797ed042fd71ad58385379f56&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d7d8a5731ce3296e&x-notion-source=api)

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
