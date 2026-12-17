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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466US2EFLZF%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035121Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHFSAFB1txRyefCDo%2F3pu6DLOP%2Fq8wD%2FuTswGfv%2Bu4wOAiEAhFMwzdJHz%2BdgO0SqBUzdxJevJY7n4ZDilWvyqasE6YoqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIOQGO2MIdo%2FfcY13yrcA5%2FVxjnp2dOND5ZPFS%2FRdLRJQWL%2F%2BApNXxJcmh6hlN1nLVB%2FfJ%2F9Lk2Z84trbTMuSsMAFkwqyL1a398EVmtRvA8VHoKV9sVONZGz0xtxKNbgo84acVAMRFFJCcNJmszZ%2FJFYaMximu76IvLwJeOmoIK1%2BPa9%2Fo8eTXilAlYrUCth7d6lqgsRxy6RxQraj2U9pZVKD8RyOqCqP6Eb118ZEA%2B5h%2B1XhQH9uxLxIwwrgQKmfPdj%2F7wMNmFs1jbG%2F4Pjap%2BdAeZSpmpQbp19glP4piSCgXhVadF9MgM4P%2BvZLZjQX6biALGSBN%2B10NMBAodKucbZTv1JcME7xQpK6jlMyOKa4ZAIh9clYL77QFG0cGYaZN%2Bp2Zl%2BtzbQ%2Fzfo2hmd3vOnFEfvmj7YpG%2F1G97PRX8bnD2Y4qce0nzTW3%2BGRkPT18cpNrV%2BIEnlLVUat%2FYNHy1GouknlRVGqIPvRCAZzuL9tpaFv%2B8TPOU747paUw8XCihNZe5ne0yOnsoAihANhZYBrNACyBkpKnA3Ff6hJft393zZBxkGmHFiOxWZhE5yHA9UzcsorDOcvM%2Badsw5g%2F9MlZJpvh2WaGARyeWYXgAq6KCVxR%2F8TbhsNzj0rilmFrilCSEANEhh%2FoqOMLi3jdkGOqUBF6Twyk3TIOhsYeCjpIQxmDMWHb8mX2rObUMJMNWVVxZmHIhBfuhYiUC5Dg%2BJ3MObf%2FwtvxAw12cbxQqbJh%2Bs3%2Ft6eOExyrA50F%2FEL5K%2B83HC0vBtYMlD17t0b3BUTFqNGn%2FZl2huRfFPuZQjXf0XKGmokjrlSEbOdW1vamX3DjfkimJ7YTmJuS0XOrP08we4dYQt7COYPjJMXeE2gd7J0%2BdFQT8U&X-Amz-Signature=d7ef64de5f1f757651d835fa89830933a5a707f63b5b2a86c94171c399bfa5a2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d6ceb9866f9c2437&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466US2EFLZF%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035121Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHFSAFB1txRyefCDo%2F3pu6DLOP%2Fq8wD%2FuTswGfv%2Bu4wOAiEAhFMwzdJHz%2BdgO0SqBUzdxJevJY7n4ZDilWvyqasE6YoqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIOQGO2MIdo%2FfcY13yrcA5%2FVxjnp2dOND5ZPFS%2FRdLRJQWL%2F%2BApNXxJcmh6hlN1nLVB%2FfJ%2F9Lk2Z84trbTMuSsMAFkwqyL1a398EVmtRvA8VHoKV9sVONZGz0xtxKNbgo84acVAMRFFJCcNJmszZ%2FJFYaMximu76IvLwJeOmoIK1%2BPa9%2Fo8eTXilAlYrUCth7d6lqgsRxy6RxQraj2U9pZVKD8RyOqCqP6Eb118ZEA%2B5h%2B1XhQH9uxLxIwwrgQKmfPdj%2F7wMNmFs1jbG%2F4Pjap%2BdAeZSpmpQbp19glP4piSCgXhVadF9MgM4P%2BvZLZjQX6biALGSBN%2B10NMBAodKucbZTv1JcME7xQpK6jlMyOKa4ZAIh9clYL77QFG0cGYaZN%2Bp2Zl%2BtzbQ%2Fzfo2hmd3vOnFEfvmj7YpG%2F1G97PRX8bnD2Y4qce0nzTW3%2BGRkPT18cpNrV%2BIEnlLVUat%2FYNHy1GouknlRVGqIPvRCAZzuL9tpaFv%2B8TPOU747paUw8XCihNZe5ne0yOnsoAihANhZYBrNACyBkpKnA3Ff6hJft393zZBxkGmHFiOxWZhE5yHA9UzcsorDOcvM%2Badsw5g%2F9MlZJpvh2WaGARyeWYXgAq6KCVxR%2F8TbhsNzj0rilmFrilCSEANEhh%2FoqOMLi3jdkGOqUBF6Twyk3TIOhsYeCjpIQxmDMWHb8mX2rObUMJMNWVVxZmHIhBfuhYiUC5Dg%2BJ3MObf%2FwtvxAw12cbxQqbJh%2Bs3%2Ft6eOExyrA50F%2FEL5K%2B83HC0vBtYMlD17t0b3BUTFqNGn%2FZl2huRfFPuZQjXf0XKGmokjrlSEbOdW1vamX3DjfkimJ7YTmJuS0XOrP08we4dYQt7COYPjJMXeE2gd7J0%2BdFQT8U&X-Amz-Signature=0a3dcac897a3535daf97526be9a92ef3a6b0b5839bce0ac17531095f465a0180&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=72142005425ea6fe&x-notion-source=api)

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
