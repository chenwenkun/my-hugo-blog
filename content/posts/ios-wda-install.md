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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665JRSCBTT%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T080337Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGcaCXVzLXdlc3QtMiJGMEQCICmewulWCOS9TOv4fERQz32eFOnR4GDdzoelOWUkE1MqAiABAmOdJFnMOyghB0hQCQRZ4x4A%2BC8noEwd2OMoZiBVGCr%2FAwgwEAAaDDYzNzQyMzE4MzgwNSIMDL9h8NPeZ9LYctgfKtwDH2G3BEe8eVHKF1d2KlTYXUJ5nT7lkX%2FXj3ZbIAYafUICzpze2N3%2B9T9TmZtyOLXuElCaXNgunVuD6tgP6VcfzILxBpX1jwge2VOcx1tjVgS4GXM4YX1ROcBjQdqfRAsI0l8%2BAAqvwQxIV17zajKsp6cKrn7Gvx5qwqTO5I7BwVAbipG130OWPBBlAUx%2FsowUVEpeqrUbWe5WfKHYT9s7xqOMvvPv2hv4DYf4RkptBx1xrcGaZeQ5fEQXmr22pGDFpqnykO8H7VTsz18VxUx5rMHPzsil4LNB05Ce16THGzP%2FyQRJTDFagU8TmTcKV99%2BOhEr4dmpR8PFX2MKIyrOlW5umV0zit5jLY5Ax80NgdG%2BBrORgNvpMW0Maafv1X6aRgbG63DNyxLj99jw9FPHBuE57dvKZSIw3sfXyvJ1VygnuFpU7I8OCik1qvGgrzPKbxLC%2F5u1pgJVWq3YoOkU8U1XyPPdOW4PBX9%2FzTJhc17%2FxcFiUkw456%2B%2BpSoaXeyP79GhYOsbPhJeah2rlEPhmx67ywNmtiT6VPRvDtepFlT7MvD6LfUxbj0Fuzuc5VZVb7sCjzcSnSCM18qx6DgFZxClIDBuRjJ06Bv2xwylCUMADqw47suYNxdr4mgwuue52AY6pgGMFMs3oBRhrjEh4cSXsUt%2Fe0%2BcIVJeXbWPyIzSHOgj3c95WNLzu14aPAkJ%2BbNjUeP%2BPCzLooe3t4fxLcXocFu096%2F0L2rTkRUnoyJBuvbRDL08OCLnZUbP1R9i0JilYadDIWr4lTDAHiMLxOnix8gdYFXXDBuE4GgAWav9gLpRs%2F7MuGbuWeSRKgWYrNCaegrubD%2FfCzUFTOzm6BJ6pR7EqgdqKKdR&X-Amz-Signature=f786d7fd772900b546052f2baf4c905bab137c6a8350ec986123706f8941e91a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665JRSCBTT%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T080338Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGcaCXVzLXdlc3QtMiJGMEQCICmewulWCOS9TOv4fERQz32eFOnR4GDdzoelOWUkE1MqAiABAmOdJFnMOyghB0hQCQRZ4x4A%2BC8noEwd2OMoZiBVGCr%2FAwgwEAAaDDYzNzQyMzE4MzgwNSIMDL9h8NPeZ9LYctgfKtwDH2G3BEe8eVHKF1d2KlTYXUJ5nT7lkX%2FXj3ZbIAYafUICzpze2N3%2B9T9TmZtyOLXuElCaXNgunVuD6tgP6VcfzILxBpX1jwge2VOcx1tjVgS4GXM4YX1ROcBjQdqfRAsI0l8%2BAAqvwQxIV17zajKsp6cKrn7Gvx5qwqTO5I7BwVAbipG130OWPBBlAUx%2FsowUVEpeqrUbWe5WfKHYT9s7xqOMvvPv2hv4DYf4RkptBx1xrcGaZeQ5fEQXmr22pGDFpqnykO8H7VTsz18VxUx5rMHPzsil4LNB05Ce16THGzP%2FyQRJTDFagU8TmTcKV99%2BOhEr4dmpR8PFX2MKIyrOlW5umV0zit5jLY5Ax80NgdG%2BBrORgNvpMW0Maafv1X6aRgbG63DNyxLj99jw9FPHBuE57dvKZSIw3sfXyvJ1VygnuFpU7I8OCik1qvGgrzPKbxLC%2F5u1pgJVWq3YoOkU8U1XyPPdOW4PBX9%2FzTJhc17%2FxcFiUkw456%2B%2BpSoaXeyP79GhYOsbPhJeah2rlEPhmx67ywNmtiT6VPRvDtepFlT7MvD6LfUxbj0Fuzuc5VZVb7sCjzcSnSCM18qx6DgFZxClIDBuRjJ06Bv2xwylCUMADqw47suYNxdr4mgwuue52AY6pgGMFMs3oBRhrjEh4cSXsUt%2Fe0%2BcIVJeXbWPyIzSHOgj3c95WNLzu14aPAkJ%2BbNjUeP%2BPCzLooe3t4fxLcXocFu096%2F0L2rTkRUnoyJBuvbRDL08OCLnZUbP1R9i0JilYadDIWr4lTDAHiMLxOnix8gdYFXXDBuE4GgAWav9gLpRs%2F7MuGbuWeSRKgWYrNCaegrubD%2FfCzUFTOzm6BJ6pR7EqgdqKKdR&X-Amz-Signature=10b3ebb8ceead5636fd479617a1fafc740e77badbd392e01cea0a9df30f3ac60&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
