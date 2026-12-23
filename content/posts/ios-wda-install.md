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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VSP6GBPT%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T222352Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCuNTMH2BZoTxMkFYY%2BMTe7ETtb%2FvQeF4RyNBKpRgAKPwIgd77T8XOmi6EYAMGKzj9YFLi4OC%2F%2F2tkL94Q0Dyn4tU4qjgQIThAAGgw2Mzc0MjMxODM4MDUiDB%2F5FjK9nx9ecHIwcCrrA14hz20ETY1Bk5KNBtVkiKif3th2b4xkfO7LwWjsROBJxH1zMALDdXXph0wmbiat%2FSN4DseVnXl54Xk%2F%2FNE86mg7CJOgMX9RDTA0ahs9SjJw8i%2BVdz%2FstaY57Qt5G6heaTHMwbobA5CEfBMUdKv%2FeGrm0puMf9c8Z8ICtHOVrXwdLYodcbM74afz%2BM9RrMvUhjAEptqn8YuTjtPwEGZFbSmDXqY6yqZ8xnixebb9V2N32qRAmyhovmHs2alpPynOEKt1ulPsIfILwl8dgm1qxUhVZhrEneWtULKArIkx4Z5QgLm1pwAEE4volRyH1bmMnNDdtZEafuo6pAGB63wq96JNwx3kZM6yAWKHfEELblAfvCOCmNAcQrgiQdWmbxw0230G6QiTOhr6znFle0cVTyv4zTn4Deh90%2BMkEeL6FKzKpN8M96Daj9kX1R5Hp%2BwArXYLztVYHCdK4x0RjxR90W%2FlsAw%2FfmuR8LxavRGjZK7qInpvvCivqlcgaQs8yCMzUMFMaK4KxuHvZraO83Ejk1QvsK9gLjVP0dZb8zSKerAUavToe81WkaVIoXyhXenhwi2jEP3Clycca319KDY7SXauzRkq70N3WFbstprp8cahLPYFouwf8DVbRw2EBT4MUHiUn%2BSpKgHwOzHrMOrysNkGOpYB6tnk%2FAtmJQz7378XPCe5DSjpHpdln7ARhM0UUn5vnRFxZ2ZPH66F2HAEwbY1QQlqggW%2FIoWwi0Lcai63q8j7NsyoG3eZcwru0rThbagQ8K%2B%2BGhZg0TK%2Bo5iN23w7yWc3XM48PJdLQGdn16Gchrr%2FQwDb2YyMRkdkkvJGBXmQq75BJr9S1mXyBqK%2B88JFiFYLQPpCFasA&X-Amz-Signature=63d1a91854882aa20cc078ac44ae11c37e8c207056c42e8e98cbe46573e1ec2d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1c73bdb9288d2fda&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VSP6GBPT%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T222352Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCuNTMH2BZoTxMkFYY%2BMTe7ETtb%2FvQeF4RyNBKpRgAKPwIgd77T8XOmi6EYAMGKzj9YFLi4OC%2F%2F2tkL94Q0Dyn4tU4qjgQIThAAGgw2Mzc0MjMxODM4MDUiDB%2F5FjK9nx9ecHIwcCrrA14hz20ETY1Bk5KNBtVkiKif3th2b4xkfO7LwWjsROBJxH1zMALDdXXph0wmbiat%2FSN4DseVnXl54Xk%2F%2FNE86mg7CJOgMX9RDTA0ahs9SjJw8i%2BVdz%2FstaY57Qt5G6heaTHMwbobA5CEfBMUdKv%2FeGrm0puMf9c8Z8ICtHOVrXwdLYodcbM74afz%2BM9RrMvUhjAEptqn8YuTjtPwEGZFbSmDXqY6yqZ8xnixebb9V2N32qRAmyhovmHs2alpPynOEKt1ulPsIfILwl8dgm1qxUhVZhrEneWtULKArIkx4Z5QgLm1pwAEE4volRyH1bmMnNDdtZEafuo6pAGB63wq96JNwx3kZM6yAWKHfEELblAfvCOCmNAcQrgiQdWmbxw0230G6QiTOhr6znFle0cVTyv4zTn4Deh90%2BMkEeL6FKzKpN8M96Daj9kX1R5Hp%2BwArXYLztVYHCdK4x0RjxR90W%2FlsAw%2FfmuR8LxavRGjZK7qInpvvCivqlcgaQs8yCMzUMFMaK4KxuHvZraO83Ejk1QvsK9gLjVP0dZb8zSKerAUavToe81WkaVIoXyhXenhwi2jEP3Clycca319KDY7SXauzRkq70N3WFbstprp8cahLPYFouwf8DVbRw2EBT4MUHiUn%2BSpKgHwOzHrMOrysNkGOpYB6tnk%2FAtmJQz7378XPCe5DSjpHpdln7ARhM0UUn5vnRFxZ2ZPH66F2HAEwbY1QQlqggW%2FIoWwi0Lcai63q8j7NsyoG3eZcwru0rThbagQ8K%2B%2BGhZg0TK%2Bo5iN23w7yWc3XM48PJdLQGdn16Gchrr%2FQwDb2YyMRkdkkvJGBXmQq75BJr9S1mXyBqK%2B88JFiFYLQPpCFasA&X-Amz-Signature=4a94f75e1fba2a0d403b180cfb4b84434b79fca91cfd349d7ca6e77ac6513f65&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2704d7f765221407&x-notion-source=api)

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
