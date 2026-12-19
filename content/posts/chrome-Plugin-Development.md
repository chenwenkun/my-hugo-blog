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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665CZ3OLQ6%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T161327Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB8aCXVzLXdlc3QtMiJHMEUCIEEals2CP1IPyO27vwHdGRuL66SVpuXIqK5hg%2Bfk%2Fhk4AiEA7PoJsyuyIWgObVUfyL0FJMy2IOGNkTxhRub7GK8Bcx4qlwQI5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBWSArc4JEkmrDwtWSrrA%2BHJ1LW6TVhjeDhRWEcwOEmwWsLIAxkVEktT0VoKYx9VYG9kjV6U7AkuowmLVlT7Z08M5gPdUupkdeAEf6gRiKE79QmeqCFqTgwrU4pmeYyFZh7i6m8GhY%2FADM7W%2FHdFckhuuk1F264tp%2BAKfgzHg3aqn5VqbW0wtNS5DEH4ToDZKHofJdy2Koc%2BNc3DUvidWEhR3oYDewRbzpanZq%2BI7AWrQGQgn5XsPltIqF%2FP3O93drjI%2B4x3BJHZDY1cteqRrxvQWbnmYld5fRW9myXcBRywW0sKzbetWazQmg%2BJU9bO8VF3s1zM7js0hvSjIl%2B3J3%2B0jZt3pw4obvlAJySX6n%2FXPUhbOKigo2gQTpMMsUW4tW%2BL1ppTxkFmX1rWFOXAEmqbj1%2FC1pYodqlN%2B9bTeRCcHNmOPVn%2BBcEAHXbGM82eDLEUdTTR5Jtx1Z075CarRMnVmhVieVaB4qEuG527axsnc1g9Ih4bhaUBQKkJyqleWu4ifz%2Bt%2F5%2FoCctVo3z%2FSrHBN%2F5EL6cTakW7ZddBDvtbppAKGclRGhBh5cE%2BBCsK%2F46BqiHadrAviS7eCs8szaRu2OJNGJsu%2BEYHr0T%2BP3GI%2BoTbbFdl5ACuId6M7LTZ6lQSoSTsAojc5UuWbjD1T255uBxnGXLaA8sfMJ2mmtkGOpYBXFMmJ1pseAppavYI31jO9%2FRsfN%2BsDwafFah%2BJbRgMgPAh1xVrlSU4ulm%2FY06RzE6oDZXVmXh42kiThx76fKKG1f9l%2BDKO3hycGu70mzVnBov5l%2FdDdmh2X6BGOL%2BE6ILKbp2G1d4U2nE1zAt6DTdJ%2FQB9jx4ExYRok9sSN3fX4rmRPjbnMhMZ70PiZb4we4peBsfDnLv&X-Amz-Signature=9593e6eefca062d89abdd6340c5afa27f2e878af260f7c29d57f53af4134bec0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7cfaf48c8b48fc8a&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665CZ3OLQ6%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T161327Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB8aCXVzLXdlc3QtMiJHMEUCIEEals2CP1IPyO27vwHdGRuL66SVpuXIqK5hg%2Bfk%2Fhk4AiEA7PoJsyuyIWgObVUfyL0FJMy2IOGNkTxhRub7GK8Bcx4qlwQI5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBWSArc4JEkmrDwtWSrrA%2BHJ1LW6TVhjeDhRWEcwOEmwWsLIAxkVEktT0VoKYx9VYG9kjV6U7AkuowmLVlT7Z08M5gPdUupkdeAEf6gRiKE79QmeqCFqTgwrU4pmeYyFZh7i6m8GhY%2FADM7W%2FHdFckhuuk1F264tp%2BAKfgzHg3aqn5VqbW0wtNS5DEH4ToDZKHofJdy2Koc%2BNc3DUvidWEhR3oYDewRbzpanZq%2BI7AWrQGQgn5XsPltIqF%2FP3O93drjI%2B4x3BJHZDY1cteqRrxvQWbnmYld5fRW9myXcBRywW0sKzbetWazQmg%2BJU9bO8VF3s1zM7js0hvSjIl%2B3J3%2B0jZt3pw4obvlAJySX6n%2FXPUhbOKigo2gQTpMMsUW4tW%2BL1ppTxkFmX1rWFOXAEmqbj1%2FC1pYodqlN%2B9bTeRCcHNmOPVn%2BBcEAHXbGM82eDLEUdTTR5Jtx1Z075CarRMnVmhVieVaB4qEuG527axsnc1g9Ih4bhaUBQKkJyqleWu4ifz%2Bt%2F5%2FoCctVo3z%2FSrHBN%2F5EL6cTakW7ZddBDvtbppAKGclRGhBh5cE%2BBCsK%2F46BqiHadrAviS7eCs8szaRu2OJNGJsu%2BEYHr0T%2BP3GI%2BoTbbFdl5ACuId6M7LTZ6lQSoSTsAojc5UuWbjD1T255uBxnGXLaA8sfMJ2mmtkGOpYBXFMmJ1pseAppavYI31jO9%2FRsfN%2BsDwafFah%2BJbRgMgPAh1xVrlSU4ulm%2FY06RzE6oDZXVmXh42kiThx76fKKG1f9l%2BDKO3hycGu70mzVnBov5l%2FdDdmh2X6BGOL%2BE6ILKbp2G1d4U2nE1zAt6DTdJ%2FQB9jx4ExYRok9sSN3fX4rmRPjbnMhMZ70PiZb4we4peBsfDnLv&X-Amz-Signature=86f8cbcfe6052f395f3c98d99a5930245dcfe5ecdd7bbc9377be32f6e9e31ff4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7f5eb5f867dddc85&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665CZ3OLQ6%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T161327Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB8aCXVzLXdlc3QtMiJHMEUCIEEals2CP1IPyO27vwHdGRuL66SVpuXIqK5hg%2Bfk%2Fhk4AiEA7PoJsyuyIWgObVUfyL0FJMy2IOGNkTxhRub7GK8Bcx4qlwQI5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBWSArc4JEkmrDwtWSrrA%2BHJ1LW6TVhjeDhRWEcwOEmwWsLIAxkVEktT0VoKYx9VYG9kjV6U7AkuowmLVlT7Z08M5gPdUupkdeAEf6gRiKE79QmeqCFqTgwrU4pmeYyFZh7i6m8GhY%2FADM7W%2FHdFckhuuk1F264tp%2BAKfgzHg3aqn5VqbW0wtNS5DEH4ToDZKHofJdy2Koc%2BNc3DUvidWEhR3oYDewRbzpanZq%2BI7AWrQGQgn5XsPltIqF%2FP3O93drjI%2B4x3BJHZDY1cteqRrxvQWbnmYld5fRW9myXcBRywW0sKzbetWazQmg%2BJU9bO8VF3s1zM7js0hvSjIl%2B3J3%2B0jZt3pw4obvlAJySX6n%2FXPUhbOKigo2gQTpMMsUW4tW%2BL1ppTxkFmX1rWFOXAEmqbj1%2FC1pYodqlN%2B9bTeRCcHNmOPVn%2BBcEAHXbGM82eDLEUdTTR5Jtx1Z075CarRMnVmhVieVaB4qEuG527axsnc1g9Ih4bhaUBQKkJyqleWu4ifz%2Bt%2F5%2FoCctVo3z%2FSrHBN%2F5EL6cTakW7ZddBDvtbppAKGclRGhBh5cE%2BBCsK%2F46BqiHadrAviS7eCs8szaRu2OJNGJsu%2BEYHr0T%2BP3GI%2BoTbbFdl5ACuId6M7LTZ6lQSoSTsAojc5UuWbjD1T255uBxnGXLaA8sfMJ2mmtkGOpYBXFMmJ1pseAppavYI31jO9%2FRsfN%2BsDwafFah%2BJbRgMgPAh1xVrlSU4ulm%2FY06RzE6oDZXVmXh42kiThx76fKKG1f9l%2BDKO3hycGu70mzVnBov5l%2FdDdmh2X6BGOL%2BE6ILKbp2G1d4U2nE1zAt6DTdJ%2FQB9jx4ExYRok9sSN3fX4rmRPjbnMhMZ70PiZb4we4peBsfDnLv&X-Amz-Signature=e7a777a1fa622150ff76e3b72d49eaceef270360f0e28d96485f1745cbe8f0f4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ed698e6f31a5a761&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665CZ3OLQ6%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T161327Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEB8aCXVzLXdlc3QtMiJHMEUCIEEals2CP1IPyO27vwHdGRuL66SVpuXIqK5hg%2Bfk%2Fhk4AiEA7PoJsyuyIWgObVUfyL0FJMy2IOGNkTxhRub7GK8Bcx4qlwQI5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBWSArc4JEkmrDwtWSrrA%2BHJ1LW6TVhjeDhRWEcwOEmwWsLIAxkVEktT0VoKYx9VYG9kjV6U7AkuowmLVlT7Z08M5gPdUupkdeAEf6gRiKE79QmeqCFqTgwrU4pmeYyFZh7i6m8GhY%2FADM7W%2FHdFckhuuk1F264tp%2BAKfgzHg3aqn5VqbW0wtNS5DEH4ToDZKHofJdy2Koc%2BNc3DUvidWEhR3oYDewRbzpanZq%2BI7AWrQGQgn5XsPltIqF%2FP3O93drjI%2B4x3BJHZDY1cteqRrxvQWbnmYld5fRW9myXcBRywW0sKzbetWazQmg%2BJU9bO8VF3s1zM7js0hvSjIl%2B3J3%2B0jZt3pw4obvlAJySX6n%2FXPUhbOKigo2gQTpMMsUW4tW%2BL1ppTxkFmX1rWFOXAEmqbj1%2FC1pYodqlN%2B9bTeRCcHNmOPVn%2BBcEAHXbGM82eDLEUdTTR5Jtx1Z075CarRMnVmhVieVaB4qEuG527axsnc1g9Ih4bhaUBQKkJyqleWu4ifz%2Bt%2F5%2FoCctVo3z%2FSrHBN%2F5EL6cTakW7ZddBDvtbppAKGclRGhBh5cE%2BBCsK%2F46BqiHadrAviS7eCs8szaRu2OJNGJsu%2BEYHr0T%2BP3GI%2BoTbbFdl5ACuId6M7LTZ6lQSoSTsAojc5UuWbjD1T255uBxnGXLaA8sfMJ2mmtkGOpYBXFMmJ1pseAppavYI31jO9%2FRsfN%2BsDwafFah%2BJbRgMgPAh1xVrlSU4ulm%2FY06RzE6oDZXVmXh42kiThx76fKKG1f9l%2BDKO3hycGu70mzVnBov5l%2FdDdmh2X6BGOL%2BE6ILKbp2G1d4U2nE1zAt6DTdJ%2FQB9jx4ExYRok9sSN3fX4rmRPjbnMhMZ70PiZb4we4peBsfDnLv&X-Amz-Signature=e3bd5fb033f56c8bc27013613ef4020b05cf69d659e4eaff7cae477c010a9e37&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=beb97e9656cf0b3e&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
