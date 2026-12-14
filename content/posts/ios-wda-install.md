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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Z5OSMEOJ%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T025224Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCo4G4f1OmUYVlDFJedit2NcgsCz2Wxkl3HPQACoqfd9AIhAPcVLY8augmzm6u%2FCvXLcCcgZ25Ze2TgEklcpRtu4luxKv8DCGIQABoMNjM3NDIzMTgzODA1IgxjSyGk1EIQU5ftnBwq3ANNmRPokGMhpA4Gk7yXzGV6eiLRdDZDtCmfNWJv%2BHRecp0iS%2FxlYEKeNherXrqxLVyHRVHT4o3E5kIqH2eYRAzNV8vbknrNvynZjEkSw4RbtfielLChI%2BNKuUzEwkrGW0Mwk0RVp4D8f8NrmAiL%2BALfvKszmxTbk2qCQjdPyujFNN1TNfh0y8u0UNwTxCoUdg59oHTZ%2BftIvt3VihR6Uo6loMXmOn03BWD2bNWRRcBy2dEsSesMOKbxUP7a9WufuSGXuhTIvPSafqwP33UqDDYYuA1cDrcvNuXLrrLuN8gkh5TLYaZgDCL%2F%2FAj4S2gUtIGm2cCbBs76xg51SrcXopOGeEVf658S5yp6Em%2FpMNZHu88IVHRQShyfSO4AfsmOcYFnvAv2adHbHb0YhxarXa%2B9WzWC6GdDL0xeRoMVA0siOpbd2kb8PqKB4%2Be8XFabrFVQv5mnS0OyoPontuzJJVPhr1201P7wqZuzxhfe%2FZjZiJ8MylRW5YiX2VIwSB68VxkAxoxCy%2B%2FsuRZXyTlZ1p581nvNziSHX9%2F0mGRb3fTHLzTxNlfYj5Y5dI3wW5W49XkbDfUSC7gS6Isz7r2cT9rYMAVU9qRCCJxD1NENLgqbtqErtn8JkCIeQ0yTTjCoif3YBjqkAT4zQNa2iGsPhMgu0puWlnFVw3bs%2B8NoTPJ87WPJozXgKYDGOle9yy3kk6BY%2FFu2t2BOug%2FnzGs5qZansCnb2k3gaFr2tv5YxF1q0XqnlN0GWjRO1v6q1axhvgZjXj0GWyQjYUyZJtVIK7cEH%2FOW%2BMCU9JiMKHOB8wKMBwxAzGqQJdBmBcLzuBuMKFnnLbEFRGg6yd4kDB60Ll0ezs%2Fn1YEsKzn7&X-Amz-Signature=3d1874fd4bd929d5a2aaa410bb2a79910a91de7b3f7ae5b7c3f37c6a11e450f1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4fd5f0f242ca7901&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Z5OSMEOJ%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T025224Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCo4G4f1OmUYVlDFJedit2NcgsCz2Wxkl3HPQACoqfd9AIhAPcVLY8augmzm6u%2FCvXLcCcgZ25Ze2TgEklcpRtu4luxKv8DCGIQABoMNjM3NDIzMTgzODA1IgxjSyGk1EIQU5ftnBwq3ANNmRPokGMhpA4Gk7yXzGV6eiLRdDZDtCmfNWJv%2BHRecp0iS%2FxlYEKeNherXrqxLVyHRVHT4o3E5kIqH2eYRAzNV8vbknrNvynZjEkSw4RbtfielLChI%2BNKuUzEwkrGW0Mwk0RVp4D8f8NrmAiL%2BALfvKszmxTbk2qCQjdPyujFNN1TNfh0y8u0UNwTxCoUdg59oHTZ%2BftIvt3VihR6Uo6loMXmOn03BWD2bNWRRcBy2dEsSesMOKbxUP7a9WufuSGXuhTIvPSafqwP33UqDDYYuA1cDrcvNuXLrrLuN8gkh5TLYaZgDCL%2F%2FAj4S2gUtIGm2cCbBs76xg51SrcXopOGeEVf658S5yp6Em%2FpMNZHu88IVHRQShyfSO4AfsmOcYFnvAv2adHbHb0YhxarXa%2B9WzWC6GdDL0xeRoMVA0siOpbd2kb8PqKB4%2Be8XFabrFVQv5mnS0OyoPontuzJJVPhr1201P7wqZuzxhfe%2FZjZiJ8MylRW5YiX2VIwSB68VxkAxoxCy%2B%2FsuRZXyTlZ1p581nvNziSHX9%2F0mGRb3fTHLzTxNlfYj5Y5dI3wW5W49XkbDfUSC7gS6Isz7r2cT9rYMAVU9qRCCJxD1NENLgqbtqErtn8JkCIeQ0yTTjCoif3YBjqkAT4zQNa2iGsPhMgu0puWlnFVw3bs%2B8NoTPJ87WPJozXgKYDGOle9yy3kk6BY%2FFu2t2BOug%2FnzGs5qZansCnb2k3gaFr2tv5YxF1q0XqnlN0GWjRO1v6q1axhvgZjXj0GWyQjYUyZJtVIK7cEH%2FOW%2BMCU9JiMKHOB8wKMBwxAzGqQJdBmBcLzuBuMKFnnLbEFRGg6yd4kDB60Ll0ezs%2Fn1YEsKzn7&X-Amz-Signature=1edf5cf7ab0a0e40570c08fd8d4c703a1f81a82a937515c6bedf7e624ec8177e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fa1efdfa3698731e&x-notion-source=api)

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
