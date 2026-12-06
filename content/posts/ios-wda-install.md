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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZIGG6MXP%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044642Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDgUvEn%2FWM06aif1N4zJc1rgJC%2BLQ65tSEu0WyVQl4pdAIgctZYDxm8SWapbDUxJ%2FG29JSDGN5ybujjpHsOl3N8ZDAqiAQIoP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIFNh%2B9UicjnkAY%2FOircA64vAh3taK7HI0PGZF%2Fzsfy3VCS4JdT%2FKqm2E%2F9QqJW75HHZrGL9i6cXNd2JFkp5XSIn7AebzMze77NOA7xLFr%2F1rhdwjHKDmIE3KXyiPIdo4pS%2BmYNl1TGVo90wo6zmHBr8DNXTGA0cE5MhVNNkzRhGVgEAaT7qzCGnKaw41eNKrUs5DmdZTxlZH4AC2H0DYeDpqi0iKfRjUgQ1PMOtc4NKbMr83FVpEUufvUXR0h%2BzxRpG67hwgIY2OfW%2Fh5X%2BRScTp13%2Fe8KvfH0jjBWT6iwqJ8%2BgjStx67CvaBDq1PWgfBaU0W4DL0NYr7uN96Ukl297EvfpKM5lGIEIHGc3HxKLDeqBLcj4HPos6d1z9jsdVjxNkRxRPh6hJnWLQQFcMGaI7m%2B%2BXT81KISKWl0Zt%2FlHba7hQrg7yu6aM8OlsHqqesgEyx3itHCyB5YA21egeqwTi58QACQdWxHGIbv1QS2lP19q1sWiQee01YwszcIc0%2FyRfDFgyUQW2fkHDsQi2e1F1nZtAvG6YHoscDYLze0l1PRpuMY3m9INo8hVGAsrvymkVgA2D%2BnGCESRkPTmV4m92EVcUT18PszNo%2F3gAoaDrrHKrZ47uzk%2F4P%2BcDmATFXbgVpGbng7EY%2FVJMPS80tgGOqUB022Be2%2FbOvsTE7fMruS0X27FFGQewgr6xepru5hwBqN0mJWhjXcOU%2B1P%2B7ZKxVX9%2FSpCtxRZTN6ldTdkvrZWOtCC5BegZORBmDcjppukMOAdvWoARnGJNUa2gD75oQo%2F9vF6jYy%2B%2BQral19WdJep11Y0dWd6F8SZr0HuYSRppE1c9GrhZ4Elkw6blgz%2FjnmUSs%2FDtjOdGBny3slBZjdK5GVF0PGQ&X-Amz-Signature=161fcf5d121f1cfd4613363c5fb17d5f0e0ff64cf1abbd1d92f0f1f954ab2f64&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZIGG6MXP%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044642Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDgUvEn%2FWM06aif1N4zJc1rgJC%2BLQ65tSEu0WyVQl4pdAIgctZYDxm8SWapbDUxJ%2FG29JSDGN5ybujjpHsOl3N8ZDAqiAQIoP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIFNh%2B9UicjnkAY%2FOircA64vAh3taK7HI0PGZF%2Fzsfy3VCS4JdT%2FKqm2E%2F9QqJW75HHZrGL9i6cXNd2JFkp5XSIn7AebzMze77NOA7xLFr%2F1rhdwjHKDmIE3KXyiPIdo4pS%2BmYNl1TGVo90wo6zmHBr8DNXTGA0cE5MhVNNkzRhGVgEAaT7qzCGnKaw41eNKrUs5DmdZTxlZH4AC2H0DYeDpqi0iKfRjUgQ1PMOtc4NKbMr83FVpEUufvUXR0h%2BzxRpG67hwgIY2OfW%2Fh5X%2BRScTp13%2Fe8KvfH0jjBWT6iwqJ8%2BgjStx67CvaBDq1PWgfBaU0W4DL0NYr7uN96Ukl297EvfpKM5lGIEIHGc3HxKLDeqBLcj4HPos6d1z9jsdVjxNkRxRPh6hJnWLQQFcMGaI7m%2B%2BXT81KISKWl0Zt%2FlHba7hQrg7yu6aM8OlsHqqesgEyx3itHCyB5YA21egeqwTi58QACQdWxHGIbv1QS2lP19q1sWiQee01YwszcIc0%2FyRfDFgyUQW2fkHDsQi2e1F1nZtAvG6YHoscDYLze0l1PRpuMY3m9INo8hVGAsrvymkVgA2D%2BnGCESRkPTmV4m92EVcUT18PszNo%2F3gAoaDrrHKrZ47uzk%2F4P%2BcDmATFXbgVpGbng7EY%2FVJMPS80tgGOqUB022Be2%2FbOvsTE7fMruS0X27FFGQewgr6xepru5hwBqN0mJWhjXcOU%2B1P%2B7ZKxVX9%2FSpCtxRZTN6ldTdkvrZWOtCC5BegZORBmDcjppukMOAdvWoARnGJNUa2gD75oQo%2F9vF6jYy%2B%2BQral19WdJep11Y0dWd6F8SZr0HuYSRppE1c9GrhZ4Elkw6blgz%2FjnmUSs%2FDtjOdGBny3slBZjdK5GVF0PGQ&X-Amz-Signature=9fcd170f2dd07685a1b18b72f2e81e86ec52a3c2ae488b03a1d36ed6151db8f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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
