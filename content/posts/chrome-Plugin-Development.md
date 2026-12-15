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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V4KMXUJT%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173244Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCp1hWZJOPBAQinZMJsh0ngQfKq3g1QMsp3xvGV1ZJZOwIhALvW4OU9b%2BnFpL7u21gghLzYzxY3N87s5lpKpbCZsU%2FqKogECIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxamIpyhk9d2ZR2AKgq3AND%2FCul9%2B7nW6yKnVmepIfCKj5RlsciHRs94KdJXZP%2B6hHqbAree6Qjq6OS1vee0MScbLUfrIO0%2Bxk44UwfdR3lfIhTy4dT%2BDavu5OBj1H4MdRKr9VYwvom8TzPqMAZtj01CYqVacr%2BYR0vaZxQqKWzBZdpWtisSKPLcf5iE5OqtZ7hnvmloh0FTw8md5cVqUbMqfbNb2OWtINS7DZA2MDg6USjUGI4LgQAbqy3gSfBhN%2F8OBPXra4MX4jEg4P9OMPvvvvRcy0ORaYPBaU4WxpuTlrOIjenyjfky1uRlc1PT7vfe4S8OaSrcHpPu9a5fqMSgcfsdh2r6Gb8U0Grjwt1jFjMvOZ6rUrWrmwPIu%2Fv7x8DkMqZuCqI6gp2QVB1njx0zLHDseMXY3vWKjlR14fpAzPq9VeCUiAFh%2F46kwbm9%2B4TK6vAv61W4eTuWqZ%2FgE%2BHBcAGnZ6bMM9TFREPkEWOhB02qLwecJ%2BJdf2dyZLaBVDBUkn3itefFWfz2dazvKXG3VDiGA4WvGvyCBdmsiIf5UMn5CxQ%2FcrkurZZ6kuDorcwBv1NM0tYilaqUqgG47881ReY7E6%2BuG0nkISFE%2BNx%2Bd7Im3IYK18XGOiGVteeBhpT64A4RDNBr1OKljDNxoXZBjqkAWal0QEhT6Y6dTQ6zerJBdHF1ussYUSiF1ISw%2FR8jK53YO1nILp3wsKNTrO5xYQnb478XOUWgQcli4cU34Rlock4uJLtUcvTg%2B51oa0dxK8i2NguAaBtysU6ssDKnz%2Bol9Dn5vcefYW2JZ2AdkTj5c40Yt7GAsEIaPcXqrYmVsfZU4gii5dE%2BDF8ovloKO7yGuEO5ISeookBqODNCIQIohDQnihB&X-Amz-Signature=10d118437f897ab733ca1571a8748dfdee374674bbccb04e91b93e669b15185f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4af5f609ba083c99&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V4KMXUJT%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173244Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCp1hWZJOPBAQinZMJsh0ngQfKq3g1QMsp3xvGV1ZJZOwIhALvW4OU9b%2BnFpL7u21gghLzYzxY3N87s5lpKpbCZsU%2FqKogECIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxamIpyhk9d2ZR2AKgq3AND%2FCul9%2B7nW6yKnVmepIfCKj5RlsciHRs94KdJXZP%2B6hHqbAree6Qjq6OS1vee0MScbLUfrIO0%2Bxk44UwfdR3lfIhTy4dT%2BDavu5OBj1H4MdRKr9VYwvom8TzPqMAZtj01CYqVacr%2BYR0vaZxQqKWzBZdpWtisSKPLcf5iE5OqtZ7hnvmloh0FTw8md5cVqUbMqfbNb2OWtINS7DZA2MDg6USjUGI4LgQAbqy3gSfBhN%2F8OBPXra4MX4jEg4P9OMPvvvvRcy0ORaYPBaU4WxpuTlrOIjenyjfky1uRlc1PT7vfe4S8OaSrcHpPu9a5fqMSgcfsdh2r6Gb8U0Grjwt1jFjMvOZ6rUrWrmwPIu%2Fv7x8DkMqZuCqI6gp2QVB1njx0zLHDseMXY3vWKjlR14fpAzPq9VeCUiAFh%2F46kwbm9%2B4TK6vAv61W4eTuWqZ%2FgE%2BHBcAGnZ6bMM9TFREPkEWOhB02qLwecJ%2BJdf2dyZLaBVDBUkn3itefFWfz2dazvKXG3VDiGA4WvGvyCBdmsiIf5UMn5CxQ%2FcrkurZZ6kuDorcwBv1NM0tYilaqUqgG47881ReY7E6%2BuG0nkISFE%2BNx%2Bd7Im3IYK18XGOiGVteeBhpT64A4RDNBr1OKljDNxoXZBjqkAWal0QEhT6Y6dTQ6zerJBdHF1ussYUSiF1ISw%2FR8jK53YO1nILp3wsKNTrO5xYQnb478XOUWgQcli4cU34Rlock4uJLtUcvTg%2B51oa0dxK8i2NguAaBtysU6ssDKnz%2Bol9Dn5vcefYW2JZ2AdkTj5c40Yt7GAsEIaPcXqrYmVsfZU4gii5dE%2BDF8ovloKO7yGuEO5ISeookBqODNCIQIohDQnihB&X-Amz-Signature=8c1cf4e496d23354e2bd0f91c6633395cf4f56bedf404ffeda6382f207f8705d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=69bf7995781b6c8a&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V4KMXUJT%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173244Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCp1hWZJOPBAQinZMJsh0ngQfKq3g1QMsp3xvGV1ZJZOwIhALvW4OU9b%2BnFpL7u21gghLzYzxY3N87s5lpKpbCZsU%2FqKogECIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxamIpyhk9d2ZR2AKgq3AND%2FCul9%2B7nW6yKnVmepIfCKj5RlsciHRs94KdJXZP%2B6hHqbAree6Qjq6OS1vee0MScbLUfrIO0%2Bxk44UwfdR3lfIhTy4dT%2BDavu5OBj1H4MdRKr9VYwvom8TzPqMAZtj01CYqVacr%2BYR0vaZxQqKWzBZdpWtisSKPLcf5iE5OqtZ7hnvmloh0FTw8md5cVqUbMqfbNb2OWtINS7DZA2MDg6USjUGI4LgQAbqy3gSfBhN%2F8OBPXra4MX4jEg4P9OMPvvvvRcy0ORaYPBaU4WxpuTlrOIjenyjfky1uRlc1PT7vfe4S8OaSrcHpPu9a5fqMSgcfsdh2r6Gb8U0Grjwt1jFjMvOZ6rUrWrmwPIu%2Fv7x8DkMqZuCqI6gp2QVB1njx0zLHDseMXY3vWKjlR14fpAzPq9VeCUiAFh%2F46kwbm9%2B4TK6vAv61W4eTuWqZ%2FgE%2BHBcAGnZ6bMM9TFREPkEWOhB02qLwecJ%2BJdf2dyZLaBVDBUkn3itefFWfz2dazvKXG3VDiGA4WvGvyCBdmsiIf5UMn5CxQ%2FcrkurZZ6kuDorcwBv1NM0tYilaqUqgG47881ReY7E6%2BuG0nkISFE%2BNx%2Bd7Im3IYK18XGOiGVteeBhpT64A4RDNBr1OKljDNxoXZBjqkAWal0QEhT6Y6dTQ6zerJBdHF1ussYUSiF1ISw%2FR8jK53YO1nILp3wsKNTrO5xYQnb478XOUWgQcli4cU34Rlock4uJLtUcvTg%2B51oa0dxK8i2NguAaBtysU6ssDKnz%2Bol9Dn5vcefYW2JZ2AdkTj5c40Yt7GAsEIaPcXqrYmVsfZU4gii5dE%2BDF8ovloKO7yGuEO5ISeookBqODNCIQIohDQnihB&X-Amz-Signature=17b57654e8844325ed5f0036595f4118b964002ab7e74469b489708a6a5adc58&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2f579f41a3913c55&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V4KMXUJT%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173244Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCp1hWZJOPBAQinZMJsh0ngQfKq3g1QMsp3xvGV1ZJZOwIhALvW4OU9b%2BnFpL7u21gghLzYzxY3N87s5lpKpbCZsU%2FqKogECIn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxamIpyhk9d2ZR2AKgq3AND%2FCul9%2B7nW6yKnVmepIfCKj5RlsciHRs94KdJXZP%2B6hHqbAree6Qjq6OS1vee0MScbLUfrIO0%2Bxk44UwfdR3lfIhTy4dT%2BDavu5OBj1H4MdRKr9VYwvom8TzPqMAZtj01CYqVacr%2BYR0vaZxQqKWzBZdpWtisSKPLcf5iE5OqtZ7hnvmloh0FTw8md5cVqUbMqfbNb2OWtINS7DZA2MDg6USjUGI4LgQAbqy3gSfBhN%2F8OBPXra4MX4jEg4P9OMPvvvvRcy0ORaYPBaU4WxpuTlrOIjenyjfky1uRlc1PT7vfe4S8OaSrcHpPu9a5fqMSgcfsdh2r6Gb8U0Grjwt1jFjMvOZ6rUrWrmwPIu%2Fv7x8DkMqZuCqI6gp2QVB1njx0zLHDseMXY3vWKjlR14fpAzPq9VeCUiAFh%2F46kwbm9%2B4TK6vAv61W4eTuWqZ%2FgE%2BHBcAGnZ6bMM9TFREPkEWOhB02qLwecJ%2BJdf2dyZLaBVDBUkn3itefFWfz2dazvKXG3VDiGA4WvGvyCBdmsiIf5UMn5CxQ%2FcrkurZZ6kuDorcwBv1NM0tYilaqUqgG47881ReY7E6%2BuG0nkISFE%2BNx%2Bd7Im3IYK18XGOiGVteeBhpT64A4RDNBr1OKljDNxoXZBjqkAWal0QEhT6Y6dTQ6zerJBdHF1ussYUSiF1ISw%2FR8jK53YO1nILp3wsKNTrO5xYQnb478XOUWgQcli4cU34Rlock4uJLtUcvTg%2B51oa0dxK8i2NguAaBtysU6ssDKnz%2Bol9Dn5vcefYW2JZ2AdkTj5c40Yt7GAsEIaPcXqrYmVsfZU4gii5dE%2BDF8ovloKO7yGuEO5ISeookBqODNCIQIohDQnihB&X-Amz-Signature=c548fe054dd8566b39b4219b730bdf9c253f44092104bce78cf1015cb6ed38ea&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=28f2932c43d5cccf&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
