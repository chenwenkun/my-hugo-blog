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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664OJO5U5F%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T081429Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC9eAkmlSGGTlDbPMT7zZiaOBz2MHtF5DWYQ4IW01x2fQIhANZY4B3DrOHI%2B2mTV64mWmv76WPTp12fmKdnLNKSyYmnKogECJf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzbOU%2BZKGH9kzQ%2Bpj0q3AMzNhER00kLHdLpYdeMktVYbCw%2B%2BGjjPn3dX0wxE1TyLnLsAdIeLgxhpsL2xp%2Bz0w3RMY7%2FDqfm6fPagNSUq2dgBjjeAByiIRbObijW6UMcYqpekexVijEl6AWTlNzCO%2F0KHPXu2HhxZNT59AEfgPRXQ9yMdiK7osScJky0%2FPx%2F0HAOVckwwwhHdFNRRzZ8CNNAaslMxVK11S8l1Z8aPJ0f%2FWwnL9z0S8A43FSTHusa4FiRLuV7%2BtBDOOzNbuI49pw%2FsppFeERUxhF68jjpm5CyIU2vxmww9poHVsKOcB3XRYMi5sQ0eMRm3q6ut7RyNwJSQEWA4Iu7tN9GhyfZEYJoeNAFXLxXmCQUAL1%2FkFbgy3Dt8LF72W9UctuGVlDZB3HEjbxY0Vf71pyEHmp58i%2FEnDut9Aweeng4QAAfMcF1HmIb8msrftbFegV05KptaHOq9xJO5FaZV2usS3V1MGHk0almhjbcEeUBskK3T%2FD6Den9xNeJ6VP%2B0JmMPEcN%2BfPVIUoNiPLyAoqzNfTV%2FCEz3ftXyb9fY9OH2iNSOl016QzIfP5xFQDeGk1WP%2Be5RAok0rxJKZJwO9wmfKqQ5P4FRZpcblgnB3Y7M3dL4udS0tY7oYionvsEsjNi7zC52ojZBjqkAcxiNUYNMNztEHkdAfTCCJS78%2FoZr0UKSRfFG35Z8WHuRm5QdjsLV64RGL0Ag9JE7I7Zzqn5W%2FTe%2Fa56OgnX9NxyUQqREFYw2fYxArxgQWO5QdpJ7sNPEbhyBPW7CHxkIPx0LhDkSJetsB0CHRKVwE3Atu50ib9Rj4gY0Wyl6%2BkwmIMvyLd%2Fqw1BGXTHFOs1CZHqi5eht4vrPnI9FZpU3tFkt4yb&X-Amz-Signature=e702d932a53709b511793645725551216d1ef3c72489322646a29fd435540ac7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aa444bf002df766a&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664OJO5U5F%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T081429Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC9eAkmlSGGTlDbPMT7zZiaOBz2MHtF5DWYQ4IW01x2fQIhANZY4B3DrOHI%2B2mTV64mWmv76WPTp12fmKdnLNKSyYmnKogECJf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzbOU%2BZKGH9kzQ%2Bpj0q3AMzNhER00kLHdLpYdeMktVYbCw%2B%2BGjjPn3dX0wxE1TyLnLsAdIeLgxhpsL2xp%2Bz0w3RMY7%2FDqfm6fPagNSUq2dgBjjeAByiIRbObijW6UMcYqpekexVijEl6AWTlNzCO%2F0KHPXu2HhxZNT59AEfgPRXQ9yMdiK7osScJky0%2FPx%2F0HAOVckwwwhHdFNRRzZ8CNNAaslMxVK11S8l1Z8aPJ0f%2FWwnL9z0S8A43FSTHusa4FiRLuV7%2BtBDOOzNbuI49pw%2FsppFeERUxhF68jjpm5CyIU2vxmww9poHVsKOcB3XRYMi5sQ0eMRm3q6ut7RyNwJSQEWA4Iu7tN9GhyfZEYJoeNAFXLxXmCQUAL1%2FkFbgy3Dt8LF72W9UctuGVlDZB3HEjbxY0Vf71pyEHmp58i%2FEnDut9Aweeng4QAAfMcF1HmIb8msrftbFegV05KptaHOq9xJO5FaZV2usS3V1MGHk0almhjbcEeUBskK3T%2FD6Den9xNeJ6VP%2B0JmMPEcN%2BfPVIUoNiPLyAoqzNfTV%2FCEz3ftXyb9fY9OH2iNSOl016QzIfP5xFQDeGk1WP%2Be5RAok0rxJKZJwO9wmfKqQ5P4FRZpcblgnB3Y7M3dL4udS0tY7oYionvsEsjNi7zC52ojZBjqkAcxiNUYNMNztEHkdAfTCCJS78%2FoZr0UKSRfFG35Z8WHuRm5QdjsLV64RGL0Ag9JE7I7Zzqn5W%2FTe%2Fa56OgnX9NxyUQqREFYw2fYxArxgQWO5QdpJ7sNPEbhyBPW7CHxkIPx0LhDkSJetsB0CHRKVwE3Atu50ib9Rj4gY0Wyl6%2BkwmIMvyLd%2Fqw1BGXTHFOs1CZHqi5eht4vrPnI9FZpU3tFkt4yb&X-Amz-Signature=f44727524c478b34d3d0ee006cfec5c744bd5992723eff8f9c8b108e1dda3bc1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=71356c84fcdb3b5d&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664OJO5U5F%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T081429Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC9eAkmlSGGTlDbPMT7zZiaOBz2MHtF5DWYQ4IW01x2fQIhANZY4B3DrOHI%2B2mTV64mWmv76WPTp12fmKdnLNKSyYmnKogECJf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzbOU%2BZKGH9kzQ%2Bpj0q3AMzNhER00kLHdLpYdeMktVYbCw%2B%2BGjjPn3dX0wxE1TyLnLsAdIeLgxhpsL2xp%2Bz0w3RMY7%2FDqfm6fPagNSUq2dgBjjeAByiIRbObijW6UMcYqpekexVijEl6AWTlNzCO%2F0KHPXu2HhxZNT59AEfgPRXQ9yMdiK7osScJky0%2FPx%2F0HAOVckwwwhHdFNRRzZ8CNNAaslMxVK11S8l1Z8aPJ0f%2FWwnL9z0S8A43FSTHusa4FiRLuV7%2BtBDOOzNbuI49pw%2FsppFeERUxhF68jjpm5CyIU2vxmww9poHVsKOcB3XRYMi5sQ0eMRm3q6ut7RyNwJSQEWA4Iu7tN9GhyfZEYJoeNAFXLxXmCQUAL1%2FkFbgy3Dt8LF72W9UctuGVlDZB3HEjbxY0Vf71pyEHmp58i%2FEnDut9Aweeng4QAAfMcF1HmIb8msrftbFegV05KptaHOq9xJO5FaZV2usS3V1MGHk0almhjbcEeUBskK3T%2FD6Den9xNeJ6VP%2B0JmMPEcN%2BfPVIUoNiPLyAoqzNfTV%2FCEz3ftXyb9fY9OH2iNSOl016QzIfP5xFQDeGk1WP%2Be5RAok0rxJKZJwO9wmfKqQ5P4FRZpcblgnB3Y7M3dL4udS0tY7oYionvsEsjNi7zC52ojZBjqkAcxiNUYNMNztEHkdAfTCCJS78%2FoZr0UKSRfFG35Z8WHuRm5QdjsLV64RGL0Ag9JE7I7Zzqn5W%2FTe%2Fa56OgnX9NxyUQqREFYw2fYxArxgQWO5QdpJ7sNPEbhyBPW7CHxkIPx0LhDkSJetsB0CHRKVwE3Atu50ib9Rj4gY0Wyl6%2BkwmIMvyLd%2Fqw1BGXTHFOs1CZHqi5eht4vrPnI9FZpU3tFkt4yb&X-Amz-Signature=792050d0c58bae3410378ea9f737670032c47a34b2cfb078ece1016ee7a4946a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8d7e47f28943ae91&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664OJO5U5F%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T081429Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC9eAkmlSGGTlDbPMT7zZiaOBz2MHtF5DWYQ4IW01x2fQIhANZY4B3DrOHI%2B2mTV64mWmv76WPTp12fmKdnLNKSyYmnKogECJf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzbOU%2BZKGH9kzQ%2Bpj0q3AMzNhER00kLHdLpYdeMktVYbCw%2B%2BGjjPn3dX0wxE1TyLnLsAdIeLgxhpsL2xp%2Bz0w3RMY7%2FDqfm6fPagNSUq2dgBjjeAByiIRbObijW6UMcYqpekexVijEl6AWTlNzCO%2F0KHPXu2HhxZNT59AEfgPRXQ9yMdiK7osScJky0%2FPx%2F0HAOVckwwwhHdFNRRzZ8CNNAaslMxVK11S8l1Z8aPJ0f%2FWwnL9z0S8A43FSTHusa4FiRLuV7%2BtBDOOzNbuI49pw%2FsppFeERUxhF68jjpm5CyIU2vxmww9poHVsKOcB3XRYMi5sQ0eMRm3q6ut7RyNwJSQEWA4Iu7tN9GhyfZEYJoeNAFXLxXmCQUAL1%2FkFbgy3Dt8LF72W9UctuGVlDZB3HEjbxY0Vf71pyEHmp58i%2FEnDut9Aweeng4QAAfMcF1HmIb8msrftbFegV05KptaHOq9xJO5FaZV2usS3V1MGHk0almhjbcEeUBskK3T%2FD6Den9xNeJ6VP%2B0JmMPEcN%2BfPVIUoNiPLyAoqzNfTV%2FCEz3ftXyb9fY9OH2iNSOl016QzIfP5xFQDeGk1WP%2Be5RAok0rxJKZJwO9wmfKqQ5P4FRZpcblgnB3Y7M3dL4udS0tY7oYionvsEsjNi7zC52ojZBjqkAcxiNUYNMNztEHkdAfTCCJS78%2FoZr0UKSRfFG35Z8WHuRm5QdjsLV64RGL0Ag9JE7I7Zzqn5W%2FTe%2Fa56OgnX9NxyUQqREFYw2fYxArxgQWO5QdpJ7sNPEbhyBPW7CHxkIPx0LhDkSJetsB0CHRKVwE3Atu50ib9Rj4gY0Wyl6%2BkwmIMvyLd%2Fqw1BGXTHFOs1CZHqi5eht4vrPnI9FZpU3tFkt4yb&X-Amz-Signature=8efb9e73e03918570c9f63489a092ca6a7d5e064f44abc9797035005df7c43ba&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b3547e2fd7a71934&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
