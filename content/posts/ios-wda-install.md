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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SFL5A5UZ%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDUZPf842qR1hLxWEJVk%2FQBhn6sxEY0WlA4b1Lpm8RdkQIgIUin2IUsNtyGHFjH0x%2FcWI2my3iYS2KvHZHDOT8NfXYqiAQIs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF227PzwWQP04RhEJCrcA3hRAahi15AIFHmTmnCkrA7OWiJvXgNKogls3%2F8VfcVguuleCz6%2ByF4sbAArmCTS6%2F1B3Ff%2F1PGDUA8cHfYYDSMa%2FvT0FW%2Br7t4A5HKyGjaCT0MtcJnsC91PagaNNRBNZtUPJ%2BtvZY6HvBRyVLPPKl5Ov8JJVuOs4KFc04aM9BgiXeQUM1PlGhO9KWfwi2ane0VXgu2UPMshAdb%2BRaePVbwSyJcRt2UnNMXZLgRCqN43VsTgbT9kZxAlmUNS1iFjcADiNToAO6MkrHT0JcyuAoSt3EhKRepHs8u3o0jQrum%2BTTKtLqOSgmAQ2OIVzIjqrHb5hngNg5gQlVLKZRFdnqd%2Fkycj%2FnPO%2B8sEkmQgEH%2BKTg7QhOPiZpqUsDsxhlmy8WMPYmlo2cFFVFUrBPjmdhOaC9ty2mdOZb%2FrXG4hNXSWz61zHk3uW9IYHni1hXjynJsUOZniH5Gix4aGB6AlrjdCfzHx6VC7nEPr12vXUzvoUFgr7tnVQbYnnjutkDbRzpHoHD%2BDds9TRlb%2FzQtuOMQ%2Bw999XTetTFQ%2BllYLQCepDgTS7g5kvWbY9Y0eghHYnJ%2BB7eh19DpdNy02gU48NYXAbNCNyPcEYkfTEDLgPr1ORRnlvjg5Sgzn%2F%2B93MNn5jtkGOqUBOQmdH0z7Mj7g7CD2a%2F80AJD%2BscOgKD%2BRDk19qHpdLp2I1ebIvnnK3CQI87MfTfdClFJeMbgeJe6lgWt%2FPY7jlc7yTYusvauWzNxH5ovrlgjgjGDFlJ9I9LS15KavGh86GvkOH7BeMslHpbAz7xOK56pV9SkcRoWyrKEoMlCbTm1886m8epJ0%2BSOf8%2FSXxle%2BhgvDLn5DdNRcbKaABW3iQ1AdKvpV&X-Amz-Signature=573d5e01848b03de70818e341a9e324b1644b62172f9969287644601e20a1bf2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7acd1d117b1778a6&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SFL5A5UZ%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDUZPf842qR1hLxWEJVk%2FQBhn6sxEY0WlA4b1Lpm8RdkQIgIUin2IUsNtyGHFjH0x%2FcWI2my3iYS2KvHZHDOT8NfXYqiAQIs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF227PzwWQP04RhEJCrcA3hRAahi15AIFHmTmnCkrA7OWiJvXgNKogls3%2F8VfcVguuleCz6%2ByF4sbAArmCTS6%2F1B3Ff%2F1PGDUA8cHfYYDSMa%2FvT0FW%2Br7t4A5HKyGjaCT0MtcJnsC91PagaNNRBNZtUPJ%2BtvZY6HvBRyVLPPKl5Ov8JJVuOs4KFc04aM9BgiXeQUM1PlGhO9KWfwi2ane0VXgu2UPMshAdb%2BRaePVbwSyJcRt2UnNMXZLgRCqN43VsTgbT9kZxAlmUNS1iFjcADiNToAO6MkrHT0JcyuAoSt3EhKRepHs8u3o0jQrum%2BTTKtLqOSgmAQ2OIVzIjqrHb5hngNg5gQlVLKZRFdnqd%2Fkycj%2FnPO%2B8sEkmQgEH%2BKTg7QhOPiZpqUsDsxhlmy8WMPYmlo2cFFVFUrBPjmdhOaC9ty2mdOZb%2FrXG4hNXSWz61zHk3uW9IYHni1hXjynJsUOZniH5Gix4aGB6AlrjdCfzHx6VC7nEPr12vXUzvoUFgr7tnVQbYnnjutkDbRzpHoHD%2BDds9TRlb%2FzQtuOMQ%2Bw999XTetTFQ%2BllYLQCepDgTS7g5kvWbY9Y0eghHYnJ%2BB7eh19DpdNy02gU48NYXAbNCNyPcEYkfTEDLgPr1ORRnlvjg5Sgzn%2F%2B93MNn5jtkGOqUBOQmdH0z7Mj7g7CD2a%2F80AJD%2BscOgKD%2BRDk19qHpdLp2I1ebIvnnK3CQI87MfTfdClFJeMbgeJe6lgWt%2FPY7jlc7yTYusvauWzNxH5ovrlgjgjGDFlJ9I9LS15KavGh86GvkOH7BeMslHpbAz7xOK56pV9SkcRoWyrKEoMlCbTm1886m8epJ0%2BSOf8%2FSXxle%2BhgvDLn5DdNRcbKaABW3iQ1AdKvpV&X-Amz-Signature=be95c677bd2bcde5e2afb360110ad29eda579cf7ec1d5e4e84d42417c0a58826&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3ee8a2947991cddf&x-notion-source=api)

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
