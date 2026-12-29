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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VM4DFGN7%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T012059Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAEaCXVzLXdlc3QtMiJHMEUCIExchZ11JP40R1dHq3Du4HENvhg%2Buj0o5gCoOgiiuc%2B9AiEAnP0s8Dh%2Fyz%2BQk20Uv%2BqmjRNwXaSqDP8DBObNdsYJnC4qlwQIyv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFqFjbjM869SyoXN%2FSrrA38jD0cpDiG8a08WhN%2F3%2Bmn%2BcrKN7PzTeMgUOfsxndLCUscUjPrex0mONzmfEmkOO1h7yhTaLU0Kz%2Bt9BaNmh8Xa2FyP4OcmfxiyiqSveHgiIfDIncVG0MnzE7yCF267qIad8Y1Ar9kN7hPMAhgX8gBYABosW1tTTX4entihCl0Uc4c6ga212cof%2Fi3F8UY8FcC8VtZsM2Q5smhyc54S9LfAyRnbeGmrF9EugNizlPW%2BIH9LkIqsAfFbkeGGfQKW353oZQjjEVshqhE%2Bwyp%2FZ2vLfvQ2fRaGCDAf8KLCr5ev1l8L8mKUWZ%2BqRfJgoOSyG5A9QYDgxkCmrbMkyHnyjHBAT7s7Q5e3WV1C4RCH0TawB%2Fo%2B%2FGpjZxI%2F6IB72G3xtSDemGvRC3ORSEKk5TDm23gBJqr7PMaijKq3qmSwBLh6fDRJ968iDiAApQ22PqMDQPDAxNFiwF2WD4AkpL1hi25kRQppHYpKbs7RBipK8Thjp3Bv9Bc8NZvxjvgL0GawajAZ%2BH2hltDimohiPGgkkYXkaXWfH2jhk6kt96%2BtLht1lFX5odAtaaXlqF2Zq2qx5RDpZzsigvOnc4jy5%2Fll%2FDhwKpVvcVEcSBxirRCbnBN1Nl7ENTpWnPQX25Kl2Bdf7CGQlTA%2B9gGeA61sMISEzNkGOpYBCIRcghrn9QYgEZjR%2FBt36sNqFWkVKsExNlX6OTj%2FSraYBlhwMgj5Y2s8En8PX1LS2a%2F3QZpUZWaAMjsG8RV%2FVyB1%2BkydnP2iCJuYagZuSRzWjnE3mshIfJthQ2ICOclvAYhFsnvZ8mxsGNrEHR4erVqR1O9Snm%2Bg3dEHgatH%2Bwuao1PCepvBNOq0x4ZqnJAuUDnSx5Gr&X-Amz-Signature=989e759f994b2a13eda51a6673fc745c3109d89a3bba739a89b2ce716e1fb7a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=58dcb406498f6c1a&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VM4DFGN7%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T012059Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAEaCXVzLXdlc3QtMiJHMEUCIExchZ11JP40R1dHq3Du4HENvhg%2Buj0o5gCoOgiiuc%2B9AiEAnP0s8Dh%2Fyz%2BQk20Uv%2BqmjRNwXaSqDP8DBObNdsYJnC4qlwQIyv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFqFjbjM869SyoXN%2FSrrA38jD0cpDiG8a08WhN%2F3%2Bmn%2BcrKN7PzTeMgUOfsxndLCUscUjPrex0mONzmfEmkOO1h7yhTaLU0Kz%2Bt9BaNmh8Xa2FyP4OcmfxiyiqSveHgiIfDIncVG0MnzE7yCF267qIad8Y1Ar9kN7hPMAhgX8gBYABosW1tTTX4entihCl0Uc4c6ga212cof%2Fi3F8UY8FcC8VtZsM2Q5smhyc54S9LfAyRnbeGmrF9EugNizlPW%2BIH9LkIqsAfFbkeGGfQKW353oZQjjEVshqhE%2Bwyp%2FZ2vLfvQ2fRaGCDAf8KLCr5ev1l8L8mKUWZ%2BqRfJgoOSyG5A9QYDgxkCmrbMkyHnyjHBAT7s7Q5e3WV1C4RCH0TawB%2Fo%2B%2FGpjZxI%2F6IB72G3xtSDemGvRC3ORSEKk5TDm23gBJqr7PMaijKq3qmSwBLh6fDRJ968iDiAApQ22PqMDQPDAxNFiwF2WD4AkpL1hi25kRQppHYpKbs7RBipK8Thjp3Bv9Bc8NZvxjvgL0GawajAZ%2BH2hltDimohiPGgkkYXkaXWfH2jhk6kt96%2BtLht1lFX5odAtaaXlqF2Zq2qx5RDpZzsigvOnc4jy5%2Fll%2FDhwKpVvcVEcSBxirRCbnBN1Nl7ENTpWnPQX25Kl2Bdf7CGQlTA%2B9gGeA61sMISEzNkGOpYBCIRcghrn9QYgEZjR%2FBt36sNqFWkVKsExNlX6OTj%2FSraYBlhwMgj5Y2s8En8PX1LS2a%2F3QZpUZWaAMjsG8RV%2FVyB1%2BkydnP2iCJuYagZuSRzWjnE3mshIfJthQ2ICOclvAYhFsnvZ8mxsGNrEHR4erVqR1O9Snm%2Bg3dEHgatH%2Bwuao1PCepvBNOq0x4ZqnJAuUDnSx5Gr&X-Amz-Signature=069bfdda377fc79dd9ad7aade47db09784b757016395a82b006c08f40677e3be&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fb15ebea8eb7523e&x-notion-source=api)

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
