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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W5HVMKXR%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T112109Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQDtMgtOp8GMfFbMH9SOmYlxDqcjQMePOHMcHZMk8Ff%2F3gIhAOo29AAxbV8W1SivYsTPt1STpMDPQoKr%2BAtUAoD1OUVBKpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzczudSw6hthS3%2BcVYq6wPBKePqxgcJT4FkjiIMq5%2FtqNBXErW9bNMDsy02UZ15IiK4jGSR2febmoajSzvEML9gtVQiLLxcVEZS0Ch%2Fexew8wNTD47pjEJvNs7%2FkLTeOOMGE4z29MxVdeRea5xCS1L7Whsub6rKHWcclK51oGms5r4Vos8tZIOChqTKsCwAAoeDlxhMXnQBKRr8S4DKKCAx1KQPS9VP3TvN9sFjM0EmvxBMZR6YGt%2FYBBsN1kvtD82Q7k76AOtNY468u8rnd6JF1yzSpScM7WJF56D3m6ax8BR0ZyIrFkxNGjx9X5ZXkRXi%2BCWYRADd6ASg%2F18%2BnMwwFICNTrvgxs6m6ueBTRfCBSZBOwEZW2wlH2SMLldei%2BxtDWmbMsS8Dmt2deZf4Ha4fGrpPWbFdZBDee14ASYbFP79HRoI82izUjR1sX36f%2F7w1ijYngPkO2u2oSR5g7wUdSDMs%2Fwepxgo%2FkibfZOEo19S%2BIlqfd%2BBNXv2ruXHasywRixnMu31CKbl20MY9JoKs1raf9rsNkplHEdCsWzOT%2FxST8W3L4pm6GJNNCNvJsFwsEyXPhAitiglxglk7G9mXUGVj9tqO0cVo7hsVHsKflKy9kEoghbm5p6YKmYX05w73xcYruLufmYnojO3nu8ODQAdl4e1ENgDUTDLip7ZBjqVATTaXp53iCToTN3FsEukuzBwuIUdJGWTk1cjWPguT9okv2mvqIAjeKCQ6Yee3mq16tlldArE%2BuotUZTbmTeKirEHg8hJ2tCgJ5b37Ch18gdm6u9gkfb2DlTFAjASUOij11tgJsuPlAGFxGzBLlxROXxtmtecrF506szpojezRE4WH7CnI98L3wo502W03syDuDLJz%2Bu7&X-Amz-Signature=a582f3eb85a8187fc93155459c114a06f1280caa8235ac212ddbd7245f5ec835&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f6bb13152001de80&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W5HVMKXR%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T112109Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQDtMgtOp8GMfFbMH9SOmYlxDqcjQMePOHMcHZMk8Ff%2F3gIhAOo29AAxbV8W1SivYsTPt1STpMDPQoKr%2BAtUAoD1OUVBKpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzczudSw6hthS3%2BcVYq6wPBKePqxgcJT4FkjiIMq5%2FtqNBXErW9bNMDsy02UZ15IiK4jGSR2febmoajSzvEML9gtVQiLLxcVEZS0Ch%2Fexew8wNTD47pjEJvNs7%2FkLTeOOMGE4z29MxVdeRea5xCS1L7Whsub6rKHWcclK51oGms5r4Vos8tZIOChqTKsCwAAoeDlxhMXnQBKRr8S4DKKCAx1KQPS9VP3TvN9sFjM0EmvxBMZR6YGt%2FYBBsN1kvtD82Q7k76AOtNY468u8rnd6JF1yzSpScM7WJF56D3m6ax8BR0ZyIrFkxNGjx9X5ZXkRXi%2BCWYRADd6ASg%2F18%2BnMwwFICNTrvgxs6m6ueBTRfCBSZBOwEZW2wlH2SMLldei%2BxtDWmbMsS8Dmt2deZf4Ha4fGrpPWbFdZBDee14ASYbFP79HRoI82izUjR1sX36f%2F7w1ijYngPkO2u2oSR5g7wUdSDMs%2Fwepxgo%2FkibfZOEo19S%2BIlqfd%2BBNXv2ruXHasywRixnMu31CKbl20MY9JoKs1raf9rsNkplHEdCsWzOT%2FxST8W3L4pm6GJNNCNvJsFwsEyXPhAitiglxglk7G9mXUGVj9tqO0cVo7hsVHsKflKy9kEoghbm5p6YKmYX05w73xcYruLufmYnojO3nu8ODQAdl4e1ENgDUTDLip7ZBjqVATTaXp53iCToTN3FsEukuzBwuIUdJGWTk1cjWPguT9okv2mvqIAjeKCQ6Yee3mq16tlldArE%2BuotUZTbmTeKirEHg8hJ2tCgJ5b37Ch18gdm6u9gkfb2DlTFAjASUOij11tgJsuPlAGFxGzBLlxROXxtmtecrF506szpojezRE4WH7CnI98L3wo502W03syDuDLJz%2Bu7&X-Amz-Signature=a13a737639242f4f9cee4af5e2d667098aab96e2ff2782f93e12a8069cb50758&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=58f0f01f3f052ff0&x-notion-source=api)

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
