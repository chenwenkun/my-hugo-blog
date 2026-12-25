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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZTGDVV27%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T124823Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCbHQhX%2FxJdZLUKp2ej%2FxJXyEGa7hhMRv%2Bnt4JI7vqPRAIhAIAe1niJ%2F6nsC%2BVloIkAcluWugD9URKtcLAUMpoL5n0lKo4ECHQQABoMNjM3NDIzMTgzODA1Igxk0JTiH23G5Nqe%2Bj4q6wMZl1fuPwOTajVap7F76NjxN8T%2B7qpRrnG5jsN5%2F5R64rdjEr0Kri%2B941aV9IyM8TCcArHCkTHK0ZQU0US6JgtdVlIq%2BMzBZPRXpviJBcs2bMguVsdGSkvBzKGopnyS8ZXAypiW3cRW6HdJ5cVODP1SaakATLt9%2BZRTzLp9fXbMD3OnoR9VSHa8EQwtVgQd%2FXz%2B6qXrjuw%2BivgQx%2FUSEsNqZ6pmBHF%2BaQKIZHpQS5NuDynIssbGm0ql1ylb44ZVxZzpNF2pkWdyj2ULZbNi62DbmYobey4E2wNZodFBoZnRL267hfwQyZWIb6daCf0zBgeyqdd12PYTfXdKLyqqUVEE4OLm4Pf%2BVF4APRd2Odzml%2BdQxqIyhK6qzyNhgMpojVni9MmPEzJ8csdD3A6quFiawXdPylrlvVHE3R2kffGzqcY88Zlwnx2mrrir6FQd9Y10dfmaQp9hELIyabitjnR4cyFyvDyxEm%2BhfucwisQAIeHht2Ea%2BXNP8RIdzBEzaY0KEmj8WD0puiNXkkg3x1N2KKQXi50FO1qnco2yEbAInx7FWaz56%2FIYnhagOK5fDGgq00p1%2FnLsIt9SLa6Zwc9OzTm4f9GyMnhJcAqK9ieS9CjjZGoU2rlsxVxXiz1EMd0WHh5E396bT2WBGDCFmLnZBjqVAYVtpHBjYVpvTMpEjHR2k1e9Jz%2BNgrhMwIQy5%2FfK%2B4y0Q%2BcOidcv89hM7mmXkk%2Btw%2FfF5a14EicDMcczBcu2WkLdM%2B24LzS69uiwUPf3NoCHb0ODD8O47%2Bnnfm8P4xRfHwt735vbsSLpWkcC%2BzT0ZsCzXSKZObL3E%2FaV5%2F5RU0SELu1zgww10PpcFVKD3uYaqkZ4641E&X-Amz-Signature=e038a3b015727807044ae7c4d05902e9b4d0c3ff96f6544aa433fc694da1ae4a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=41ea5d2afea2047f&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZTGDVV27%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T124823Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCbHQhX%2FxJdZLUKp2ej%2FxJXyEGa7hhMRv%2Bnt4JI7vqPRAIhAIAe1niJ%2F6nsC%2BVloIkAcluWugD9URKtcLAUMpoL5n0lKo4ECHQQABoMNjM3NDIzMTgzODA1Igxk0JTiH23G5Nqe%2Bj4q6wMZl1fuPwOTajVap7F76NjxN8T%2B7qpRrnG5jsN5%2F5R64rdjEr0Kri%2B941aV9IyM8TCcArHCkTHK0ZQU0US6JgtdVlIq%2BMzBZPRXpviJBcs2bMguVsdGSkvBzKGopnyS8ZXAypiW3cRW6HdJ5cVODP1SaakATLt9%2BZRTzLp9fXbMD3OnoR9VSHa8EQwtVgQd%2FXz%2B6qXrjuw%2BivgQx%2FUSEsNqZ6pmBHF%2BaQKIZHpQS5NuDynIssbGm0ql1ylb44ZVxZzpNF2pkWdyj2ULZbNi62DbmYobey4E2wNZodFBoZnRL267hfwQyZWIb6daCf0zBgeyqdd12PYTfXdKLyqqUVEE4OLm4Pf%2BVF4APRd2Odzml%2BdQxqIyhK6qzyNhgMpojVni9MmPEzJ8csdD3A6quFiawXdPylrlvVHE3R2kffGzqcY88Zlwnx2mrrir6FQd9Y10dfmaQp9hELIyabitjnR4cyFyvDyxEm%2BhfucwisQAIeHht2Ea%2BXNP8RIdzBEzaY0KEmj8WD0puiNXkkg3x1N2KKQXi50FO1qnco2yEbAInx7FWaz56%2FIYnhagOK5fDGgq00p1%2FnLsIt9SLa6Zwc9OzTm4f9GyMnhJcAqK9ieS9CjjZGoU2rlsxVxXiz1EMd0WHh5E396bT2WBGDCFmLnZBjqVAYVtpHBjYVpvTMpEjHR2k1e9Jz%2BNgrhMwIQy5%2FfK%2B4y0Q%2BcOidcv89hM7mmXkk%2Btw%2FfF5a14EicDMcczBcu2WkLdM%2B24LzS69uiwUPf3NoCHb0ODD8O47%2Bnnfm8P4xRfHwt735vbsSLpWkcC%2BzT0ZsCzXSKZObL3E%2FaV5%2F5RU0SELu1zgww10PpcFVKD3uYaqkZ4641E&X-Amz-Signature=9399da3829b1658904c987257da34b2a23db08e112e349d64c7bd02f57db57d8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ecde77c0fe0cc1cc&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZTGDVV27%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T124823Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCbHQhX%2FxJdZLUKp2ej%2FxJXyEGa7hhMRv%2Bnt4JI7vqPRAIhAIAe1niJ%2F6nsC%2BVloIkAcluWugD9URKtcLAUMpoL5n0lKo4ECHQQABoMNjM3NDIzMTgzODA1Igxk0JTiH23G5Nqe%2Bj4q6wMZl1fuPwOTajVap7F76NjxN8T%2B7qpRrnG5jsN5%2F5R64rdjEr0Kri%2B941aV9IyM8TCcArHCkTHK0ZQU0US6JgtdVlIq%2BMzBZPRXpviJBcs2bMguVsdGSkvBzKGopnyS8ZXAypiW3cRW6HdJ5cVODP1SaakATLt9%2BZRTzLp9fXbMD3OnoR9VSHa8EQwtVgQd%2FXz%2B6qXrjuw%2BivgQx%2FUSEsNqZ6pmBHF%2BaQKIZHpQS5NuDynIssbGm0ql1ylb44ZVxZzpNF2pkWdyj2ULZbNi62DbmYobey4E2wNZodFBoZnRL267hfwQyZWIb6daCf0zBgeyqdd12PYTfXdKLyqqUVEE4OLm4Pf%2BVF4APRd2Odzml%2BdQxqIyhK6qzyNhgMpojVni9MmPEzJ8csdD3A6quFiawXdPylrlvVHE3R2kffGzqcY88Zlwnx2mrrir6FQd9Y10dfmaQp9hELIyabitjnR4cyFyvDyxEm%2BhfucwisQAIeHht2Ea%2BXNP8RIdzBEzaY0KEmj8WD0puiNXkkg3x1N2KKQXi50FO1qnco2yEbAInx7FWaz56%2FIYnhagOK5fDGgq00p1%2FnLsIt9SLa6Zwc9OzTm4f9GyMnhJcAqK9ieS9CjjZGoU2rlsxVxXiz1EMd0WHh5E396bT2WBGDCFmLnZBjqVAYVtpHBjYVpvTMpEjHR2k1e9Jz%2BNgrhMwIQy5%2FfK%2B4y0Q%2BcOidcv89hM7mmXkk%2Btw%2FfF5a14EicDMcczBcu2WkLdM%2B24LzS69uiwUPf3NoCHb0ODD8O47%2Bnnfm8P4xRfHwt735vbsSLpWkcC%2BzT0ZsCzXSKZObL3E%2FaV5%2F5RU0SELu1zgww10PpcFVKD3uYaqkZ4641E&X-Amz-Signature=2c3d284db2ebeabedc5a129898ffb48e0c2f6e8a95437d7761f133b5c7941ade&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2b17cc4cbd28803f&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZTGDVV27%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T124823Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCbHQhX%2FxJdZLUKp2ej%2FxJXyEGa7hhMRv%2Bnt4JI7vqPRAIhAIAe1niJ%2F6nsC%2BVloIkAcluWugD9URKtcLAUMpoL5n0lKo4ECHQQABoMNjM3NDIzMTgzODA1Igxk0JTiH23G5Nqe%2Bj4q6wMZl1fuPwOTajVap7F76NjxN8T%2B7qpRrnG5jsN5%2F5R64rdjEr0Kri%2B941aV9IyM8TCcArHCkTHK0ZQU0US6JgtdVlIq%2BMzBZPRXpviJBcs2bMguVsdGSkvBzKGopnyS8ZXAypiW3cRW6HdJ5cVODP1SaakATLt9%2BZRTzLp9fXbMD3OnoR9VSHa8EQwtVgQd%2FXz%2B6qXrjuw%2BivgQx%2FUSEsNqZ6pmBHF%2BaQKIZHpQS5NuDynIssbGm0ql1ylb44ZVxZzpNF2pkWdyj2ULZbNi62DbmYobey4E2wNZodFBoZnRL267hfwQyZWIb6daCf0zBgeyqdd12PYTfXdKLyqqUVEE4OLm4Pf%2BVF4APRd2Odzml%2BdQxqIyhK6qzyNhgMpojVni9MmPEzJ8csdD3A6quFiawXdPylrlvVHE3R2kffGzqcY88Zlwnx2mrrir6FQd9Y10dfmaQp9hELIyabitjnR4cyFyvDyxEm%2BhfucwisQAIeHht2Ea%2BXNP8RIdzBEzaY0KEmj8WD0puiNXkkg3x1N2KKQXi50FO1qnco2yEbAInx7FWaz56%2FIYnhagOK5fDGgq00p1%2FnLsIt9SLa6Zwc9OzTm4f9GyMnhJcAqK9ieS9CjjZGoU2rlsxVxXiz1EMd0WHh5E396bT2WBGDCFmLnZBjqVAYVtpHBjYVpvTMpEjHR2k1e9Jz%2BNgrhMwIQy5%2FfK%2B4y0Q%2BcOidcv89hM7mmXkk%2Btw%2FfF5a14EicDMcczBcu2WkLdM%2B24LzS69uiwUPf3NoCHb0ODD8O47%2Bnnfm8P4xRfHwt735vbsSLpWkcC%2BzT0ZsCzXSKZObL3E%2FaV5%2F5RU0SELu1zgww10PpcFVKD3uYaqkZ4641E&X-Amz-Signature=aaec1c64b3adf46edbe82d1fc4756c3bfe7785e3e0e55567119f674031f6fb7b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0c07f2eddaaa00da&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
