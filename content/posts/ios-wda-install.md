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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QQZQBXOQ%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T035919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJIMEYCIQD7iWi17lkHSPTEVUSeWFAMGkS%2Bbc%2Bx%2FwXcyi6H7ikxpwIhAJABvTZOa8W6r2BUMS5gvfBKmIYGQ96Y5p9UqdSrRO8VKo4ECCwQABoMNjM3NDIzMTgzODA1IgxgP6u%2FxL7jS1Jv0Jgq6wPE18h8louDRfYUU%2F%2FTWmoI13%2F%2Fqpfue29Vrpbbntt%2F6IQepJfBBZg1C4cYoBjPVZ5hqYMGL16sCUJYdUz%2BQQIDfH%2FXPQcNlzQB%2BrZFCcqffWqnZ9z2RofyjR4M61ecW%2F6cp7sa4mxjC4f%2BcGCNFfHOsixkeRvknm4WgXq28Ga%2FDY7AyaX2aOzqDnN1HVfCOggEcuUgxdaQAErgOSOoJoNF3bxThrpIitYK%2FwjH5kORzdiTyQjMDGJqN6qVKKrKpVo643KBFc048flSU3MkYoZbjUxBars%2Bjp6dVxZ5OduFZfeYFBVWNxMjmhRfUGZDpphrakmxytbgulB3dJMb0SfvDyU0tyMB%2FysDrr9In79z1LL9K2RCYvC8buAwtNgEHc0kKNzeB0mdNIP9wLaB%2BROjetS0x4aeRxLgE8p%2BFsZuBMnOfjrcPXDNw36KavektW6pL82JVOJITo1IKLNKJmrfRaAzKwgHJplA57ILw%2FcsfLtyR44ooeQRZwmpuzmchdmnpIrnoevmnjpPM%2FpXZskOdxcG%2FsAvZh%2Bz4aiZqJMZWrlZtsauNlVsRyGfkHkQbZfR0VP8K4rBlWlFbVLFt41CplZNA34SSpKmfcGeDpPE%2B3L6n7R0jFtNIngqqRJwA6owAZ8URm4JZZHpBTCcy%2BHZBjqVAeT8xB1OVJKtvBiHlMu1btkB4Lkg65U%2BEM3GP3le8jiP0NlXyhyq%2F2HHQLKNpik9jWQf%2BTyBO2T0gI9iBTFZyr8DGu87uwcVNWmxd716brdJtD2t7dNSxgjqmUQrlWDIVlGqnmOv9H3qEblKK4pXnaIzlaMle0itNVZZU7O4BJDgDNJfnDgaXEKeXohkCVVZklysY6vU&X-Amz-Signature=8d02be8e38d112ec8be2558945daff70b1cef9fb32e28b3e2ef827a3f21d2457&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=42906bdf6a0f1f62&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QQZQBXOQ%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T035919Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJIMEYCIQD7iWi17lkHSPTEVUSeWFAMGkS%2Bbc%2Bx%2FwXcyi6H7ikxpwIhAJABvTZOa8W6r2BUMS5gvfBKmIYGQ96Y5p9UqdSrRO8VKo4ECCwQABoMNjM3NDIzMTgzODA1IgxgP6u%2FxL7jS1Jv0Jgq6wPE18h8louDRfYUU%2F%2FTWmoI13%2F%2Fqpfue29Vrpbbntt%2F6IQepJfBBZg1C4cYoBjPVZ5hqYMGL16sCUJYdUz%2BQQIDfH%2FXPQcNlzQB%2BrZFCcqffWqnZ9z2RofyjR4M61ecW%2F6cp7sa4mxjC4f%2BcGCNFfHOsixkeRvknm4WgXq28Ga%2FDY7AyaX2aOzqDnN1HVfCOggEcuUgxdaQAErgOSOoJoNF3bxThrpIitYK%2FwjH5kORzdiTyQjMDGJqN6qVKKrKpVo643KBFc048flSU3MkYoZbjUxBars%2Bjp6dVxZ5OduFZfeYFBVWNxMjmhRfUGZDpphrakmxytbgulB3dJMb0SfvDyU0tyMB%2FysDrr9In79z1LL9K2RCYvC8buAwtNgEHc0kKNzeB0mdNIP9wLaB%2BROjetS0x4aeRxLgE8p%2BFsZuBMnOfjrcPXDNw36KavektW6pL82JVOJITo1IKLNKJmrfRaAzKwgHJplA57ILw%2FcsfLtyR44ooeQRZwmpuzmchdmnpIrnoevmnjpPM%2FpXZskOdxcG%2FsAvZh%2Bz4aiZqJMZWrlZtsauNlVsRyGfkHkQbZfR0VP8K4rBlWlFbVLFt41CplZNA34SSpKmfcGeDpPE%2B3L6n7R0jFtNIngqqRJwA6owAZ8URm4JZZHpBTCcy%2BHZBjqVAeT8xB1OVJKtvBiHlMu1btkB4Lkg65U%2BEM3GP3le8jiP0NlXyhyq%2F2HHQLKNpik9jWQf%2BTyBO2T0gI9iBTFZyr8DGu87uwcVNWmxd716brdJtD2t7dNSxgjqmUQrlWDIVlGqnmOv9H3qEblKK4pXnaIzlaMle0itNVZZU7O4BJDgDNJfnDgaXEKeXohkCVVZklysY6vU&X-Amz-Signature=978a8e1433b16b7251742b5788f7f4999f23f1a1958320a593ec8d743ddf46cb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=583e79de701ae064&x-notion-source=api)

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
