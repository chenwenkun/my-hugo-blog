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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666JW6WOFE%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T172444Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIQD9JkOBIauf0dM7x729r3yvX9MvLOD9pGaI9Ni%2FPM6BjAIgRl%2FZznvrYwfnDDnki0x5TZxG%2FfTxuZBpBpsocjTE1QUqiAQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFQGcHzvpU2itzpjWircA9f%2FisfAQSYax%2F99H77nEdvOm72rm3qN8vBP5fVriWiU8lR6g81lAaOF%2Bgx%2F1bXnxmmorEDdlx5PBExgHrYO5ycSewlNFUEsfEPeCh%2Fdgce43ZiTecfamwTqkKmyjwS24j6E1xSm2bFBXP0CibXkOWoYLI8c8aeqGNkJhSP7pBzjOG79qV3ckEXUCZTOZITFEmap6NU9xJA0nSaHRTkLN5eQuL3sWhUdWBHfy5gi4dUt7ZHOsJ0AJ60pjBQ1yhr71oG8Q2iMSGvm49KGVQMI7gkzxEHjwXMBMwZoTjT6UJofmbAu1qzFVDzv7wAokAWEM1QvWI2oMDwHhsI0hpJlUBQfjoMKTMcw8gKhcImx30Ar%2F1Bf6%2FahLB5zZsiV%2BTVJGHas3TqJDyvCuZQoR0tbHX3wceEAhQ5MHHc0QOh56v%2B%2Ff%2BcgPGsC3AWpAoZ%2FM2dnhoC20yCh7E2ZJ9NNiFH1Fiz6lfRVJxJfcMAdGVsF3%2BKlt9dwQpIu17BQPujeK9gk1oh3Yaq%2FCwF3lKlEZt1JEOg0fTRP%2FLDHZAKX09h71ahMrQdgZ9X5COSlhWwOOa%2F5uLywTMdIEnk1Q6p7%2FB2ITnHnEDlMAtWv6WtB73gtDBE5pn6%2FWap4YlkHl%2FUqMNT34NgGOqUBCnrWPyzAMVjou6yHy%2BlJ%2FdJq8oDyFNi1%2BFXzlg12%2BKRnLSeuD1rfcDzNMKdyO%2BYjTnPJKfrD4ZIgr7%2BLiKjjy1dcI3qUFV4hG%2BYSipdeHF76M%2FRykaizbHt4lyZP4P5SdRy%2BDpkIOhoZlOCLcIpMIKhrqzAht4H8w20II2BdQ4y1PPHfTx3zxIIx2kk13PqwGrZT5tr99%2Ft7SUjPmZ%2Fb%2BkLQj7U9&X-Amz-Signature=4317724a5030efdeaeb3920a82c80f5a9c8332f32d946dd3b06711f3ade66230&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666JW6WOFE%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T172444Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIQD9JkOBIauf0dM7x729r3yvX9MvLOD9pGaI9Ni%2FPM6BjAIgRl%2FZznvrYwfnDDnki0x5TZxG%2FfTxuZBpBpsocjTE1QUqiAQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFQGcHzvpU2itzpjWircA9f%2FisfAQSYax%2F99H77nEdvOm72rm3qN8vBP5fVriWiU8lR6g81lAaOF%2Bgx%2F1bXnxmmorEDdlx5PBExgHrYO5ycSewlNFUEsfEPeCh%2Fdgce43ZiTecfamwTqkKmyjwS24j6E1xSm2bFBXP0CibXkOWoYLI8c8aeqGNkJhSP7pBzjOG79qV3ckEXUCZTOZITFEmap6NU9xJA0nSaHRTkLN5eQuL3sWhUdWBHfy5gi4dUt7ZHOsJ0AJ60pjBQ1yhr71oG8Q2iMSGvm49KGVQMI7gkzxEHjwXMBMwZoTjT6UJofmbAu1qzFVDzv7wAokAWEM1QvWI2oMDwHhsI0hpJlUBQfjoMKTMcw8gKhcImx30Ar%2F1Bf6%2FahLB5zZsiV%2BTVJGHas3TqJDyvCuZQoR0tbHX3wceEAhQ5MHHc0QOh56v%2B%2Ff%2BcgPGsC3AWpAoZ%2FM2dnhoC20yCh7E2ZJ9NNiFH1Fiz6lfRVJxJfcMAdGVsF3%2BKlt9dwQpIu17BQPujeK9gk1oh3Yaq%2FCwF3lKlEZt1JEOg0fTRP%2FLDHZAKX09h71ahMrQdgZ9X5COSlhWwOOa%2F5uLywTMdIEnk1Q6p7%2FB2ITnHnEDlMAtWv6WtB73gtDBE5pn6%2FWap4YlkHl%2FUqMNT34NgGOqUBCnrWPyzAMVjou6yHy%2BlJ%2FdJq8oDyFNi1%2BFXzlg12%2BKRnLSeuD1rfcDzNMKdyO%2BYjTnPJKfrD4ZIgr7%2BLiKjjy1dcI3qUFV4hG%2BYSipdeHF76M%2FRykaizbHt4lyZP4P5SdRy%2BDpkIOhoZlOCLcIpMIKhrqzAht4H8w20II2BdQ4y1PPHfTx3zxIIx2kk13PqwGrZT5tr99%2Ft7SUjPmZ%2Fb%2BkLQj7U9&X-Amz-Signature=c38bc6c8802ef4503acc730c7e5fcd9d30ae60e5057fb70d20a2528faba8bbc8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
