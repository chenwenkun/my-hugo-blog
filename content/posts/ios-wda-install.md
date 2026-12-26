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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZXX3UKRJ%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T211205Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBG05I1Jzh940%2F93KJzyLQXEL0m5HuBtzM5V7w2byfTvAiEA6lciZCOdsE%2BwsrBWxu%2FB901dSDFdBH0IMy4H%2BpHoBu4qlwQIkP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPTmMN%2B6NA2JHYpbOyrrA0hn2dc5urMcF0Qz7S53Z%2BzMULekOdDSMbOChOl35T%2BwHEhjTkzkNBkQ3FDPlNqOaiJgq6sXOu3bFPkz1%2FPtBzPpVTNshfOMbhUGGHg0KcL9hG7wjUHPuQa%2FTLK%2Bi05nUWnr2jNFb%2F1geExZqkrTfBjQiyM%2FOYq4wXiIPYC1omPVNJeKB2e5ZHq4F%2BbyL1isaacMDsMl73EssGdMPcwBXYlAxtwSsvXzcWXxzIYrKoE72acTauTzMO09aw9EjeFGxWI14Djwr34MHYyoK5atiKnM5mewVaJa8b0psRjYmuY2RHGUzzk3GBB3i4BqJias51JEmhmYHRtORYjmQw5w1PLnFI0UDEiGAqswMEC67lbTkWJuWJFbc%2BCZOFEuJd2CDYxdkSVzGQB%2Fo0RuYmoaumIB6MDQk27E7qLDRWpqsUeLgyOYs%2FmJYttL7xRt306gdWbGbrz7EcdmrdEwlUFDp1oV8IGe5afhi5VZJIpA%2BBA3A%2F25c2Xtm05ucWRuFdyc61974OwjAeCPljdkNoKNEDDJIHj2rt59keDIfMDMVWFSHf44jiCm5XB1vzE0U4WVoSdHZ8OfIpRHx8mdFzv2EuCNNLgJ6TpHmr7uN0T%2BlEbB6F%2FHawwKXEe7GXu%2FYSRZ32trSG3ncNqKAcleMOO%2Bv9kGOpYBfCWZLIw1eFlA6hrMRjJWyzvJEsnoA5SprTR91l%2FOLvUVEYBzIe5TDs7Fjbcz57aKkvuZvLZHiDQ4hrFnFxmtxChy3iMCPG2HzAiqyablp%2FnxuD7D3%2FJYEi33ikzQdvH6FUKcNdE7jyF6SIe0ofEBO9I0h1r7Z6VSGXLpA4bYzT%2BdQ%2BKqoMtvpvPKUBUTIJ8YN0wfX9NM&X-Amz-Signature=d8391bef8ef375d7e245bb879c574949a8f93e3f62fcc8d56a90d39f110e642f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=130019a3b29dd977&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZXX3UKRJ%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T211205Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBG05I1Jzh940%2F93KJzyLQXEL0m5HuBtzM5V7w2byfTvAiEA6lciZCOdsE%2BwsrBWxu%2FB901dSDFdBH0IMy4H%2BpHoBu4qlwQIkP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPTmMN%2B6NA2JHYpbOyrrA0hn2dc5urMcF0Qz7S53Z%2BzMULekOdDSMbOChOl35T%2BwHEhjTkzkNBkQ3FDPlNqOaiJgq6sXOu3bFPkz1%2FPtBzPpVTNshfOMbhUGGHg0KcL9hG7wjUHPuQa%2FTLK%2Bi05nUWnr2jNFb%2F1geExZqkrTfBjQiyM%2FOYq4wXiIPYC1omPVNJeKB2e5ZHq4F%2BbyL1isaacMDsMl73EssGdMPcwBXYlAxtwSsvXzcWXxzIYrKoE72acTauTzMO09aw9EjeFGxWI14Djwr34MHYyoK5atiKnM5mewVaJa8b0psRjYmuY2RHGUzzk3GBB3i4BqJias51JEmhmYHRtORYjmQw5w1PLnFI0UDEiGAqswMEC67lbTkWJuWJFbc%2BCZOFEuJd2CDYxdkSVzGQB%2Fo0RuYmoaumIB6MDQk27E7qLDRWpqsUeLgyOYs%2FmJYttL7xRt306gdWbGbrz7EcdmrdEwlUFDp1oV8IGe5afhi5VZJIpA%2BBA3A%2F25c2Xtm05ucWRuFdyc61974OwjAeCPljdkNoKNEDDJIHj2rt59keDIfMDMVWFSHf44jiCm5XB1vzE0U4WVoSdHZ8OfIpRHx8mdFzv2EuCNNLgJ6TpHmr7uN0T%2BlEbB6F%2FHawwKXEe7GXu%2FYSRZ32trSG3ncNqKAcleMOO%2Bv9kGOpYBfCWZLIw1eFlA6hrMRjJWyzvJEsnoA5SprTR91l%2FOLvUVEYBzIe5TDs7Fjbcz57aKkvuZvLZHiDQ4hrFnFxmtxChy3iMCPG2HzAiqyablp%2FnxuD7D3%2FJYEi33ikzQdvH6FUKcNdE7jyF6SIe0ofEBO9I0h1r7Z6VSGXLpA4bYzT%2BdQ%2BKqoMtvpvPKUBUTIJ8YN0wfX9NM&X-Amz-Signature=95da560b44ce52dc1744a6b280dccd51681369a1f4a457cc9db7ca73ccaecd93&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6ee8acb256819ed1&x-notion-source=api)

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
