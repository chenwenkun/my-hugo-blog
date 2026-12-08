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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZPDK6TRB%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T055300Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAgaCXVzLXdlc3QtMiJHMEUCIHN3JSHK6sJwKwbjovgPOLet59eaEApVEa%2BBl6f%2BxMW7AiEA%2FQLo4HlfEHH8kAucClaiw4mM4Hws4bzA2E5SbTbe818qiAQI0P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLkA7R935eLixnu2jircA%2BH%2FSVg71Ra0gRYhoXVCWooZqg%2FkuzjAo1v8cjIF5hf%2BpNZg5DQfXuqHRuzi0Y4%2FJHbEMMYLTwOEvQLoLofQPO6NeeFVrWCny%2BArUowN6uEEdyYAGyz1e40sygdQsKP%2FD2OUmk%2FmHipb2KkBqL2%2BpTmA6mh1%2BpNB318f%2BRguw0s4YcGYV7XEWRtkx%2Fb8A%2FdVHe9ezkPVFWSm9xWJiyxo7BTg6WYrVUyA4lbua2tObhN0XKM2tddBpcp%2FdLyS1w2i2KmHrDpy0TKRL0iuSYuQNXODDPPgl8bazAWZS%2F4q9wdlZdaND1kEvslC36yedDA0rFj6FdWbovg3MRVE0LMlQc6QMUuCEhbek25rn8W5zk51%2F7wblTgZHj4ricA%2F2ydtkucx6eXanAkTFlZRXiGgQ91V4u%2B9KBcpX%2BOe2t750IGRiFRJCQqKtm4NEi6ZCBL60n1l%2BGcyXVAomPFzsnPPBgJstjHtcjjaBmDIyuTtgp1n1mRk2SXfnih8OeEMnpo2Mm6YBIdh3PHckD144JFCqsdugdZlyfkfad7PPA6XT%2FjWehwIgslJYpt8RaAHgwBrJO5Lv68BAWzoaU1KvJnMMXS9dJfaaF9YK0N7mWHnMsmabrWs8JPrcaRmEBXzMOyT3dgGOqUBBOw3m%2FO82edQfnLLIkGP0rNSleDBBFrO1ObdrFdYjzbwhu382raFg6VDCHIKsUgOBtkvz65q8qG4AH598NmSLeTNBqq02dji4NruwxRcMnL8X277xPfZ28rYlJP3FONuQ6IEjU2zducnf6Cweq4%2BVS%2BHy%2FFeyty2ql9b2%2FA61s1Lme%2FVByxyiIaWA7jZDOCt8I5gOInQruiyOjxk2eTbWFmb0lO1&X-Amz-Signature=69a9ef809252cee30015338d47214e767ef4f5bc50db5621d39f18765dc20d4f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZPDK6TRB%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T055300Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAgaCXVzLXdlc3QtMiJHMEUCIHN3JSHK6sJwKwbjovgPOLet59eaEApVEa%2BBl6f%2BxMW7AiEA%2FQLo4HlfEHH8kAucClaiw4mM4Hws4bzA2E5SbTbe818qiAQI0P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLkA7R935eLixnu2jircA%2BH%2FSVg71Ra0gRYhoXVCWooZqg%2FkuzjAo1v8cjIF5hf%2BpNZg5DQfXuqHRuzi0Y4%2FJHbEMMYLTwOEvQLoLofQPO6NeeFVrWCny%2BArUowN6uEEdyYAGyz1e40sygdQsKP%2FD2OUmk%2FmHipb2KkBqL2%2BpTmA6mh1%2BpNB318f%2BRguw0s4YcGYV7XEWRtkx%2Fb8A%2FdVHe9ezkPVFWSm9xWJiyxo7BTg6WYrVUyA4lbua2tObhN0XKM2tddBpcp%2FdLyS1w2i2KmHrDpy0TKRL0iuSYuQNXODDPPgl8bazAWZS%2F4q9wdlZdaND1kEvslC36yedDA0rFj6FdWbovg3MRVE0LMlQc6QMUuCEhbek25rn8W5zk51%2F7wblTgZHj4ricA%2F2ydtkucx6eXanAkTFlZRXiGgQ91V4u%2B9KBcpX%2BOe2t750IGRiFRJCQqKtm4NEi6ZCBL60n1l%2BGcyXVAomPFzsnPPBgJstjHtcjjaBmDIyuTtgp1n1mRk2SXfnih8OeEMnpo2Mm6YBIdh3PHckD144JFCqsdugdZlyfkfad7PPA6XT%2FjWehwIgslJYpt8RaAHgwBrJO5Lv68BAWzoaU1KvJnMMXS9dJfaaF9YK0N7mWHnMsmabrWs8JPrcaRmEBXzMOyT3dgGOqUBBOw3m%2FO82edQfnLLIkGP0rNSleDBBFrO1ObdrFdYjzbwhu382raFg6VDCHIKsUgOBtkvz65q8qG4AH598NmSLeTNBqq02dji4NruwxRcMnL8X277xPfZ28rYlJP3FONuQ6IEjU2zducnf6Cweq4%2BVS%2BHy%2FFeyty2ql9b2%2FA61s1Lme%2FVByxyiIaWA7jZDOCt8I5gOInQruiyOjxk2eTbWFmb0lO1&X-Amz-Signature=4bea369f9238c588685d5979c09fe72092057686b3ccc1b0ac096cc781922607&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
