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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q55ZROJA%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T203312Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEGbIuN2NHj1ew%2BTBfNz6so4lHU8ZkrBeW3mrMOCxCcqAiEAlHmkyM3eOpBnU5uWt6JG9RY4witH0RwsS1pkCWEdsBsqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLzPYanmanuna9T4nyrcA%2FN5h8k%2BdD0RSZlaUiFuBkikDeVblQsHuGVTbCRavFYiUziETks2SOUpvQEGgTbyF9vG5lDhSDjG4GrJsCE9GEEeC1cs6Oto%2BxRV3E4pDHT0%2B89xrqgGlZCzVQdL3w47LoEhhnaDhkUKoNXYP8%2B%2BAU2nnF3qy%2FaIdXa9MjaLfpgn98CeEFBuu5ivPBvCGggR8k9OxpkmUVso8LIcInDxKxkB5AsnB7gGRgRFblxEDHLJfTeuHtQzwmlR391cuwONgulLigLa0%2BsywqLeFoCkYqaTbTBa93VfGy1AtAReIG%2FKVcJCub%2FanUSsL60eAaoQxdxt9x3LP84eo0Ekhm7%2FWu89p3KKmiPjCdepiGOuQoFnXB4ZMKX3omi1zO7kNRNke%2BwkNaE9Mup%2BzLIiP8Q%2B7JV9ae17hpfC6ROn4OkWTQQW7tc3MWtF7aCRSDFW8oj9HKJIfaaf7SPhpW4dMRuPoTUa%2BzCt%2BJSbdedXlowHcmpiHNsd8TIK55AiH5i8gi%2Fnm3hQMAv3%2F4lakP%2FkjC%2Fe9kewPVAtSuodHgqLogTnUSRNpKJBUzGkhFpqhVj3o%2BP5dUMfsAwX5iazgoeUgIToOkecvKUgTNGu4mUBasmJVh20Yc3xAnur%2FRhSC4ukMIyNi9kGOqUBrfkr57kjWNvE49AygmXZYNM4Dc7rPJijeb7St9i3ZaUdEwUvMueapxmXyv2lKUAAxWvhqCakmy2HuvEpVdwGAqGPhGlb%2Fil7eyZoCky9hF1LRTCuTNkeWBh9dqr5n1et8hKRuBR6LGSUS4Ls8q%2B8YMYKrTKXng%2B1DXMmIvac%2FXAILuV0Q%2BKol9maZO%2BXEPtEUM8bK%2FL%2B3zKA%2FePrScVzmB%2Fk3qtJ&X-Amz-Signature=6a15d5f948db87679737876e62c8ffa11e907997bad27863e2e6fc86a51f3e98&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d3cf44e0619efae6&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q55ZROJA%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T203312Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEGbIuN2NHj1ew%2BTBfNz6so4lHU8ZkrBeW3mrMOCxCcqAiEAlHmkyM3eOpBnU5uWt6JG9RY4witH0RwsS1pkCWEdsBsqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLzPYanmanuna9T4nyrcA%2FN5h8k%2BdD0RSZlaUiFuBkikDeVblQsHuGVTbCRavFYiUziETks2SOUpvQEGgTbyF9vG5lDhSDjG4GrJsCE9GEEeC1cs6Oto%2BxRV3E4pDHT0%2B89xrqgGlZCzVQdL3w47LoEhhnaDhkUKoNXYP8%2B%2BAU2nnF3qy%2FaIdXa9MjaLfpgn98CeEFBuu5ivPBvCGggR8k9OxpkmUVso8LIcInDxKxkB5AsnB7gGRgRFblxEDHLJfTeuHtQzwmlR391cuwONgulLigLa0%2BsywqLeFoCkYqaTbTBa93VfGy1AtAReIG%2FKVcJCub%2FanUSsL60eAaoQxdxt9x3LP84eo0Ekhm7%2FWu89p3KKmiPjCdepiGOuQoFnXB4ZMKX3omi1zO7kNRNke%2BwkNaE9Mup%2BzLIiP8Q%2B7JV9ae17hpfC6ROn4OkWTQQW7tc3MWtF7aCRSDFW8oj9HKJIfaaf7SPhpW4dMRuPoTUa%2BzCt%2BJSbdedXlowHcmpiHNsd8TIK55AiH5i8gi%2Fnm3hQMAv3%2F4lakP%2FkjC%2Fe9kewPVAtSuodHgqLogTnUSRNpKJBUzGkhFpqhVj3o%2BP5dUMfsAwX5iazgoeUgIToOkecvKUgTNGu4mUBasmJVh20Yc3xAnur%2FRhSC4ukMIyNi9kGOqUBrfkr57kjWNvE49AygmXZYNM4Dc7rPJijeb7St9i3ZaUdEwUvMueapxmXyv2lKUAAxWvhqCakmy2HuvEpVdwGAqGPhGlb%2Fil7eyZoCky9hF1LRTCuTNkeWBh9dqr5n1et8hKRuBR6LGSUS4Ls8q%2B8YMYKrTKXng%2B1DXMmIvac%2FXAILuV0Q%2BKol9maZO%2BXEPtEUM8bK%2FL%2B3zKA%2FePrScVzmB%2Fk3qtJ&X-Amz-Signature=aa2da091cd08b9c571143b830a98f05af4eec22a0e30010594180e53e3655ffc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=495bf946036cf042&x-notion-source=api)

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
