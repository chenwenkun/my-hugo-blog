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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TQXUU6UT%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T163002Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIErkGbAdwsKHoYEZP7b%2FV9S6NCyd6i5gD14X3cPypTKcAiEA1s87khIZh4RKKdxkFwh%2FpiON4dr6sXDbJAAncQ6ahewqlwQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCqeK%2Fn34CkrKbbbgyrrA%2FA%2B8rl1hdmlvKRe8R3iYb%2BLiJY7lCdufMvqlR9vuF%2F8X7RM9XcKCXcuSQSkOq%2FyUL6XsmMnjXIsAfQsyXCnN4Jjfd71g3usJ%2BV82SmXMteUiHohlHgzdNaTOPRYu%2BuD%2B%2BB%2B4ECuxfGq7GuWpeoXhUmX7%2B3GLJdQUD07FANHG30v6rzX5FYazfLHSIO8iLAX9vhbyzQvcgwSqtNVPQ6bk16hpjnXOBU16qwbOSIpOmBH4SIGrV96kVnJRWMy2Jk5YTt06NuPk2PVrly8sZllvdrZm6EFGRFJQp4N%2Blwqbpda%2FcNi98IkC9a4NsYpFLClPFMgQSbVh6bjrlQXzzejX9zpUsYhm%2BwtLQ1cDj54Peaop8yt1b6euyn3VYkx6fgXOwL8jj6vGBQQIztVrEjpCCymY%2FufewNOctqbCglceMKHem8UCBdloNu5BGT1pM2gSfoEGCMFDs9CU1OvnJ68DoiyFK81Wsf2yx611WfEOQGk%2Bgywssr01%2BpVAEE17ioFwjxmpOoTfuJPhbknZeJrNPrDN04FOCC11SVqKXg8knWvdfMbdMvjOkpqnaIQazZK%2BcpGntcsp8Kk36G7ABsKSvGwRe8zE1ksJsZhCKDSH63gv7OGo5WLuIApYWhTFHApOt07NhtqX2UELipZMITVn9kGOpYBQ9ad%2F2K2%2B0OldWyD%2BVzbnSFfEhBfix3tn%2FkYOetaLjqmhrslWBZA8Ip3xuqvcrlbG7R7cbq4eFH8KkDVcVR%2B5capq8KqvSHFIFuVR3cHenGJwaGWVAmG8vMmj4SDwv2L3fEdlHxDn0s9IUk480zWaXobSSonOfdUnoHLufbwj7Dg%2BY3TaSkhVLCoh80AtFI9QQG8hUvS&X-Amz-Signature=9180ad45f98c9e995a39ee44dcffcece93de67fb8119428fb3528d5c74c51a93&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cdc785442726e1cc&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TQXUU6UT%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T163002Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIErkGbAdwsKHoYEZP7b%2FV9S6NCyd6i5gD14X3cPypTKcAiEA1s87khIZh4RKKdxkFwh%2FpiON4dr6sXDbJAAncQ6ahewqlwQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCqeK%2Fn34CkrKbbbgyrrA%2FA%2B8rl1hdmlvKRe8R3iYb%2BLiJY7lCdufMvqlR9vuF%2F8X7RM9XcKCXcuSQSkOq%2FyUL6XsmMnjXIsAfQsyXCnN4Jjfd71g3usJ%2BV82SmXMteUiHohlHgzdNaTOPRYu%2BuD%2B%2BB%2B4ECuxfGq7GuWpeoXhUmX7%2B3GLJdQUD07FANHG30v6rzX5FYazfLHSIO8iLAX9vhbyzQvcgwSqtNVPQ6bk16hpjnXOBU16qwbOSIpOmBH4SIGrV96kVnJRWMy2Jk5YTt06NuPk2PVrly8sZllvdrZm6EFGRFJQp4N%2Blwqbpda%2FcNi98IkC9a4NsYpFLClPFMgQSbVh6bjrlQXzzejX9zpUsYhm%2BwtLQ1cDj54Peaop8yt1b6euyn3VYkx6fgXOwL8jj6vGBQQIztVrEjpCCymY%2FufewNOctqbCglceMKHem8UCBdloNu5BGT1pM2gSfoEGCMFDs9CU1OvnJ68DoiyFK81Wsf2yx611WfEOQGk%2Bgywssr01%2BpVAEE17ioFwjxmpOoTfuJPhbknZeJrNPrDN04FOCC11SVqKXg8knWvdfMbdMvjOkpqnaIQazZK%2BcpGntcsp8Kk36G7ABsKSvGwRe8zE1ksJsZhCKDSH63gv7OGo5WLuIApYWhTFHApOt07NhtqX2UELipZMITVn9kGOpYBQ9ad%2F2K2%2B0OldWyD%2BVzbnSFfEhBfix3tn%2FkYOetaLjqmhrslWBZA8Ip3xuqvcrlbG7R7cbq4eFH8KkDVcVR%2B5capq8KqvSHFIFuVR3cHenGJwaGWVAmG8vMmj4SDwv2L3fEdlHxDn0s9IUk480zWaXobSSonOfdUnoHLufbwj7Dg%2BY3TaSkhVLCoh80AtFI9QQG8hUvS&X-Amz-Signature=080e35385e6e08ef58c41f2517b5d28f335d141776c3c103cbfe27195e999b3b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d9d166557e30edfd&x-notion-source=api)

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
