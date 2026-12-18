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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YR3N6NJO%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T114445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAMaCXVzLXdlc3QtMiJHMEUCIQDNXXrk6czuu%2FGZoGA1daJ7PUty0MMNLkF3tEsTdhSHYQIgWDG8IsncWnsLVHxeOZTxrbzMvl2Q5AwSnDDJPvr92MAqiAQIzP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJKh%2Bbha7fn7etwdbCrcA95Pnn%2F4aG53FX8auwu6Qb3iY1DZGJIPSxBiaZ3d%2BkakzmqODnmj9HczTcaYqGyQ11qU6Ogyk%2BxrjqqJm8Sj3lTDOeF0bbOJPQmtkr%2BI5mKtG2oyWOYBEf%2BhmgbdcH4g%2FBf8NmZi29paZl0H6n%2F7vx3CB5aoBbPydGL40IUqUPme05hN%2BwpWEmFiDGlq6xUqdcz8T2M1Cd4I2v%2B8B3DZJzfh6pa7HEJjiof6ibGKZ6NXn9YdsTOQXdls33uM%2ByTfso2tSvn0vxwJHalDDbfPvfpnowIHwHTYx%2B4og6cFIur3ACeOzkS7MSCz0hxDJLoaG6s69mfpbL8eLZsJExHsnGKNivy8cNWekj5NNoorvslsRMacRapB7mL36Tm8MpImLA69XOQFBfTbaSIXJSQxseW8DTxmd9Ab%2BGeeAajY6F%2B6JIp%2FoYEb3JponE01fddHFmxuAS6tjGNyZQ1ifflnFU2l9IOH3REzIv47HTDjDu2vY0te0wr08JqdbVBBFSeE3vJnAR0BZjThmUg0wAlcb6MllCyAkMSBeMumKaHYZkT%2F6UngnahMwkEH4AZbujNjZp%2BEFBZEpuW9asYaZ7845hIYZT8TVTsGTBUeTitkQ%2FQS2BG4Y%2F4FALqvbo71MLuelNkGOqUBBlweOELabA7xxrE22wTqTbjXOMEJGXNDSveg4FaKXcUCU%2FIcnMO9SXF6V6gNSwamMvAGWxlEfhy%2F5%2FEGsEgl5zArEBqy5HU%2Fn6Uo8U75qsRjHr5KvIPucRKUsxv10pte%2B50zdJOyYh4e7YT4Knh0Rf841lDhd%2FuuKYuVD1xsihMYs7MvOyynZp55Z2dW1SzFD4Jslnhmdmzw2bNdi6lSZ9cxKdgc&X-Amz-Signature=2da9278bbbbd64d7941fd827717fd82ca827a369da9c7f67897bcd908b383d35&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=01a8c0826acc053c&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YR3N6NJO%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T114445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAMaCXVzLXdlc3QtMiJHMEUCIQDNXXrk6czuu%2FGZoGA1daJ7PUty0MMNLkF3tEsTdhSHYQIgWDG8IsncWnsLVHxeOZTxrbzMvl2Q5AwSnDDJPvr92MAqiAQIzP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJKh%2Bbha7fn7etwdbCrcA95Pnn%2F4aG53FX8auwu6Qb3iY1DZGJIPSxBiaZ3d%2BkakzmqODnmj9HczTcaYqGyQ11qU6Ogyk%2BxrjqqJm8Sj3lTDOeF0bbOJPQmtkr%2BI5mKtG2oyWOYBEf%2BhmgbdcH4g%2FBf8NmZi29paZl0H6n%2F7vx3CB5aoBbPydGL40IUqUPme05hN%2BwpWEmFiDGlq6xUqdcz8T2M1Cd4I2v%2B8B3DZJzfh6pa7HEJjiof6ibGKZ6NXn9YdsTOQXdls33uM%2ByTfso2tSvn0vxwJHalDDbfPvfpnowIHwHTYx%2B4og6cFIur3ACeOzkS7MSCz0hxDJLoaG6s69mfpbL8eLZsJExHsnGKNivy8cNWekj5NNoorvslsRMacRapB7mL36Tm8MpImLA69XOQFBfTbaSIXJSQxseW8DTxmd9Ab%2BGeeAajY6F%2B6JIp%2FoYEb3JponE01fddHFmxuAS6tjGNyZQ1ifflnFU2l9IOH3REzIv47HTDjDu2vY0te0wr08JqdbVBBFSeE3vJnAR0BZjThmUg0wAlcb6MllCyAkMSBeMumKaHYZkT%2F6UngnahMwkEH4AZbujNjZp%2BEFBZEpuW9asYaZ7845hIYZT8TVTsGTBUeTitkQ%2FQS2BG4Y%2F4FALqvbo71MLuelNkGOqUBBlweOELabA7xxrE22wTqTbjXOMEJGXNDSveg4FaKXcUCU%2FIcnMO9SXF6V6gNSwamMvAGWxlEfhy%2F5%2FEGsEgl5zArEBqy5HU%2Fn6Uo8U75qsRjHr5KvIPucRKUsxv10pte%2B50zdJOyYh4e7YT4Knh0Rf841lDhd%2FuuKYuVD1xsihMYs7MvOyynZp55Z2dW1SzFD4Jslnhmdmzw2bNdi6lSZ9cxKdgc&X-Amz-Signature=99a61a9a3779c735c8fca1dbd61a1192c6f563f644b97ee788c723331e2c80b6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9e832e250435cd22&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YR3N6NJO%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T114445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAMaCXVzLXdlc3QtMiJHMEUCIQDNXXrk6czuu%2FGZoGA1daJ7PUty0MMNLkF3tEsTdhSHYQIgWDG8IsncWnsLVHxeOZTxrbzMvl2Q5AwSnDDJPvr92MAqiAQIzP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJKh%2Bbha7fn7etwdbCrcA95Pnn%2F4aG53FX8auwu6Qb3iY1DZGJIPSxBiaZ3d%2BkakzmqODnmj9HczTcaYqGyQ11qU6Ogyk%2BxrjqqJm8Sj3lTDOeF0bbOJPQmtkr%2BI5mKtG2oyWOYBEf%2BhmgbdcH4g%2FBf8NmZi29paZl0H6n%2F7vx3CB5aoBbPydGL40IUqUPme05hN%2BwpWEmFiDGlq6xUqdcz8T2M1Cd4I2v%2B8B3DZJzfh6pa7HEJjiof6ibGKZ6NXn9YdsTOQXdls33uM%2ByTfso2tSvn0vxwJHalDDbfPvfpnowIHwHTYx%2B4og6cFIur3ACeOzkS7MSCz0hxDJLoaG6s69mfpbL8eLZsJExHsnGKNivy8cNWekj5NNoorvslsRMacRapB7mL36Tm8MpImLA69XOQFBfTbaSIXJSQxseW8DTxmd9Ab%2BGeeAajY6F%2B6JIp%2FoYEb3JponE01fddHFmxuAS6tjGNyZQ1ifflnFU2l9IOH3REzIv47HTDjDu2vY0te0wr08JqdbVBBFSeE3vJnAR0BZjThmUg0wAlcb6MllCyAkMSBeMumKaHYZkT%2F6UngnahMwkEH4AZbujNjZp%2BEFBZEpuW9asYaZ7845hIYZT8TVTsGTBUeTitkQ%2FQS2BG4Y%2F4FALqvbo71MLuelNkGOqUBBlweOELabA7xxrE22wTqTbjXOMEJGXNDSveg4FaKXcUCU%2FIcnMO9SXF6V6gNSwamMvAGWxlEfhy%2F5%2FEGsEgl5zArEBqy5HU%2Fn6Uo8U75qsRjHr5KvIPucRKUsxv10pte%2B50zdJOyYh4e7YT4Knh0Rf841lDhd%2FuuKYuVD1xsihMYs7MvOyynZp55Z2dW1SzFD4Jslnhmdmzw2bNdi6lSZ9cxKdgc&X-Amz-Signature=b16658506d2c178800c5c410268b8c06009fdf9fb0238b439ab65dadff20df5d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=de079f9babdc1b3a&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YR3N6NJO%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T114445Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAMaCXVzLXdlc3QtMiJHMEUCIQDNXXrk6czuu%2FGZoGA1daJ7PUty0MMNLkF3tEsTdhSHYQIgWDG8IsncWnsLVHxeOZTxrbzMvl2Q5AwSnDDJPvr92MAqiAQIzP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJKh%2Bbha7fn7etwdbCrcA95Pnn%2F4aG53FX8auwu6Qb3iY1DZGJIPSxBiaZ3d%2BkakzmqODnmj9HczTcaYqGyQ11qU6Ogyk%2BxrjqqJm8Sj3lTDOeF0bbOJPQmtkr%2BI5mKtG2oyWOYBEf%2BhmgbdcH4g%2FBf8NmZi29paZl0H6n%2F7vx3CB5aoBbPydGL40IUqUPme05hN%2BwpWEmFiDGlq6xUqdcz8T2M1Cd4I2v%2B8B3DZJzfh6pa7HEJjiof6ibGKZ6NXn9YdsTOQXdls33uM%2ByTfso2tSvn0vxwJHalDDbfPvfpnowIHwHTYx%2B4og6cFIur3ACeOzkS7MSCz0hxDJLoaG6s69mfpbL8eLZsJExHsnGKNivy8cNWekj5NNoorvslsRMacRapB7mL36Tm8MpImLA69XOQFBfTbaSIXJSQxseW8DTxmd9Ab%2BGeeAajY6F%2B6JIp%2FoYEb3JponE01fddHFmxuAS6tjGNyZQ1ifflnFU2l9IOH3REzIv47HTDjDu2vY0te0wr08JqdbVBBFSeE3vJnAR0BZjThmUg0wAlcb6MllCyAkMSBeMumKaHYZkT%2F6UngnahMwkEH4AZbujNjZp%2BEFBZEpuW9asYaZ7845hIYZT8TVTsGTBUeTitkQ%2FQS2BG4Y%2F4FALqvbo71MLuelNkGOqUBBlweOELabA7xxrE22wTqTbjXOMEJGXNDSveg4FaKXcUCU%2FIcnMO9SXF6V6gNSwamMvAGWxlEfhy%2F5%2FEGsEgl5zArEBqy5HU%2Fn6Uo8U75qsRjHr5KvIPucRKUsxv10pte%2B50zdJOyYh4e7YT4Knh0Rf841lDhd%2FuuKYuVD1xsihMYs7MvOyynZp55Z2dW1SzFD4Jslnhmdmzw2bNdi6lSZ9cxKdgc&X-Amz-Signature=82ce524483587c2c97f06a776cf5ad79130dab17c1ee7b17061a56260dcf8b13&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b19b7e14c50ae9a6&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
