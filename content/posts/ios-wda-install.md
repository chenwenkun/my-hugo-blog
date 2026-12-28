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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZD7SWFLA%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T150247Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBZK8TIHoBjot2RuWVC6nuX%2FdMGOrBeyAnV7bTYkJr1hAiAYS8svFqbcO5OtAzjWJZPB8nDJf2YqJguduZxOTMNS2yqXBAi%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMQ4MufanG4Hn8cY84KusDp0l9AgLoQcCssudoUqbB1kjXo4hTYDJ6ioeez3zH1%2FWAs%2Bg6BjjIv1d4OiqJGLIda2ARUvn8w9lKkJvLvfnzVBuwxKbT7SVGoVgAgEY3cNytxWV0c7sp1mQguGnKCRvgzgoqeh8F6NIMK2Pw3NlgErx7O9IFdssK8Ic%2BWFQQUg61wIUNHIubPkmsHOn3zuiMdu%2BPhmpqmM48KXUpLlhQImM8YAXgtP77f4fuHepHG4rLvr7dCAcgqXL7UyAhEabZStXpolUq0ucMJmgFO%2F%2FQofAPxthti7JzRpWl9xm1nzDJQxMjtvkUaW0cdIrAUbA3WL%2BHmtANRVHzLprJjlK6QQ%2B4YuuuZLumncZMSGzVuZXPMlLSLIV1qLzhtByAHUHF9inWEbshPEFHJzKXf3qQ5Nhvv0%2Fx%2FxveYNIxTuFVAmHiDxoyzOcCclL3dJ2%2BOi%2BDg518cZL6o%2Bq5n6X%2B68T9rE80u5pVd4sghCuHXtcaomHzVbqnsJLTRsDTSd3UZb7VYkbGMbTbGV%2BRQKu5Z0W8%2B8LMXIGH0gIeYdOz6cmwMeyFs9nD6zkoFW8I3XvkFC750d97bl7xQh4GOtpaYV2RbiTRgexdR%2FMM5Jrui43trUrYG0P4aXhfxZW8lBTVoDfr0iibwEMjOFkRZmQwiMzJ2QY6lwH4phoqrEeLNmFx3n%2ByB7vhmxK%2F1MNf%2BUYVBhMtYryaFnzQZiqiT4O6ozDLNM8j4lwJXWBvRtkH3%2FHVN2tdc2OOqK%2BTfqDwzO5vNZXejqOo%2BsS0Uzb4YZvWDZnz1jA2%2F9DMI51oaM7Aamfr%2B86cbHucN8EpWqCw0tOSYtuYsptyptfpWya0SPolQPqZk3BZ0zkosuQO0BiV&X-Amz-Signature=a65c122042a92b700ebd098a091ace41cac6a5942923af6c34086e9902cdcb16&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ca25abadf8a459e9&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZD7SWFLA%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T150247Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBZK8TIHoBjot2RuWVC6nuX%2FdMGOrBeyAnV7bTYkJr1hAiAYS8svFqbcO5OtAzjWJZPB8nDJf2YqJguduZxOTMNS2yqXBAi%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMQ4MufanG4Hn8cY84KusDp0l9AgLoQcCssudoUqbB1kjXo4hTYDJ6ioeez3zH1%2FWAs%2Bg6BjjIv1d4OiqJGLIda2ARUvn8w9lKkJvLvfnzVBuwxKbT7SVGoVgAgEY3cNytxWV0c7sp1mQguGnKCRvgzgoqeh8F6NIMK2Pw3NlgErx7O9IFdssK8Ic%2BWFQQUg61wIUNHIubPkmsHOn3zuiMdu%2BPhmpqmM48KXUpLlhQImM8YAXgtP77f4fuHepHG4rLvr7dCAcgqXL7UyAhEabZStXpolUq0ucMJmgFO%2F%2FQofAPxthti7JzRpWl9xm1nzDJQxMjtvkUaW0cdIrAUbA3WL%2BHmtANRVHzLprJjlK6QQ%2B4YuuuZLumncZMSGzVuZXPMlLSLIV1qLzhtByAHUHF9inWEbshPEFHJzKXf3qQ5Nhvv0%2Fx%2FxveYNIxTuFVAmHiDxoyzOcCclL3dJ2%2BOi%2BDg518cZL6o%2Bq5n6X%2B68T9rE80u5pVd4sghCuHXtcaomHzVbqnsJLTRsDTSd3UZb7VYkbGMbTbGV%2BRQKu5Z0W8%2B8LMXIGH0gIeYdOz6cmwMeyFs9nD6zkoFW8I3XvkFC750d97bl7xQh4GOtpaYV2RbiTRgexdR%2FMM5Jrui43trUrYG0P4aXhfxZW8lBTVoDfr0iibwEMjOFkRZmQwiMzJ2QY6lwH4phoqrEeLNmFx3n%2ByB7vhmxK%2F1MNf%2BUYVBhMtYryaFnzQZiqiT4O6ozDLNM8j4lwJXWBvRtkH3%2FHVN2tdc2OOqK%2BTfqDwzO5vNZXejqOo%2BsS0Uzb4YZvWDZnz1jA2%2F9DMI51oaM7Aamfr%2B86cbHucN8EpWqCw0tOSYtuYsptyptfpWya0SPolQPqZk3BZ0zkosuQO0BiV&X-Amz-Signature=81fbba978735674f820cdb470931d10ab7ecd2e7baaa5a30e7b1b413fb5ebda1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=041e79eb1e144b70&x-notion-source=api)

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
