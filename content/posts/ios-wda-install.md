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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46653NEWEPF%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T030707Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDwk6T2sAIoXbo%2FultzVbofupwYhRsFc%2Bge8UCYSZB1ewIhAKAfWu70JatJ4dHgB79rfY7Qfe%2BmvSX%2F6gcxc8K4C1pEKogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzgzOaQe%2BhCNjaP%2FIIq3ANdAUiyywYf9MHiztOyrZQ5lYdHHw7EFilhspJfDl8YJKtFsCEIg27vuw5ruUKY%2Bmid%2F342RX%2Fv4nTH%2F7Q3zYxunv3wBC1x2%2B3yDbFn8nhv3A%2BpZ5cNkeJsQvQ4cSJE0C8GfaPYzTCoEGPSiRTxcB42keWAKKstv9q8ENRlYMqPSkm3LxMiRoAIWtQIKZo6Luexs8KiqlcaLFhYEj4QOj4S%2FD3FIzS%2BryOePaP8EYbDFDm1xDsmzdR6kpp%2BVenAKHYBjKOHRQxvMrH6qp0GeIGJr4q9P6lCmsq1F9Yd6DUel40ZRBBwQu7%2F8ewGPBuTepv3bvYDgCkSxDoFKfVySlHd2kVr8yydouLlcWaUfyIAO%2Fr5wPPdJGaUJTm2Ze%2FVfncolshrqE8kXTchdFRxXfGFQKhtY4VwqMIU25Q1uM81xgKFhOgG5pKuLo8%2F5JVeDtErZXM4XjsoFbYJ5qK20RI9CSHC1OvzBUvkthPUgtjVCuRT37IRpHHf3iIDDa%2B9NqbDDtw60rPqejDuIF4o4vn2U%2BHKIcnHoUWkW47j9%2B31gI%2Ft%2FLYzA7RqVX0Aof8z0pkIisYSeIBRvVNAO56LVnmcdCurZrCQLMUaoT8xO7UHXcNVbzCU1sHCPNz5fjD%2BqJLZBjqkAU%2FxtQMsXka5xmsycQ41wiubXGqrugeYE9PdoPUhoqP7CxRg%2FkXbn6qVneZoRh5y6N3BY2%2Fv5pC%2BCCM7t02z9gKcSQuS75J14pjH%2BtCJt4ec%2Bc0qOiB4MN2PiN8cd%2BNeJy9SSSR0qdewK5LdlHMn1yu6FSzk6u35d3IKmC7uoq%2BXBYMFgvETte6Olo1SwVrx8Xue%2B1DF%2FvKigRT4M7iQu5mzh0R%2F&X-Amz-Signature=38532d833698aafff199dc8029c7e2872f010bca0340c7e0b111986d023e063f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ef162293bf8576e6&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46653NEWEPF%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T030707Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDwk6T2sAIoXbo%2FultzVbofupwYhRsFc%2Bge8UCYSZB1ewIhAKAfWu70JatJ4dHgB79rfY7Qfe%2BmvSX%2F6gcxc8K4C1pEKogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzgzOaQe%2BhCNjaP%2FIIq3ANdAUiyywYf9MHiztOyrZQ5lYdHHw7EFilhspJfDl8YJKtFsCEIg27vuw5ruUKY%2Bmid%2F342RX%2Fv4nTH%2F7Q3zYxunv3wBC1x2%2B3yDbFn8nhv3A%2BpZ5cNkeJsQvQ4cSJE0C8GfaPYzTCoEGPSiRTxcB42keWAKKstv9q8ENRlYMqPSkm3LxMiRoAIWtQIKZo6Luexs8KiqlcaLFhYEj4QOj4S%2FD3FIzS%2BryOePaP8EYbDFDm1xDsmzdR6kpp%2BVenAKHYBjKOHRQxvMrH6qp0GeIGJr4q9P6lCmsq1F9Yd6DUel40ZRBBwQu7%2F8ewGPBuTepv3bvYDgCkSxDoFKfVySlHd2kVr8yydouLlcWaUfyIAO%2Fr5wPPdJGaUJTm2Ze%2FVfncolshrqE8kXTchdFRxXfGFQKhtY4VwqMIU25Q1uM81xgKFhOgG5pKuLo8%2F5JVeDtErZXM4XjsoFbYJ5qK20RI9CSHC1OvzBUvkthPUgtjVCuRT37IRpHHf3iIDDa%2B9NqbDDtw60rPqejDuIF4o4vn2U%2BHKIcnHoUWkW47j9%2B31gI%2Ft%2FLYzA7RqVX0Aof8z0pkIisYSeIBRvVNAO56LVnmcdCurZrCQLMUaoT8xO7UHXcNVbzCU1sHCPNz5fjD%2BqJLZBjqkAU%2FxtQMsXka5xmsycQ41wiubXGqrugeYE9PdoPUhoqP7CxRg%2FkXbn6qVneZoRh5y6N3BY2%2Fv5pC%2BCCM7t02z9gKcSQuS75J14pjH%2BtCJt4ec%2Bc0qOiB4MN2PiN8cd%2BNeJy9SSSR0qdewK5LdlHMn1yu6FSzk6u35d3IKmC7uoq%2BXBYMFgvETte6Olo1SwVrx8Xue%2B1DF%2FvKigRT4M7iQu5mzh0R%2F&X-Amz-Signature=93acb55e8732e7c921c9c9ddcd24d7a1b6b62503087bad6435f1e779193ed4df&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=43954573384cae7c&x-notion-source=api)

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
