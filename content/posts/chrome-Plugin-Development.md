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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQ443IMB%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T012100Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFA7OAcTGdruZnCbAO%2FHKMbDou3cAW9eLho5sMMDTrmFAiEA%2FgXPJUdZpU7jHDyQbVSCEmZc%2BxXro01pG5kLObIT0SQqlwQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAddxEUSsRlAcYtJ%2BCrrAxRHwvHayt23LbyN3nIAc%2FjAp5WmdGIcvHkVvlMackpzt6rwaaIAWwhfR9dYoeaYNqqO55UAPbDOCmFKIhLGL79TLqJNceJlRiWQP26fJpvykqWUI1s4YXyWcm3skzMg%2BEEIB%2Bgnx3WzcMvzyiVtz2is7hj85bE%2BQtxUtOI30t2zuxZYgzWpnQD8Z%2FhozA3%2B137pdBgtfTqx5VInIm6ALDlivHu%2FzDWzoGR5K8Mxg3EwiB1sauckoApGCXoHxC6G4fg%2BjQ6SEd38EZTJSTefeocZnql1p9Sbpn5GPukvdTsSJ6JPup318WyrA45lQ%2FPsTf4IIBVscrsKnPBYiPUwDbuhcQcAo9EhCRs4uimRw1iH%2ByLcQdl8T9FHC6kNY5dyJDIT2c6DKaBzDtz5ry%2FG23X6KaEnLxBu%2FLov610aldMspDyW%2BGK%2Bw3byo%2FW6AIUOShLn4sK8JqWTfZc9xeUbVa6JGhmveZnPjt6b5DkLOj5z6kBNqbS%2BBoSPh%2BzWuP2orpID4EXXSuQfzkfbX3skSOlA293IAnrLwLNlYceF3%2BMQOp%2FYs0uNrxHSGonKrI%2FO0Fw7kDO0VVFsyCwemEmZlgalxrPKUXFt%2F9SgYdF4fGfpnUR0wVoSdyBgIOfboz7KC2JUwdd2Gat%2FfNgPMM%2F7ytkGOpYBb9kIMM1xruLRjgx3%2BxdtMCxakuxQe%2BvACqz%2B7R563Jm11DhN%2FcergAZkcIt%2B%2BMJdReqm%2FB6pZpXntGYzqsKpC983LzqipWrNmJZXKXd40hTpS1a43lH0XBeLO%2B8yYkHCs2BMlDEjq2DsEXXrzUVhQPVQ%2FZqFlmuhK2iKo7K5NbmGC0ddhHVoaWdE9FshJ5vWm3f2pVf6&X-Amz-Signature=b07278421f1798ea05ecec885f96face9e884291a5ba91b8d813747e4afb3053&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4848b26d4ff1d07a&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQ443IMB%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T012100Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFA7OAcTGdruZnCbAO%2FHKMbDou3cAW9eLho5sMMDTrmFAiEA%2FgXPJUdZpU7jHDyQbVSCEmZc%2BxXro01pG5kLObIT0SQqlwQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAddxEUSsRlAcYtJ%2BCrrAxRHwvHayt23LbyN3nIAc%2FjAp5WmdGIcvHkVvlMackpzt6rwaaIAWwhfR9dYoeaYNqqO55UAPbDOCmFKIhLGL79TLqJNceJlRiWQP26fJpvykqWUI1s4YXyWcm3skzMg%2BEEIB%2Bgnx3WzcMvzyiVtz2is7hj85bE%2BQtxUtOI30t2zuxZYgzWpnQD8Z%2FhozA3%2B137pdBgtfTqx5VInIm6ALDlivHu%2FzDWzoGR5K8Mxg3EwiB1sauckoApGCXoHxC6G4fg%2BjQ6SEd38EZTJSTefeocZnql1p9Sbpn5GPukvdTsSJ6JPup318WyrA45lQ%2FPsTf4IIBVscrsKnPBYiPUwDbuhcQcAo9EhCRs4uimRw1iH%2ByLcQdl8T9FHC6kNY5dyJDIT2c6DKaBzDtz5ry%2FG23X6KaEnLxBu%2FLov610aldMspDyW%2BGK%2Bw3byo%2FW6AIUOShLn4sK8JqWTfZc9xeUbVa6JGhmveZnPjt6b5DkLOj5z6kBNqbS%2BBoSPh%2BzWuP2orpID4EXXSuQfzkfbX3skSOlA293IAnrLwLNlYceF3%2BMQOp%2FYs0uNrxHSGonKrI%2FO0Fw7kDO0VVFsyCwemEmZlgalxrPKUXFt%2F9SgYdF4fGfpnUR0wVoSdyBgIOfboz7KC2JUwdd2Gat%2FfNgPMM%2F7ytkGOpYBb9kIMM1xruLRjgx3%2BxdtMCxakuxQe%2BvACqz%2B7R563Jm11DhN%2FcergAZkcIt%2B%2BMJdReqm%2FB6pZpXntGYzqsKpC983LzqipWrNmJZXKXd40hTpS1a43lH0XBeLO%2B8yYkHCs2BMlDEjq2DsEXXrzUVhQPVQ%2FZqFlmuhK2iKo7K5NbmGC0ddhHVoaWdE9FshJ5vWm3f2pVf6&X-Amz-Signature=ba95f5f1915b02d7b2e9ec3ee12086cfe511a753c5efdadbc3df3e1fb3a6ff29&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=34273bc44945ca41&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQ443IMB%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T012100Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFA7OAcTGdruZnCbAO%2FHKMbDou3cAW9eLho5sMMDTrmFAiEA%2FgXPJUdZpU7jHDyQbVSCEmZc%2BxXro01pG5kLObIT0SQqlwQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAddxEUSsRlAcYtJ%2BCrrAxRHwvHayt23LbyN3nIAc%2FjAp5WmdGIcvHkVvlMackpzt6rwaaIAWwhfR9dYoeaYNqqO55UAPbDOCmFKIhLGL79TLqJNceJlRiWQP26fJpvykqWUI1s4YXyWcm3skzMg%2BEEIB%2Bgnx3WzcMvzyiVtz2is7hj85bE%2BQtxUtOI30t2zuxZYgzWpnQD8Z%2FhozA3%2B137pdBgtfTqx5VInIm6ALDlivHu%2FzDWzoGR5K8Mxg3EwiB1sauckoApGCXoHxC6G4fg%2BjQ6SEd38EZTJSTefeocZnql1p9Sbpn5GPukvdTsSJ6JPup318WyrA45lQ%2FPsTf4IIBVscrsKnPBYiPUwDbuhcQcAo9EhCRs4uimRw1iH%2ByLcQdl8T9FHC6kNY5dyJDIT2c6DKaBzDtz5ry%2FG23X6KaEnLxBu%2FLov610aldMspDyW%2BGK%2Bw3byo%2FW6AIUOShLn4sK8JqWTfZc9xeUbVa6JGhmveZnPjt6b5DkLOj5z6kBNqbS%2BBoSPh%2BzWuP2orpID4EXXSuQfzkfbX3skSOlA293IAnrLwLNlYceF3%2BMQOp%2FYs0uNrxHSGonKrI%2FO0Fw7kDO0VVFsyCwemEmZlgalxrPKUXFt%2F9SgYdF4fGfpnUR0wVoSdyBgIOfboz7KC2JUwdd2Gat%2FfNgPMM%2F7ytkGOpYBb9kIMM1xruLRjgx3%2BxdtMCxakuxQe%2BvACqz%2B7R563Jm11DhN%2FcergAZkcIt%2B%2BMJdReqm%2FB6pZpXntGYzqsKpC983LzqipWrNmJZXKXd40hTpS1a43lH0XBeLO%2B8yYkHCs2BMlDEjq2DsEXXrzUVhQPVQ%2FZqFlmuhK2iKo7K5NbmGC0ddhHVoaWdE9FshJ5vWm3f2pVf6&X-Amz-Signature=2769ec9f8cff1f5272c07c1b4185896c1f88058bb50fffad390e35db489c1e91&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d6340a3e52f38bdc&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQ443IMB%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T012100Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFA7OAcTGdruZnCbAO%2FHKMbDou3cAW9eLho5sMMDTrmFAiEA%2FgXPJUdZpU7jHDyQbVSCEmZc%2BxXro01pG5kLObIT0SQqlwQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAddxEUSsRlAcYtJ%2BCrrAxRHwvHayt23LbyN3nIAc%2FjAp5WmdGIcvHkVvlMackpzt6rwaaIAWwhfR9dYoeaYNqqO55UAPbDOCmFKIhLGL79TLqJNceJlRiWQP26fJpvykqWUI1s4YXyWcm3skzMg%2BEEIB%2Bgnx3WzcMvzyiVtz2is7hj85bE%2BQtxUtOI30t2zuxZYgzWpnQD8Z%2FhozA3%2B137pdBgtfTqx5VInIm6ALDlivHu%2FzDWzoGR5K8Mxg3EwiB1sauckoApGCXoHxC6G4fg%2BjQ6SEd38EZTJSTefeocZnql1p9Sbpn5GPukvdTsSJ6JPup318WyrA45lQ%2FPsTf4IIBVscrsKnPBYiPUwDbuhcQcAo9EhCRs4uimRw1iH%2ByLcQdl8T9FHC6kNY5dyJDIT2c6DKaBzDtz5ry%2FG23X6KaEnLxBu%2FLov610aldMspDyW%2BGK%2Bw3byo%2FW6AIUOShLn4sK8JqWTfZc9xeUbVa6JGhmveZnPjt6b5DkLOj5z6kBNqbS%2BBoSPh%2BzWuP2orpID4EXXSuQfzkfbX3skSOlA293IAnrLwLNlYceF3%2BMQOp%2FYs0uNrxHSGonKrI%2FO0Fw7kDO0VVFsyCwemEmZlgalxrPKUXFt%2F9SgYdF4fGfpnUR0wVoSdyBgIOfboz7KC2JUwdd2Gat%2FfNgPMM%2F7ytkGOpYBb9kIMM1xruLRjgx3%2BxdtMCxakuxQe%2BvACqz%2B7R563Jm11DhN%2FcergAZkcIt%2B%2BMJdReqm%2FB6pZpXntGYzqsKpC983LzqipWrNmJZXKXd40hTpS1a43lH0XBeLO%2B8yYkHCs2BMlDEjq2DsEXXrzUVhQPVQ%2FZqFlmuhK2iKo7K5NbmGC0ddhHVoaWdE9FshJ5vWm3f2pVf6&X-Amz-Signature=25239d852cc162e03e45e60d2c76a7cffda58502913f16323cbb69148b34a205&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a13fe14fde0dca6d&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
