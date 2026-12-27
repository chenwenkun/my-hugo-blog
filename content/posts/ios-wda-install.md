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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/cb756a73-27bc-4b0d-951a-858df3344b59/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUK6HP7V%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032011Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDcxRFLBGEPJOw7Vm6OF1N8hDowQPry5pgN6i%2FGBVZXsAIhAIj2H7qeUkdg4nbnQa3ZHvMfB9ORBjJONHf1kvZ8HT0rKpcECJz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx5xWrQ7u2yHsBeqrMq6wOras3we7paucwjBNUZLUTnggdjPQ1cCWstCUE6sCAE52VbMLLwzBzv0jMfK9UMY5wH0iEneViL52H9J9UYq3vgMeDgdo%2F%2F6km9bEP9ZeT8LznF1Y%2BGtTKUYGi6YeDC7h98iuMGmoGKVj6dpJnFe5lTouGJNNZjqsZAZTcQqO7Br%2FYfAFk48BtYI5NS%2BG7KU7i0VXF%2BgsWm9k4SkCNqEisbEUUqhdTi%2Fna6XCrsO8TeFEaBG76DVa4d3ll2D3QIn7bGddAl983CHHkWLH7AiIq5v2Dl8D%2FSq%2BCUV7S1cwrrZIHAx36RheFgaUwkJA3XjQ62%2BGr8GKzq0QMmEoI1AIeqsu95WSwsd6nWE6L1h8DKHxlWtuE%2FFQGttlkYLBrXHjCKJ%2FWqqAnNBWPiHGjarzCMaFjcduue7K%2B%2BJc5o61U6b%2ByStdw52eAYgry%2FoDGwy4T31Wp57rSacoC0WfUX%2BH7Gm1CaRqQ7TFziPiKVYeWb5FBqYmf3wgNULTckC1lgXi7CxPWQfUWoDyGtQrmdYvYbZc1VQ9WEFFwQnjJpE5ozh6XpCjhhz70c1rCcZ%2FMQpMjj8QYbGOK7O5AEUopKWU2h07TFiROsynM0Op9UfGbb2xHQrnavKJ0X67ibXmmz0Ex69FY6KfUkBh8ihjC49sHZBjqVAfAA7Gzj786C5x3ngmWrN8q7GrbO5595sHSp4bCXlDOikeBCRMabj8F3yOm5Gh2T62BrVDTOs4gnEbpxZd6aNemhN63wyq%2Bq1BVO0C3pxY%2BRlC4YEzcbqc4PcAi8IuligF%2Fdydkjw3PQvQBIDC7%2B3QPU%2Fv25gewI10bTkNBGlSSqwcYXYEIvD6FSl%2B5DWG%2Bk3HYB5mE8&X-Amz-Signature=93921d2ef8118e7664a866bae2bd8bbb73f194392d0a22bbb426b4b92a21463f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=904642cf13f472c8&x-notion-source=api)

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

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/358b8d2b-1bfe-4fb9-beb5-83e1de5f201e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUK6HP7V%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032011Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDcxRFLBGEPJOw7Vm6OF1N8hDowQPry5pgN6i%2FGBVZXsAIhAIj2H7qeUkdg4nbnQa3ZHvMfB9ORBjJONHf1kvZ8HT0rKpcECJz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx5xWrQ7u2yHsBeqrMq6wOras3we7paucwjBNUZLUTnggdjPQ1cCWstCUE6sCAE52VbMLLwzBzv0jMfK9UMY5wH0iEneViL52H9J9UYq3vgMeDgdo%2F%2F6km9bEP9ZeT8LznF1Y%2BGtTKUYGi6YeDC7h98iuMGmoGKVj6dpJnFe5lTouGJNNZjqsZAZTcQqO7Br%2FYfAFk48BtYI5NS%2BG7KU7i0VXF%2BgsWm9k4SkCNqEisbEUUqhdTi%2Fna6XCrsO8TeFEaBG76DVa4d3ll2D3QIn7bGddAl983CHHkWLH7AiIq5v2Dl8D%2FSq%2BCUV7S1cwrrZIHAx36RheFgaUwkJA3XjQ62%2BGr8GKzq0QMmEoI1AIeqsu95WSwsd6nWE6L1h8DKHxlWtuE%2FFQGttlkYLBrXHjCKJ%2FWqqAnNBWPiHGjarzCMaFjcduue7K%2B%2BJc5o61U6b%2ByStdw52eAYgry%2FoDGwy4T31Wp57rSacoC0WfUX%2BH7Gm1CaRqQ7TFziPiKVYeWb5FBqYmf3wgNULTckC1lgXi7CxPWQfUWoDyGtQrmdYvYbZc1VQ9WEFFwQnjJpE5ozh6XpCjhhz70c1rCcZ%2FMQpMjj8QYbGOK7O5AEUopKWU2h07TFiROsynM0Op9UfGbb2xHQrnavKJ0X67ibXmmz0Ex69FY6KfUkBh8ihjC49sHZBjqVAfAA7Gzj786C5x3ngmWrN8q7GrbO5595sHSp4bCXlDOikeBCRMabj8F3yOm5Gh2T62BrVDTOs4gnEbpxZd6aNemhN63wyq%2Bq1BVO0C3pxY%2BRlC4YEzcbqc4PcAi8IuligF%2Fdydkjw3PQvQBIDC7%2B3QPU%2Fv25gewI10bTkNBGlSSqwcYXYEIvD6FSl%2B5DWG%2Bk3HYB5mE8&X-Amz-Signature=2e7818f8418c3b89ec45e326eacc66bc422dd0675e308548f7b9ce4bf3702db3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2981e4b6ef231d6f&x-notion-source=api)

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
