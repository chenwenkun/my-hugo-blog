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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QWY3HKSE%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T222353Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDgUpjg9gK6DMHC0fOhXdHOx9zijYUEpY8Vg5XE4GA15AiA9X3CJWB2W%2Fr%2BNIpufMFZgIYzNh4i8DuUnkTrpSoz6ViqOBAhOEAAaDDYzNzQyMzE4MzgwNSIM%2BUn5nrGJVqq87mBoKusD33Uw9b3S3rnA1TL%2FKRf%2Bw4DapZVYakyOHO0RSI6ZwMCGu3KfBJRP7nhLlXQa7Ms3JqQn0lhn7HjVXJnT6LB1BI3TbWpkYteFbiOB6GsQ8N0qGnKkBhWndAjzvnGbzzpY7624ETfBlCuJIU93fDUYksB40ADu67oAFb4K%2BxC2wMiCLr8ZT8OBHgNMVXU88QQ4K3ovM2DWBYUUS%2BzFPWo%2FRmFmQpcHAgLJ2mbY2FWumC5VRwo24SuEpQSAFyHkHvC7H%2F9AM2cUdewIBPQyuw5SAHvemdf7k1QzYYCYtRJ8Q9zySlbkmMUHYcPedPbIh2l94hr2pRwZvGF0GEbeQhYELZfOfcOHxbbRX6kCmHfQtrTkaLL09KBH6%2FymqkmpzSbwFcnv7GIsEVcoXR82yJqdrgIEFRU5ShRB5BlQlENNfd5MXOq%2FbhS6muzrsfMPs8J1UjaQDclxTDestd3XvFDfQFah%2FeCZVfdeWEo%2Bp%2FprJ34wSfKM5E4BtBLv1KqAndVF4JR%2BEe%2Bq9TETcUJU8TLqDyTiYqrM%2BPR2ouCMoH%2FRvDtumNgrBmK4zwGRjfzFDrgP9hPYsfjpqi0hx9b%2FE3ymRYOnL9mmy40gpzNGBagP4oaS4FqHpmVuJVtyMtEsNy5ZMJAQf28YCkXyCGAwv%2Faw2QY6lwEb1J%2F2c4mgC1qWV14%2FQbAt1w59wKktt9dRYLe%2BZTtRsCHnlQ%2FqSiibTZZnwLXTTL7K6RijduMNX5uDuHlGgkjtt6%2FFmOLXf0HnE22eLR0uxkzYaf9AezH0p0cv2j%2BAuIYPuO1GiQMod6KtQpfgCmrOFaJKW6%2FXdDDllpomMJcmCRqfXNCIQ9jyNMz0HGdFfuX0nhCi5sNs&X-Amz-Signature=5f8f730a777b544f1880cf208b53d766803da0b9469176321ba718578739f0c7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=12bc369a7f87f33b&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QWY3HKSE%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T222353Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDgUpjg9gK6DMHC0fOhXdHOx9zijYUEpY8Vg5XE4GA15AiA9X3CJWB2W%2Fr%2BNIpufMFZgIYzNh4i8DuUnkTrpSoz6ViqOBAhOEAAaDDYzNzQyMzE4MzgwNSIM%2BUn5nrGJVqq87mBoKusD33Uw9b3S3rnA1TL%2FKRf%2Bw4DapZVYakyOHO0RSI6ZwMCGu3KfBJRP7nhLlXQa7Ms3JqQn0lhn7HjVXJnT6LB1BI3TbWpkYteFbiOB6GsQ8N0qGnKkBhWndAjzvnGbzzpY7624ETfBlCuJIU93fDUYksB40ADu67oAFb4K%2BxC2wMiCLr8ZT8OBHgNMVXU88QQ4K3ovM2DWBYUUS%2BzFPWo%2FRmFmQpcHAgLJ2mbY2FWumC5VRwo24SuEpQSAFyHkHvC7H%2F9AM2cUdewIBPQyuw5SAHvemdf7k1QzYYCYtRJ8Q9zySlbkmMUHYcPedPbIh2l94hr2pRwZvGF0GEbeQhYELZfOfcOHxbbRX6kCmHfQtrTkaLL09KBH6%2FymqkmpzSbwFcnv7GIsEVcoXR82yJqdrgIEFRU5ShRB5BlQlENNfd5MXOq%2FbhS6muzrsfMPs8J1UjaQDclxTDestd3XvFDfQFah%2FeCZVfdeWEo%2Bp%2FprJ34wSfKM5E4BtBLv1KqAndVF4JR%2BEe%2Bq9TETcUJU8TLqDyTiYqrM%2BPR2ouCMoH%2FRvDtumNgrBmK4zwGRjfzFDrgP9hPYsfjpqi0hx9b%2FE3ymRYOnL9mmy40gpzNGBagP4oaS4FqHpmVuJVtyMtEsNy5ZMJAQf28YCkXyCGAwv%2Faw2QY6lwEb1J%2F2c4mgC1qWV14%2FQbAt1w59wKktt9dRYLe%2BZTtRsCHnlQ%2FqSiibTZZnwLXTTL7K6RijduMNX5uDuHlGgkjtt6%2FFmOLXf0HnE22eLR0uxkzYaf9AezH0p0cv2j%2BAuIYPuO1GiQMod6KtQpfgCmrOFaJKW6%2FXdDDllpomMJcmCRqfXNCIQ9jyNMz0HGdFfuX0nhCi5sNs&X-Amz-Signature=0208e36c0154afd5e15cba357cf5cd363fe1e029ed6b8958d2f9ca712ac91ce7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4dc39672aa4c72d0&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QWY3HKSE%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T222353Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDgUpjg9gK6DMHC0fOhXdHOx9zijYUEpY8Vg5XE4GA15AiA9X3CJWB2W%2Fr%2BNIpufMFZgIYzNh4i8DuUnkTrpSoz6ViqOBAhOEAAaDDYzNzQyMzE4MzgwNSIM%2BUn5nrGJVqq87mBoKusD33Uw9b3S3rnA1TL%2FKRf%2Bw4DapZVYakyOHO0RSI6ZwMCGu3KfBJRP7nhLlXQa7Ms3JqQn0lhn7HjVXJnT6LB1BI3TbWpkYteFbiOB6GsQ8N0qGnKkBhWndAjzvnGbzzpY7624ETfBlCuJIU93fDUYksB40ADu67oAFb4K%2BxC2wMiCLr8ZT8OBHgNMVXU88QQ4K3ovM2DWBYUUS%2BzFPWo%2FRmFmQpcHAgLJ2mbY2FWumC5VRwo24SuEpQSAFyHkHvC7H%2F9AM2cUdewIBPQyuw5SAHvemdf7k1QzYYCYtRJ8Q9zySlbkmMUHYcPedPbIh2l94hr2pRwZvGF0GEbeQhYELZfOfcOHxbbRX6kCmHfQtrTkaLL09KBH6%2FymqkmpzSbwFcnv7GIsEVcoXR82yJqdrgIEFRU5ShRB5BlQlENNfd5MXOq%2FbhS6muzrsfMPs8J1UjaQDclxTDestd3XvFDfQFah%2FeCZVfdeWEo%2Bp%2FprJ34wSfKM5E4BtBLv1KqAndVF4JR%2BEe%2Bq9TETcUJU8TLqDyTiYqrM%2BPR2ouCMoH%2FRvDtumNgrBmK4zwGRjfzFDrgP9hPYsfjpqi0hx9b%2FE3ymRYOnL9mmy40gpzNGBagP4oaS4FqHpmVuJVtyMtEsNy5ZMJAQf28YCkXyCGAwv%2Faw2QY6lwEb1J%2F2c4mgC1qWV14%2FQbAt1w59wKktt9dRYLe%2BZTtRsCHnlQ%2FqSiibTZZnwLXTTL7K6RijduMNX5uDuHlGgkjtt6%2FFmOLXf0HnE22eLR0uxkzYaf9AezH0p0cv2j%2BAuIYPuO1GiQMod6KtQpfgCmrOFaJKW6%2FXdDDllpomMJcmCRqfXNCIQ9jyNMz0HGdFfuX0nhCi5sNs&X-Amz-Signature=082cb22679a5cde16704f9bc7fd578d61ac2031354558f1621ca7df93ea3030a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=30d3bde2f175f5f2&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QWY3HKSE%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T222353Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDgUpjg9gK6DMHC0fOhXdHOx9zijYUEpY8Vg5XE4GA15AiA9X3CJWB2W%2Fr%2BNIpufMFZgIYzNh4i8DuUnkTrpSoz6ViqOBAhOEAAaDDYzNzQyMzE4MzgwNSIM%2BUn5nrGJVqq87mBoKusD33Uw9b3S3rnA1TL%2FKRf%2Bw4DapZVYakyOHO0RSI6ZwMCGu3KfBJRP7nhLlXQa7Ms3JqQn0lhn7HjVXJnT6LB1BI3TbWpkYteFbiOB6GsQ8N0qGnKkBhWndAjzvnGbzzpY7624ETfBlCuJIU93fDUYksB40ADu67oAFb4K%2BxC2wMiCLr8ZT8OBHgNMVXU88QQ4K3ovM2DWBYUUS%2BzFPWo%2FRmFmQpcHAgLJ2mbY2FWumC5VRwo24SuEpQSAFyHkHvC7H%2F9AM2cUdewIBPQyuw5SAHvemdf7k1QzYYCYtRJ8Q9zySlbkmMUHYcPedPbIh2l94hr2pRwZvGF0GEbeQhYELZfOfcOHxbbRX6kCmHfQtrTkaLL09KBH6%2FymqkmpzSbwFcnv7GIsEVcoXR82yJqdrgIEFRU5ShRB5BlQlENNfd5MXOq%2FbhS6muzrsfMPs8J1UjaQDclxTDestd3XvFDfQFah%2FeCZVfdeWEo%2Bp%2FprJ34wSfKM5E4BtBLv1KqAndVF4JR%2BEe%2Bq9TETcUJU8TLqDyTiYqrM%2BPR2ouCMoH%2FRvDtumNgrBmK4zwGRjfzFDrgP9hPYsfjpqi0hx9b%2FE3ymRYOnL9mmy40gpzNGBagP4oaS4FqHpmVuJVtyMtEsNy5ZMJAQf28YCkXyCGAwv%2Faw2QY6lwEb1J%2F2c4mgC1qWV14%2FQbAt1w59wKktt9dRYLe%2BZTtRsCHnlQ%2FqSiibTZZnwLXTTL7K6RijduMNX5uDuHlGgkjtt6%2FFmOLXf0HnE22eLR0uxkzYaf9AezH0p0cv2j%2BAuIYPuO1GiQMod6KtQpfgCmrOFaJKW6%2FXdDDllpomMJcmCRqfXNCIQ9jyNMz0HGdFfuX0nhCi5sNs&X-Amz-Signature=a7cb8047390753a6cdb3c86db5a8c264538259dffb1d3eb08f5ca790a1b934a3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=53d760f8e3a11469&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
