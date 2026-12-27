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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VZ7X7PSR%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T214004Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEuFz6YelcTchI0A1x3rhPV7aKwPMoBsf646kVaCEwp1AiEApfVCYERlwUtlnJRYcn%2BVm6LUUgFYiYYl6efD3IT1Nr4qlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL6fuI3MOI7H%2B9mCISrrA%2FfJ%2F34LxAZ9U59oFMZYg%2Bako4e2lnlRgegMh1RzI3npHDWwRNhetitbSp76eFAVh4adHSpHxOypuyIsjDxK8r6jg3RlurW2vMcax8i4tDuVO2n4fE5DobS6TCOaCSBeveplCznDolfObv4r%2FbSNESu%2Be396lmFS3%2BZlMytbZMQV%2Bn5s35Wtx3aaftVl8tK7PgQRsdk64tSti%2FM1iGCEl24bvyoRhyiKivtTaK%2Fx98J%2FU3Okj6z5t79w3I3yclA3LWrA8b2Ev%2Bx3UAwQbZPb9farKoVGwqp94%2FO7RCxmhiHURbj3kDlLAj2Yvx3QtxN%2FIuXLJ1%2BILC1C2We5lifz4fUfNkUxXOxvCLzP1o5KyEkj4kERKefiXMC%2FGMa2WjfNvmQ4%2BJRV4Tjqaq91HhBd0ouEW%2BxhbIzvLsXTA%2BUmK4vLl98w8gPuqCt7FaPIwy5NEukIbaUFYa%2BgWyi8Qk7Jqe%2Fpc6thqMTuFBivRFNFUoBt47HQHG66xPPDGxHwnT4O6QUa%2BMeZiKcJn7Oku28WirgvO9kRqsTyUVqjH4LiXRu6Eh4zwjwluk60Gaf7DQpdeV2BJU5Jq%2BP8aC6B1Uk6msjWGdYgPLpzIZMIjXbwHIKZy3R3B0xhRCRn4kETnxj33hYxBoNvxM3uYmXRMJjgxdkGOpYBguDqcaJVq4%2BPui5R481qCUtOSIdii2p9rRpoGaEDVxifKtjLAnUNiEFgi5eQKcRPnGIAiKBpOZ%2FUh%2FFqI8X%2BKL8iIMirbxRaZZCXBIxz3kLC5l7eWFqD3cw%2Fgk8uhB7lzRqzlPxzMQFmWVQMWlJIBGcJAxoNl%2FXhEVgV9Q4jSYJAIOubvxCqI87D3iESBiz4gOZv%2FrSK&X-Amz-Signature=6883742e1acbc3d49f831a36a9793fe9fc2a3523640337c51d388616e24732a6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c1309bb2c6499a84&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VZ7X7PSR%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T214004Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEuFz6YelcTchI0A1x3rhPV7aKwPMoBsf646kVaCEwp1AiEApfVCYERlwUtlnJRYcn%2BVm6LUUgFYiYYl6efD3IT1Nr4qlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL6fuI3MOI7H%2B9mCISrrA%2FfJ%2F34LxAZ9U59oFMZYg%2Bako4e2lnlRgegMh1RzI3npHDWwRNhetitbSp76eFAVh4adHSpHxOypuyIsjDxK8r6jg3RlurW2vMcax8i4tDuVO2n4fE5DobS6TCOaCSBeveplCznDolfObv4r%2FbSNESu%2Be396lmFS3%2BZlMytbZMQV%2Bn5s35Wtx3aaftVl8tK7PgQRsdk64tSti%2FM1iGCEl24bvyoRhyiKivtTaK%2Fx98J%2FU3Okj6z5t79w3I3yclA3LWrA8b2Ev%2Bx3UAwQbZPb9farKoVGwqp94%2FO7RCxmhiHURbj3kDlLAj2Yvx3QtxN%2FIuXLJ1%2BILC1C2We5lifz4fUfNkUxXOxvCLzP1o5KyEkj4kERKefiXMC%2FGMa2WjfNvmQ4%2BJRV4Tjqaq91HhBd0ouEW%2BxhbIzvLsXTA%2BUmK4vLl98w8gPuqCt7FaPIwy5NEukIbaUFYa%2BgWyi8Qk7Jqe%2Fpc6thqMTuFBivRFNFUoBt47HQHG66xPPDGxHwnT4O6QUa%2BMeZiKcJn7Oku28WirgvO9kRqsTyUVqjH4LiXRu6Eh4zwjwluk60Gaf7DQpdeV2BJU5Jq%2BP8aC6B1Uk6msjWGdYgPLpzIZMIjXbwHIKZy3R3B0xhRCRn4kETnxj33hYxBoNvxM3uYmXRMJjgxdkGOpYBguDqcaJVq4%2BPui5R481qCUtOSIdii2p9rRpoGaEDVxifKtjLAnUNiEFgi5eQKcRPnGIAiKBpOZ%2FUh%2FFqI8X%2BKL8iIMirbxRaZZCXBIxz3kLC5l7eWFqD3cw%2Fgk8uhB7lzRqzlPxzMQFmWVQMWlJIBGcJAxoNl%2FXhEVgV9Q4jSYJAIOubvxCqI87D3iESBiz4gOZv%2FrSK&X-Amz-Signature=69b70ab31be39fbcd0ed5dcc2746e469c3310aa131027c3fe243f0a6b3297b75&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5cc5ac25ea1ed3a2&x-notion-source=api)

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
