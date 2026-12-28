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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666G6SOSL3%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIA57D1REev5v0mJXxaDvbyj11XJMw25W5%2BmnWzutPes%2BAiAD9XLN9brs243qdZF9mZiWR8nSnwe1MEtOclCTsjHjaSqXBAiy%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMXzHkrjjRP0HUeVmrKusD1kU13MN39lI7ciMaCCcu5dEF%2B25Vd%2BUjCBM0kz7hW%2Ba%2BgD9bRnTlTKQgcetRxOMp2cx%2FDtGYL672S%2BRaMLS7PF5CRoM3V7GFi2pMItATDG5O2GaPNGSGM5OcFmmZcd4U1xm9zIhKdKTIEKzEyDsx6UDNF0hBkIbjJZQjlF0ENS5OECsoZQdcpQ%2Fp4onCaKVDQOBqWdidRBxjaJ7oK%2Bfh4PPD6Xx8IkFle%2BJxUyQV9lCfYNuGzgV9me3WafbNHUrqmFc5vZJafWhabal%2FSVVI%2BInhUk3JG5XbAfBS4qfXxyvVZdZyRJmCnJG6uH3KUYJmkxcNKrJLWmoX2kTD7MiyogM7ufe1vkJfIz9ahbFckrg2tJEZgEFpvI9JrRGB77f%2B3ieGUjfNnWEa6a0CwMkPrU9KyzQ79Ka8F%2Fx4aEcggjEopIki4pq146HhdftdWR%2F%2Bucg%2FFtyYcpYAeDBbzXs0QOc4ltrzstZYG3QRigiDy%2BsqXc4zcNrS36N1KCxZFeGblDs0wF7blbVcJY16jNtn1X8WHnTiz2vuw5JFWxwsAW%2B9P%2FAi8I1rFkPBp%2BJbe3WuRr%2BLJLrH0IzFIUK6XEHJsAJmms8bfSgMw5yTexhVh6oi9rOj5X1ljBKRBFFcR8BUEjSESTAqGcKbJtQwvvzG2QY6lwH7ZgGs%2FKkzksqqhx%2F5H%2FbdbbDrTnkIkGrXyjp1%2BYE81rynOfmT0TCTOZWLYPFynQZmu2962VmtJ9ZmettZLI8s3F1d7G87YafG%2BQpQKyYvn49slvsPb32m%2Bk1DSIaDFisfAa1fUG9SQqJJp6aaiEjizTN85qOS5BdW8wWPTKF6Nkrz3OTBBdLy6fux6Jua%2Bl%2Fi1LkES4Oh&X-Amz-Signature=407c0297c54d8c0971bdc280dfb770d7c95cf09eb6891993fcb5ba567ab194d2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4939e8a34bc20eec&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666G6SOSL3%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035030Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIA57D1REev5v0mJXxaDvbyj11XJMw25W5%2BmnWzutPes%2BAiAD9XLN9brs243qdZF9mZiWR8nSnwe1MEtOclCTsjHjaSqXBAiy%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMXzHkrjjRP0HUeVmrKusD1kU13MN39lI7ciMaCCcu5dEF%2B25Vd%2BUjCBM0kz7hW%2Ba%2BgD9bRnTlTKQgcetRxOMp2cx%2FDtGYL672S%2BRaMLS7PF5CRoM3V7GFi2pMItATDG5O2GaPNGSGM5OcFmmZcd4U1xm9zIhKdKTIEKzEyDsx6UDNF0hBkIbjJZQjlF0ENS5OECsoZQdcpQ%2Fp4onCaKVDQOBqWdidRBxjaJ7oK%2Bfh4PPD6Xx8IkFle%2BJxUyQV9lCfYNuGzgV9me3WafbNHUrqmFc5vZJafWhabal%2FSVVI%2BInhUk3JG5XbAfBS4qfXxyvVZdZyRJmCnJG6uH3KUYJmkxcNKrJLWmoX2kTD7MiyogM7ufe1vkJfIz9ahbFckrg2tJEZgEFpvI9JrRGB77f%2B3ieGUjfNnWEa6a0CwMkPrU9KyzQ79Ka8F%2Fx4aEcggjEopIki4pq146HhdftdWR%2F%2Bucg%2FFtyYcpYAeDBbzXs0QOc4ltrzstZYG3QRigiDy%2BsqXc4zcNrS36N1KCxZFeGblDs0wF7blbVcJY16jNtn1X8WHnTiz2vuw5JFWxwsAW%2B9P%2FAi8I1rFkPBp%2BJbe3WuRr%2BLJLrH0IzFIUK6XEHJsAJmms8bfSgMw5yTexhVh6oi9rOj5X1ljBKRBFFcR8BUEjSESTAqGcKbJtQwvvzG2QY6lwH7ZgGs%2FKkzksqqhx%2F5H%2FbdbbDrTnkIkGrXyjp1%2BYE81rynOfmT0TCTOZWLYPFynQZmu2962VmtJ9ZmettZLI8s3F1d7G87YafG%2BQpQKyYvn49slvsPb32m%2Bk1DSIaDFisfAa1fUG9SQqJJp6aaiEjizTN85qOS5BdW8wWPTKF6Nkrz3OTBBdLy6fux6Jua%2Bl%2Fi1LkES4Oh&X-Amz-Signature=6b99d577129efaaf575bda6e7465ee41ed8aaea61bf4c22865aa7e3290999128&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=86d15dec3fa2927b&x-notion-source=api)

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
