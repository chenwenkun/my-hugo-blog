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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YAEFSLHK%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T050657Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF%2FpaXy4B35QmOm%2B57QXD8lapSrYH8NXItsEGrUumsTJAiEAzFIWBzwwzFFtnIc49k3sRSS0YJZ6ZNEf3EuPdyag9ioqiAQIjv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMJFkNQwblYrgE4iNCrcA%2F3PMdn2pgNVVwHiFdXdHWAe%2BXQuFIDi%2BaQeuS0pMy%2BhbGSAN7nIAbn0DDRuPRTtxpT0LwL8V4rdIPJ21oCZgREsk751VEYLiDP1Z9NRVdkSe4Ooz935ugwmRt85z%2Fpi4XXluq8fBCbuSCAeEnUoXcXOA0hl%2FtalvM%2BvI1ZQSMYFpGFh6kGUkie0NDYeIwDfkFoVuE213F5ZZXgwPDrZzMWRX4HT6Sv2Vqg3%2Fto1FtUHwGve%2Fk5aSf20bR2rvjwVynqEb%2BPEsokabDQvfkNOntC6voazXc0d1VVaE0IFs2PIIvtN13EKcDTSfcrFiXhoYZjS9Yape2ReHbfL1WcQtmtPuBQzxe5Yc4fGjDliY7NIkN2EZ189okGfmJcmTDya4pfmE%2BfIt0aHZjRAmElhsHpp25Oub2hsAYMQI86xKF%2FfpVSmq%2FuU9%2BtFfZEAc1dncDBGSd5qUSW9TzbjyFoTbKNLnT9XA6dT88Oi%2BpgcPU99v81%2BjLq80HXF3xsN%2BPGwb2783wF4yJTqDFLttDRB%2Bjqcaj%2FRyCtWUhiyCtRfGYdkf3zL2pOnIiEsqzEP4P0E2dXygKEPK5DN4Ed5wIyOrsjMJq26unL9%2FIQiteU%2FZ%2FXoRNMATVjVqF8LEl56MMatztgGOqUBXn6d6czt585vgZK6pq7prtYhOm3HsVRvEIMyVC%2Fgx6r5cdPrAvRaevv4IQMN2N9cbhYfRhik0u%2B5DJxgszQBPRZW5Tnq%2Brkkf16Yb9fsDSeERvtiQ5HZTLwWA1YrIetOqaWk40LylCV98EgaS0zv%2FY29Q2t8436xa3L1MJR8nLbPPIVVu8PNEHEF%2FAWMXpvg1FLsc9zGfkoXvB%2FHK69Lvd%2FNA3C8&X-Amz-Signature=f019545002fd1b7bf699b49b6d09f197d0326d302b494eab28a1723bd7503e02&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YAEFSLHK%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T050657Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF%2FpaXy4B35QmOm%2B57QXD8lapSrYH8NXItsEGrUumsTJAiEAzFIWBzwwzFFtnIc49k3sRSS0YJZ6ZNEf3EuPdyag9ioqiAQIjv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMJFkNQwblYrgE4iNCrcA%2F3PMdn2pgNVVwHiFdXdHWAe%2BXQuFIDi%2BaQeuS0pMy%2BhbGSAN7nIAbn0DDRuPRTtxpT0LwL8V4rdIPJ21oCZgREsk751VEYLiDP1Z9NRVdkSe4Ooz935ugwmRt85z%2Fpi4XXluq8fBCbuSCAeEnUoXcXOA0hl%2FtalvM%2BvI1ZQSMYFpGFh6kGUkie0NDYeIwDfkFoVuE213F5ZZXgwPDrZzMWRX4HT6Sv2Vqg3%2Fto1FtUHwGve%2Fk5aSf20bR2rvjwVynqEb%2BPEsokabDQvfkNOntC6voazXc0d1VVaE0IFs2PIIvtN13EKcDTSfcrFiXhoYZjS9Yape2ReHbfL1WcQtmtPuBQzxe5Yc4fGjDliY7NIkN2EZ189okGfmJcmTDya4pfmE%2BfIt0aHZjRAmElhsHpp25Oub2hsAYMQI86xKF%2FfpVSmq%2FuU9%2BtFfZEAc1dncDBGSd5qUSW9TzbjyFoTbKNLnT9XA6dT88Oi%2BpgcPU99v81%2BjLq80HXF3xsN%2BPGwb2783wF4yJTqDFLttDRB%2Bjqcaj%2FRyCtWUhiyCtRfGYdkf3zL2pOnIiEsqzEP4P0E2dXygKEPK5DN4Ed5wIyOrsjMJq26unL9%2FIQiteU%2FZ%2FXoRNMATVjVqF8LEl56MMatztgGOqUBXn6d6czt585vgZK6pq7prtYhOm3HsVRvEIMyVC%2Fgx6r5cdPrAvRaevv4IQMN2N9cbhYfRhik0u%2B5DJxgszQBPRZW5Tnq%2Brkkf16Yb9fsDSeERvtiQ5HZTLwWA1YrIetOqaWk40LylCV98EgaS0zv%2FY29Q2t8436xa3L1MJR8nLbPPIVVu8PNEHEF%2FAWMXpvg1FLsc9zGfkoXvB%2FHK69Lvd%2FNA3C8&X-Amz-Signature=a13cb79eeb2fb111e9190f785cdd3ec4ed8e8c1e39ead93c5481dbffc1ed7dcc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YAEFSLHK%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T050657Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF%2FpaXy4B35QmOm%2B57QXD8lapSrYH8NXItsEGrUumsTJAiEAzFIWBzwwzFFtnIc49k3sRSS0YJZ6ZNEf3EuPdyag9ioqiAQIjv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMJFkNQwblYrgE4iNCrcA%2F3PMdn2pgNVVwHiFdXdHWAe%2BXQuFIDi%2BaQeuS0pMy%2BhbGSAN7nIAbn0DDRuPRTtxpT0LwL8V4rdIPJ21oCZgREsk751VEYLiDP1Z9NRVdkSe4Ooz935ugwmRt85z%2Fpi4XXluq8fBCbuSCAeEnUoXcXOA0hl%2FtalvM%2BvI1ZQSMYFpGFh6kGUkie0NDYeIwDfkFoVuE213F5ZZXgwPDrZzMWRX4HT6Sv2Vqg3%2Fto1FtUHwGve%2Fk5aSf20bR2rvjwVynqEb%2BPEsokabDQvfkNOntC6voazXc0d1VVaE0IFs2PIIvtN13EKcDTSfcrFiXhoYZjS9Yape2ReHbfL1WcQtmtPuBQzxe5Yc4fGjDliY7NIkN2EZ189okGfmJcmTDya4pfmE%2BfIt0aHZjRAmElhsHpp25Oub2hsAYMQI86xKF%2FfpVSmq%2FuU9%2BtFfZEAc1dncDBGSd5qUSW9TzbjyFoTbKNLnT9XA6dT88Oi%2BpgcPU99v81%2BjLq80HXF3xsN%2BPGwb2783wF4yJTqDFLttDRB%2Bjqcaj%2FRyCtWUhiyCtRfGYdkf3zL2pOnIiEsqzEP4P0E2dXygKEPK5DN4Ed5wIyOrsjMJq26unL9%2FIQiteU%2FZ%2FXoRNMATVjVqF8LEl56MMatztgGOqUBXn6d6czt585vgZK6pq7prtYhOm3HsVRvEIMyVC%2Fgx6r5cdPrAvRaevv4IQMN2N9cbhYfRhik0u%2B5DJxgszQBPRZW5Tnq%2Brkkf16Yb9fsDSeERvtiQ5HZTLwWA1YrIetOqaWk40LylCV98EgaS0zv%2FY29Q2t8436xa3L1MJR8nLbPPIVVu8PNEHEF%2FAWMXpvg1FLsc9zGfkoXvB%2FHK69Lvd%2FNA3C8&X-Amz-Signature=93d39c774f2685db5def623e993eb50ec5e6e66451a8922e1e3e85f74662b321&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YAEFSLHK%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T050657Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF%2FpaXy4B35QmOm%2B57QXD8lapSrYH8NXItsEGrUumsTJAiEAzFIWBzwwzFFtnIc49k3sRSS0YJZ6ZNEf3EuPdyag9ioqiAQIjv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMJFkNQwblYrgE4iNCrcA%2F3PMdn2pgNVVwHiFdXdHWAe%2BXQuFIDi%2BaQeuS0pMy%2BhbGSAN7nIAbn0DDRuPRTtxpT0LwL8V4rdIPJ21oCZgREsk751VEYLiDP1Z9NRVdkSe4Ooz935ugwmRt85z%2Fpi4XXluq8fBCbuSCAeEnUoXcXOA0hl%2FtalvM%2BvI1ZQSMYFpGFh6kGUkie0NDYeIwDfkFoVuE213F5ZZXgwPDrZzMWRX4HT6Sv2Vqg3%2Fto1FtUHwGve%2Fk5aSf20bR2rvjwVynqEb%2BPEsokabDQvfkNOntC6voazXc0d1VVaE0IFs2PIIvtN13EKcDTSfcrFiXhoYZjS9Yape2ReHbfL1WcQtmtPuBQzxe5Yc4fGjDliY7NIkN2EZ189okGfmJcmTDya4pfmE%2BfIt0aHZjRAmElhsHpp25Oub2hsAYMQI86xKF%2FfpVSmq%2FuU9%2BtFfZEAc1dncDBGSd5qUSW9TzbjyFoTbKNLnT9XA6dT88Oi%2BpgcPU99v81%2BjLq80HXF3xsN%2BPGwb2783wF4yJTqDFLttDRB%2Bjqcaj%2FRyCtWUhiyCtRfGYdkf3zL2pOnIiEsqzEP4P0E2dXygKEPK5DN4Ed5wIyOrsjMJq26unL9%2FIQiteU%2FZ%2FXoRNMATVjVqF8LEl56MMatztgGOqUBXn6d6czt585vgZK6pq7prtYhOm3HsVRvEIMyVC%2Fgx6r5cdPrAvRaevv4IQMN2N9cbhYfRhik0u%2B5DJxgszQBPRZW5Tnq%2Brkkf16Yb9fsDSeERvtiQ5HZTLwWA1YrIetOqaWk40LylCV98EgaS0zv%2FY29Q2t8436xa3L1MJR8nLbPPIVVu8PNEHEF%2FAWMXpvg1FLsc9zGfkoXvB%2FHK69Lvd%2FNA3C8&X-Amz-Signature=3799fcc204a714b752096a4422618583c468d9a796bf14182e5d0c2b3c098650&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
