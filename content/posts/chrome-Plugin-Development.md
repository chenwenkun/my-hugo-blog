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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46633X7VTAD%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCICNvbjRWC%2B8MRCE5TAKsVGfF8nd%2FNSrF8Tm7wF5NBVRyAiEA8s1M%2BkSBs1TGCtUV2l17QMvdYHaZ%2FWZcgzhAjV%2BzAswqlwQIgP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFlz4pDzK5iN0lbC8irrA0qF4QyMT1SyZxsQwP9k4XH3oqmRklaq%2B2PeY1Efvp513lbtB70B4hUCNVlFN086OpI%2FYleHGWZaIGfiQV5Wo2U6be50AyP2c6in7gN17fU5ZYSaXZrWdFRT6HdOXLo%2FU2GcfIxezGhGUm8b09sRtvMlgbRpjy6Mdzjpv91t7oKjudCFtguGkPVC0Q8irHbQPXGVFs0S3drp9CEiqTT0xtE5czylungXTGvzfZGD6bRVb5oyPVy8QTBOcescx5N%2B0n2Nzvxlu%2BkJ3FfnkfvJXlnSfqDeIGHkgchXozyej%2FzDwZJBhth9gGdzIS9%2BB8hyDN9iWtepC7WyuK2xrEMefscUbHwPxb0pz51pgmd2J3x7cQLD4%2FVt5Tdbcq2GAYMafqJ3O%2FzBKx5E15M3vNSd0h3ZMb1k35LKfNn%2BmeSjyRuyC7iSQZghs0jQnkWzaGihdxHmNE4VSHs2I34H7ZzhywvcMgUpaS3FnJLYvL85Oi0G%2Ff2XwUQyq8ZTODHdoop1kd1ME3je8uxbE50AmplHUBXWxIKceDAQm%2F5%2Fl1i8xHXUmCgONIK57PppK1JyfBqOrZbcKjoDXPqKqzWV43AU8UKrzcrFb01k8dRgU9XkqTvEJ8d%2Bvjcke6MbTUoA8xIe45kVRTceDcBUq3mTML%2Feu9kGOpYBmU%2FfZ%2BdbJRofrjOVmOE%2BdSINS5eo6C6biiMX%2B7bIJc%2BkXMiuTHYBJ6oBlxc4lljxXRZp1at1vqJqQ8FONeV1Vc1lWezI53QHXaQLJbwQekb5Q2JggN8mTiO0tYSts7zWSDPO6X9bQqhJpQtkOXvoe33%2FlAcoI94wkcOYosjKp%2F8NZaZMvoHks%2BRIIwZm0DYLiAaeSQa4&X-Amz-Signature=e9e8547be254212af7a3f1f55797721c2153aac3e52497fcaaacfc50762c5979&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f0dbdb390e67185f&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46633X7VTAD%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCICNvbjRWC%2B8MRCE5TAKsVGfF8nd%2FNSrF8Tm7wF5NBVRyAiEA8s1M%2BkSBs1TGCtUV2l17QMvdYHaZ%2FWZcgzhAjV%2BzAswqlwQIgP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFlz4pDzK5iN0lbC8irrA0qF4QyMT1SyZxsQwP9k4XH3oqmRklaq%2B2PeY1Efvp513lbtB70B4hUCNVlFN086OpI%2FYleHGWZaIGfiQV5Wo2U6be50AyP2c6in7gN17fU5ZYSaXZrWdFRT6HdOXLo%2FU2GcfIxezGhGUm8b09sRtvMlgbRpjy6Mdzjpv91t7oKjudCFtguGkPVC0Q8irHbQPXGVFs0S3drp9CEiqTT0xtE5czylungXTGvzfZGD6bRVb5oyPVy8QTBOcescx5N%2B0n2Nzvxlu%2BkJ3FfnkfvJXlnSfqDeIGHkgchXozyej%2FzDwZJBhth9gGdzIS9%2BB8hyDN9iWtepC7WyuK2xrEMefscUbHwPxb0pz51pgmd2J3x7cQLD4%2FVt5Tdbcq2GAYMafqJ3O%2FzBKx5E15M3vNSd0h3ZMb1k35LKfNn%2BmeSjyRuyC7iSQZghs0jQnkWzaGihdxHmNE4VSHs2I34H7ZzhywvcMgUpaS3FnJLYvL85Oi0G%2Ff2XwUQyq8ZTODHdoop1kd1ME3je8uxbE50AmplHUBXWxIKceDAQm%2F5%2Fl1i8xHXUmCgONIK57PppK1JyfBqOrZbcKjoDXPqKqzWV43AU8UKrzcrFb01k8dRgU9XkqTvEJ8d%2Bvjcke6MbTUoA8xIe45kVRTceDcBUq3mTML%2Feu9kGOpYBmU%2FfZ%2BdbJRofrjOVmOE%2BdSINS5eo6C6biiMX%2B7bIJc%2BkXMiuTHYBJ6oBlxc4lljxXRZp1at1vqJqQ8FONeV1Vc1lWezI53QHXaQLJbwQekb5Q2JggN8mTiO0tYSts7zWSDPO6X9bQqhJpQtkOXvoe33%2FlAcoI94wkcOYosjKp%2F8NZaZMvoHks%2BRIIwZm0DYLiAaeSQa4&X-Amz-Signature=ddaf9883ba40dedce15b7cd83279f8666f867d81ecf9eaf24f646ff8ee1f4b8a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7016de14062424d3&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46633X7VTAD%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCICNvbjRWC%2B8MRCE5TAKsVGfF8nd%2FNSrF8Tm7wF5NBVRyAiEA8s1M%2BkSBs1TGCtUV2l17QMvdYHaZ%2FWZcgzhAjV%2BzAswqlwQIgP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFlz4pDzK5iN0lbC8irrA0qF4QyMT1SyZxsQwP9k4XH3oqmRklaq%2B2PeY1Efvp513lbtB70B4hUCNVlFN086OpI%2FYleHGWZaIGfiQV5Wo2U6be50AyP2c6in7gN17fU5ZYSaXZrWdFRT6HdOXLo%2FU2GcfIxezGhGUm8b09sRtvMlgbRpjy6Mdzjpv91t7oKjudCFtguGkPVC0Q8irHbQPXGVFs0S3drp9CEiqTT0xtE5czylungXTGvzfZGD6bRVb5oyPVy8QTBOcescx5N%2B0n2Nzvxlu%2BkJ3FfnkfvJXlnSfqDeIGHkgchXozyej%2FzDwZJBhth9gGdzIS9%2BB8hyDN9iWtepC7WyuK2xrEMefscUbHwPxb0pz51pgmd2J3x7cQLD4%2FVt5Tdbcq2GAYMafqJ3O%2FzBKx5E15M3vNSd0h3ZMb1k35LKfNn%2BmeSjyRuyC7iSQZghs0jQnkWzaGihdxHmNE4VSHs2I34H7ZzhywvcMgUpaS3FnJLYvL85Oi0G%2Ff2XwUQyq8ZTODHdoop1kd1ME3je8uxbE50AmplHUBXWxIKceDAQm%2F5%2Fl1i8xHXUmCgONIK57PppK1JyfBqOrZbcKjoDXPqKqzWV43AU8UKrzcrFb01k8dRgU9XkqTvEJ8d%2Bvjcke6MbTUoA8xIe45kVRTceDcBUq3mTML%2Feu9kGOpYBmU%2FfZ%2BdbJRofrjOVmOE%2BdSINS5eo6C6biiMX%2B7bIJc%2BkXMiuTHYBJ6oBlxc4lljxXRZp1at1vqJqQ8FONeV1Vc1lWezI53QHXaQLJbwQekb5Q2JggN8mTiO0tYSts7zWSDPO6X9bQqhJpQtkOXvoe33%2FlAcoI94wkcOYosjKp%2F8NZaZMvoHks%2BRIIwZm0DYLiAaeSQa4&X-Amz-Signature=c14d62163d888b2dee3743a5c80760a152f4eb1c443fed103576938ffbf30c00&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=51fc7cba6819de47&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46633X7VTAD%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCICNvbjRWC%2B8MRCE5TAKsVGfF8nd%2FNSrF8Tm7wF5NBVRyAiEA8s1M%2BkSBs1TGCtUV2l17QMvdYHaZ%2FWZcgzhAjV%2BzAswqlwQIgP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDFlz4pDzK5iN0lbC8irrA0qF4QyMT1SyZxsQwP9k4XH3oqmRklaq%2B2PeY1Efvp513lbtB70B4hUCNVlFN086OpI%2FYleHGWZaIGfiQV5Wo2U6be50AyP2c6in7gN17fU5ZYSaXZrWdFRT6HdOXLo%2FU2GcfIxezGhGUm8b09sRtvMlgbRpjy6Mdzjpv91t7oKjudCFtguGkPVC0Q8irHbQPXGVFs0S3drp9CEiqTT0xtE5czylungXTGvzfZGD6bRVb5oyPVy8QTBOcescx5N%2B0n2Nzvxlu%2BkJ3FfnkfvJXlnSfqDeIGHkgchXozyej%2FzDwZJBhth9gGdzIS9%2BB8hyDN9iWtepC7WyuK2xrEMefscUbHwPxb0pz51pgmd2J3x7cQLD4%2FVt5Tdbcq2GAYMafqJ3O%2FzBKx5E15M3vNSd0h3ZMb1k35LKfNn%2BmeSjyRuyC7iSQZghs0jQnkWzaGihdxHmNE4VSHs2I34H7ZzhywvcMgUpaS3FnJLYvL85Oi0G%2Ff2XwUQyq8ZTODHdoop1kd1ME3je8uxbE50AmplHUBXWxIKceDAQm%2F5%2Fl1i8xHXUmCgONIK57PppK1JyfBqOrZbcKjoDXPqKqzWV43AU8UKrzcrFb01k8dRgU9XkqTvEJ8d%2Bvjcke6MbTUoA8xIe45kVRTceDcBUq3mTML%2Feu9kGOpYBmU%2FfZ%2BdbJRofrjOVmOE%2BdSINS5eo6C6biiMX%2B7bIJc%2BkXMiuTHYBJ6oBlxc4lljxXRZp1at1vqJqQ8FONeV1Vc1lWezI53QHXaQLJbwQekb5Q2JggN8mTiO0tYSts7zWSDPO6X9bQqhJpQtkOXvoe33%2FlAcoI94wkcOYosjKp%2F8NZaZMvoHks%2BRIIwZm0DYLiAaeSQa4&X-Amz-Signature=842001f86502bca2619afd9fcc656239ad2ac88941a393199373a08a340d528e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=df4ff281c79eec9a&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
