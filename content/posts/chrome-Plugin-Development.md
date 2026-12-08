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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466REFDRBRV%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T172445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIHMcFQGWb3vXt6%2BSnzooyKBGPiso%2BkFExCihjSyo9fGyAiEAr0%2FYWFcxb%2BfPrg1zxMvF%2FtwiPArqm%2BCbtBxq6e9rnCMqiAQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCJnYK8LXS5F7Tz6WCrcA5AX%2Bt20%2B5IPoM40r9v5fKP3znEBBxZBc7NriSr423snNKAGBJ8%2Ff6oh9IpZIddT6av7wrqAArmz6dOD2c1myeXJo8qYHop9vKXW2doP%2F2AI%2FODI3%2B2mw8h5OG%2Fg5CwsSgHwTdFK%2FlBcWiS7q3iwhtxe%2Bnd3qr%2Fr%2B2a4RsV%2Bj4bZPAtCJMwvRev0so1kP65fPhHEKeTxB%2BIM8I1UgxmWSVDgFVGgwSF4hpGupfOIquvU3ROCsdOiUuH2roDHcnY0FLqLPsP6QzDYyusH7Esym%2BH0SQh7GyWdMjtdLcew%2F20LAEmVWIRpy53WMaw5NSY2lnyo5Ewu2qdDXdWClFkx2GTXX1xDSD9EDuUzQcFFpiiYCDuBKAy4qZ%2BMANTu35Y6uxm24yyLcYQBQXHD4kWIB%2FwRNKaYI0Lh71RRoJZ9R%2BzC5Va1v4zTPg0ZbMWUMzb3MMoSsYdzBys41ZcnsQOovBkcfoTdeWjnm3hHuozzrCX5%2FtQGxxM%2F9gwpRRiyB7sbieCAMNdoXJTUzyr6evT3HIJZa3lTeXqY8DR8noe2V8POuq2SKNFhrfynAedmvTQSzN1AH2qVCMM5nOkaTygMhpB7jZ6qjFgds5uAUYD8jdh5pueJAKzzkVCGiAX7MIr54NgGOqUBZ13eCVx9fdJ%2BBeNNRfr3zaFHUpAC8KB%2BiTpdbDoW%2BzK6LG0gHBRlgwuRwmUc8c9hQEFeeoBDswQ6YbdGLh%2FlXFhoOOZl%2BoEsEUsJElffVm6iGTmK84jQv4cu1R8y94RzrlZzDD6piGNtDQWth9z1YV6hyazuJ6Ef7oHpJO3TFGB5FYAwheoZGuiooc1TbByrL30%2B1RqVHdeWX5cNiK3cTgwt36kH&X-Amz-Signature=8044eb8183cb2c55c9cf4be25d286c4bee40a67bd141c5ef2491dbb7aa0607a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466REFDRBRV%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T172445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIHMcFQGWb3vXt6%2BSnzooyKBGPiso%2BkFExCihjSyo9fGyAiEAr0%2FYWFcxb%2BfPrg1zxMvF%2FtwiPArqm%2BCbtBxq6e9rnCMqiAQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCJnYK8LXS5F7Tz6WCrcA5AX%2Bt20%2B5IPoM40r9v5fKP3znEBBxZBc7NriSr423snNKAGBJ8%2Ff6oh9IpZIddT6av7wrqAArmz6dOD2c1myeXJo8qYHop9vKXW2doP%2F2AI%2FODI3%2B2mw8h5OG%2Fg5CwsSgHwTdFK%2FlBcWiS7q3iwhtxe%2Bnd3qr%2Fr%2B2a4RsV%2Bj4bZPAtCJMwvRev0so1kP65fPhHEKeTxB%2BIM8I1UgxmWSVDgFVGgwSF4hpGupfOIquvU3ROCsdOiUuH2roDHcnY0FLqLPsP6QzDYyusH7Esym%2BH0SQh7GyWdMjtdLcew%2F20LAEmVWIRpy53WMaw5NSY2lnyo5Ewu2qdDXdWClFkx2GTXX1xDSD9EDuUzQcFFpiiYCDuBKAy4qZ%2BMANTu35Y6uxm24yyLcYQBQXHD4kWIB%2FwRNKaYI0Lh71RRoJZ9R%2BzC5Va1v4zTPg0ZbMWUMzb3MMoSsYdzBys41ZcnsQOovBkcfoTdeWjnm3hHuozzrCX5%2FtQGxxM%2F9gwpRRiyB7sbieCAMNdoXJTUzyr6evT3HIJZa3lTeXqY8DR8noe2V8POuq2SKNFhrfynAedmvTQSzN1AH2qVCMM5nOkaTygMhpB7jZ6qjFgds5uAUYD8jdh5pueJAKzzkVCGiAX7MIr54NgGOqUBZ13eCVx9fdJ%2BBeNNRfr3zaFHUpAC8KB%2BiTpdbDoW%2BzK6LG0gHBRlgwuRwmUc8c9hQEFeeoBDswQ6YbdGLh%2FlXFhoOOZl%2BoEsEUsJElffVm6iGTmK84jQv4cu1R8y94RzrlZzDD6piGNtDQWth9z1YV6hyazuJ6Ef7oHpJO3TFGB5FYAwheoZGuiooc1TbByrL30%2B1RqVHdeWX5cNiK3cTgwt36kH&X-Amz-Signature=8e00f11de1250c6b3eaea85c47d4c39fddebce65bad26b8f99e57a3cd3e2acbe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466REFDRBRV%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T172445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIHMcFQGWb3vXt6%2BSnzooyKBGPiso%2BkFExCihjSyo9fGyAiEAr0%2FYWFcxb%2BfPrg1zxMvF%2FtwiPArqm%2BCbtBxq6e9rnCMqiAQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCJnYK8LXS5F7Tz6WCrcA5AX%2Bt20%2B5IPoM40r9v5fKP3znEBBxZBc7NriSr423snNKAGBJ8%2Ff6oh9IpZIddT6av7wrqAArmz6dOD2c1myeXJo8qYHop9vKXW2doP%2F2AI%2FODI3%2B2mw8h5OG%2Fg5CwsSgHwTdFK%2FlBcWiS7q3iwhtxe%2Bnd3qr%2Fr%2B2a4RsV%2Bj4bZPAtCJMwvRev0so1kP65fPhHEKeTxB%2BIM8I1UgxmWSVDgFVGgwSF4hpGupfOIquvU3ROCsdOiUuH2roDHcnY0FLqLPsP6QzDYyusH7Esym%2BH0SQh7GyWdMjtdLcew%2F20LAEmVWIRpy53WMaw5NSY2lnyo5Ewu2qdDXdWClFkx2GTXX1xDSD9EDuUzQcFFpiiYCDuBKAy4qZ%2BMANTu35Y6uxm24yyLcYQBQXHD4kWIB%2FwRNKaYI0Lh71RRoJZ9R%2BzC5Va1v4zTPg0ZbMWUMzb3MMoSsYdzBys41ZcnsQOovBkcfoTdeWjnm3hHuozzrCX5%2FtQGxxM%2F9gwpRRiyB7sbieCAMNdoXJTUzyr6evT3HIJZa3lTeXqY8DR8noe2V8POuq2SKNFhrfynAedmvTQSzN1AH2qVCMM5nOkaTygMhpB7jZ6qjFgds5uAUYD8jdh5pueJAKzzkVCGiAX7MIr54NgGOqUBZ13eCVx9fdJ%2BBeNNRfr3zaFHUpAC8KB%2BiTpdbDoW%2BzK6LG0gHBRlgwuRwmUc8c9hQEFeeoBDswQ6YbdGLh%2FlXFhoOOZl%2BoEsEUsJElffVm6iGTmK84jQv4cu1R8y94RzrlZzDD6piGNtDQWth9z1YV6hyazuJ6Ef7oHpJO3TFGB5FYAwheoZGuiooc1TbByrL30%2B1RqVHdeWX5cNiK3cTgwt36kH&X-Amz-Signature=3b4700f654e1aaa1ddd8741f344c9ae9c081a2996ad8bd903b49917b183e6256&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466REFDRBRV%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T172445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJHMEUCIHMcFQGWb3vXt6%2BSnzooyKBGPiso%2BkFExCihjSyo9fGyAiEAr0%2FYWFcxb%2BfPrg1zxMvF%2FtwiPArqm%2BCbtBxq6e9rnCMqiAQI4v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCJnYK8LXS5F7Tz6WCrcA5AX%2Bt20%2B5IPoM40r9v5fKP3znEBBxZBc7NriSr423snNKAGBJ8%2Ff6oh9IpZIddT6av7wrqAArmz6dOD2c1myeXJo8qYHop9vKXW2doP%2F2AI%2FODI3%2B2mw8h5OG%2Fg5CwsSgHwTdFK%2FlBcWiS7q3iwhtxe%2Bnd3qr%2Fr%2B2a4RsV%2Bj4bZPAtCJMwvRev0so1kP65fPhHEKeTxB%2BIM8I1UgxmWSVDgFVGgwSF4hpGupfOIquvU3ROCsdOiUuH2roDHcnY0FLqLPsP6QzDYyusH7Esym%2BH0SQh7GyWdMjtdLcew%2F20LAEmVWIRpy53WMaw5NSY2lnyo5Ewu2qdDXdWClFkx2GTXX1xDSD9EDuUzQcFFpiiYCDuBKAy4qZ%2BMANTu35Y6uxm24yyLcYQBQXHD4kWIB%2FwRNKaYI0Lh71RRoJZ9R%2BzC5Va1v4zTPg0ZbMWUMzb3MMoSsYdzBys41ZcnsQOovBkcfoTdeWjnm3hHuozzrCX5%2FtQGxxM%2F9gwpRRiyB7sbieCAMNdoXJTUzyr6evT3HIJZa3lTeXqY8DR8noe2V8POuq2SKNFhrfynAedmvTQSzN1AH2qVCMM5nOkaTygMhpB7jZ6qjFgds5uAUYD8jdh5pueJAKzzkVCGiAX7MIr54NgGOqUBZ13eCVx9fdJ%2BBeNNRfr3zaFHUpAC8KB%2BiTpdbDoW%2BzK6LG0gHBRlgwuRwmUc8c9hQEFeeoBDswQ6YbdGLh%2FlXFhoOOZl%2BoEsEUsJElffVm6iGTmK84jQv4cu1R8y94RzrlZzDD6piGNtDQWth9z1YV6hyazuJ6Ef7oHpJO3TFGB5FYAwheoZGuiooc1TbByrL30%2B1RqVHdeWX5cNiK3cTgwt36kH&X-Amz-Signature=c05168375810202de3886045be8c4c63e2db5d4f2b2ee775da404f28e4973a10&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
