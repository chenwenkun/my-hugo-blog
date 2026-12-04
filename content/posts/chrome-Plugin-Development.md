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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W6YYTJWC%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T200242Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICsckNDswthF13Zlq3xm%2F%2BuFQGiQph9xFi6h0SkftOEAAiA8AFcsFjWm4CUsbvrpv2AQ5fM%2F6yepX6Ym6oZQnkEr2CqIBAiD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMw67DiCdYhxzk9QCcKtwDjoeLkh2fygvsuBp%2B48nZU1N2EqCAscJBxeJ%2FiAlb5HfBc8UJ6GqzR2fuI8F0r8DOkYZAYH2rpUGHS9%2BGlEHhp3pN4tCCjmCGijnVEZAqK7JcU7ZEeD6DYW%2BWETfFwH3VkNvVkC63d7Sf9kqHEBOrtZ4GXsCLDM7SwvspGsx1%2FB8ml%2FsxObCqu3MOOrDCP2U5fnioMkVXnaUe1mMWnxUISL7KRtT200s%2BzX3Oa1SAlaH97AI30huUGom49v5kj%2FC8iKAKiBko55PeJm0lP5F9O6v1ZbzzNrQvIL21I8aCF2PxQOps7SpR2kCqKJ8fPYQutjgfyVGisn6LObTQS0vmv9TmlnGHTxI4gS%2BPyuTOEXvPshyen3lktO9UotN7yOSoKpeehjE96VxiBx0xaqXjC4W%2FHufZ08L1w%2F7aRBbiehetOTs3PgDkvScXrFPlY09ZWgnxNxvqWV6BVPVdgtjW%2F3xL1BV9XFtbkkvdV6AaqV5XBc%2FYLi5BmA3s7xUQjIW2iJiLiQ%2Bl%2BnHkxuzRxp8CSZwdOHdpAF3hqHLX4RHZNwg1K6plKDjb2sh5BAXQRKEL3lJ5NMMhfU6OZR1GiLR%2BJM%2Bxy22Yp6wFUDDI2hCGF0xzGzewGtrqzZiPb48wm4zM2AY6pgHs95KRYiAwP78uYlgjrDx7ls7fQ%2FFgJFmnj%2FChOdbW5VDeTh3mM%2Bga3lbao9CgsApkrwjd90oRxH8VJFEXm5icSyZnW8L5O7ws9FcX6nj0odcJ28%2FqEdp%2FLUElDZwOfU9DyytmDZjmQQ0Q8JmWmSvRDXRMdRcaqi8i%2FFHBOIBqTqGyoob2QWB9HOQJRuEO3S5lf2EUHJjykv5JVgArb3C1VFznSeE8&X-Amz-Signature=d92e7b660b8a75f8c3e1b3366179c9cc20f1220106c17c7339d6abd1b1c5fba5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W6YYTJWC%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T200242Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICsckNDswthF13Zlq3xm%2F%2BuFQGiQph9xFi6h0SkftOEAAiA8AFcsFjWm4CUsbvrpv2AQ5fM%2F6yepX6Ym6oZQnkEr2CqIBAiD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMw67DiCdYhxzk9QCcKtwDjoeLkh2fygvsuBp%2B48nZU1N2EqCAscJBxeJ%2FiAlb5HfBc8UJ6GqzR2fuI8F0r8DOkYZAYH2rpUGHS9%2BGlEHhp3pN4tCCjmCGijnVEZAqK7JcU7ZEeD6DYW%2BWETfFwH3VkNvVkC63d7Sf9kqHEBOrtZ4GXsCLDM7SwvspGsx1%2FB8ml%2FsxObCqu3MOOrDCP2U5fnioMkVXnaUe1mMWnxUISL7KRtT200s%2BzX3Oa1SAlaH97AI30huUGom49v5kj%2FC8iKAKiBko55PeJm0lP5F9O6v1ZbzzNrQvIL21I8aCF2PxQOps7SpR2kCqKJ8fPYQutjgfyVGisn6LObTQS0vmv9TmlnGHTxI4gS%2BPyuTOEXvPshyen3lktO9UotN7yOSoKpeehjE96VxiBx0xaqXjC4W%2FHufZ08L1w%2F7aRBbiehetOTs3PgDkvScXrFPlY09ZWgnxNxvqWV6BVPVdgtjW%2F3xL1BV9XFtbkkvdV6AaqV5XBc%2FYLi5BmA3s7xUQjIW2iJiLiQ%2Bl%2BnHkxuzRxp8CSZwdOHdpAF3hqHLX4RHZNwg1K6plKDjb2sh5BAXQRKEL3lJ5NMMhfU6OZR1GiLR%2BJM%2Bxy22Yp6wFUDDI2hCGF0xzGzewGtrqzZiPb48wm4zM2AY6pgHs95KRYiAwP78uYlgjrDx7ls7fQ%2FFgJFmnj%2FChOdbW5VDeTh3mM%2Bga3lbao9CgsApkrwjd90oRxH8VJFEXm5icSyZnW8L5O7ws9FcX6nj0odcJ28%2FqEdp%2FLUElDZwOfU9DyytmDZjmQQ0Q8JmWmSvRDXRMdRcaqi8i%2FFHBOIBqTqGyoob2QWB9HOQJRuEO3S5lf2EUHJjykv5JVgArb3C1VFznSeE8&X-Amz-Signature=3709805865cd879b38f342a9f02b9d6832b2c784cec90c47eb70227557c17b79&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W6YYTJWC%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T200242Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICsckNDswthF13Zlq3xm%2F%2BuFQGiQph9xFi6h0SkftOEAAiA8AFcsFjWm4CUsbvrpv2AQ5fM%2F6yepX6Ym6oZQnkEr2CqIBAiD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMw67DiCdYhxzk9QCcKtwDjoeLkh2fygvsuBp%2B48nZU1N2EqCAscJBxeJ%2FiAlb5HfBc8UJ6GqzR2fuI8F0r8DOkYZAYH2rpUGHS9%2BGlEHhp3pN4tCCjmCGijnVEZAqK7JcU7ZEeD6DYW%2BWETfFwH3VkNvVkC63d7Sf9kqHEBOrtZ4GXsCLDM7SwvspGsx1%2FB8ml%2FsxObCqu3MOOrDCP2U5fnioMkVXnaUe1mMWnxUISL7KRtT200s%2BzX3Oa1SAlaH97AI30huUGom49v5kj%2FC8iKAKiBko55PeJm0lP5F9O6v1ZbzzNrQvIL21I8aCF2PxQOps7SpR2kCqKJ8fPYQutjgfyVGisn6LObTQS0vmv9TmlnGHTxI4gS%2BPyuTOEXvPshyen3lktO9UotN7yOSoKpeehjE96VxiBx0xaqXjC4W%2FHufZ08L1w%2F7aRBbiehetOTs3PgDkvScXrFPlY09ZWgnxNxvqWV6BVPVdgtjW%2F3xL1BV9XFtbkkvdV6AaqV5XBc%2FYLi5BmA3s7xUQjIW2iJiLiQ%2Bl%2BnHkxuzRxp8CSZwdOHdpAF3hqHLX4RHZNwg1K6plKDjb2sh5BAXQRKEL3lJ5NMMhfU6OZR1GiLR%2BJM%2Bxy22Yp6wFUDDI2hCGF0xzGzewGtrqzZiPb48wm4zM2AY6pgHs95KRYiAwP78uYlgjrDx7ls7fQ%2FFgJFmnj%2FChOdbW5VDeTh3mM%2Bga3lbao9CgsApkrwjd90oRxH8VJFEXm5icSyZnW8L5O7ws9FcX6nj0odcJ28%2FqEdp%2FLUElDZwOfU9DyytmDZjmQQ0Q8JmWmSvRDXRMdRcaqi8i%2FFHBOIBqTqGyoob2QWB9HOQJRuEO3S5lf2EUHJjykv5JVgArb3C1VFznSeE8&X-Amz-Signature=b494be63aac1262482f3ea0d0d9728bef1b79373fe0e3f15bf2847c2f98eb775&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W6YYTJWC%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T200242Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICsckNDswthF13Zlq3xm%2F%2BuFQGiQph9xFi6h0SkftOEAAiA8AFcsFjWm4CUsbvrpv2AQ5fM%2F6yepX6Ym6oZQnkEr2CqIBAiD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMw67DiCdYhxzk9QCcKtwDjoeLkh2fygvsuBp%2B48nZU1N2EqCAscJBxeJ%2FiAlb5HfBc8UJ6GqzR2fuI8F0r8DOkYZAYH2rpUGHS9%2BGlEHhp3pN4tCCjmCGijnVEZAqK7JcU7ZEeD6DYW%2BWETfFwH3VkNvVkC63d7Sf9kqHEBOrtZ4GXsCLDM7SwvspGsx1%2FB8ml%2FsxObCqu3MOOrDCP2U5fnioMkVXnaUe1mMWnxUISL7KRtT200s%2BzX3Oa1SAlaH97AI30huUGom49v5kj%2FC8iKAKiBko55PeJm0lP5F9O6v1ZbzzNrQvIL21I8aCF2PxQOps7SpR2kCqKJ8fPYQutjgfyVGisn6LObTQS0vmv9TmlnGHTxI4gS%2BPyuTOEXvPshyen3lktO9UotN7yOSoKpeehjE96VxiBx0xaqXjC4W%2FHufZ08L1w%2F7aRBbiehetOTs3PgDkvScXrFPlY09ZWgnxNxvqWV6BVPVdgtjW%2F3xL1BV9XFtbkkvdV6AaqV5XBc%2FYLi5BmA3s7xUQjIW2iJiLiQ%2Bl%2BnHkxuzRxp8CSZwdOHdpAF3hqHLX4RHZNwg1K6plKDjb2sh5BAXQRKEL3lJ5NMMhfU6OZR1GiLR%2BJM%2Bxy22Yp6wFUDDI2hCGF0xzGzewGtrqzZiPb48wm4zM2AY6pgHs95KRYiAwP78uYlgjrDx7ls7fQ%2FFgJFmnj%2FChOdbW5VDeTh3mM%2Bga3lbao9CgsApkrwjd90oRxH8VJFEXm5icSyZnW8L5O7ws9FcX6nj0odcJ28%2FqEdp%2FLUElDZwOfU9DyytmDZjmQQ0Q8JmWmSvRDXRMdRcaqi8i%2FFHBOIBqTqGyoob2QWB9HOQJRuEO3S5lf2EUHJjykv5JVgArb3C1VFznSeE8&X-Amz-Signature=37aaaf4b5fa8fe9728f089bf1488db009a55c6a1a6fb0a8791133ccf0511fe78&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
