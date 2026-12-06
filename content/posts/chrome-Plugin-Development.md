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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UDKPDAC3%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T234337Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICaMXr3iJbhqFW%2Be9GE62Fx021v9FsrSXSQBrCxgBDp2AiAMNXo2BouTUiWNFF9psph7xzADqVlmB%2BezrqQm6qM%2B0yqIBAi2%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM2F5bBrnFyJRzTsZnKtwDLv9iVW2xMBJIB4e0q5qOZ8z92LfJVbBc5%2B0hTxY%2F3vUOhLiHy8Vx2BLTQxbyS8zuMlFv0MqhxY3yvgP%2B%2BPrNBqVKqdgOJMR8zlxo7VH%2FG73h1THHheGsrOkSfO3f1f3%2BLmPHqj0HpxbZBH4SK7qJI4krUYG3T6ZkBuFo8wR1T9yed0J81M16IxxU%2FblMcb8sdmxvfRTLqhE1G8wKPQhbGatxOlqFymgfNtnjOOEHnEZsDbDLI3Knep7a%2F6ROH5UZdf6ZkvwgaFu2qnxpSaVd6fQMFWsm7VdLdrCqBC%2FP9vOPf4j9KvDULvgS%2Bpc7X%2FPvEZM9msRupxsvpSbcBe3VPSjEA8DEYAlhXf8SeouL7clWyhMfmZmJvtu5%2FcVTlOU9nAGU0W64x09dlec9sWadmxlusu%2Fw7UdagmRd9AH18Qa1xYYU4cDYygzrMAib2RF4MPwj2ye05YXDQzITY8fzmn5CAwG3oTbWp7A7DdH8BlkS%2F73NZ%2B70tny2RYAqIM%2FFA4ffrZq88v42dXdReunPnpnHMhxpz5blnu4ytIBi3LJ9U1hIR5sdubrbBE%2FglVTpFqmw0gS7rLu%2B6NlripkMMmTbdZHOmh%2BfbdLylL%2B1dvKMb%2FTVnELaGFevEDEwv5rX2AY6pgHr%2Beq4pf0b6nScKrFeou9pGb%2FhG6arsJSufEXLI%2FFndm6TFbkA6d5euAgSLuQTgEx7YqspqUEaD81xTCjDk5npt98voTPFIwaBqvOSqagbXtYuSI1qjRj4%2BO2iFxSEveVdt0d9WLRHa%2Fw8myagycwvfGjD2kKJAbKVPoTrJXPt1YWSOtovqozgdG2xdKz7JbS7hbFCaPDuAteG7%2BCK0jN%2BVIJAt8hi&X-Amz-Signature=27fbfbc99c16ee5785990c03a099756820ed4ba2b9f2e27431bd2b02bb94ad35&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UDKPDAC3%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T234337Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICaMXr3iJbhqFW%2Be9GE62Fx021v9FsrSXSQBrCxgBDp2AiAMNXo2BouTUiWNFF9psph7xzADqVlmB%2BezrqQm6qM%2B0yqIBAi2%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM2F5bBrnFyJRzTsZnKtwDLv9iVW2xMBJIB4e0q5qOZ8z92LfJVbBc5%2B0hTxY%2F3vUOhLiHy8Vx2BLTQxbyS8zuMlFv0MqhxY3yvgP%2B%2BPrNBqVKqdgOJMR8zlxo7VH%2FG73h1THHheGsrOkSfO3f1f3%2BLmPHqj0HpxbZBH4SK7qJI4krUYG3T6ZkBuFo8wR1T9yed0J81M16IxxU%2FblMcb8sdmxvfRTLqhE1G8wKPQhbGatxOlqFymgfNtnjOOEHnEZsDbDLI3Knep7a%2F6ROH5UZdf6ZkvwgaFu2qnxpSaVd6fQMFWsm7VdLdrCqBC%2FP9vOPf4j9KvDULvgS%2Bpc7X%2FPvEZM9msRupxsvpSbcBe3VPSjEA8DEYAlhXf8SeouL7clWyhMfmZmJvtu5%2FcVTlOU9nAGU0W64x09dlec9sWadmxlusu%2Fw7UdagmRd9AH18Qa1xYYU4cDYygzrMAib2RF4MPwj2ye05YXDQzITY8fzmn5CAwG3oTbWp7A7DdH8BlkS%2F73NZ%2B70tny2RYAqIM%2FFA4ffrZq88v42dXdReunPnpnHMhxpz5blnu4ytIBi3LJ9U1hIR5sdubrbBE%2FglVTpFqmw0gS7rLu%2B6NlripkMMmTbdZHOmh%2BfbdLylL%2B1dvKMb%2FTVnELaGFevEDEwv5rX2AY6pgHr%2Beq4pf0b6nScKrFeou9pGb%2FhG6arsJSufEXLI%2FFndm6TFbkA6d5euAgSLuQTgEx7YqspqUEaD81xTCjDk5npt98voTPFIwaBqvOSqagbXtYuSI1qjRj4%2BO2iFxSEveVdt0d9WLRHa%2Fw8myagycwvfGjD2kKJAbKVPoTrJXPt1YWSOtovqozgdG2xdKz7JbS7hbFCaPDuAteG7%2BCK0jN%2BVIJAt8hi&X-Amz-Signature=391deb103ad270ba48bb0a443541c24e412a45fbc8ff9d6a7c33c24a8d5beace&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UDKPDAC3%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T234337Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICaMXr3iJbhqFW%2Be9GE62Fx021v9FsrSXSQBrCxgBDp2AiAMNXo2BouTUiWNFF9psph7xzADqVlmB%2BezrqQm6qM%2B0yqIBAi2%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM2F5bBrnFyJRzTsZnKtwDLv9iVW2xMBJIB4e0q5qOZ8z92LfJVbBc5%2B0hTxY%2F3vUOhLiHy8Vx2BLTQxbyS8zuMlFv0MqhxY3yvgP%2B%2BPrNBqVKqdgOJMR8zlxo7VH%2FG73h1THHheGsrOkSfO3f1f3%2BLmPHqj0HpxbZBH4SK7qJI4krUYG3T6ZkBuFo8wR1T9yed0J81M16IxxU%2FblMcb8sdmxvfRTLqhE1G8wKPQhbGatxOlqFymgfNtnjOOEHnEZsDbDLI3Knep7a%2F6ROH5UZdf6ZkvwgaFu2qnxpSaVd6fQMFWsm7VdLdrCqBC%2FP9vOPf4j9KvDULvgS%2Bpc7X%2FPvEZM9msRupxsvpSbcBe3VPSjEA8DEYAlhXf8SeouL7clWyhMfmZmJvtu5%2FcVTlOU9nAGU0W64x09dlec9sWadmxlusu%2Fw7UdagmRd9AH18Qa1xYYU4cDYygzrMAib2RF4MPwj2ye05YXDQzITY8fzmn5CAwG3oTbWp7A7DdH8BlkS%2F73NZ%2B70tny2RYAqIM%2FFA4ffrZq88v42dXdReunPnpnHMhxpz5blnu4ytIBi3LJ9U1hIR5sdubrbBE%2FglVTpFqmw0gS7rLu%2B6NlripkMMmTbdZHOmh%2BfbdLylL%2B1dvKMb%2FTVnELaGFevEDEwv5rX2AY6pgHr%2Beq4pf0b6nScKrFeou9pGb%2FhG6arsJSufEXLI%2FFndm6TFbkA6d5euAgSLuQTgEx7YqspqUEaD81xTCjDk5npt98voTPFIwaBqvOSqagbXtYuSI1qjRj4%2BO2iFxSEveVdt0d9WLRHa%2Fw8myagycwvfGjD2kKJAbKVPoTrJXPt1YWSOtovqozgdG2xdKz7JbS7hbFCaPDuAteG7%2BCK0jN%2BVIJAt8hi&X-Amz-Signature=d6a5c22562376f1c22c2323d8299287a076c34d5b1b304df26d7faea37836fee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UDKPDAC3%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T234337Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICaMXr3iJbhqFW%2Be9GE62Fx021v9FsrSXSQBrCxgBDp2AiAMNXo2BouTUiWNFF9psph7xzADqVlmB%2BezrqQm6qM%2B0yqIBAi2%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM2F5bBrnFyJRzTsZnKtwDLv9iVW2xMBJIB4e0q5qOZ8z92LfJVbBc5%2B0hTxY%2F3vUOhLiHy8Vx2BLTQxbyS8zuMlFv0MqhxY3yvgP%2B%2BPrNBqVKqdgOJMR8zlxo7VH%2FG73h1THHheGsrOkSfO3f1f3%2BLmPHqj0HpxbZBH4SK7qJI4krUYG3T6ZkBuFo8wR1T9yed0J81M16IxxU%2FblMcb8sdmxvfRTLqhE1G8wKPQhbGatxOlqFymgfNtnjOOEHnEZsDbDLI3Knep7a%2F6ROH5UZdf6ZkvwgaFu2qnxpSaVd6fQMFWsm7VdLdrCqBC%2FP9vOPf4j9KvDULvgS%2Bpc7X%2FPvEZM9msRupxsvpSbcBe3VPSjEA8DEYAlhXf8SeouL7clWyhMfmZmJvtu5%2FcVTlOU9nAGU0W64x09dlec9sWadmxlusu%2Fw7UdagmRd9AH18Qa1xYYU4cDYygzrMAib2RF4MPwj2ye05YXDQzITY8fzmn5CAwG3oTbWp7A7DdH8BlkS%2F73NZ%2B70tny2RYAqIM%2FFA4ffrZq88v42dXdReunPnpnHMhxpz5blnu4ytIBi3LJ9U1hIR5sdubrbBE%2FglVTpFqmw0gS7rLu%2B6NlripkMMmTbdZHOmh%2BfbdLylL%2B1dvKMb%2FTVnELaGFevEDEwv5rX2AY6pgHr%2Beq4pf0b6nScKrFeou9pGb%2FhG6arsJSufEXLI%2FFndm6TFbkA6d5euAgSLuQTgEx7YqspqUEaD81xTCjDk5npt98voTPFIwaBqvOSqagbXtYuSI1qjRj4%2BO2iFxSEveVdt0d9WLRHa%2Fw8myagycwvfGjD2kKJAbKVPoTrJXPt1YWSOtovqozgdG2xdKz7JbS7hbFCaPDuAteG7%2BCK0jN%2BVIJAt8hi&X-Amz-Signature=ca425b5822f90f970e9fc4004683b1ac1d883dd27a877a7bf22b5ac19a7a9a54&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
