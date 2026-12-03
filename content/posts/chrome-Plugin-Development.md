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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YSOAFAUP%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T140424Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8eyPaLSo6P%2Fx2gjb8iSH5iVshpSjHqdnQnIEISEjFIAiEAhzStBEp04fkCi%2FbkM6UpOf1SFw8PwHICWY%2B4FZQa0mcq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDGb77FdH%2Frtt7X4rLSrcAwHgL1lCPCZiOka8njmiIvrdX7NiDu%2FGu0IUT3R2daqcZdtq09mKAXrOA%2FMm1Qi2WXAOwmW2iyNej1oXbziiXYH7p%2FDQZlYzgJfZ%2FuKAQpa9as1h0tod5gWu0cbxdabQuzgfSgOsVBjQlzhN78yqqkrON3tidtLggx9ytaV5qvH7BkVOWTnHxfYyeoNfpc%2F%2FltTSSocTzciyj%2FB02iwWNdeaTVl4Kq15%2BZAaRBpVZmTeR7%2BsHVcpPin5%2BBlvIv3pZxhf4NBGrQTUbP4bo5SSbD5GCb5SvFAWUpM3SkjLXcCHY%2FAbRiLmeVgc7UCv6QtwSptY9Rtgj9Dm5EYnxGxGHzjlXO5TVT8c%2FObQKZoXxlP6r5FnqK3Dxn49YLz2NTIMziF4p1MafaBFOq7SucwbSCyLo4uK4eMSTXbcxHpVptXMh2hgBDuqfMYHNczXeo9UwiIGoF7ZhetaFyofdc4ljTs9ELHOZ2nSFRqN%2BGJewcqlobbfPaVFTlEA5byqU89VKIJillv4PGnn4XAEngXtA0wDDQFqitBmag7E0it4af8ewAdTAUNOkQdMnLI%2BKvUrO0X%2BQgura2GUZTz%2BtE7Nu%2BkzXeJ7DB3XJUPrXOMW5wkOF5q%2FZya2Dc4Q71mTMO3WxdgGOqUBahHAeEzdEXk%2FwRUgdDaO4HXG77X9hBI1JEWtS3PihVpBqWo%2F16TC4b2Q5aznpWPKkbIlz%2BYCfnwHAZdqwmBE94FeMT%2FwH5c13%2F7L5D4GtRA%2F8tIoSHkaH2IFg8QWm6sS1KMZoxixmFMbSzfK2LU5sNu0QT2W5TuwqN85S7IxDqW17Ckfz1i%2BB3754rSO94TH9qtWW%2BGsL0v3ect2LpO28AE0k6Z5&X-Amz-Signature=bd1e3ea990710135621e21a5298234694381ec7c8e6a3a84859602d5cdeab9dc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YSOAFAUP%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T140424Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8eyPaLSo6P%2Fx2gjb8iSH5iVshpSjHqdnQnIEISEjFIAiEAhzStBEp04fkCi%2FbkM6UpOf1SFw8PwHICWY%2B4FZQa0mcq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDGb77FdH%2Frtt7X4rLSrcAwHgL1lCPCZiOka8njmiIvrdX7NiDu%2FGu0IUT3R2daqcZdtq09mKAXrOA%2FMm1Qi2WXAOwmW2iyNej1oXbziiXYH7p%2FDQZlYzgJfZ%2FuKAQpa9as1h0tod5gWu0cbxdabQuzgfSgOsVBjQlzhN78yqqkrON3tidtLggx9ytaV5qvH7BkVOWTnHxfYyeoNfpc%2F%2FltTSSocTzciyj%2FB02iwWNdeaTVl4Kq15%2BZAaRBpVZmTeR7%2BsHVcpPin5%2BBlvIv3pZxhf4NBGrQTUbP4bo5SSbD5GCb5SvFAWUpM3SkjLXcCHY%2FAbRiLmeVgc7UCv6QtwSptY9Rtgj9Dm5EYnxGxGHzjlXO5TVT8c%2FObQKZoXxlP6r5FnqK3Dxn49YLz2NTIMziF4p1MafaBFOq7SucwbSCyLo4uK4eMSTXbcxHpVptXMh2hgBDuqfMYHNczXeo9UwiIGoF7ZhetaFyofdc4ljTs9ELHOZ2nSFRqN%2BGJewcqlobbfPaVFTlEA5byqU89VKIJillv4PGnn4XAEngXtA0wDDQFqitBmag7E0it4af8ewAdTAUNOkQdMnLI%2BKvUrO0X%2BQgura2GUZTz%2BtE7Nu%2BkzXeJ7DB3XJUPrXOMW5wkOF5q%2FZya2Dc4Q71mTMO3WxdgGOqUBahHAeEzdEXk%2FwRUgdDaO4HXG77X9hBI1JEWtS3PihVpBqWo%2F16TC4b2Q5aznpWPKkbIlz%2BYCfnwHAZdqwmBE94FeMT%2FwH5c13%2F7L5D4GtRA%2F8tIoSHkaH2IFg8QWm6sS1KMZoxixmFMbSzfK2LU5sNu0QT2W5TuwqN85S7IxDqW17Ckfz1i%2BB3754rSO94TH9qtWW%2BGsL0v3ect2LpO28AE0k6Z5&X-Amz-Signature=22e0a4f25e6981d5dcd161aaabf69a01695bd813cb02ebbaf3af8aa5bebef1ec&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YSOAFAUP%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T140424Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8eyPaLSo6P%2Fx2gjb8iSH5iVshpSjHqdnQnIEISEjFIAiEAhzStBEp04fkCi%2FbkM6UpOf1SFw8PwHICWY%2B4FZQa0mcq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDGb77FdH%2Frtt7X4rLSrcAwHgL1lCPCZiOka8njmiIvrdX7NiDu%2FGu0IUT3R2daqcZdtq09mKAXrOA%2FMm1Qi2WXAOwmW2iyNej1oXbziiXYH7p%2FDQZlYzgJfZ%2FuKAQpa9as1h0tod5gWu0cbxdabQuzgfSgOsVBjQlzhN78yqqkrON3tidtLggx9ytaV5qvH7BkVOWTnHxfYyeoNfpc%2F%2FltTSSocTzciyj%2FB02iwWNdeaTVl4Kq15%2BZAaRBpVZmTeR7%2BsHVcpPin5%2BBlvIv3pZxhf4NBGrQTUbP4bo5SSbD5GCb5SvFAWUpM3SkjLXcCHY%2FAbRiLmeVgc7UCv6QtwSptY9Rtgj9Dm5EYnxGxGHzjlXO5TVT8c%2FObQKZoXxlP6r5FnqK3Dxn49YLz2NTIMziF4p1MafaBFOq7SucwbSCyLo4uK4eMSTXbcxHpVptXMh2hgBDuqfMYHNczXeo9UwiIGoF7ZhetaFyofdc4ljTs9ELHOZ2nSFRqN%2BGJewcqlobbfPaVFTlEA5byqU89VKIJillv4PGnn4XAEngXtA0wDDQFqitBmag7E0it4af8ewAdTAUNOkQdMnLI%2BKvUrO0X%2BQgura2GUZTz%2BtE7Nu%2BkzXeJ7DB3XJUPrXOMW5wkOF5q%2FZya2Dc4Q71mTMO3WxdgGOqUBahHAeEzdEXk%2FwRUgdDaO4HXG77X9hBI1JEWtS3PihVpBqWo%2F16TC4b2Q5aznpWPKkbIlz%2BYCfnwHAZdqwmBE94FeMT%2FwH5c13%2F7L5D4GtRA%2F8tIoSHkaH2IFg8QWm6sS1KMZoxixmFMbSzfK2LU5sNu0QT2W5TuwqN85S7IxDqW17Ckfz1i%2BB3754rSO94TH9qtWW%2BGsL0v3ect2LpO28AE0k6Z5&X-Amz-Signature=7b1b58bee4e756754baf776bfa8457a060dafd4ae526ed3d2f7fbb048a2f9929&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YSOAFAUP%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T140424Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIH8eyPaLSo6P%2Fx2gjb8iSH5iVshpSjHqdnQnIEISEjFIAiEAhzStBEp04fkCi%2FbkM6UpOf1SFw8PwHICWY%2B4FZQa0mcq%2FwMIZhAAGgw2Mzc0MjMxODM4MDUiDGb77FdH%2Frtt7X4rLSrcAwHgL1lCPCZiOka8njmiIvrdX7NiDu%2FGu0IUT3R2daqcZdtq09mKAXrOA%2FMm1Qi2WXAOwmW2iyNej1oXbziiXYH7p%2FDQZlYzgJfZ%2FuKAQpa9as1h0tod5gWu0cbxdabQuzgfSgOsVBjQlzhN78yqqkrON3tidtLggx9ytaV5qvH7BkVOWTnHxfYyeoNfpc%2F%2FltTSSocTzciyj%2FB02iwWNdeaTVl4Kq15%2BZAaRBpVZmTeR7%2BsHVcpPin5%2BBlvIv3pZxhf4NBGrQTUbP4bo5SSbD5GCb5SvFAWUpM3SkjLXcCHY%2FAbRiLmeVgc7UCv6QtwSptY9Rtgj9Dm5EYnxGxGHzjlXO5TVT8c%2FObQKZoXxlP6r5FnqK3Dxn49YLz2NTIMziF4p1MafaBFOq7SucwbSCyLo4uK4eMSTXbcxHpVptXMh2hgBDuqfMYHNczXeo9UwiIGoF7ZhetaFyofdc4ljTs9ELHOZ2nSFRqN%2BGJewcqlobbfPaVFTlEA5byqU89VKIJillv4PGnn4XAEngXtA0wDDQFqitBmag7E0it4af8ewAdTAUNOkQdMnLI%2BKvUrO0X%2BQgura2GUZTz%2BtE7Nu%2BkzXeJ7DB3XJUPrXOMW5wkOF5q%2FZya2Dc4Q71mTMO3WxdgGOqUBahHAeEzdEXk%2FwRUgdDaO4HXG77X9hBI1JEWtS3PihVpBqWo%2F16TC4b2Q5aznpWPKkbIlz%2BYCfnwHAZdqwmBE94FeMT%2FwH5c13%2F7L5D4GtRA%2F8tIoSHkaH2IFg8QWm6sS1KMZoxixmFMbSzfK2LU5sNu0QT2W5TuwqN85S7IxDqW17Ckfz1i%2BB3754rSO94TH9qtWW%2BGsL0v3ect2LpO28AE0k6Z5&X-Amz-Signature=d2b9d017e28e3886b49fae8590d7d5393116f1de8094270676fa2c40917ad330&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
