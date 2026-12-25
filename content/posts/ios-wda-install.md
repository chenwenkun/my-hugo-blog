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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJDIRIZM%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T221652Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBLPrZvdxQ2fB1g3XC9bgVdrHNe00BPh3wus%2F2Sv0AysAiEAn04b8Z4arR4EzdOjJ7lrnByzX5v%2B6dAaFsX0n7IP53EqjgQIehAAGgw2Mzc0MjMxODM4MDUiDDGWjjAdNS29FkShEirrA4kFUbXp8C%2BdcFnKKANgYXXZDCtHe4%2B%2FnX5gFuBQpP7670MQmupvw480X5Z81dXghJ9u7uAML9SosuwLG3zIG1loi0zOuJslql90xAOLHliu39rheIWDIAI1rSKj%2FPQzWmew53A6oe%2BBpGANERt1XGGj6YkvdMvTrroAzDQ%2Ft8oFjhRUAlCEZdouxmMIaxr%2BiTJEr1ixCrDXf310a58e0cEoqfAUyxyysRYYnI0fVDwl%2BApRjmjEw%2F3iUBHUCZ5oLO5Rf%2F304YAFbkrm1BgiGx6PfYbakUdhtTaPFjY61lBCc4cKVpo5rhqXi5OfJ9jyyHn%2Fz94OAbsdjrrKpBoQPZK%2B4QoUfNWK6UeBBKfATszxSPuwbdB33P8nXQRE6iDWp7WkIve9TQneSBIogE36pfQy0ebJ%2Fqc7xll%2FRzQlUYdbdADeiNqcMKuCQB0AYzebQZdY2GMnEiraPk83kbNXb4cntbmFZQxKy971cdYEhRxLK3Kub8sI%2BonLHFoimOcHGWD1c5t57T%2BN4dc1NYljNrnP6YsER493W70Jah5nthJFFzKvBGjxH6jxWHUKBAopK66ezbPJsTGqZO%2F%2FOMDdc%2BGnfj0nlwN8swCcHToNEgra87R4Fjldx0VbG5dF9Y%2BE2g4c%2FV3Lc2%2B3XW1yMN22utkGOpYBCmnDGKkytXSpsxVgJt00crtkoDS0Q%2FST5fuwJUbUDt9R17xWuX5%2BDlgOoVQZWEzazltIfjICLRc5hHNHnhF8hr%2FlC1E6i0AGjRs0VUiR%2Fb0PiEPamnt1ojuNmM5LNth11F9QA%2FgsKaU3%2B9yIgfcut9Pa%2FLh6GJzuB7c2EO8fFhkI9pVSCu9DqpsupM0ipW5IzdeSPJG2&X-Amz-Signature=a1ca29d8acb94e86a1cabcec8729d05cda2daaba7c3d8c1dccd2720bc9792d9f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4931b5c674a7e644&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJDIRIZM%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T221652Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBLPrZvdxQ2fB1g3XC9bgVdrHNe00BPh3wus%2F2Sv0AysAiEAn04b8Z4arR4EzdOjJ7lrnByzX5v%2B6dAaFsX0n7IP53EqjgQIehAAGgw2Mzc0MjMxODM4MDUiDDGWjjAdNS29FkShEirrA4kFUbXp8C%2BdcFnKKANgYXXZDCtHe4%2B%2FnX5gFuBQpP7670MQmupvw480X5Z81dXghJ9u7uAML9SosuwLG3zIG1loi0zOuJslql90xAOLHliu39rheIWDIAI1rSKj%2FPQzWmew53A6oe%2BBpGANERt1XGGj6YkvdMvTrroAzDQ%2Ft8oFjhRUAlCEZdouxmMIaxr%2BiTJEr1ixCrDXf310a58e0cEoqfAUyxyysRYYnI0fVDwl%2BApRjmjEw%2F3iUBHUCZ5oLO5Rf%2F304YAFbkrm1BgiGx6PfYbakUdhtTaPFjY61lBCc4cKVpo5rhqXi5OfJ9jyyHn%2Fz94OAbsdjrrKpBoQPZK%2B4QoUfNWK6UeBBKfATszxSPuwbdB33P8nXQRE6iDWp7WkIve9TQneSBIogE36pfQy0ebJ%2Fqc7xll%2FRzQlUYdbdADeiNqcMKuCQB0AYzebQZdY2GMnEiraPk83kbNXb4cntbmFZQxKy971cdYEhRxLK3Kub8sI%2BonLHFoimOcHGWD1c5t57T%2BN4dc1NYljNrnP6YsER493W70Jah5nthJFFzKvBGjxH6jxWHUKBAopK66ezbPJsTGqZO%2F%2FOMDdc%2BGnfj0nlwN8swCcHToNEgra87R4Fjldx0VbG5dF9Y%2BE2g4c%2FV3Lc2%2B3XW1yMN22utkGOpYBCmnDGKkytXSpsxVgJt00crtkoDS0Q%2FST5fuwJUbUDt9R17xWuX5%2BDlgOoVQZWEzazltIfjICLRc5hHNHnhF8hr%2FlC1E6i0AGjRs0VUiR%2Fb0PiEPamnt1ojuNmM5LNth11F9QA%2FgsKaU3%2B9yIgfcut9Pa%2FLh6GJzuB7c2EO8fFhkI9pVSCu9DqpsupM0ipW5IzdeSPJG2&X-Amz-Signature=1a0141f68a47ea763805f8b98b4ac027d2b50d5d764a48e79be12608d2353957&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7f7d4d1c1f1ea982&x-notion-source=api)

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
