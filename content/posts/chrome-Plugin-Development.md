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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665XIGLJHC%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T125553Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDd4V0wVtiDB%2Fd8aC47VccVZ1Bi%2BDM5nXbZWUDgOSQYvAiEAigPBUYybRk%2BfV%2Bos84bbjYqO5kiEM2eW8bEW%2BWQexVkqjgQIWhAAGgw2Mzc0MjMxODM4MDUiDL2MfP66bUEluNVicirrA7Dl9WpCjsd5LCEWb1uij5OJF%2BuWbv5BVR9j0gunZhYeZ7nDRIAl%2BbG%2FNyCJmZX4TTOAJP%2B6QPV74LIB3YmdOJaO41RtqQrfTOAUYeVzRSraKiuaKFIGaRVHTGRYnjwmZcWybYc4aLpbp4tQ%2B2Zddy5BZicGIerHE3DWM%2BPUs0Xjp7mZ%2B4odznWthCB8EXKWyN4KeEx36GzU547cNMuuXwgaJdiWeOqOQ9G1IXRlKTiSs6RTKp8x%2Bo%2FVr2PWVnN1tUHYcf7FYi3nsbFqepTTzNUqKn3WPF7QK3Etci67YrKx8lDIAZ0iL1N1Kh5bhNKakeCJXUxfO398JNrLTLvisLp3C6XHJe%2FzE%2FvOsU2lAktAhIblPg9PGCsJeJyBA9OdjgE0MU60kfNuJ113sC9ohFu3U4V%2Fh5SkLYFcMiRYeO54DosnqGAM%2Fyp3Q6dSRi8fXoCCEvL8lgpw1WCKYSoY6X8P7ROL1JFHOyCrTgHYxuuCVksTf7Qpu7Yrc33CSMMee7mFV38gK8OMlOd7EPToIOjjwqHgqURhWJdtb%2FXfDOxBbFYoXtCXHsX3WbY9tlMLqy9Oqj0NFsrUt6QXqgud9ANeH%2Fus15EJ8y47JsYxBYChCS%2B7Ly3iyqsK2wRWhNk9YLQm8vABo3a5FBy3MJ%2FRs9kGOpYB8jjWEpNiWuUsCZmaY65%2FG2S0krva%2B3%2FdPo40f5XQArB3A4s3oD8%2BejSaG%2Bt2MXs4cvBhUytTCEVvVjZd%2B%2BffI%2BR%2B%2FFmrVdxY%2Bqi39JfgUUKFfw6wbd6ICHTgeoiqufKEbBswuemoSUf8kwhC3v6relTUKWjcZ7KC2XiyIuiuYxHlby5YHATdUKrRFqnumM35PJkZNBNu&X-Amz-Signature=310254bed639bf99ed658c2f5e84131836d392d2c892befcd073b2c823214ed3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1843d22a7d2a385e&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665XIGLJHC%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T125553Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDd4V0wVtiDB%2Fd8aC47VccVZ1Bi%2BDM5nXbZWUDgOSQYvAiEAigPBUYybRk%2BfV%2Bos84bbjYqO5kiEM2eW8bEW%2BWQexVkqjgQIWhAAGgw2Mzc0MjMxODM4MDUiDL2MfP66bUEluNVicirrA7Dl9WpCjsd5LCEWb1uij5OJF%2BuWbv5BVR9j0gunZhYeZ7nDRIAl%2BbG%2FNyCJmZX4TTOAJP%2B6QPV74LIB3YmdOJaO41RtqQrfTOAUYeVzRSraKiuaKFIGaRVHTGRYnjwmZcWybYc4aLpbp4tQ%2B2Zddy5BZicGIerHE3DWM%2BPUs0Xjp7mZ%2B4odznWthCB8EXKWyN4KeEx36GzU547cNMuuXwgaJdiWeOqOQ9G1IXRlKTiSs6RTKp8x%2Bo%2FVr2PWVnN1tUHYcf7FYi3nsbFqepTTzNUqKn3WPF7QK3Etci67YrKx8lDIAZ0iL1N1Kh5bhNKakeCJXUxfO398JNrLTLvisLp3C6XHJe%2FzE%2FvOsU2lAktAhIblPg9PGCsJeJyBA9OdjgE0MU60kfNuJ113sC9ohFu3U4V%2Fh5SkLYFcMiRYeO54DosnqGAM%2Fyp3Q6dSRi8fXoCCEvL8lgpw1WCKYSoY6X8P7ROL1JFHOyCrTgHYxuuCVksTf7Qpu7Yrc33CSMMee7mFV38gK8OMlOd7EPToIOjjwqHgqURhWJdtb%2FXfDOxBbFYoXtCXHsX3WbY9tlMLqy9Oqj0NFsrUt6QXqgud9ANeH%2Fus15EJ8y47JsYxBYChCS%2B7Ly3iyqsK2wRWhNk9YLQm8vABo3a5FBy3MJ%2FRs9kGOpYB8jjWEpNiWuUsCZmaY65%2FG2S0krva%2B3%2FdPo40f5XQArB3A4s3oD8%2BejSaG%2Bt2MXs4cvBhUytTCEVvVjZd%2B%2BffI%2BR%2B%2FFmrVdxY%2Bqi39JfgUUKFfw6wbd6ICHTgeoiqufKEbBswuemoSUf8kwhC3v6relTUKWjcZ7KC2XiyIuiuYxHlby5YHATdUKrRFqnumM35PJkZNBNu&X-Amz-Signature=57be06595ce7b9fab2189a11b3d4b8cbe5f625b06333b44f50554115f1fd4d18&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f05df709e567cd5c&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665XIGLJHC%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T125553Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDd4V0wVtiDB%2Fd8aC47VccVZ1Bi%2BDM5nXbZWUDgOSQYvAiEAigPBUYybRk%2BfV%2Bos84bbjYqO5kiEM2eW8bEW%2BWQexVkqjgQIWhAAGgw2Mzc0MjMxODM4MDUiDL2MfP66bUEluNVicirrA7Dl9WpCjsd5LCEWb1uij5OJF%2BuWbv5BVR9j0gunZhYeZ7nDRIAl%2BbG%2FNyCJmZX4TTOAJP%2B6QPV74LIB3YmdOJaO41RtqQrfTOAUYeVzRSraKiuaKFIGaRVHTGRYnjwmZcWybYc4aLpbp4tQ%2B2Zddy5BZicGIerHE3DWM%2BPUs0Xjp7mZ%2B4odznWthCB8EXKWyN4KeEx36GzU547cNMuuXwgaJdiWeOqOQ9G1IXRlKTiSs6RTKp8x%2Bo%2FVr2PWVnN1tUHYcf7FYi3nsbFqepTTzNUqKn3WPF7QK3Etci67YrKx8lDIAZ0iL1N1Kh5bhNKakeCJXUxfO398JNrLTLvisLp3C6XHJe%2FzE%2FvOsU2lAktAhIblPg9PGCsJeJyBA9OdjgE0MU60kfNuJ113sC9ohFu3U4V%2Fh5SkLYFcMiRYeO54DosnqGAM%2Fyp3Q6dSRi8fXoCCEvL8lgpw1WCKYSoY6X8P7ROL1JFHOyCrTgHYxuuCVksTf7Qpu7Yrc33CSMMee7mFV38gK8OMlOd7EPToIOjjwqHgqURhWJdtb%2FXfDOxBbFYoXtCXHsX3WbY9tlMLqy9Oqj0NFsrUt6QXqgud9ANeH%2Fus15EJ8y47JsYxBYChCS%2B7Ly3iyqsK2wRWhNk9YLQm8vABo3a5FBy3MJ%2FRs9kGOpYB8jjWEpNiWuUsCZmaY65%2FG2S0krva%2B3%2FdPo40f5XQArB3A4s3oD8%2BejSaG%2Bt2MXs4cvBhUytTCEVvVjZd%2B%2BffI%2BR%2B%2FFmrVdxY%2Bqi39JfgUUKFfw6wbd6ICHTgeoiqufKEbBswuemoSUf8kwhC3v6relTUKWjcZ7KC2XiyIuiuYxHlby5YHATdUKrRFqnumM35PJkZNBNu&X-Amz-Signature=3df39785ca585e0a6b0a44d8c29ab554716ec6c3614315378c66507ec9b16720&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5ce52621dbffb5d9&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665XIGLJHC%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T125553Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDd4V0wVtiDB%2Fd8aC47VccVZ1Bi%2BDM5nXbZWUDgOSQYvAiEAigPBUYybRk%2BfV%2Bos84bbjYqO5kiEM2eW8bEW%2BWQexVkqjgQIWhAAGgw2Mzc0MjMxODM4MDUiDL2MfP66bUEluNVicirrA7Dl9WpCjsd5LCEWb1uij5OJF%2BuWbv5BVR9j0gunZhYeZ7nDRIAl%2BbG%2FNyCJmZX4TTOAJP%2B6QPV74LIB3YmdOJaO41RtqQrfTOAUYeVzRSraKiuaKFIGaRVHTGRYnjwmZcWybYc4aLpbp4tQ%2B2Zddy5BZicGIerHE3DWM%2BPUs0Xjp7mZ%2B4odznWthCB8EXKWyN4KeEx36GzU547cNMuuXwgaJdiWeOqOQ9G1IXRlKTiSs6RTKp8x%2Bo%2FVr2PWVnN1tUHYcf7FYi3nsbFqepTTzNUqKn3WPF7QK3Etci67YrKx8lDIAZ0iL1N1Kh5bhNKakeCJXUxfO398JNrLTLvisLp3C6XHJe%2FzE%2FvOsU2lAktAhIblPg9PGCsJeJyBA9OdjgE0MU60kfNuJ113sC9ohFu3U4V%2Fh5SkLYFcMiRYeO54DosnqGAM%2Fyp3Q6dSRi8fXoCCEvL8lgpw1WCKYSoY6X8P7ROL1JFHOyCrTgHYxuuCVksTf7Qpu7Yrc33CSMMee7mFV38gK8OMlOd7EPToIOjjwqHgqURhWJdtb%2FXfDOxBbFYoXtCXHsX3WbY9tlMLqy9Oqj0NFsrUt6QXqgud9ANeH%2Fus15EJ8y47JsYxBYChCS%2B7Ly3iyqsK2wRWhNk9YLQm8vABo3a5FBy3MJ%2FRs9kGOpYB8jjWEpNiWuUsCZmaY65%2FG2S0krva%2B3%2FdPo40f5XQArB3A4s3oD8%2BejSaG%2Bt2MXs4cvBhUytTCEVvVjZd%2B%2BffI%2BR%2B%2FFmrVdxY%2Bqi39JfgUUKFfw6wbd6ICHTgeoiqufKEbBswuemoSUf8kwhC3v6relTUKWjcZ7KC2XiyIuiuYxHlby5YHATdUKrRFqnumM35PJkZNBNu&X-Amz-Signature=de667c8a88778c9d5c1287f57c32e50363c5494e7ff7fabf7f890aabfa29bd1b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=981a469b9e3eadf1&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
