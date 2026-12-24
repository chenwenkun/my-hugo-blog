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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T3LYTLN5%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCKJqbpoZ1Cw5YgnErPCCReWK8pu7PwpJCaDtjSH2b7%2BwIhANt%2BSRupQ02nMi2gHdZkhBiRD0Q4dZ1s7CvAUkVSNIJ%2BKo4ECFIQABoMNjM3NDIzMTgzODA1IgxnQRrbVjJjsR85QRgq6wP6YKMofTlWpNluO1%2B2MfcCiRBjn%2BJzIdOGMkYwTBYr0Z2mTfvgi7HOCs5fu2lfWy9OipMn44Q9ExWcto1Rm8I2WIxZHnosNtp7Y2WfkNJ8zS03aQ5sgLXkgZC5z%2FpUwjtyamAeAItUYD%2FNHiT%2BKPybjImfi5i7tyGEm6kYnIKetURng8OJ4OnRAbgOInqNZxKhK%2FbhOaG6tMAbpr4VFtE%2F7RaRnp0v0dme1ONVZdCUSAdty6vvUBJYYb%2Bvnv5RxJNGpPmQynm5LbTPA0yu627wXh0raWZh%2Fi3MEohWaTozZrDfOxqxAdx%2FGKjCkrmc7WqQMhs4U%2BB53pW0xCBcN1FikFenV6Ta6AaKOXRDEnA6LvClPfcgNyXwfg3cBrKZf0uI96PHDjOYUo3nCLXBT3lOQaW4sViK7W1KJ1CvBz%2FgNS4I5ZMWRt8Vaqm%2F5PaJ1mRY%2B3LynpeUke63nrbNOc20aLdhSOjl9GWHgBwekZEd8FyDw9Y8HExxINp2dgDszwN3lVlsZmzIvEt9ubQQpUdU9BTgpxqTwpl3E5Wc6MEG0t7t%2BmJGBXcc4N0lOaTPmKWbwDNizYKoHSoxWBXsEwYYyRoaoGXQZPLNktrcWaBEM1uHUCTiLBnyF8yFBuwie8sr8%2BBWt%2BLktFfQjTDq57HZBjqVAVFszb8k0E6Q3W7EYDDqQuEksiYU%2BPyk9Qp6qh%2Fg3UT6JfjsJvvj%2FLXrm1Kob8DGxHXNcHlbbc5T84Ijwu%2B7rKD4qK5KzZLg%2Bc%2FRxicKipCTOZ3aGSgKKIORC0lleOyVn8x8wXghX6ReHQyFHGkYXMPeV2hlqxhZwcpDU2eQUyt5mmoB%2FCSUiwFzZFSVzw7PYho0z8Ug&X-Amz-Signature=acad5adead87c49548497b92c230f78c635281958b914a84eb2eb61d1095d48c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=dfd6faef3db1daef&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T3LYTLN5%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCKJqbpoZ1Cw5YgnErPCCReWK8pu7PwpJCaDtjSH2b7%2BwIhANt%2BSRupQ02nMi2gHdZkhBiRD0Q4dZ1s7CvAUkVSNIJ%2BKo4ECFIQABoMNjM3NDIzMTgzODA1IgxnQRrbVjJjsR85QRgq6wP6YKMofTlWpNluO1%2B2MfcCiRBjn%2BJzIdOGMkYwTBYr0Z2mTfvgi7HOCs5fu2lfWy9OipMn44Q9ExWcto1Rm8I2WIxZHnosNtp7Y2WfkNJ8zS03aQ5sgLXkgZC5z%2FpUwjtyamAeAItUYD%2FNHiT%2BKPybjImfi5i7tyGEm6kYnIKetURng8OJ4OnRAbgOInqNZxKhK%2FbhOaG6tMAbpr4VFtE%2F7RaRnp0v0dme1ONVZdCUSAdty6vvUBJYYb%2Bvnv5RxJNGpPmQynm5LbTPA0yu627wXh0raWZh%2Fi3MEohWaTozZrDfOxqxAdx%2FGKjCkrmc7WqQMhs4U%2BB53pW0xCBcN1FikFenV6Ta6AaKOXRDEnA6LvClPfcgNyXwfg3cBrKZf0uI96PHDjOYUo3nCLXBT3lOQaW4sViK7W1KJ1CvBz%2FgNS4I5ZMWRt8Vaqm%2F5PaJ1mRY%2B3LynpeUke63nrbNOc20aLdhSOjl9GWHgBwekZEd8FyDw9Y8HExxINp2dgDszwN3lVlsZmzIvEt9ubQQpUdU9BTgpxqTwpl3E5Wc6MEG0t7t%2BmJGBXcc4N0lOaTPmKWbwDNizYKoHSoxWBXsEwYYyRoaoGXQZPLNktrcWaBEM1uHUCTiLBnyF8yFBuwie8sr8%2BBWt%2BLktFfQjTDq57HZBjqVAVFszb8k0E6Q3W7EYDDqQuEksiYU%2BPyk9Qp6qh%2Fg3UT6JfjsJvvj%2FLXrm1Kob8DGxHXNcHlbbc5T84Ijwu%2B7rKD4qK5KzZLg%2Bc%2FRxicKipCTOZ3aGSgKKIORC0lleOyVn8x8wXghX6ReHQyFHGkYXMPeV2hlqxhZwcpDU2eQUyt5mmoB%2FCSUiwFzZFSVzw7PYho0z8Ug&X-Amz-Signature=fab8aad6cb52fc660402d00dd9e18dc1eca409d48f8774354f4357804f2e9ae5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=811040b88c6fe401&x-notion-source=api)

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
