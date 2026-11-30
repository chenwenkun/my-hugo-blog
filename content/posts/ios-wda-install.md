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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SHXTICPF%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050016Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEgaCXVzLXdlc3QtMiJIMEYCIQCw3MORh9MPDpwFg9oCjy0mM7o1fwLkkAlaXDKkzhh%2FlAIhANEMQ0utmsJoFQA%2BkUzdefrvOLTlGEtVPqTQQa6GoH2wKv8DCBAQABoMNjM3NDIzMTgzODA1IgwrVca%2FD7%2FXCEGdgY4q3AO4eFvxffU%2BmnUCtnxv8Ed9rHlK6GiNMzLKlTSOlBgLuu99yfufBkHC5h8I4hDCn2XHEv8DE%2FPzNsBScyBCfZd0gPUTC9pCrUVwMNRJDebh6td4pQNEAW8OuJ8RmPvRUGsid3q5XOrW2IqFlrshgDygqMtbBHTcd%2FN4jlT%2BlGrdh5BVIESShVppkr5Jvo7pSNEKuTOWJ35xSAt0et0UC4bvyMRVkWQNO%2BTKwFzqSEl9FcwnlBKg7sLw7DbJwNBZJrGBUlnh2%2BUDUQCKzMvhmUjvQx1JGly7LM3crOfc1omyebh5%2Fti3YLzKcGFrP6SZE4RiJFi%2FnTLhtelUfDdnUHaZsJyy%2BZbW3G%2F%2FqWRcW9C0GLeg1XUcv6hb3Mes1vNoYR6fEyX%2FeX07ti%2FwrHMEoPCuG9xwoxMs3O%2B3iDFJA4hSTqi1zadD%2FX7o3Xy1lT9wZU8RhLDHSGVerIB1IGIYxB146HZUIPtGBjYhu4GiBERd9D2KZ4b6PdKqV1iI0WpGJQCyyDalRBp8lMDvzGm%2Bx%2BFldB7ZMaN6d3FsN2oWr73xbxdyfVidINNzTOq8sJHkUaMwTR4LzwYJpNrdLREIWpJWTj05aEs%2FDVTd6SlaCTo0Xn8g8Jv1ilsrZVw8ijD39LLYBjqkAZFh4sJCbVEhiM99%2BC0%2BKhmScAgm%2BO93GKOGCBNbYPLotqAP4l4du5atiMUL%2BKzMvDZwExhm0C2klimCH3%2FSincbmu2lQXKWPQP6sTXvp3OGfYe757PiONK7aJ8g3MiDP0OPGL0ofQ%2BWgf%2FjTysB%2BKN3p6viLPEdzBr4i1WZhgW3rCoxZnHYSMkaUG4rLP13fFHCHG3ySVPsirSStuK0CvdTO5CU&X-Amz-Signature=0ca602df74862402a6286f6a297abb1d5bef6ad79a3e3d2e566ced00e45d8793&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SHXTICPF%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050017Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEgaCXVzLXdlc3QtMiJIMEYCIQCw3MORh9MPDpwFg9oCjy0mM7o1fwLkkAlaXDKkzhh%2FlAIhANEMQ0utmsJoFQA%2BkUzdefrvOLTlGEtVPqTQQa6GoH2wKv8DCBAQABoMNjM3NDIzMTgzODA1IgwrVca%2FD7%2FXCEGdgY4q3AO4eFvxffU%2BmnUCtnxv8Ed9rHlK6GiNMzLKlTSOlBgLuu99yfufBkHC5h8I4hDCn2XHEv8DE%2FPzNsBScyBCfZd0gPUTC9pCrUVwMNRJDebh6td4pQNEAW8OuJ8RmPvRUGsid3q5XOrW2IqFlrshgDygqMtbBHTcd%2FN4jlT%2BlGrdh5BVIESShVppkr5Jvo7pSNEKuTOWJ35xSAt0et0UC4bvyMRVkWQNO%2BTKwFzqSEl9FcwnlBKg7sLw7DbJwNBZJrGBUlnh2%2BUDUQCKzMvhmUjvQx1JGly7LM3crOfc1omyebh5%2Fti3YLzKcGFrP6SZE4RiJFi%2FnTLhtelUfDdnUHaZsJyy%2BZbW3G%2F%2FqWRcW9C0GLeg1XUcv6hb3Mes1vNoYR6fEyX%2FeX07ti%2FwrHMEoPCuG9xwoxMs3O%2B3iDFJA4hSTqi1zadD%2FX7o3Xy1lT9wZU8RhLDHSGVerIB1IGIYxB146HZUIPtGBjYhu4GiBERd9D2KZ4b6PdKqV1iI0WpGJQCyyDalRBp8lMDvzGm%2Bx%2BFldB7ZMaN6d3FsN2oWr73xbxdyfVidINNzTOq8sJHkUaMwTR4LzwYJpNrdLREIWpJWTj05aEs%2FDVTd6SlaCTo0Xn8g8Jv1ilsrZVw8ijD39LLYBjqkAZFh4sJCbVEhiM99%2BC0%2BKhmScAgm%2BO93GKOGCBNbYPLotqAP4l4du5atiMUL%2BKzMvDZwExhm0C2klimCH3%2FSincbmu2lQXKWPQP6sTXvp3OGfYe757PiONK7aJ8g3MiDP0OPGL0ofQ%2BWgf%2FjTysB%2BKN3p6viLPEdzBr4i1WZhgW3rCoxZnHYSMkaUG4rLP13fFHCHG3ySVPsirSStuK0CvdTO5CU&X-Amz-Signature=a30cf623d3c0e55364a3a1f52ad06fbd0b61e47c840d3a8c67a5b8b87b4b697f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
