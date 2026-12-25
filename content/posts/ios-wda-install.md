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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YKPXQP5%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T124822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCMq7sMeeBuY4atfbXkSrZx1%2BA%2B%2Bvs3HmmUbz1yVMaTzgIgM9R%2F%2B4vtE9H7fzhmr6HZXx13aCtsfbs65PVytCMqDaUqjgQIdBAAGgw2Mzc0MjMxODM4MDUiDG0wr57PnCMsumZDcyrrA6tmYy2uwwjqP3gpoyV0zOvyn%2Fy6ZyD5S5Qw%2Fs%2Bl1eP3UbPMUbTt%2FfOBm%2Fut8vzu034mvYrUQfU46wwHTXMJOZ2Y2VXMWTx8evAnPUJwxLMQIc2u7duPgQHnDDn11nkpfQgY7%2BRYd9k3i88IckJ9nwTxcWTbbUufKUJnlPYSg%2BAXjmwESM%2B2vLazZ7pxzmhgJbtyX0nf6w9AxjzexcNBQJnifkrS8lHwvKANbVMdKws%2BJ68ekawnQgGapdeq2IhWssjjSPYoHe0e0IA2t5iO6rA472Iv%2BvtzGwuN8dsbf0W6wRdk%2FR5ZFpn2Y73arXM4l%2BwmuNnwhoESfDyXJ5CYcjh5wcsI3v5bfRM7%2FqG99W161e7OH%2Fru%2B5G1oOz0nTQEqOHsUVJ88SHpOtTrMnEC%2F9udvqjh1NXkosZDr0vVOhtKnHURfWKvYUhpELc6deLdoxrb7DcTnluo2JjIasTC5vo9zur%2FLOCLoJcozQUQk4X3bvA5AyDUgyfF6Xn6%2FbtEESrLggQb1gn9vxcqJfHAObw4OdHfgI8Qyv%2BBrfuQxlFJWZ%2BpZ04ei8GyCrwNpnyQ%2Fa0K7LlqHlSVzLBxd7htgPSPK0z5%2FkasE5sXyrxFT6ZF2pAyclzLdv5PxlFrWaruSAJCtURPsYyV4bwdMMyYudkGOpYB2MyrIeGlkR4asm2oVmkQi0IhQK4Cj68Xd%2BfTKFm9QcMHoZeA%2FlR6pQdYDdbNRYv99KEbrNIusuxf13VCrnbthRNdAlyufvTcmxTJDXfq392eHrFUKkk04y07%2Bos7V8DAFrmG2v24p6xi61%2BveBzirgpJeqbXjr6DqVNAE49mIPDKOHO0Lsz2ePtKYG4YGa2LMN7Ye8VN&X-Amz-Signature=5fe302f6ac5672820179d79f4e56789e8913c96099c9c91a3aa610fb389027e7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=489f755cce46f28a&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YKPXQP5%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T124822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCMq7sMeeBuY4atfbXkSrZx1%2BA%2B%2Bvs3HmmUbz1yVMaTzgIgM9R%2F%2B4vtE9H7fzhmr6HZXx13aCtsfbs65PVytCMqDaUqjgQIdBAAGgw2Mzc0MjMxODM4MDUiDG0wr57PnCMsumZDcyrrA6tmYy2uwwjqP3gpoyV0zOvyn%2Fy6ZyD5S5Qw%2Fs%2Bl1eP3UbPMUbTt%2FfOBm%2Fut8vzu034mvYrUQfU46wwHTXMJOZ2Y2VXMWTx8evAnPUJwxLMQIc2u7duPgQHnDDn11nkpfQgY7%2BRYd9k3i88IckJ9nwTxcWTbbUufKUJnlPYSg%2BAXjmwESM%2B2vLazZ7pxzmhgJbtyX0nf6w9AxjzexcNBQJnifkrS8lHwvKANbVMdKws%2BJ68ekawnQgGapdeq2IhWssjjSPYoHe0e0IA2t5iO6rA472Iv%2BvtzGwuN8dsbf0W6wRdk%2FR5ZFpn2Y73arXM4l%2BwmuNnwhoESfDyXJ5CYcjh5wcsI3v5bfRM7%2FqG99W161e7OH%2Fru%2B5G1oOz0nTQEqOHsUVJ88SHpOtTrMnEC%2F9udvqjh1NXkosZDr0vVOhtKnHURfWKvYUhpELc6deLdoxrb7DcTnluo2JjIasTC5vo9zur%2FLOCLoJcozQUQk4X3bvA5AyDUgyfF6Xn6%2FbtEESrLggQb1gn9vxcqJfHAObw4OdHfgI8Qyv%2BBrfuQxlFJWZ%2BpZ04ei8GyCrwNpnyQ%2Fa0K7LlqHlSVzLBxd7htgPSPK0z5%2FkasE5sXyrxFT6ZF2pAyclzLdv5PxlFrWaruSAJCtURPsYyV4bwdMMyYudkGOpYB2MyrIeGlkR4asm2oVmkQi0IhQK4Cj68Xd%2BfTKFm9QcMHoZeA%2FlR6pQdYDdbNRYv99KEbrNIusuxf13VCrnbthRNdAlyufvTcmxTJDXfq392eHrFUKkk04y07%2Bos7V8DAFrmG2v24p6xi61%2BveBzirgpJeqbXjr6DqVNAE49mIPDKOHO0Lsz2ePtKYG4YGa2LMN7Ye8VN&X-Amz-Signature=0aab206e62ba1cd9e70044bc79e4afbbaed425953baadd503026340f8095010c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c6da28bef1be483c&x-notion-source=api)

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
