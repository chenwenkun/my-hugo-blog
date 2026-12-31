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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466REZT2LAL%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041526Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJIMEYCIQCAtphSJlsVERfSFhBhq7kBMliUrxDP0UKoHMFNDcychQIhAJMZgB2eKyvgw7aaI0sKx%2FXcQiPqvQuli7bD97amyQc0KpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igxn9YB%2FktfGcgGyntUq6wNAzcdgT4M5rElyMLzXKJ9Fa0ir8ZZKOZ7huEVH3dti9NFRK9NQunJl8EUtzL2R%2BuirWMApJdpJzNtqVBV7nFWoP17CZlHEDRKceWxvkdeQieTTgJBUxmlbg%2BJsljewMbIsuSbQXXAigGmDTQwuo%2Fie2fg5XPHzsYg%2FuNZ1s56N2Yhv40vdDSDFFV%2FnlIkGm%2BK4A7HEautgS%2Bgkgf4ZVqF3EYZo2G3YdPe07oHqlHPgVWbrSWZhwYvVhP93GtOJ9VbK1RYyY3Y4bdSkFGq7DWI0iqlaJAa4tcMXDTU%2F%2F5BTtMbS6edAjncyRw%2Bk9OzOB0JdwUb7SvGJUZbvBCgn8dhMWZ9iHHMxuz5ImBScMQ3UKjQl1OjbEyGgpuMdfBFdvqflWDl39ycVY9IcKSGY9FAe3EH0QVQAAFiZd8yj8DH5T4uM%2FnYNPPx9LjVmQTuNaFm9JPUPyfDTxlp5rxFiaht0zFJDIXSM54e01M0zM8ke60Ud6rUSy52YZp%2Bzr9kWIYxmKN3bqrp7%2Fo2HV482BN5sy2Z7Pnbtc%2BGXFOUVh7igqBWDYOxERfXfDI9ues8CF6iYl%2FbaVJGP3SYSUTzQlFLvCS3DLaaWGtw2ZjRAkjSLRxDIpEj%2Bt9OchbqIz5FMMHAx1CG7XV0AYZxDzTDYodbZBjqVAVDnWrKjunrha%2FIRlooMvKkeWIGD1cCV1eC7cNI7QF6hQQBZC6GDGy7ltyH43cvu%2FL%2Bm34kGuksU%2BjZOP7cDB6Jm176zYvCHYOxY92RVDzZXFQbn7h3Gdyq1yB36oWpLsyr%2FYSiAT0bZSTuUWloqxCl3mC77LgJxrsNPXTInYZXNG8ljkcwAViaM48vWJEhdB3U1mNeB&X-Amz-Signature=e830e638634f6eec012ceb6742702853f725df0b8534147c94498c19f8522cbd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e87225befe8d0257&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466REZT2LAL%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041526Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJIMEYCIQCAtphSJlsVERfSFhBhq7kBMliUrxDP0UKoHMFNDcychQIhAJMZgB2eKyvgw7aaI0sKx%2FXcQiPqvQuli7bD97amyQc0KpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igxn9YB%2FktfGcgGyntUq6wNAzcdgT4M5rElyMLzXKJ9Fa0ir8ZZKOZ7huEVH3dti9NFRK9NQunJl8EUtzL2R%2BuirWMApJdpJzNtqVBV7nFWoP17CZlHEDRKceWxvkdeQieTTgJBUxmlbg%2BJsljewMbIsuSbQXXAigGmDTQwuo%2Fie2fg5XPHzsYg%2FuNZ1s56N2Yhv40vdDSDFFV%2FnlIkGm%2BK4A7HEautgS%2Bgkgf4ZVqF3EYZo2G3YdPe07oHqlHPgVWbrSWZhwYvVhP93GtOJ9VbK1RYyY3Y4bdSkFGq7DWI0iqlaJAa4tcMXDTU%2F%2F5BTtMbS6edAjncyRw%2Bk9OzOB0JdwUb7SvGJUZbvBCgn8dhMWZ9iHHMxuz5ImBScMQ3UKjQl1OjbEyGgpuMdfBFdvqflWDl39ycVY9IcKSGY9FAe3EH0QVQAAFiZd8yj8DH5T4uM%2FnYNPPx9LjVmQTuNaFm9JPUPyfDTxlp5rxFiaht0zFJDIXSM54e01M0zM8ke60Ud6rUSy52YZp%2Bzr9kWIYxmKN3bqrp7%2Fo2HV482BN5sy2Z7Pnbtc%2BGXFOUVh7igqBWDYOxERfXfDI9ues8CF6iYl%2FbaVJGP3SYSUTzQlFLvCS3DLaaWGtw2ZjRAkjSLRxDIpEj%2Bt9OchbqIz5FMMHAx1CG7XV0AYZxDzTDYodbZBjqVAVDnWrKjunrha%2FIRlooMvKkeWIGD1cCV1eC7cNI7QF6hQQBZC6GDGy7ltyH43cvu%2FL%2Bm34kGuksU%2BjZOP7cDB6Jm176zYvCHYOxY92RVDzZXFQbn7h3Gdyq1yB36oWpLsyr%2FYSiAT0bZSTuUWloqxCl3mC77LgJxrsNPXTInYZXNG8ljkcwAViaM48vWJEhdB3U1mNeB&X-Amz-Signature=306776f8b45a7f14bbc155ff51b0eb99b853075f85b2741014beb1b7a23f901d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7a6fdcf05c354a56&x-notion-source=api)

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
