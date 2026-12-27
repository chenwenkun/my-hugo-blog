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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664TSHQO5G%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T121909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBvMJ8ga5JYQqh%2BrSa%2BuhgVwWeKijiZmp00Wl5WEanvYAiEA79kMR55sJ%2FyYpwfg%2BlI0QZg9MDs9kt8IBkdajwZ1uyUqlwQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJN0R50c%2Fp%2BjDJ2LeCrrA7teIuBqVGxJTXz5BGp7y3ok8Wmyug1B76l75WPUsWTNN7%2B%2Fb7gDBAtBSRXUCSLlsXGV04%2FUK%2Fv2j9plOIzghwbCQYVBvjoKTqnCttJRaY7ZoWWZ73X4%2BAh8STc24oEPILbBU1xqNp8ZjTLY95twGt0dfc%2BzvPon%2Brwr5Ny2BGdDT4a%2BpsrDYJPq1gcweejsTrOVnTFVs6vciXDz3tbs9nKHIyvRoCjVJ7xYmZx9OY3nwk4OvvT857yToWDYH3rIz17El4MeszBzlvMRBTlTC2NHO%2FMJ5LCdBC6N8DT6WyD0rf1ysIzXpbwaBG6TjHxwfIbkTHwm736dBIlZgVZUjP0Go2Jk6YYlivVt2fY%2BgwhWO7SyiS47RZnPqVLV8luj3v1ssJR%2BkdcPxGxnN2G7WCDZrTq75MI9eElxLXSMp3n4T%2FZbozF%2Fg6tO0O9MzIJvK%2BnZ832sx3HW0r2Rn3yJy0En4C7rkIy%2FhRqDy3Zq%2B0kv%2BzT8jeujE%2FA3oTQKxHYmYM3WsiTy0Nqy7igmooPbLtf%2FZwoAJRZvP469TVcZg7jJPIumPD7W75efgWD%2BuNseF8PnkWfFvHPFo4b5gG3a5lMC7q4dw53URACcZqKhp3263HfU5q5uj22PxG2RpRY2ne6Dz%2BEM3IT1AvIaMOClw9kGOpYBke9nqbtyhOhubrfYsfLDzDMCHEE9yCykNnR8Ad3UBHboD0Wd1fMa5MlAbLJ4vXsZKjONOd9unPj6vJ0MmsZPEXkaFWRN5xjL%2BVHSKObz6eL8EQiS%2F7s%2B49YBaBCY%2FyjEWFUdqsDcX%2Fcf2V3%2FB0QwX9vn%2BgO9Vd3c7aBJYTn7wT3Y2SkCJs9Qw8h7dcRtejeLwAbjBDaX&X-Amz-Signature=8f03256413775885851b4b47ba7c183d015040a5f7643be4e9fe95e1adff5968&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5276608bfc2a0184&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664TSHQO5G%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T121909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBvMJ8ga5JYQqh%2BrSa%2BuhgVwWeKijiZmp00Wl5WEanvYAiEA79kMR55sJ%2FyYpwfg%2BlI0QZg9MDs9kt8IBkdajwZ1uyUqlwQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJN0R50c%2Fp%2BjDJ2LeCrrA7teIuBqVGxJTXz5BGp7y3ok8Wmyug1B76l75WPUsWTNN7%2B%2Fb7gDBAtBSRXUCSLlsXGV04%2FUK%2Fv2j9plOIzghwbCQYVBvjoKTqnCttJRaY7ZoWWZ73X4%2BAh8STc24oEPILbBU1xqNp8ZjTLY95twGt0dfc%2BzvPon%2Brwr5Ny2BGdDT4a%2BpsrDYJPq1gcweejsTrOVnTFVs6vciXDz3tbs9nKHIyvRoCjVJ7xYmZx9OY3nwk4OvvT857yToWDYH3rIz17El4MeszBzlvMRBTlTC2NHO%2FMJ5LCdBC6N8DT6WyD0rf1ysIzXpbwaBG6TjHxwfIbkTHwm736dBIlZgVZUjP0Go2Jk6YYlivVt2fY%2BgwhWO7SyiS47RZnPqVLV8luj3v1ssJR%2BkdcPxGxnN2G7WCDZrTq75MI9eElxLXSMp3n4T%2FZbozF%2Fg6tO0O9MzIJvK%2BnZ832sx3HW0r2Rn3yJy0En4C7rkIy%2FhRqDy3Zq%2B0kv%2BzT8jeujE%2FA3oTQKxHYmYM3WsiTy0Nqy7igmooPbLtf%2FZwoAJRZvP469TVcZg7jJPIumPD7W75efgWD%2BuNseF8PnkWfFvHPFo4b5gG3a5lMC7q4dw53URACcZqKhp3263HfU5q5uj22PxG2RpRY2ne6Dz%2BEM3IT1AvIaMOClw9kGOpYBke9nqbtyhOhubrfYsfLDzDMCHEE9yCykNnR8Ad3UBHboD0Wd1fMa5MlAbLJ4vXsZKjONOd9unPj6vJ0MmsZPEXkaFWRN5xjL%2BVHSKObz6eL8EQiS%2F7s%2B49YBaBCY%2FyjEWFUdqsDcX%2Fcf2V3%2FB0QwX9vn%2BgO9Vd3c7aBJYTn7wT3Y2SkCJs9Qw8h7dcRtejeLwAbjBDaX&X-Amz-Signature=8aeae9e74c442da007e982c560a337f0db8924ab9fd0bac7b0270e1380c66644&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=74db4717e7e95dcb&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664TSHQO5G%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T121909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBvMJ8ga5JYQqh%2BrSa%2BuhgVwWeKijiZmp00Wl5WEanvYAiEA79kMR55sJ%2FyYpwfg%2BlI0QZg9MDs9kt8IBkdajwZ1uyUqlwQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJN0R50c%2Fp%2BjDJ2LeCrrA7teIuBqVGxJTXz5BGp7y3ok8Wmyug1B76l75WPUsWTNN7%2B%2Fb7gDBAtBSRXUCSLlsXGV04%2FUK%2Fv2j9plOIzghwbCQYVBvjoKTqnCttJRaY7ZoWWZ73X4%2BAh8STc24oEPILbBU1xqNp8ZjTLY95twGt0dfc%2BzvPon%2Brwr5Ny2BGdDT4a%2BpsrDYJPq1gcweejsTrOVnTFVs6vciXDz3tbs9nKHIyvRoCjVJ7xYmZx9OY3nwk4OvvT857yToWDYH3rIz17El4MeszBzlvMRBTlTC2NHO%2FMJ5LCdBC6N8DT6WyD0rf1ysIzXpbwaBG6TjHxwfIbkTHwm736dBIlZgVZUjP0Go2Jk6YYlivVt2fY%2BgwhWO7SyiS47RZnPqVLV8luj3v1ssJR%2BkdcPxGxnN2G7WCDZrTq75MI9eElxLXSMp3n4T%2FZbozF%2Fg6tO0O9MzIJvK%2BnZ832sx3HW0r2Rn3yJy0En4C7rkIy%2FhRqDy3Zq%2B0kv%2BzT8jeujE%2FA3oTQKxHYmYM3WsiTy0Nqy7igmooPbLtf%2FZwoAJRZvP469TVcZg7jJPIumPD7W75efgWD%2BuNseF8PnkWfFvHPFo4b5gG3a5lMC7q4dw53URACcZqKhp3263HfU5q5uj22PxG2RpRY2ne6Dz%2BEM3IT1AvIaMOClw9kGOpYBke9nqbtyhOhubrfYsfLDzDMCHEE9yCykNnR8Ad3UBHboD0Wd1fMa5MlAbLJ4vXsZKjONOd9unPj6vJ0MmsZPEXkaFWRN5xjL%2BVHSKObz6eL8EQiS%2F7s%2B49YBaBCY%2FyjEWFUdqsDcX%2Fcf2V3%2FB0QwX9vn%2BgO9Vd3c7aBJYTn7wT3Y2SkCJs9Qw8h7dcRtejeLwAbjBDaX&X-Amz-Signature=cc09109c7e80b1210e56740beb4a9237d862bf7d7060d3e8a153111a7b7423da&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ddf744dbd4412dc7&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664TSHQO5G%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T121909Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBvMJ8ga5JYQqh%2BrSa%2BuhgVwWeKijiZmp00Wl5WEanvYAiEA79kMR55sJ%2FyYpwfg%2BlI0QZg9MDs9kt8IBkdajwZ1uyUqlwQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJN0R50c%2Fp%2BjDJ2LeCrrA7teIuBqVGxJTXz5BGp7y3ok8Wmyug1B76l75WPUsWTNN7%2B%2Fb7gDBAtBSRXUCSLlsXGV04%2FUK%2Fv2j9plOIzghwbCQYVBvjoKTqnCttJRaY7ZoWWZ73X4%2BAh8STc24oEPILbBU1xqNp8ZjTLY95twGt0dfc%2BzvPon%2Brwr5Ny2BGdDT4a%2BpsrDYJPq1gcweejsTrOVnTFVs6vciXDz3tbs9nKHIyvRoCjVJ7xYmZx9OY3nwk4OvvT857yToWDYH3rIz17El4MeszBzlvMRBTlTC2NHO%2FMJ5LCdBC6N8DT6WyD0rf1ysIzXpbwaBG6TjHxwfIbkTHwm736dBIlZgVZUjP0Go2Jk6YYlivVt2fY%2BgwhWO7SyiS47RZnPqVLV8luj3v1ssJR%2BkdcPxGxnN2G7WCDZrTq75MI9eElxLXSMp3n4T%2FZbozF%2Fg6tO0O9MzIJvK%2BnZ832sx3HW0r2Rn3yJy0En4C7rkIy%2FhRqDy3Zq%2B0kv%2BzT8jeujE%2FA3oTQKxHYmYM3WsiTy0Nqy7igmooPbLtf%2FZwoAJRZvP469TVcZg7jJPIumPD7W75efgWD%2BuNseF8PnkWfFvHPFo4b5gG3a5lMC7q4dw53URACcZqKhp3263HfU5q5uj22PxG2RpRY2ne6Dz%2BEM3IT1AvIaMOClw9kGOpYBke9nqbtyhOhubrfYsfLDzDMCHEE9yCykNnR8Ad3UBHboD0Wd1fMa5MlAbLJ4vXsZKjONOd9unPj6vJ0MmsZPEXkaFWRN5xjL%2BVHSKObz6eL8EQiS%2F7s%2B49YBaBCY%2FyjEWFUdqsDcX%2Fcf2V3%2FB0QwX9vn%2BgO9Vd3c7aBJYTn7wT3Y2SkCJs9Qw8h7dcRtejeLwAbjBDaX&X-Amz-Signature=02c41fc707efe7e04d15fb01ee45698e2e61fec7c4c82c40bdb37b2ae7a3c453&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=36fbf0890ba37ed8&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
