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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RK6PDZP2%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T225902Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJGMEQCIHG%2FoeIqRC64eavKBFPsLCw%2FeI%2BC%2F6g1WXkAXzHzQGe8AiApNuRWRSzgncr2ai%2Bj3AzTyA7RFRO%2FLFEI%2FfCujY%2B0aCqOBAgmEAAaDDYzNzQyMzE4MzgwNSIMTPlk3gYPP8utnYvBKusDBW9H3sflckInILLc2dzo72%2BJgN%2F48KgI27tSaQLRlMs4NiZUxOzcWxMTjithBS%2F63InqDIaBR4YGzw9R5GzqkqppxIdbdyiKdtuhy%2BesRTfBXCEecgDIy655kAN4%2Bnl8JxaV2reZC7uJTNF2n4cOE9ASJbCHO%2BnOK%2BqVNNfoYGVNJy85dkGRGDtY52z8DFR7wqfnZ%2FWNlWD8u4TId7l1uSWeOm7qScy4Es%2FbzU8DNYS4oVFMOs4p8gsCAygSv3VaAukhhQNjSl4k6ohlgcA0mxQCQgglnr7a3yDW%2Fzs2Q%2B8n7jslw%2BqDoZZ7gJNREJm56otk5dle67QhcK5yuOCASgdmESEd21HpxLLK2Dfej7dVqBeVG%2BF5XumKFGclds%2Fg3pM%2BzdZFcH4EkNyqu58tN5CejJoo4AP48Z5HFZHcBinv6Rm9cUvVIjy9zIJYQXO2nWUXU1%2FZBEMtsqVtPht3RMv4O4Dl%2FLJEznW3ikYaxy62ajnvp4KC9BG5ThcBP9FPfKfCIDCq0Pl73MVY80gd7G0Hn2M6YsuO9NyruxHAg5bxb8uME%2F%2FyRlG%2FUIOGYSp5bp46HF5JeYTybNHdtcbAE6%2FsX02Qbt01Zs9I4HKcwwYTgKAMo3h1i1gshH2duZ6bIGVDUe9dHeTgpmgw8Krg2QY6lwGo%2BVadZBKEDhtzyR603v2HJl0fxnQx%2BaXqhM5k5EDPL%2FnyGSOGmNC1JFsvLJNo%2Fc4vwAZfhF9UyAN4W2yVUSOnDvysMwS6fZR4qy8%2B0DShJQcjqyTZXe%2F%2BrRI%2Bz4uc2up37FmwrMVc6494l9mtZGKZOTFVU7OPjmFFKfkPcVuJiuHgvWIdhkG0wrmMZEEfa9Tc3zg14gUx&X-Amz-Signature=71a775e7f0d05940686b0c0d28df583a28a8bf42d19da0cf7994def06fcab0aa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d70ef7eb36a7cb5c&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RK6PDZP2%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T225902Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJGMEQCIHG%2FoeIqRC64eavKBFPsLCw%2FeI%2BC%2F6g1WXkAXzHzQGe8AiApNuRWRSzgncr2ai%2Bj3AzTyA7RFRO%2FLFEI%2FfCujY%2B0aCqOBAgmEAAaDDYzNzQyMzE4MzgwNSIMTPlk3gYPP8utnYvBKusDBW9H3sflckInILLc2dzo72%2BJgN%2F48KgI27tSaQLRlMs4NiZUxOzcWxMTjithBS%2F63InqDIaBR4YGzw9R5GzqkqppxIdbdyiKdtuhy%2BesRTfBXCEecgDIy655kAN4%2Bnl8JxaV2reZC7uJTNF2n4cOE9ASJbCHO%2BnOK%2BqVNNfoYGVNJy85dkGRGDtY52z8DFR7wqfnZ%2FWNlWD8u4TId7l1uSWeOm7qScy4Es%2FbzU8DNYS4oVFMOs4p8gsCAygSv3VaAukhhQNjSl4k6ohlgcA0mxQCQgglnr7a3yDW%2Fzs2Q%2B8n7jslw%2BqDoZZ7gJNREJm56otk5dle67QhcK5yuOCASgdmESEd21HpxLLK2Dfej7dVqBeVG%2BF5XumKFGclds%2Fg3pM%2BzdZFcH4EkNyqu58tN5CejJoo4AP48Z5HFZHcBinv6Rm9cUvVIjy9zIJYQXO2nWUXU1%2FZBEMtsqVtPht3RMv4O4Dl%2FLJEznW3ikYaxy62ajnvp4KC9BG5ThcBP9FPfKfCIDCq0Pl73MVY80gd7G0Hn2M6YsuO9NyruxHAg5bxb8uME%2F%2FyRlG%2FUIOGYSp5bp46HF5JeYTybNHdtcbAE6%2FsX02Qbt01Zs9I4HKcwwYTgKAMo3h1i1gshH2duZ6bIGVDUe9dHeTgpmgw8Krg2QY6lwGo%2BVadZBKEDhtzyR603v2HJl0fxnQx%2BaXqhM5k5EDPL%2FnyGSOGmNC1JFsvLJNo%2Fc4vwAZfhF9UyAN4W2yVUSOnDvysMwS6fZR4qy8%2B0DShJQcjqyTZXe%2F%2BrRI%2Bz4uc2up37FmwrMVc6494l9mtZGKZOTFVU7OPjmFFKfkPcVuJiuHgvWIdhkG0wrmMZEEfa9Tc3zg14gUx&X-Amz-Signature=716e51517afd750b83eeff99c8b1ca1ec2e843e43f6d7e36ce3d90ed349a672e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c33f65eca12a5844&x-notion-source=api)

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
