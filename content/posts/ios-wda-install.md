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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBPJKXLC%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T170345Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAgaCXVzLXdlc3QtMiJHMEUCIAV%2BCz08K%2FJmuxPuShftfaWpDfqVIPonygY6LiiLZri7AiEAlQeUvZjE4SVa%2BvUHZRwjnp4BEe%2BSMHUeWiNEtAjjkRkqiAQI0P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMBIs0NqMXeNz63JZircA5RUn7WvhkMHr4AemvBgEnz1YefAXOk4ZZohcEC9sHpNLJZZLarZLG7wWZOAdIqYz8cOZMtRoVC%2FuN3E1rCNFjVt8UwOyGucveSqbyXYxutnf%2FQb8TvF2SCn%2BzPsV83bJMTT6DxFgo0kTLJu0CNeoBxO0ER19q8v2t8%2BAOVln07bzNT%2FO%2B52Whw%2Fy%2FccK%2BLy3ktFhoc48TRTqXR1aXT2FP8STUrxWcCbnjQCB52cksxlD1s7tf3t7kzDzDoNW%2FpSpp9Z%2FMlk9Bw%2FikLQ9JzmjR30VVplN84Y3Z4byPeVVBIcgOgj0f%2FMsJ6kJBuLzl%2BqFBvSD3zh1IHmZug47R6mk%2BgdNuxaW5LzGKOmjGOlIDIZ%2B%2FGTe6%2F1NCw1ExjGSB90FZI4kzg5LMgIpcggDe84EwcJ6R2hNiEROVjdOkSsJ93CbNyo%2F%2F1LOgyShiiPG3RcNat74IlJ%2Fkl2nWfKZw7V2mlowhKh3Z6NB13T30d2FKdwIP%2BangvwcIfv%2FovKjQFUfRvIuFZsbPyzthmG5r8IpY3ip%2FEpixTLs75vqzTWbzF4D%2BFyKN8p6jyCz0BI2nvsS8%2FYbDkTFcbJpvTwYClQY50cI0WqceVHJqPNnMTzznFm2oF1pmaISakij4v5MLapldkGOqUB7oYg4cONFM%2BBc%2F21MYFmBjqpppWsc4TvcciijSmTIoYmo%2F2eZGjRtJ2SnSKjcaM9I0flWVxKQTOBBcz%2BbvgiuWxxtQOk7dq1G%2FQHDesXe1Jtiqh7ZVMI2dFLwHb0v36yBAh%2Fj%2BJ8wkppEGF78odiDGs5n98OrwXiVngNSPLARqcNQ%2F%2BMRArbgInPPqrjT7Ul%2FlGI3iHZ2UU7GK61RR5JSJ3yw1qM&X-Amz-Signature=bce8523425dcd64551c8269c0e154e158889580f9b392a01bbaff77a16577ea4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ca4eeb1e15d4c11d&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBPJKXLC%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T170346Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAgaCXVzLXdlc3QtMiJHMEUCIAV%2BCz08K%2FJmuxPuShftfaWpDfqVIPonygY6LiiLZri7AiEAlQeUvZjE4SVa%2BvUHZRwjnp4BEe%2BSMHUeWiNEtAjjkRkqiAQI0P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMBIs0NqMXeNz63JZircA5RUn7WvhkMHr4AemvBgEnz1YefAXOk4ZZohcEC9sHpNLJZZLarZLG7wWZOAdIqYz8cOZMtRoVC%2FuN3E1rCNFjVt8UwOyGucveSqbyXYxutnf%2FQb8TvF2SCn%2BzPsV83bJMTT6DxFgo0kTLJu0CNeoBxO0ER19q8v2t8%2BAOVln07bzNT%2FO%2B52Whw%2Fy%2FccK%2BLy3ktFhoc48TRTqXR1aXT2FP8STUrxWcCbnjQCB52cksxlD1s7tf3t7kzDzDoNW%2FpSpp9Z%2FMlk9Bw%2FikLQ9JzmjR30VVplN84Y3Z4byPeVVBIcgOgj0f%2FMsJ6kJBuLzl%2BqFBvSD3zh1IHmZug47R6mk%2BgdNuxaW5LzGKOmjGOlIDIZ%2B%2FGTe6%2F1NCw1ExjGSB90FZI4kzg5LMgIpcggDe84EwcJ6R2hNiEROVjdOkSsJ93CbNyo%2F%2F1LOgyShiiPG3RcNat74IlJ%2Fkl2nWfKZw7V2mlowhKh3Z6NB13T30d2FKdwIP%2BangvwcIfv%2FovKjQFUfRvIuFZsbPyzthmG5r8IpY3ip%2FEpixTLs75vqzTWbzF4D%2BFyKN8p6jyCz0BI2nvsS8%2FYbDkTFcbJpvTwYClQY50cI0WqceVHJqPNnMTzznFm2oF1pmaISakij4v5MLapldkGOqUB7oYg4cONFM%2BBc%2F21MYFmBjqpppWsc4TvcciijSmTIoYmo%2F2eZGjRtJ2SnSKjcaM9I0flWVxKQTOBBcz%2BbvgiuWxxtQOk7dq1G%2FQHDesXe1Jtiqh7ZVMI2dFLwHb0v36yBAh%2Fj%2BJ8wkppEGF78odiDGs5n98OrwXiVngNSPLARqcNQ%2F%2BMRArbgInPPqrjT7Ul%2FlGI3iHZ2UU7GK61RR5JSJ3yw1qM&X-Amz-Signature=c9a55f177f21d35bc071f14812e234d9616dcff866594b0dfea79c40dce24e7b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=670f36fb030e77c9&x-notion-source=api)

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
