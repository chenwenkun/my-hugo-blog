---
title: 谷歌浏览器插件类测试工具
date: '2025-09-25'
tags:
  - 开发
draft: false
author: chenwenkun
toc: true
show_reading_time: true
---
## 目标

整理一组我常用的「浏览器插件 / 辅助工具」能力，主要面向：

- 测试 / 预发 / 生产环境快速区分
- 页面刷新、缓存清理类操作
- 禅道（ZenTao）用例与测试单效率提升
---

## 1）页面强制刷新器（强刷 + 清缓存）

**用途：**

- 避免浏览器缓存导致“看起来没更新”
- 页面调试时快速清理缓存并强制重新加载资源
**要点：**

- 提供两个刷新功能：
（下方保留原有对象/附件）

---

## 2）测试 / 预发 / 正式环境标识器

**用途：**

- 通过 tab / 页面角标明显提示当前环境
- 降低在不同环境之间切换时的误操作风险（尤其是生产环境）
（下方保留原有对象/附件）

---

## 3）禅道测试用例支持 shift+批量选择插件

**用途：**

- 在禅道用例列表中，支持 Shift 多选，提高批量操作效率
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UVHBWVTG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQCCmePAL6gDRPzABYFoh6OT9aDU9cD12a%2BiqAEWKYJQXwIhAIUveNpb0GiNdLyk5VGr0ijZtzW%2B12MGWVWNzqjglMeIKpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgycjcWOLLf3RBXXG3Eq6wMMC8F70cbHod5tVfjMJCewigv2m6CWZ0OP5a%2BkclWrQxLHjSkbj5dKeO1hNLZ4K0zi97Wz2S4lL3RzLGqx%2BvIUsMxpwVfRnpExBBF%2BMWA4IBLQJXpWtgJwSG1DUaeX7Yp6QPI3X208nUCfMJKp2l9jruCevWhLAsGw087A%2B%2Fl9q9ashpM8AUv6LSz4vcZ%2FGTzbJLW0GBk5iNlVVAghw07OhyDGBZa51b43N3r5XvaRUVAz2O5i5nS3uio%2FzLezlAWu7qFJMTq1x8zis0nzZ7dCDjrZMGMeEM91ZMoi2vwqzbOmDmeuAGTG5A5sk%2B6iEm8LQD%2BVPltgntx2pdM8rmhLWHv%2FZEbZtzlkc8t7eJEYVwNgVDKwI4TM4MwzUOJOi%2Bkq%2F5YkMEMDdL0eljrZWUvi%2FrlVoifASLCWYbAY4qxX9geeXL9J9snS2AImd3Zqcg6hRQwj3b%2BeS9mdu%2FJAr0VMMiArcGwNoRtgM75wrcDHD10W5nZyfdC%2FpM6bhBKqXm5IO1cB9c4BJknjdox09UnxzBv7HTe%2Fk4%2BxIqrhj1REgAZ0NUAoplGZ3jb4QDfB%2Fq8aiMIjVu3dEfZxeXx6%2BtddWF4qXxB9KtWIis%2Fo4f2j4shFzmb6fSst1F9G7skQdMoDvyfJTTMQc3XFrDCDrdbZBjqVAY2eOyFdkzSMF4ESZoWPpZYHL%2FYNoTQhnVrjwrNvudFbWV60BnjMyEzvtpa4txkeI5AsVO89j7ggw0MhfUduhWrbYCVfP1Oo8qxofhBZDW8IQE0bByR5UbWBVoBbV%2BR1Jyz40mvgEZsXq2DTvFTRN5o0uoBp91LFTYpQq73uMd%2Fh6g%2FCOfU%2FisbYUMyO92t1GkybuAnY&X-Amz-Signature=da1bd434fa7f462eb24fd4a2cf95ce72a1c5244e2453093c3db6d3197e190bb3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=319c88236843308f&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UVHBWVTG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQCCmePAL6gDRPzABYFoh6OT9aDU9cD12a%2BiqAEWKYJQXwIhAIUveNpb0GiNdLyk5VGr0ijZtzW%2B12MGWVWNzqjglMeIKpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgycjcWOLLf3RBXXG3Eq6wMMC8F70cbHod5tVfjMJCewigv2m6CWZ0OP5a%2BkclWrQxLHjSkbj5dKeO1hNLZ4K0zi97Wz2S4lL3RzLGqx%2BvIUsMxpwVfRnpExBBF%2BMWA4IBLQJXpWtgJwSG1DUaeX7Yp6QPI3X208nUCfMJKp2l9jruCevWhLAsGw087A%2B%2Fl9q9ashpM8AUv6LSz4vcZ%2FGTzbJLW0GBk5iNlVVAghw07OhyDGBZa51b43N3r5XvaRUVAz2O5i5nS3uio%2FzLezlAWu7qFJMTq1x8zis0nzZ7dCDjrZMGMeEM91ZMoi2vwqzbOmDmeuAGTG5A5sk%2B6iEm8LQD%2BVPltgntx2pdM8rmhLWHv%2FZEbZtzlkc8t7eJEYVwNgVDKwI4TM4MwzUOJOi%2Bkq%2F5YkMEMDdL0eljrZWUvi%2FrlVoifASLCWYbAY4qxX9geeXL9J9snS2AImd3Zqcg6hRQwj3b%2BeS9mdu%2FJAr0VMMiArcGwNoRtgM75wrcDHD10W5nZyfdC%2FpM6bhBKqXm5IO1cB9c4BJknjdox09UnxzBv7HTe%2Fk4%2BxIqrhj1REgAZ0NUAoplGZ3jb4QDfB%2Fq8aiMIjVu3dEfZxeXx6%2BtddWF4qXxB9KtWIis%2Fo4f2j4shFzmb6fSst1F9G7skQdMoDvyfJTTMQc3XFrDCDrdbZBjqVAY2eOyFdkzSMF4ESZoWPpZYHL%2FYNoTQhnVrjwrNvudFbWV60BnjMyEzvtpa4txkeI5AsVO89j7ggw0MhfUduhWrbYCVfP1Oo8qxofhBZDW8IQE0bByR5UbWBVoBbV%2BR1Jyz40mvgEZsXq2DTvFTRN5o0uoBp91LFTYpQq73uMd%2Fh6g%2FCOfU%2FisbYUMyO92t1GkybuAnY&X-Amz-Signature=3e8b5524fd464f78af56b5fce44d248b29f0d470c587aa33669f54e22120f3c1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=eeacad03c2fc6738&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UVHBWVTG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQCCmePAL6gDRPzABYFoh6OT9aDU9cD12a%2BiqAEWKYJQXwIhAIUveNpb0GiNdLyk5VGr0ijZtzW%2B12MGWVWNzqjglMeIKpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgycjcWOLLf3RBXXG3Eq6wMMC8F70cbHod5tVfjMJCewigv2m6CWZ0OP5a%2BkclWrQxLHjSkbj5dKeO1hNLZ4K0zi97Wz2S4lL3RzLGqx%2BvIUsMxpwVfRnpExBBF%2BMWA4IBLQJXpWtgJwSG1DUaeX7Yp6QPI3X208nUCfMJKp2l9jruCevWhLAsGw087A%2B%2Fl9q9ashpM8AUv6LSz4vcZ%2FGTzbJLW0GBk5iNlVVAghw07OhyDGBZa51b43N3r5XvaRUVAz2O5i5nS3uio%2FzLezlAWu7qFJMTq1x8zis0nzZ7dCDjrZMGMeEM91ZMoi2vwqzbOmDmeuAGTG5A5sk%2B6iEm8LQD%2BVPltgntx2pdM8rmhLWHv%2FZEbZtzlkc8t7eJEYVwNgVDKwI4TM4MwzUOJOi%2Bkq%2F5YkMEMDdL0eljrZWUvi%2FrlVoifASLCWYbAY4qxX9geeXL9J9snS2AImd3Zqcg6hRQwj3b%2BeS9mdu%2FJAr0VMMiArcGwNoRtgM75wrcDHD10W5nZyfdC%2FpM6bhBKqXm5IO1cB9c4BJknjdox09UnxzBv7HTe%2Fk4%2BxIqrhj1REgAZ0NUAoplGZ3jb4QDfB%2Fq8aiMIjVu3dEfZxeXx6%2BtddWF4qXxB9KtWIis%2Fo4f2j4shFzmb6fSst1F9G7skQdMoDvyfJTTMQc3XFrDCDrdbZBjqVAY2eOyFdkzSMF4ESZoWPpZYHL%2FYNoTQhnVrjwrNvudFbWV60BnjMyEzvtpa4txkeI5AsVO89j7ggw0MhfUduhWrbYCVfP1Oo8qxofhBZDW8IQE0bByR5UbWBVoBbV%2BR1Jyz40mvgEZsXq2DTvFTRN5o0uoBp91LFTYpQq73uMd%2Fh6g%2FCOfU%2FisbYUMyO92t1GkybuAnY&X-Amz-Signature=ac64623b543435b7440aae3c3fbf895fb3c5cb9addfab6a62fb1bfdd477aba84&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=49baea0bb5694652&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UVHBWVTG%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQCCmePAL6gDRPzABYFoh6OT9aDU9cD12a%2BiqAEWKYJQXwIhAIUveNpb0GiNdLyk5VGr0ijZtzW%2B12MGWVWNzqjglMeIKpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgycjcWOLLf3RBXXG3Eq6wMMC8F70cbHod5tVfjMJCewigv2m6CWZ0OP5a%2BkclWrQxLHjSkbj5dKeO1hNLZ4K0zi97Wz2S4lL3RzLGqx%2BvIUsMxpwVfRnpExBBF%2BMWA4IBLQJXpWtgJwSG1DUaeX7Yp6QPI3X208nUCfMJKp2l9jruCevWhLAsGw087A%2B%2Fl9q9ashpM8AUv6LSz4vcZ%2FGTzbJLW0GBk5iNlVVAghw07OhyDGBZa51b43N3r5XvaRUVAz2O5i5nS3uio%2FzLezlAWu7qFJMTq1x8zis0nzZ7dCDjrZMGMeEM91ZMoi2vwqzbOmDmeuAGTG5A5sk%2B6iEm8LQD%2BVPltgntx2pdM8rmhLWHv%2FZEbZtzlkc8t7eJEYVwNgVDKwI4TM4MwzUOJOi%2Bkq%2F5YkMEMDdL0eljrZWUvi%2FrlVoifASLCWYbAY4qxX9geeXL9J9snS2AImd3Zqcg6hRQwj3b%2BeS9mdu%2FJAr0VMMiArcGwNoRtgM75wrcDHD10W5nZyfdC%2FpM6bhBKqXm5IO1cB9c4BJknjdox09UnxzBv7HTe%2Fk4%2BxIqrhj1REgAZ0NUAoplGZ3jb4QDfB%2Fq8aiMIjVu3dEfZxeXx6%2BtddWF4qXxB9KtWIis%2Fo4f2j4shFzmb6fSst1F9G7skQdMoDvyfJTTMQc3XFrDCDrdbZBjqVAY2eOyFdkzSMF4ESZoWPpZYHL%2FYNoTQhnVrjwrNvudFbWV60BnjMyEzvtpa4txkeI5AsVO89j7ggw0MhfUduhWrbYCVfP1Oo8qxofhBZDW8IQE0bByR5UbWBVoBbV%2BR1Jyz40mvgEZsXq2DTvFTRN5o0uoBp91LFTYpQq73uMd%2Fh6g%2FCOfU%2FisbYUMyO92t1GkybuAnY&X-Amz-Signature=293486056c41c993e36dc1d7690ba3b6a7a0cd497f87f7a3e8188c2d8eee8e0a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7a512502c3d26a87&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
