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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TH6HBNEO%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T145221Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDjXk8FFg2sCaXePZ7hDixjiQnhqRud%2B2IOcgFfH61yWQIgSBRG4l%2FuS29jiFaYZ3f2O%2Bi07rDBI8mdr0OhUFQXU%2BAqiAQIlf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAIQsYl6NUiLfMgxdircA4hn7NO5F3N7qxBYt4vIBIipBwduzcEnYF%2BD7hivVr2kezZsGpatcZEH5Ee5qHYLjUKT1EdPHm4H0DUudvQtl9DS9F8z4CJTtFaHS3Ceq4hQqajOS0We0uXv3hxPH62QITOGqxOOOFgStlhr%2BpZvuVQ0F7lklMc%2FEJOBEFlo7Ej%2BqUzkPIGjsx4H22drVn1FDdCR8oGFD8Fmbxn5flWQ5LV0%2F9XwLLHwCiuymy%2B8udoAiaqEEnqr6sljOS2okxrzhh5vVZUqv%2B%2BpgsNg9UpDlF8FmyVWdMvxPf89LafqrCA0m9ZShFAUVdPfj%2BFmJzE4Dbjm6PkLHxzQhRRkmdHnqBZ%2BxYR4gs3MJVxcmTFlOQ5c44mBMCePe9IVjP82vhtLTPobmaCRDz6k9%2FZ6%2FRK1f1s%2FgxV5bxJWEAWfCjtcpZGOmB0V6qYaWTPTFkPElwY9q4gEZSOHtM9zyagQdtKhhsgEL1cfd8D4hoxaDkbDL9gD62GgjE3rA7%2FIsl7OQ%2FZUUEN0Y60Lkq9L%2Fvac%2BxDeghb%2B%2BsyVR55aeZ72UfT8KEtZMtkb4NzPYWXaEQOih50bEX%2BKVTFAf7ivXKBS%2BpF1M38UP5rB5mhIFyly%2BX5dQZFUofRuqMGywFTv3YLmMP6I0NgGOqUBlVSvzOomdcSJ9JPdYshGZeGCwBiYpBTblB96Mgq1GchkCWfsSOgTlxRWFz00dRvR2sGfIy27iXmS5tiAv0nB9jpfQk%2B9CSwrQBEQci7lAI8eWKcoUzUPws9lJaVC4uG%2B3piIlBGddIBW9oUUuO8WAazRRyUggFNm5AfKUYE%2BYj0DJBIiMX59ysIZ5mqT%2BLZVf0xcDbfEbJH9yFeDSHX0bEC0Q9t1&X-Amz-Signature=a36c8cf61be679f594f0581e16dd7773520e17846d50200e750b45b08d4f20b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TH6HBNEO%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T145221Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDjXk8FFg2sCaXePZ7hDixjiQnhqRud%2B2IOcgFfH61yWQIgSBRG4l%2FuS29jiFaYZ3f2O%2Bi07rDBI8mdr0OhUFQXU%2BAqiAQIlf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAIQsYl6NUiLfMgxdircA4hn7NO5F3N7qxBYt4vIBIipBwduzcEnYF%2BD7hivVr2kezZsGpatcZEH5Ee5qHYLjUKT1EdPHm4H0DUudvQtl9DS9F8z4CJTtFaHS3Ceq4hQqajOS0We0uXv3hxPH62QITOGqxOOOFgStlhr%2BpZvuVQ0F7lklMc%2FEJOBEFlo7Ej%2BqUzkPIGjsx4H22drVn1FDdCR8oGFD8Fmbxn5flWQ5LV0%2F9XwLLHwCiuymy%2B8udoAiaqEEnqr6sljOS2okxrzhh5vVZUqv%2B%2BpgsNg9UpDlF8FmyVWdMvxPf89LafqrCA0m9ZShFAUVdPfj%2BFmJzE4Dbjm6PkLHxzQhRRkmdHnqBZ%2BxYR4gs3MJVxcmTFlOQ5c44mBMCePe9IVjP82vhtLTPobmaCRDz6k9%2FZ6%2FRK1f1s%2FgxV5bxJWEAWfCjtcpZGOmB0V6qYaWTPTFkPElwY9q4gEZSOHtM9zyagQdtKhhsgEL1cfd8D4hoxaDkbDL9gD62GgjE3rA7%2FIsl7OQ%2FZUUEN0Y60Lkq9L%2Fvac%2BxDeghb%2B%2BsyVR55aeZ72UfT8KEtZMtkb4NzPYWXaEQOih50bEX%2BKVTFAf7ivXKBS%2BpF1M38UP5rB5mhIFyly%2BX5dQZFUofRuqMGywFTv3YLmMP6I0NgGOqUBlVSvzOomdcSJ9JPdYshGZeGCwBiYpBTblB96Mgq1GchkCWfsSOgTlxRWFz00dRvR2sGfIy27iXmS5tiAv0nB9jpfQk%2B9CSwrQBEQci7lAI8eWKcoUzUPws9lJaVC4uG%2B3piIlBGddIBW9oUUuO8WAazRRyUggFNm5AfKUYE%2BYj0DJBIiMX59ysIZ5mqT%2BLZVf0xcDbfEbJH9yFeDSHX0bEC0Q9t1&X-Amz-Signature=8242c2a12e74f7a07287f011ddad569bcf4d9857eba98ba2d3f9481416483ad9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TH6HBNEO%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T145221Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDjXk8FFg2sCaXePZ7hDixjiQnhqRud%2B2IOcgFfH61yWQIgSBRG4l%2FuS29jiFaYZ3f2O%2Bi07rDBI8mdr0OhUFQXU%2BAqiAQIlf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAIQsYl6NUiLfMgxdircA4hn7NO5F3N7qxBYt4vIBIipBwduzcEnYF%2BD7hivVr2kezZsGpatcZEH5Ee5qHYLjUKT1EdPHm4H0DUudvQtl9DS9F8z4CJTtFaHS3Ceq4hQqajOS0We0uXv3hxPH62QITOGqxOOOFgStlhr%2BpZvuVQ0F7lklMc%2FEJOBEFlo7Ej%2BqUzkPIGjsx4H22drVn1FDdCR8oGFD8Fmbxn5flWQ5LV0%2F9XwLLHwCiuymy%2B8udoAiaqEEnqr6sljOS2okxrzhh5vVZUqv%2B%2BpgsNg9UpDlF8FmyVWdMvxPf89LafqrCA0m9ZShFAUVdPfj%2BFmJzE4Dbjm6PkLHxzQhRRkmdHnqBZ%2BxYR4gs3MJVxcmTFlOQ5c44mBMCePe9IVjP82vhtLTPobmaCRDz6k9%2FZ6%2FRK1f1s%2FgxV5bxJWEAWfCjtcpZGOmB0V6qYaWTPTFkPElwY9q4gEZSOHtM9zyagQdtKhhsgEL1cfd8D4hoxaDkbDL9gD62GgjE3rA7%2FIsl7OQ%2FZUUEN0Y60Lkq9L%2Fvac%2BxDeghb%2B%2BsyVR55aeZ72UfT8KEtZMtkb4NzPYWXaEQOih50bEX%2BKVTFAf7ivXKBS%2BpF1M38UP5rB5mhIFyly%2BX5dQZFUofRuqMGywFTv3YLmMP6I0NgGOqUBlVSvzOomdcSJ9JPdYshGZeGCwBiYpBTblB96Mgq1GchkCWfsSOgTlxRWFz00dRvR2sGfIy27iXmS5tiAv0nB9jpfQk%2B9CSwrQBEQci7lAI8eWKcoUzUPws9lJaVC4uG%2B3piIlBGddIBW9oUUuO8WAazRRyUggFNm5AfKUYE%2BYj0DJBIiMX59ysIZ5mqT%2BLZVf0xcDbfEbJH9yFeDSHX0bEC0Q9t1&X-Amz-Signature=972746244102d6abb93bd7784105d2aeec848d7cfe71001461f2d0f2e8d81a6b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TH6HBNEO%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T145221Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDjXk8FFg2sCaXePZ7hDixjiQnhqRud%2B2IOcgFfH61yWQIgSBRG4l%2FuS29jiFaYZ3f2O%2Bi07rDBI8mdr0OhUFQXU%2BAqiAQIlf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAIQsYl6NUiLfMgxdircA4hn7NO5F3N7qxBYt4vIBIipBwduzcEnYF%2BD7hivVr2kezZsGpatcZEH5Ee5qHYLjUKT1EdPHm4H0DUudvQtl9DS9F8z4CJTtFaHS3Ceq4hQqajOS0We0uXv3hxPH62QITOGqxOOOFgStlhr%2BpZvuVQ0F7lklMc%2FEJOBEFlo7Ej%2BqUzkPIGjsx4H22drVn1FDdCR8oGFD8Fmbxn5flWQ5LV0%2F9XwLLHwCiuymy%2B8udoAiaqEEnqr6sljOS2okxrzhh5vVZUqv%2B%2BpgsNg9UpDlF8FmyVWdMvxPf89LafqrCA0m9ZShFAUVdPfj%2BFmJzE4Dbjm6PkLHxzQhRRkmdHnqBZ%2BxYR4gs3MJVxcmTFlOQ5c44mBMCePe9IVjP82vhtLTPobmaCRDz6k9%2FZ6%2FRK1f1s%2FgxV5bxJWEAWfCjtcpZGOmB0V6qYaWTPTFkPElwY9q4gEZSOHtM9zyagQdtKhhsgEL1cfd8D4hoxaDkbDL9gD62GgjE3rA7%2FIsl7OQ%2FZUUEN0Y60Lkq9L%2Fvac%2BxDeghb%2B%2BsyVR55aeZ72UfT8KEtZMtkb4NzPYWXaEQOih50bEX%2BKVTFAf7ivXKBS%2BpF1M38UP5rB5mhIFyly%2BX5dQZFUofRuqMGywFTv3YLmMP6I0NgGOqUBlVSvzOomdcSJ9JPdYshGZeGCwBiYpBTblB96Mgq1GchkCWfsSOgTlxRWFz00dRvR2sGfIy27iXmS5tiAv0nB9jpfQk%2B9CSwrQBEQci7lAI8eWKcoUzUPws9lJaVC4uG%2B3piIlBGddIBW9oUUuO8WAazRRyUggFNm5AfKUYE%2BYj0DJBIiMX59ysIZ5mqT%2BLZVf0xcDbfEbJH9yFeDSHX0bEC0Q9t1&X-Amz-Signature=2392b602d3037d835dbcae8ccd1389d974a93f2d8674e0ae4a5edec9e9a166d4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
