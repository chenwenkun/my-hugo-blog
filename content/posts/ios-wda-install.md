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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663PAQJ3CL%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T230350Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECkaCXVzLXdlc3QtMiJIMEYCIQDwcqZp0nOxuTQ8LYWopyB%2BwNBGnJB3gfQ6FhQuhVv74gIhAPXKCRpYBj7R5CdDA2oTvYSmsMGNhXzHPeYkYBNorwpEKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzsSBnKM%2BmXt9Qo%2FOkq6wMbStYnZeBQgdGI8kZ8QFyOqr60UeEjyytDDBYchamxzsYvJZd5vQgQe3QWEGdeniscJN8clRV7cNeea4k7kGUdpTZZtNz9KbTW30He%2FZyd%2BjIjutABUBBEUtsJEQ4s5nCU7fH4lXpHjVwVWdsOYFlCxHiwL6h9Mw0sbPu%2F5iNKsYAuMBh3c7JNaVkpQQyualdUb8xyKPcHFuH0OV0wCmNpCQY3T76AjflWGR27XfAm2Z0QOfkdqsgUxlq1m0vZq7cWFVURsOja52GwJQ9B7b2o592kW47vReYw5aqDBHoSwiRHsm58j6WcE228GVJW54RBEsVwrTJGRu80xWVJXVPUXQLoOEiXqbsnI6T4rLu2nCreO9V9XKEIocEl8h%2FL4jOGjoQ7LNW2ijS32guAUOC65sIutQlqNECU03mtFxoKL54pW5xybRs1Y%2FbajdvTp56XXWje%2B3wY3L7ik3FaAXUNmbh3nHGCFU%2BaUyQQSdZJk8GK%2BAmogIRBJR6DErw1ciQT3G%2Bne3r64tKCFrTJ6IY1GNN8Z%2BPAdMqyrb9CtFSeRulTzSg97kUC7JjAv%2FWou4JBUjttnj5Cobb7ruTuZuiex%2F%2FpU2yXrRWzTgmm%2FlYrrhNt046Xg%2BztN2rbyPPtERDmvuRC3FBfH9NEJDCe%2BNTZBjqVAY3x3PR%2F4PKSxiGPVZ%2Bfsi02g6FEMVJqk%2BQUBS2ImilfNIqFoX04GCl2C33dDDqnUOp%2B6ZPp2nm4qeJx8WrhIcKBRsGyljjPhO5bu%2FytmDFX1C5WAFxYCsmFRTu2VRVx3Nya4Q1gcZZ%2Bo1v11xDQmsrZbBRn9Db%2BV3MPJXdEnRlM%2F%2BAuNU5f0ekQ%2FHoQxTJ1hHziaANu&X-Amz-Signature=79f6c71e19e545b06269925c28a8955680bb545793fe84e39ca346eac2a1c0ec&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c5473feaed0436e3&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663PAQJ3CL%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T230350Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECkaCXVzLXdlc3QtMiJIMEYCIQDwcqZp0nOxuTQ8LYWopyB%2BwNBGnJB3gfQ6FhQuhVv74gIhAPXKCRpYBj7R5CdDA2oTvYSmsMGNhXzHPeYkYBNorwpEKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzsSBnKM%2BmXt9Qo%2FOkq6wMbStYnZeBQgdGI8kZ8QFyOqr60UeEjyytDDBYchamxzsYvJZd5vQgQe3QWEGdeniscJN8clRV7cNeea4k7kGUdpTZZtNz9KbTW30He%2FZyd%2BjIjutABUBBEUtsJEQ4s5nCU7fH4lXpHjVwVWdsOYFlCxHiwL6h9Mw0sbPu%2F5iNKsYAuMBh3c7JNaVkpQQyualdUb8xyKPcHFuH0OV0wCmNpCQY3T76AjflWGR27XfAm2Z0QOfkdqsgUxlq1m0vZq7cWFVURsOja52GwJQ9B7b2o592kW47vReYw5aqDBHoSwiRHsm58j6WcE228GVJW54RBEsVwrTJGRu80xWVJXVPUXQLoOEiXqbsnI6T4rLu2nCreO9V9XKEIocEl8h%2FL4jOGjoQ7LNW2ijS32guAUOC65sIutQlqNECU03mtFxoKL54pW5xybRs1Y%2FbajdvTp56XXWje%2B3wY3L7ik3FaAXUNmbh3nHGCFU%2BaUyQQSdZJk8GK%2BAmogIRBJR6DErw1ciQT3G%2Bne3r64tKCFrTJ6IY1GNN8Z%2BPAdMqyrb9CtFSeRulTzSg97kUC7JjAv%2FWou4JBUjttnj5Cobb7ruTuZuiex%2F%2FpU2yXrRWzTgmm%2FlYrrhNt046Xg%2BztN2rbyPPtERDmvuRC3FBfH9NEJDCe%2BNTZBjqVAY3x3PR%2F4PKSxiGPVZ%2Bfsi02g6FEMVJqk%2BQUBS2ImilfNIqFoX04GCl2C33dDDqnUOp%2B6ZPp2nm4qeJx8WrhIcKBRsGyljjPhO5bu%2FytmDFX1C5WAFxYCsmFRTu2VRVx3Nya4Q1gcZZ%2Bo1v11xDQmsrZbBRn9Db%2BV3MPJXdEnRlM%2F%2BAuNU5f0ekQ%2FHoQxTJ1hHziaANu&X-Amz-Signature=467167e6f4b7f2aa2c51ae256a3205e41ef3329cd9ec160e182442c1942ee66a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a5f8f89b10872389&x-notion-source=api)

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
