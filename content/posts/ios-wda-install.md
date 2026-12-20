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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662L3JYJZV%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T205353Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJHMEUCIQCcLOPmXHQeXyy%2B51dNDjBWRhN1S79gf2k6gjqeNVNNoAIgMYtOywOmI5425fpXrg1dijsNSMK7pY5oG%2B1SsjYzV3cqjgQIBBAAGgw2Mzc0MjMxODM4MDUiDCjJQjZjBLvAGqK1kCrrA4z5sNZOGGWKKpQw2G8YjXuUxALJz1nEPB0ADhEfVc28FtSXzHo1SHLzcwQX%2FKE5GHCaiB7BTU58T1dYaFWLPGNqXPCAJoNus7q7eVwNIqRVHw7befCbr%2BY134d3qbYWzBmEkirVPiKhmFkfm8OH8c5JmCDJ9cgoS6eZrqiaiC46pf%2FAkNKlUibNhCAbh8xKuas5ovvIdgnTzu%2BWFzMQNY4ky9WK%2FxZEryh6a5Z%2FXgjMhshIEbOFpzmvkBJRmLpv8nnJS0OlWn4ujOP%2Bxrjnp4suhS8qXg5bicb14VFH7wUr7CD8RFx%2B%2FbxgzBXPWT%2FMtdTIDktyFONfuJPqZ6Z8gIDT5MXm5CGiieB2PgW6jXGR46lofi1ITQLtq%2F1tSrzqPWeAECYh5%2BCT%2FmCyBBzUwYT8VII5jlqU1MaMzZ37%2Fv3uuvBU6%2F5cY69Du7%2FDDVCxoMNVBrx04V9znpV1I8Y35AmBrqwx8Ay3ktZ7HkQUGpGVFOguIHPrE3FtI4Du24YC2rTcv9%2BPM3n6duzldZi7eV302atpOJwrL%2B5oUTuBPz2spa9OsTHNXFaDLSom1B997M%2BCgVTF5teARl5okOH9fHc%2B0%2BBFR4AHhbVQMvfFpLe0cXyY3ZINh73nuUFs5ftPnCMI7bqR2l60lWTMMJHToNkGOpYBS73o2rUN0kzhdx2ASgpnqdksao19FGwkG6CARHkiaPjF4mKyqMB6%2B%2FRBN8APExco10kcJyzlhU60qcYn6WqZe2t0NfCh%2BlFwp0TYmEbF9h8%2FUs%2BeenkCAj0uvcCDh1onjAxni2biTl8GAtfnyM0sMiTKyCJRMDaUObiO%2BNhZE1LS%2B4znDFausxCky5OpZGvVb5UUmJbT&X-Amz-Signature=f50bf896eba2a8e3742b8d0acee98a911a59dcc004ede0f7e2d86da8d74ba69d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c7a27cca26fb2b0a&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662L3JYJZV%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T205354Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJHMEUCIQCcLOPmXHQeXyy%2B51dNDjBWRhN1S79gf2k6gjqeNVNNoAIgMYtOywOmI5425fpXrg1dijsNSMK7pY5oG%2B1SsjYzV3cqjgQIBBAAGgw2Mzc0MjMxODM4MDUiDCjJQjZjBLvAGqK1kCrrA4z5sNZOGGWKKpQw2G8YjXuUxALJz1nEPB0ADhEfVc28FtSXzHo1SHLzcwQX%2FKE5GHCaiB7BTU58T1dYaFWLPGNqXPCAJoNus7q7eVwNIqRVHw7befCbr%2BY134d3qbYWzBmEkirVPiKhmFkfm8OH8c5JmCDJ9cgoS6eZrqiaiC46pf%2FAkNKlUibNhCAbh8xKuas5ovvIdgnTzu%2BWFzMQNY4ky9WK%2FxZEryh6a5Z%2FXgjMhshIEbOFpzmvkBJRmLpv8nnJS0OlWn4ujOP%2Bxrjnp4suhS8qXg5bicb14VFH7wUr7CD8RFx%2B%2FbxgzBXPWT%2FMtdTIDktyFONfuJPqZ6Z8gIDT5MXm5CGiieB2PgW6jXGR46lofi1ITQLtq%2F1tSrzqPWeAECYh5%2BCT%2FmCyBBzUwYT8VII5jlqU1MaMzZ37%2Fv3uuvBU6%2F5cY69Du7%2FDDVCxoMNVBrx04V9znpV1I8Y35AmBrqwx8Ay3ktZ7HkQUGpGVFOguIHPrE3FtI4Du24YC2rTcv9%2BPM3n6duzldZi7eV302atpOJwrL%2B5oUTuBPz2spa9OsTHNXFaDLSom1B997M%2BCgVTF5teARl5okOH9fHc%2B0%2BBFR4AHhbVQMvfFpLe0cXyY3ZINh73nuUFs5ftPnCMI7bqR2l60lWTMMJHToNkGOpYBS73o2rUN0kzhdx2ASgpnqdksao19FGwkG6CARHkiaPjF4mKyqMB6%2B%2FRBN8APExco10kcJyzlhU60qcYn6WqZe2t0NfCh%2BlFwp0TYmEbF9h8%2FUs%2BeenkCAj0uvcCDh1onjAxni2biTl8GAtfnyM0sMiTKyCJRMDaUObiO%2BNhZE1LS%2B4znDFausxCky5OpZGvVb5UUmJbT&X-Amz-Signature=7618cf16af2883e6e8e9d4bb1f0be401a7eb17ffddb444b455f09d28ee299590&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=66d55404103668b5&x-notion-source=api)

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
