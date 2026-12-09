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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667HY24AUH%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T193743Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDQaCXVzLXdlc3QtMiJHMEUCIQC55ZzWQ2USyoldYzpBTJ7uuatVmDOdUlJj3y1LHqzZdwIgWUmKnaep8A8fgjtdEk7xDiX9sI3BRpqFHjKnWhdsaYwqiAQI%2FP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIDLkYGuCi6WcYvImircAx64HN86tryyRjSjdEmo0dopAGzluD%2BkGcIaem4Cx96g0hrZ8wEWMZ%2B%2BIusIt3zJd%2BS7cyadkNHnA4LJ4Go2MlPfmRPAhnm7SGMYoe1mtn6ETNmpFuEAFQN0L9eQ6Qf14Whw9D7WKvKRP50dukk1Puuc6vt9P6bx7r5d9KU6LEIfyTj4sb4IZNac7FiGq7vUnyEDju1KtQ%2BwGA4EY3vM2jrMh0gTbGabL9m0SGB%2BynoBBqxMDv0NLazEMUYZAp%2BvH5F8mcC0Pm%2Fy5%2FEwEzW2xMITtnRjLDoFCtK8zK%2F79w0wjSneMdMch0uM6bD2sri2xNIqCW6MvqYGskHz9PPWRcIpKg5t9LjbgHzJxOJpojuGaqOeA%2Bm2ZECUuJmbtX8O7eX3e56ByW6cPQ2E5bvaWloxyb%2BPYsVcAnBHTgT1CWapqkhrBrLSSG%2F1CZp0hli8nOjlALdZXg0nkKgMtDKDXZbhXbtu8FUbLsAUDkT4U5DTRtAqgXTO0MDqfTeV7wGSWKpUV6Czh%2BQolooYFau9jMgPIHmVx7VhVSi%2F0lzk96kaRL7exiZ3IT5WMRU77iHHnL6B69SA6nviPBnto1%2FDZMnPX78sHePdeZvFoyqZddwS%2FwHy6Dww08pN019XMO3Y5tgGOqUBCmpYVPO%2FG1PDZ5nmPDAaSW8ML9FL13U%2BZAgm0jkbNIxSTfQaAD16%2BCLg2WuTl%2BJzlQZ8Pjm5qQHagvcZoeEo35NCs5HLW%2BNFXdjTeoP%2F1hsmkhT%2BAwZeIaxfJXutxmNR4fyb05QfJR%2Fiqc29M3KR%2FZ4snFkxDFRTqOZOwNktRYu8GGW9ovkvSHkRrKYOcBYQ6R4CwxTQ7kzWZprcpOfnhpeil1oX&X-Amz-Signature=1f326c4638a9b5ac7f12cf40d419a08cd5cef5fc5b2b655d754c9c9119e704b0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667HY24AUH%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T193743Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDQaCXVzLXdlc3QtMiJHMEUCIQC55ZzWQ2USyoldYzpBTJ7uuatVmDOdUlJj3y1LHqzZdwIgWUmKnaep8A8fgjtdEk7xDiX9sI3BRpqFHjKnWhdsaYwqiAQI%2FP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIDLkYGuCi6WcYvImircAx64HN86tryyRjSjdEmo0dopAGzluD%2BkGcIaem4Cx96g0hrZ8wEWMZ%2B%2BIusIt3zJd%2BS7cyadkNHnA4LJ4Go2MlPfmRPAhnm7SGMYoe1mtn6ETNmpFuEAFQN0L9eQ6Qf14Whw9D7WKvKRP50dukk1Puuc6vt9P6bx7r5d9KU6LEIfyTj4sb4IZNac7FiGq7vUnyEDju1KtQ%2BwGA4EY3vM2jrMh0gTbGabL9m0SGB%2BynoBBqxMDv0NLazEMUYZAp%2BvH5F8mcC0Pm%2Fy5%2FEwEzW2xMITtnRjLDoFCtK8zK%2F79w0wjSneMdMch0uM6bD2sri2xNIqCW6MvqYGskHz9PPWRcIpKg5t9LjbgHzJxOJpojuGaqOeA%2Bm2ZECUuJmbtX8O7eX3e56ByW6cPQ2E5bvaWloxyb%2BPYsVcAnBHTgT1CWapqkhrBrLSSG%2F1CZp0hli8nOjlALdZXg0nkKgMtDKDXZbhXbtu8FUbLsAUDkT4U5DTRtAqgXTO0MDqfTeV7wGSWKpUV6Czh%2BQolooYFau9jMgPIHmVx7VhVSi%2F0lzk96kaRL7exiZ3IT5WMRU77iHHnL6B69SA6nviPBnto1%2FDZMnPX78sHePdeZvFoyqZddwS%2FwHy6Dww08pN019XMO3Y5tgGOqUBCmpYVPO%2FG1PDZ5nmPDAaSW8ML9FL13U%2BZAgm0jkbNIxSTfQaAD16%2BCLg2WuTl%2BJzlQZ8Pjm5qQHagvcZoeEo35NCs5HLW%2BNFXdjTeoP%2F1hsmkhT%2BAwZeIaxfJXutxmNR4fyb05QfJR%2Fiqc29M3KR%2FZ4snFkxDFRTqOZOwNktRYu8GGW9ovkvSHkRrKYOcBYQ6R4CwxTQ7kzWZprcpOfnhpeil1oX&X-Amz-Signature=15dc97f92087d8caf9ca99eabd1fae802a5826947c81bc2498858255c503947d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
