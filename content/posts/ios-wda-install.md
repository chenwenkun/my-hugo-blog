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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664LTUGPQP%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030115Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIQDc0zJRTMEHHZXPgiJRw0efBiRXKxlpO37f1L7H5N%2BtRgIgfdpenNE6eOXZ7CqjLtbFHE8girfqwIJFKnLjv13VUNAqjgQICxAAGgw2Mzc0MjMxODM4MDUiDPWNR%2FOChqFJopZ9pCrrA5mbk6Ln454jlMjNqiCUiIfPPhIraBGL%2B7LdnJybgiI2oWxuqxvrF7QoLhwjpZPyCMHQnpcNQgnc61%2B3GwPThUggovuu027NcWKbAyNxtMx1SyNsd5f3HbHCkU1HEeXnmnAlA7ws9AzhTijDrakF7mIJXGL5mOeqBD7S%2F5LT6xd8umZKGSxfId7BUdKA59%2FGoDKGmBuUiJBUCxcD2GuXS5DI%2BbXCm3izT%2B2NwSf85OK3y990uhTF%2BH5bni4rs7FZdPeBrRTaRgA5UIdyCZRvO%2Bf3Yd%2Fj9F1sxR9eceLtEQD%2F1e8LQSnxVunN216%2BxBsJzfYsoQQtxR0LvpFyV722ISaDLP1cAA%2ByKGJxoTIzSyx%2B5MdxEBk49cmNHaYVjER2y%2FjMb%2FwhlzONTb811CGLOsPCSnK1hedKbDLm%2BFic4y9jz1ppEXHWEScvoF%2FvfDFsruezysjqG4fKH4TiipftYVOTtpwjfDbwwEL%2FMDv8rqJu41VoLVZe9McbgObqB9U%2B8650duBqGCoEDU3heu1vc9iDKTOipiIllyhkKOGklSdkQ00RZC8YD7J0ELOga7jwwck9hQ%2BNRvTbB%2F1E6L%2F0RMl75KXgPoQfqaYgMQBVLXclR6FppDicOBpCNltupAJlSRPCx96LGbLQGuJaMIGDotkGOpYBlTA0PtkFUaVJeudbjT7H48bCL%2FKOShfEvRLRWCYxnQfKJ18MGfJCHNDuaAoMH57hr%2BpbmDFti%2FJqC6m4J1PaI6Koiz2PN0JfH9lkgD24WAiDps7vXHJU4rJUCpeTsBqhsia5qvTBpZsfxjf3TO5fKycLAyHdipHNXw%2FHsWkiGmVvxalz7S3eKbE1dykjp9dGCjuhSo4R&X-Amz-Signature=a056416848692f012913ef8b771bc64678ff98aa8e7ee7942206ec674f91ba32&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8b5c342e78d92495&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664LTUGPQP%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030115Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIQDc0zJRTMEHHZXPgiJRw0efBiRXKxlpO37f1L7H5N%2BtRgIgfdpenNE6eOXZ7CqjLtbFHE8girfqwIJFKnLjv13VUNAqjgQICxAAGgw2Mzc0MjMxODM4MDUiDPWNR%2FOChqFJopZ9pCrrA5mbk6Ln454jlMjNqiCUiIfPPhIraBGL%2B7LdnJybgiI2oWxuqxvrF7QoLhwjpZPyCMHQnpcNQgnc61%2B3GwPThUggovuu027NcWKbAyNxtMx1SyNsd5f3HbHCkU1HEeXnmnAlA7ws9AzhTijDrakF7mIJXGL5mOeqBD7S%2F5LT6xd8umZKGSxfId7BUdKA59%2FGoDKGmBuUiJBUCxcD2GuXS5DI%2BbXCm3izT%2B2NwSf85OK3y990uhTF%2BH5bni4rs7FZdPeBrRTaRgA5UIdyCZRvO%2Bf3Yd%2Fj9F1sxR9eceLtEQD%2F1e8LQSnxVunN216%2BxBsJzfYsoQQtxR0LvpFyV722ISaDLP1cAA%2ByKGJxoTIzSyx%2B5MdxEBk49cmNHaYVjER2y%2FjMb%2FwhlzONTb811CGLOsPCSnK1hedKbDLm%2BFic4y9jz1ppEXHWEScvoF%2FvfDFsruezysjqG4fKH4TiipftYVOTtpwjfDbwwEL%2FMDv8rqJu41VoLVZe9McbgObqB9U%2B8650duBqGCoEDU3heu1vc9iDKTOipiIllyhkKOGklSdkQ00RZC8YD7J0ELOga7jwwck9hQ%2BNRvTbB%2F1E6L%2F0RMl75KXgPoQfqaYgMQBVLXclR6FppDicOBpCNltupAJlSRPCx96LGbLQGuJaMIGDotkGOpYBlTA0PtkFUaVJeudbjT7H48bCL%2FKOShfEvRLRWCYxnQfKJ18MGfJCHNDuaAoMH57hr%2BpbmDFti%2FJqC6m4J1PaI6Koiz2PN0JfH9lkgD24WAiDps7vXHJU4rJUCpeTsBqhsia5qvTBpZsfxjf3TO5fKycLAyHdipHNXw%2FHsWkiGmVvxalz7S3eKbE1dykjp9dGCjuhSo4R&X-Amz-Signature=6420dd6be281168b340e0dac9257b525b417defeb72b3a2294b1ec58a2546ec3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bfe0f82860b880ea&x-notion-source=api)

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
