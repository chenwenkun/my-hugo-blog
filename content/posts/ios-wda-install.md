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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666RIU5S2L%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T034828Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHCqW8tFNlW50kVrgYN05WHA1fJ6ytCx1CWTLyeBRlkzAiEAhF%2FHVjhZtjgOlQzqUPs7ggQqkHHWF8KoVCDB6IgLOJAqjgQIaBAAGgw2Mzc0MjMxODM4MDUiDKf1xaaxlhOtzsoJ5yrrA%2BDygejir9FSnMRQzoU%2BNEYRfJ6C2RB0pp1jyqfbW6IF9SwbLssdda5awHntLqByt9v3ZV5KV%2BmG8C7P3gDakkTQBHvfXYFWVxuDtUTJzE%2FRxvg%2BcQcelgxUMf2uVhScPg6khOIt0TZg7c4POcS5VCmmh8Nq%2FvtlNH5ntLPNj%2FLhcJ20xrgQJhStCYk5gHkBoYJ1xEJLYH6k9XESG7VoRpo63JhRwSO2t1d5LP1EpSZCO1PFqqAdQhSwXXw%2F%2BmIWjZoDn%2Bo2kVPn5Nod0kmPxsvxQJd0GzzX%2FZ0p5HAbkMSDgVcDWIdQLS%2FpU6VU4XpXn9TOJ9k0i8Emx6qPQiMa0HLA1UNnf9QtfH9lMgDxY4QXmHlqdfwdt5qJcenUldKRhIFVQ%2FS1aaaG89H7hmkhbKlK48f4A8MpHeo9MmnYerEhZFNq84WsAU7El%2B9eW1UJKpR7KYI7I3ZxH0AAD6NBLxCsseXDle7%2BWeHivS25dwyGLzn5t31Us7dNJxvgOXe7x0nMUSaI%2FuLJGMfIgR5gZPSYhLA4plYSNkL5qWoidsxFg9dyCCKrQD1m9OqO3%2BM2sZ%2B5MTBdIp%2FR2zfH%2B%2BUtgftDD160%2B3lZnPon%2FId88xvw7UG6Fnth4dQOs7xpszI1iC7Te%2BlUoh%2BFBUXXMJ3QttkGOpYBWsT8Bznc0jxoVwchWaouZS08skKNfsN6nEWbz8%2BtxyXUnOvulY0XlRuY4mI7dwfQqULkXIq4sXFen%2FEvnqpfcivZ%2BJO6e634yHYED7s48%2Fj8fHwCPo5l21NuaNSySZTg%2FJ%2Fvy9bRb8d63PeOkB3nGealhKrwL1tbIF85CRxSjb5tgMcuzQmUlap8l9GngpL50%2BZmLj0F&X-Amz-Signature=35f4ac4b7e82751d13b3447426374b11e808e5ce4c360f0b98467550ae53433a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e0ede4c209f5c704&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666RIU5S2L%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T034828Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHCqW8tFNlW50kVrgYN05WHA1fJ6ytCx1CWTLyeBRlkzAiEAhF%2FHVjhZtjgOlQzqUPs7ggQqkHHWF8KoVCDB6IgLOJAqjgQIaBAAGgw2Mzc0MjMxODM4MDUiDKf1xaaxlhOtzsoJ5yrrA%2BDygejir9FSnMRQzoU%2BNEYRfJ6C2RB0pp1jyqfbW6IF9SwbLssdda5awHntLqByt9v3ZV5KV%2BmG8C7P3gDakkTQBHvfXYFWVxuDtUTJzE%2FRxvg%2BcQcelgxUMf2uVhScPg6khOIt0TZg7c4POcS5VCmmh8Nq%2FvtlNH5ntLPNj%2FLhcJ20xrgQJhStCYk5gHkBoYJ1xEJLYH6k9XESG7VoRpo63JhRwSO2t1d5LP1EpSZCO1PFqqAdQhSwXXw%2F%2BmIWjZoDn%2Bo2kVPn5Nod0kmPxsvxQJd0GzzX%2FZ0p5HAbkMSDgVcDWIdQLS%2FpU6VU4XpXn9TOJ9k0i8Emx6qPQiMa0HLA1UNnf9QtfH9lMgDxY4QXmHlqdfwdt5qJcenUldKRhIFVQ%2FS1aaaG89H7hmkhbKlK48f4A8MpHeo9MmnYerEhZFNq84WsAU7El%2B9eW1UJKpR7KYI7I3ZxH0AAD6NBLxCsseXDle7%2BWeHivS25dwyGLzn5t31Us7dNJxvgOXe7x0nMUSaI%2FuLJGMfIgR5gZPSYhLA4plYSNkL5qWoidsxFg9dyCCKrQD1m9OqO3%2BM2sZ%2B5MTBdIp%2FR2zfH%2B%2BUtgftDD160%2B3lZnPon%2FId88xvw7UG6Fnth4dQOs7xpszI1iC7Te%2BlUoh%2BFBUXXMJ3QttkGOpYBWsT8Bznc0jxoVwchWaouZS08skKNfsN6nEWbz8%2BtxyXUnOvulY0XlRuY4mI7dwfQqULkXIq4sXFen%2FEvnqpfcivZ%2BJO6e634yHYED7s48%2Fj8fHwCPo5l21NuaNSySZTg%2FJ%2Fvy9bRb8d63PeOkB3nGealhKrwL1tbIF85CRxSjb5tgMcuzQmUlap8l9GngpL50%2BZmLj0F&X-Amz-Signature=f993c08e3c9258f18aa4ff074b476a2b6708e25cd0593cdd12b02e33011748b0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5b6645d39747055b&x-notion-source=api)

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
