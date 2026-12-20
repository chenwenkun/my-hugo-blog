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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662Q6SMYFX%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T163002Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIQDOWG2jca07cvH8HG6eID948HYI9K9RGH%2F%2FFfFob9kWdwIgZOaItpUDhhFodscnX7tBk4PW3e8hfIhJnn0oGlnWpzwqlwQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAYiII%2FsINdI7QbggSrrA1CGA3hBFxXdt7BYKRkrQ5RKWnhyixPQV0gRq0qssOaY%2FHjW4OF%2F388ReiF1DO86wPHPDnxH%2BXeIAHKht1tisFwt4eSlWk5PYDM7ySCmfe%2FdwX6xeucYUKRWWeeNlss2XtE6lfM9VMLK6NtVNBqCWWwkx2yNWyfMbAro1TvthiaUa2a3VQbdVXGVdxl8CCuFqMhRChh2DRCsSznpm49oTYTiN3OkUMVvOvPdR0fHbjRqA8t0imNxzXCAl8UQwqNTr7B%2FYP6UVkv%2Fnl%2BbVptUUpvhUBMz%2Fr%2ByyABlm4cm%2Bd5ZsKsNPFfdgcHWfJlxAN0Na00Mdrwe%2BfKVNiJYw%2Bb7HQtdj1Sm4wA6fSYIkaIDK81tehTYsdyYauLgtbT8QYKJs6iJOdrSiJKonBJD1p6cH3s2M4qjFv%2BTHPYjKvaL42V0U0SNUca6U4sWn9KiOMRtIrswKcDmPmjptY85Eu3cyqKqpyEVtMCbL8Hy%2BMbWVur3AFT1QVW6XDaENYaoIWnO4qYeySrP7zLNmey6SRrg8j0R8mzk7Z23ux%2FgsXRB7AfTxhROkB0hu6C6XK1%2B8GBLiWW4RWEdVZkgRfDsi%2FREeLM2hUZ2BGP5m%2BiuO8iHFq19RitLNysFFAm%2FmKXhlz3zY%2BcOn0%2Bsg%2FF0OV9AMLPUn9kGOpYBu5kiqzxThRht0Qbtd8HCwyXQTzIzx1QYfcSx5PSjflFB1Y6fDCvWl5q1amyJwPkrlzHhoUdF8owdqOLVVBlj44PVlGG40Y%2FLmd08keXkna9UTNcnvEWybAivzG9HZvEjWEEhm2tpQ%2Bs5VEeqVOTL3%2Fujt6rXZ1jadhIP4gWznHI70KQDlhmaYvniQ1GN6MROk73GKhdV&X-Amz-Signature=08b27dc07c5d461d29fc2fbdb5dc168cbe30efc00cd69644d64e0c58372cabac&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1eda678ba639fe87&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662Q6SMYFX%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T163002Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIQDOWG2jca07cvH8HG6eID948HYI9K9RGH%2F%2FFfFob9kWdwIgZOaItpUDhhFodscnX7tBk4PW3e8hfIhJnn0oGlnWpzwqlwQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAYiII%2FsINdI7QbggSrrA1CGA3hBFxXdt7BYKRkrQ5RKWnhyixPQV0gRq0qssOaY%2FHjW4OF%2F388ReiF1DO86wPHPDnxH%2BXeIAHKht1tisFwt4eSlWk5PYDM7ySCmfe%2FdwX6xeucYUKRWWeeNlss2XtE6lfM9VMLK6NtVNBqCWWwkx2yNWyfMbAro1TvthiaUa2a3VQbdVXGVdxl8CCuFqMhRChh2DRCsSznpm49oTYTiN3OkUMVvOvPdR0fHbjRqA8t0imNxzXCAl8UQwqNTr7B%2FYP6UVkv%2Fnl%2BbVptUUpvhUBMz%2Fr%2ByyABlm4cm%2Bd5ZsKsNPFfdgcHWfJlxAN0Na00Mdrwe%2BfKVNiJYw%2Bb7HQtdj1Sm4wA6fSYIkaIDK81tehTYsdyYauLgtbT8QYKJs6iJOdrSiJKonBJD1p6cH3s2M4qjFv%2BTHPYjKvaL42V0U0SNUca6U4sWn9KiOMRtIrswKcDmPmjptY85Eu3cyqKqpyEVtMCbL8Hy%2BMbWVur3AFT1QVW6XDaENYaoIWnO4qYeySrP7zLNmey6SRrg8j0R8mzk7Z23ux%2FgsXRB7AfTxhROkB0hu6C6XK1%2B8GBLiWW4RWEdVZkgRfDsi%2FREeLM2hUZ2BGP5m%2BiuO8iHFq19RitLNysFFAm%2FmKXhlz3zY%2BcOn0%2Bsg%2FF0OV9AMLPUn9kGOpYBu5kiqzxThRht0Qbtd8HCwyXQTzIzx1QYfcSx5PSjflFB1Y6fDCvWl5q1amyJwPkrlzHhoUdF8owdqOLVVBlj44PVlGG40Y%2FLmd08keXkna9UTNcnvEWybAivzG9HZvEjWEEhm2tpQ%2Bs5VEeqVOTL3%2Fujt6rXZ1jadhIP4gWznHI70KQDlhmaYvniQ1GN6MROk73GKhdV&X-Amz-Signature=7b4ab3ce1b033a0fe7d88613ab8416a9b5ec11668cca4fdabcbbb598ca1d6084&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d30a5db3f33fcad5&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662Q6SMYFX%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T163002Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIQDOWG2jca07cvH8HG6eID948HYI9K9RGH%2F%2FFfFob9kWdwIgZOaItpUDhhFodscnX7tBk4PW3e8hfIhJnn0oGlnWpzwqlwQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAYiII%2FsINdI7QbggSrrA1CGA3hBFxXdt7BYKRkrQ5RKWnhyixPQV0gRq0qssOaY%2FHjW4OF%2F388ReiF1DO86wPHPDnxH%2BXeIAHKht1tisFwt4eSlWk5PYDM7ySCmfe%2FdwX6xeucYUKRWWeeNlss2XtE6lfM9VMLK6NtVNBqCWWwkx2yNWyfMbAro1TvthiaUa2a3VQbdVXGVdxl8CCuFqMhRChh2DRCsSznpm49oTYTiN3OkUMVvOvPdR0fHbjRqA8t0imNxzXCAl8UQwqNTr7B%2FYP6UVkv%2Fnl%2BbVptUUpvhUBMz%2Fr%2ByyABlm4cm%2Bd5ZsKsNPFfdgcHWfJlxAN0Na00Mdrwe%2BfKVNiJYw%2Bb7HQtdj1Sm4wA6fSYIkaIDK81tehTYsdyYauLgtbT8QYKJs6iJOdrSiJKonBJD1p6cH3s2M4qjFv%2BTHPYjKvaL42V0U0SNUca6U4sWn9KiOMRtIrswKcDmPmjptY85Eu3cyqKqpyEVtMCbL8Hy%2BMbWVur3AFT1QVW6XDaENYaoIWnO4qYeySrP7zLNmey6SRrg8j0R8mzk7Z23ux%2FgsXRB7AfTxhROkB0hu6C6XK1%2B8GBLiWW4RWEdVZkgRfDsi%2FREeLM2hUZ2BGP5m%2BiuO8iHFq19RitLNysFFAm%2FmKXhlz3zY%2BcOn0%2Bsg%2FF0OV9AMLPUn9kGOpYBu5kiqzxThRht0Qbtd8HCwyXQTzIzx1QYfcSx5PSjflFB1Y6fDCvWl5q1amyJwPkrlzHhoUdF8owdqOLVVBlj44PVlGG40Y%2FLmd08keXkna9UTNcnvEWybAivzG9HZvEjWEEhm2tpQ%2Bs5VEeqVOTL3%2Fujt6rXZ1jadhIP4gWznHI70KQDlhmaYvniQ1GN6MROk73GKhdV&X-Amz-Signature=bc14994ff65474b80c4482638bd34e34652b25f8dcd521089e37520f1d0941e1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d3d5a186af8d9489&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662Q6SMYFX%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T163002Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDcaCXVzLXdlc3QtMiJHMEUCIQDOWG2jca07cvH8HG6eID948HYI9K9RGH%2F%2FFfFob9kWdwIgZOaItpUDhhFodscnX7tBk4PW3e8hfIhJnn0oGlnWpzwqlwQI%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDAYiII%2FsINdI7QbggSrrA1CGA3hBFxXdt7BYKRkrQ5RKWnhyixPQV0gRq0qssOaY%2FHjW4OF%2F388ReiF1DO86wPHPDnxH%2BXeIAHKht1tisFwt4eSlWk5PYDM7ySCmfe%2FdwX6xeucYUKRWWeeNlss2XtE6lfM9VMLK6NtVNBqCWWwkx2yNWyfMbAro1TvthiaUa2a3VQbdVXGVdxl8CCuFqMhRChh2DRCsSznpm49oTYTiN3OkUMVvOvPdR0fHbjRqA8t0imNxzXCAl8UQwqNTr7B%2FYP6UVkv%2Fnl%2BbVptUUpvhUBMz%2Fr%2ByyABlm4cm%2Bd5ZsKsNPFfdgcHWfJlxAN0Na00Mdrwe%2BfKVNiJYw%2Bb7HQtdj1Sm4wA6fSYIkaIDK81tehTYsdyYauLgtbT8QYKJs6iJOdrSiJKonBJD1p6cH3s2M4qjFv%2BTHPYjKvaL42V0U0SNUca6U4sWn9KiOMRtIrswKcDmPmjptY85Eu3cyqKqpyEVtMCbL8Hy%2BMbWVur3AFT1QVW6XDaENYaoIWnO4qYeySrP7zLNmey6SRrg8j0R8mzk7Z23ux%2FgsXRB7AfTxhROkB0hu6C6XK1%2B8GBLiWW4RWEdVZkgRfDsi%2FREeLM2hUZ2BGP5m%2BiuO8iHFq19RitLNysFFAm%2FmKXhlz3zY%2BcOn0%2Bsg%2FF0OV9AMLPUn9kGOpYBu5kiqzxThRht0Qbtd8HCwyXQTzIzx1QYfcSx5PSjflFB1Y6fDCvWl5q1amyJwPkrlzHhoUdF8owdqOLVVBlj44PVlGG40Y%2FLmd08keXkna9UTNcnvEWybAivzG9HZvEjWEEhm2tpQ%2Bs5VEeqVOTL3%2Fujt6rXZ1jadhIP4gWznHI70KQDlhmaYvniQ1GN6MROk73GKhdV&X-Amz-Signature=7e6ba05ae1d700f1cd762f639b66e11ca8f76c99a299d937357f7a33ce2f846e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=889544d0d255fc8c&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
