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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663NRH3MZK%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T211206Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8Md9jZcy86zxLnSyYH%2B%2BgZWDUHvdYGWDLEtAvGCJlcAiEAxgPTjIH9gTQIf6yHvskjObNxpKTSavBxA2l6HsqKfCQqlwQIlv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGcVonedLGXZoxy9UCrrA88m101PFRA423VqBPJ8USys0NgYbPdZnko4xoTVn9lTRDpK1O%2BC3vFiARFdMCoFKAdpk2yVs6y3XvahRSD8sGGh%2BMReCluWy0DSKDS4wdUT3dIbWUDX6ud%2FwJEXb2dwieizQqHg6wGRft2pN9E46bQDvb3vL%2FZEf2VjRcsWnsVaL2%2BjpOiBwcRkvuhmlgeDgEaAPeOWDZ%2FYCeQsaxmeZ7ADr1ZpDdk8aOQ0lZ937gF5ypO%2FbgNLByTG30nneU%2BZ%2Btn7BPZUxsQOJRGXBOGsz20Jp1veM1ulKTawVA2a8AG8hOmNJayOJZzJPeQHaMXHxTek2drqgcKdUMB5b5FZ2CVe%2FkqiaKD7nIPKF0MlURZHqBe2KbHrtBLQTasovt8arM2IkrU3gvS357Jv9tO%2BnibpEU1rZWnMNmWk9fkDL4rUTzFm6kiJjS8lO5DTpRN5H9bz%2FkJ0X8IUp%2B0dNTjfPg4tZQGgTtf6fSJNnXtxXNg55IertxTXW1H4zRb8iXW9hPGYL6gYWT%2FNft1eJwlzz0EXrzPWyKF2qaQuCXj80lgSaKRq7o2jRpGhM%2BHXa1llqOXFwTyFH3lYQZc2sRkqMr7WzdtLDe4juDKRW%2FlwDHWj2PAiQPjBcInVda5fTWxDUTwVMQ8bM%2BCSraXtMNHIwNkGOpYBBFU%2FCyt28BgLR9VJZeVssA0t1b3SMGkz%2F%2F9xy2H%2FOi53FJ5wssA36caSioZE0eIP2Ki2R69IjwidaXfcdarVt9pSncCQdLl10VW5twN%2BGLR730uKNQaQRvrQ4cZy5Eywr%2BY54VGpObLBu1LqOdrGEKmIlAg2GFwnRUvfssr3a6FarKCvaREmxb%2BoL523C8VpPWBULp5%2B&X-Amz-Signature=d186755e47de19d355fecd4c5bbb847d15829e6a1010a20d6290a297deba43dc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0d21980fbc4db060&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663NRH3MZK%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T211206Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8Md9jZcy86zxLnSyYH%2B%2BgZWDUHvdYGWDLEtAvGCJlcAiEAxgPTjIH9gTQIf6yHvskjObNxpKTSavBxA2l6HsqKfCQqlwQIlv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGcVonedLGXZoxy9UCrrA88m101PFRA423VqBPJ8USys0NgYbPdZnko4xoTVn9lTRDpK1O%2BC3vFiARFdMCoFKAdpk2yVs6y3XvahRSD8sGGh%2BMReCluWy0DSKDS4wdUT3dIbWUDX6ud%2FwJEXb2dwieizQqHg6wGRft2pN9E46bQDvb3vL%2FZEf2VjRcsWnsVaL2%2BjpOiBwcRkvuhmlgeDgEaAPeOWDZ%2FYCeQsaxmeZ7ADr1ZpDdk8aOQ0lZ937gF5ypO%2FbgNLByTG30nneU%2BZ%2Btn7BPZUxsQOJRGXBOGsz20Jp1veM1ulKTawVA2a8AG8hOmNJayOJZzJPeQHaMXHxTek2drqgcKdUMB5b5FZ2CVe%2FkqiaKD7nIPKF0MlURZHqBe2KbHrtBLQTasovt8arM2IkrU3gvS357Jv9tO%2BnibpEU1rZWnMNmWk9fkDL4rUTzFm6kiJjS8lO5DTpRN5H9bz%2FkJ0X8IUp%2B0dNTjfPg4tZQGgTtf6fSJNnXtxXNg55IertxTXW1H4zRb8iXW9hPGYL6gYWT%2FNft1eJwlzz0EXrzPWyKF2qaQuCXj80lgSaKRq7o2jRpGhM%2BHXa1llqOXFwTyFH3lYQZc2sRkqMr7WzdtLDe4juDKRW%2FlwDHWj2PAiQPjBcInVda5fTWxDUTwVMQ8bM%2BCSraXtMNHIwNkGOpYBBFU%2FCyt28BgLR9VJZeVssA0t1b3SMGkz%2F%2F9xy2H%2FOi53FJ5wssA36caSioZE0eIP2Ki2R69IjwidaXfcdarVt9pSncCQdLl10VW5twN%2BGLR730uKNQaQRvrQ4cZy5Eywr%2BY54VGpObLBu1LqOdrGEKmIlAg2GFwnRUvfssr3a6FarKCvaREmxb%2BoL523C8VpPWBULp5%2B&X-Amz-Signature=3411177a099edf1447f0a1ca1bd4ba8ce609212510d4d7b31d7c20269f5af825&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=35f667be28c5e789&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663NRH3MZK%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T211206Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8Md9jZcy86zxLnSyYH%2B%2BgZWDUHvdYGWDLEtAvGCJlcAiEAxgPTjIH9gTQIf6yHvskjObNxpKTSavBxA2l6HsqKfCQqlwQIlv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGcVonedLGXZoxy9UCrrA88m101PFRA423VqBPJ8USys0NgYbPdZnko4xoTVn9lTRDpK1O%2BC3vFiARFdMCoFKAdpk2yVs6y3XvahRSD8sGGh%2BMReCluWy0DSKDS4wdUT3dIbWUDX6ud%2FwJEXb2dwieizQqHg6wGRft2pN9E46bQDvb3vL%2FZEf2VjRcsWnsVaL2%2BjpOiBwcRkvuhmlgeDgEaAPeOWDZ%2FYCeQsaxmeZ7ADr1ZpDdk8aOQ0lZ937gF5ypO%2FbgNLByTG30nneU%2BZ%2Btn7BPZUxsQOJRGXBOGsz20Jp1veM1ulKTawVA2a8AG8hOmNJayOJZzJPeQHaMXHxTek2drqgcKdUMB5b5FZ2CVe%2FkqiaKD7nIPKF0MlURZHqBe2KbHrtBLQTasovt8arM2IkrU3gvS357Jv9tO%2BnibpEU1rZWnMNmWk9fkDL4rUTzFm6kiJjS8lO5DTpRN5H9bz%2FkJ0X8IUp%2B0dNTjfPg4tZQGgTtf6fSJNnXtxXNg55IertxTXW1H4zRb8iXW9hPGYL6gYWT%2FNft1eJwlzz0EXrzPWyKF2qaQuCXj80lgSaKRq7o2jRpGhM%2BHXa1llqOXFwTyFH3lYQZc2sRkqMr7WzdtLDe4juDKRW%2FlwDHWj2PAiQPjBcInVda5fTWxDUTwVMQ8bM%2BCSraXtMNHIwNkGOpYBBFU%2FCyt28BgLR9VJZeVssA0t1b3SMGkz%2F%2F9xy2H%2FOi53FJ5wssA36caSioZE0eIP2Ki2R69IjwidaXfcdarVt9pSncCQdLl10VW5twN%2BGLR730uKNQaQRvrQ4cZy5Eywr%2BY54VGpObLBu1LqOdrGEKmIlAg2GFwnRUvfssr3a6FarKCvaREmxb%2BoL523C8VpPWBULp5%2B&X-Amz-Signature=215eed38fc34f9d785733ce1dc82d340f0aba7cb6197f8278c87e4b8ae86b4eb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b6921fb4059d3e4f&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663NRH3MZK%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T211206Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEM3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8Md9jZcy86zxLnSyYH%2B%2BgZWDUHvdYGWDLEtAvGCJlcAiEAxgPTjIH9gTQIf6yHvskjObNxpKTSavBxA2l6HsqKfCQqlwQIlv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGcVonedLGXZoxy9UCrrA88m101PFRA423VqBPJ8USys0NgYbPdZnko4xoTVn9lTRDpK1O%2BC3vFiARFdMCoFKAdpk2yVs6y3XvahRSD8sGGh%2BMReCluWy0DSKDS4wdUT3dIbWUDX6ud%2FwJEXb2dwieizQqHg6wGRft2pN9E46bQDvb3vL%2FZEf2VjRcsWnsVaL2%2BjpOiBwcRkvuhmlgeDgEaAPeOWDZ%2FYCeQsaxmeZ7ADr1ZpDdk8aOQ0lZ937gF5ypO%2FbgNLByTG30nneU%2BZ%2Btn7BPZUxsQOJRGXBOGsz20Jp1veM1ulKTawVA2a8AG8hOmNJayOJZzJPeQHaMXHxTek2drqgcKdUMB5b5FZ2CVe%2FkqiaKD7nIPKF0MlURZHqBe2KbHrtBLQTasovt8arM2IkrU3gvS357Jv9tO%2BnibpEU1rZWnMNmWk9fkDL4rUTzFm6kiJjS8lO5DTpRN5H9bz%2FkJ0X8IUp%2B0dNTjfPg4tZQGgTtf6fSJNnXtxXNg55IertxTXW1H4zRb8iXW9hPGYL6gYWT%2FNft1eJwlzz0EXrzPWyKF2qaQuCXj80lgSaKRq7o2jRpGhM%2BHXa1llqOXFwTyFH3lYQZc2sRkqMr7WzdtLDe4juDKRW%2FlwDHWj2PAiQPjBcInVda5fTWxDUTwVMQ8bM%2BCSraXtMNHIwNkGOpYBBFU%2FCyt28BgLR9VJZeVssA0t1b3SMGkz%2F%2F9xy2H%2FOi53FJ5wssA36caSioZE0eIP2Ki2R69IjwidaXfcdarVt9pSncCQdLl10VW5twN%2BGLR730uKNQaQRvrQ4cZy5Eywr%2BY54VGpObLBu1LqOdrGEKmIlAg2GFwnRUvfssr3a6FarKCvaREmxb%2BoL523C8VpPWBULp5%2B&X-Amz-Signature=be9081e600053d1892f39f47f290a8ee66fed04b96b82b0a9939f226d268c1b9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1eedcdd015168af5&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
