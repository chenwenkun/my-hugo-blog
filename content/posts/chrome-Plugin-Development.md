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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZOFOK7DQ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T225546Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJHMEUCIQDW41YnDk8%2BQfdtRuax%2BTd9rpx1eQ3NDPWzGwNPjhaAkwIgYKrok4V54ywv4qiqLSJ%2BE8n2I2ozuWN6R1z4Xt9pBQEqlwQI3v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGp%2F5b6Uf%2F72WxpylSrrAyPpp2SDDoval0lGj4mpgqDnGNZVxr4c%2Fw7n9Iv0xYoin2sMOFOOZtKal9ZL60ZRFAaosU5ophQ%2FJfqYI%2BylXisa0z7m77po1TXh5coGa61%2Bh%2BqDAfs%2B6W%2FC02QaSBZjWPROvtCK8wT%2FdhTN2360HIh4rfAO5dGBqggrNoIy0lfkn2EWkGewdN%2F%2BaDZfJtFa%2FHNXUpDW3tLEEZefTvXJ6lXqbBeFH5nHz6lHUILn%2FCzgWyrYv%2F9T1zA19Lz5u%2F%2BWVxyPQ8hTFZ6P79oImPEZ3wMnTMrs1VVSWiTRkHOYQykhz70U2so3eRjLWDGRRu75mdD%2FJ67i5IJQGYuRTkw61osj5qNLe5fdsbWHd28cvj%2BkOp7r71HR%2FZnmloSEBnENVNKqOWD9a%2B6u1lw8ZXLRk3gj0K%2FpCi%2Buu4LxWyZUdO%2BD6lYllh3H7RtRMe7criJgR%2Bf%2FYESMnzmnsErKTGKAVgF%2BN3EGzY2lxVNZGjyL6TsGLn0pmeZFwyFM6sUYhIlcsOVx8XpKMU2I00TctBCKaLia6DqnuxFN9XyU4PepfZRQmT4BW7zbmt16jLpPBXYuE59UGNBQvs%2BHayqruGVylTn7t9l5MsudnHXj4caSdembZVG2q98XUOWrSHhR06qiJE5oQ2p3gwq5YfCgMPLX0NkGOpYB9sc5Gf%2BibALvWOk2Nx%2FpnJgNAjgLEH2Sa6e8AotUvqanqIM6LiNbt4YUtoBzb4Ufwri0JPOWMHi7XcZXDyiTRiflHubrn8HOHIdgu7dL8XYmm7m3CTIorm7mDrgoj25NT8Rz3VnrlcmrrH%2B0KFI3PvlqfzDJmdha9PMtjJr7zFVamAd5RbZJna2vtP88jBmLA2Qn9ZWM&X-Amz-Signature=15726d41f812de5cf04e7dd503493ffa9e0d09424779fadfb78ca16486c36fea&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a047ab6b79dd8aa5&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZOFOK7DQ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T225546Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJHMEUCIQDW41YnDk8%2BQfdtRuax%2BTd9rpx1eQ3NDPWzGwNPjhaAkwIgYKrok4V54ywv4qiqLSJ%2BE8n2I2ozuWN6R1z4Xt9pBQEqlwQI3v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGp%2F5b6Uf%2F72WxpylSrrAyPpp2SDDoval0lGj4mpgqDnGNZVxr4c%2Fw7n9Iv0xYoin2sMOFOOZtKal9ZL60ZRFAaosU5ophQ%2FJfqYI%2BylXisa0z7m77po1TXh5coGa61%2Bh%2BqDAfs%2B6W%2FC02QaSBZjWPROvtCK8wT%2FdhTN2360HIh4rfAO5dGBqggrNoIy0lfkn2EWkGewdN%2F%2BaDZfJtFa%2FHNXUpDW3tLEEZefTvXJ6lXqbBeFH5nHz6lHUILn%2FCzgWyrYv%2F9T1zA19Lz5u%2F%2BWVxyPQ8hTFZ6P79oImPEZ3wMnTMrs1VVSWiTRkHOYQykhz70U2so3eRjLWDGRRu75mdD%2FJ67i5IJQGYuRTkw61osj5qNLe5fdsbWHd28cvj%2BkOp7r71HR%2FZnmloSEBnENVNKqOWD9a%2B6u1lw8ZXLRk3gj0K%2FpCi%2Buu4LxWyZUdO%2BD6lYllh3H7RtRMe7criJgR%2Bf%2FYESMnzmnsErKTGKAVgF%2BN3EGzY2lxVNZGjyL6TsGLn0pmeZFwyFM6sUYhIlcsOVx8XpKMU2I00TctBCKaLia6DqnuxFN9XyU4PepfZRQmT4BW7zbmt16jLpPBXYuE59UGNBQvs%2BHayqruGVylTn7t9l5MsudnHXj4caSdembZVG2q98XUOWrSHhR06qiJE5oQ2p3gwq5YfCgMPLX0NkGOpYB9sc5Gf%2BibALvWOk2Nx%2FpnJgNAjgLEH2Sa6e8AotUvqanqIM6LiNbt4YUtoBzb4Ufwri0JPOWMHi7XcZXDyiTRiflHubrn8HOHIdgu7dL8XYmm7m3CTIorm7mDrgoj25NT8Rz3VnrlcmrrH%2B0KFI3PvlqfzDJmdha9PMtjJr7zFVamAd5RbZJna2vtP88jBmLA2Qn9ZWM&X-Amz-Signature=8f695d530feaf63047f6e850cc7eb986de629862e8e572936ed90162f3c9e0a2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e0b6f4b4db1b7c93&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZOFOK7DQ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T225546Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJHMEUCIQDW41YnDk8%2BQfdtRuax%2BTd9rpx1eQ3NDPWzGwNPjhaAkwIgYKrok4V54ywv4qiqLSJ%2BE8n2I2ozuWN6R1z4Xt9pBQEqlwQI3v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGp%2F5b6Uf%2F72WxpylSrrAyPpp2SDDoval0lGj4mpgqDnGNZVxr4c%2Fw7n9Iv0xYoin2sMOFOOZtKal9ZL60ZRFAaosU5ophQ%2FJfqYI%2BylXisa0z7m77po1TXh5coGa61%2Bh%2BqDAfs%2B6W%2FC02QaSBZjWPROvtCK8wT%2FdhTN2360HIh4rfAO5dGBqggrNoIy0lfkn2EWkGewdN%2F%2BaDZfJtFa%2FHNXUpDW3tLEEZefTvXJ6lXqbBeFH5nHz6lHUILn%2FCzgWyrYv%2F9T1zA19Lz5u%2F%2BWVxyPQ8hTFZ6P79oImPEZ3wMnTMrs1VVSWiTRkHOYQykhz70U2so3eRjLWDGRRu75mdD%2FJ67i5IJQGYuRTkw61osj5qNLe5fdsbWHd28cvj%2BkOp7r71HR%2FZnmloSEBnENVNKqOWD9a%2B6u1lw8ZXLRk3gj0K%2FpCi%2Buu4LxWyZUdO%2BD6lYllh3H7RtRMe7criJgR%2Bf%2FYESMnzmnsErKTGKAVgF%2BN3EGzY2lxVNZGjyL6TsGLn0pmeZFwyFM6sUYhIlcsOVx8XpKMU2I00TctBCKaLia6DqnuxFN9XyU4PepfZRQmT4BW7zbmt16jLpPBXYuE59UGNBQvs%2BHayqruGVylTn7t9l5MsudnHXj4caSdembZVG2q98XUOWrSHhR06qiJE5oQ2p3gwq5YfCgMPLX0NkGOpYB9sc5Gf%2BibALvWOk2Nx%2FpnJgNAjgLEH2Sa6e8AotUvqanqIM6LiNbt4YUtoBzb4Ufwri0JPOWMHi7XcZXDyiTRiflHubrn8HOHIdgu7dL8XYmm7m3CTIorm7mDrgoj25NT8Rz3VnrlcmrrH%2B0KFI3PvlqfzDJmdha9PMtjJr7zFVamAd5RbZJna2vtP88jBmLA2Qn9ZWM&X-Amz-Signature=8f68ddc0958819804478eb82b5437d8e6b163bcf8a4bc731d81464e6cc0d7a87&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6f34b7958d03c2cf&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZOFOK7DQ%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T225546Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJHMEUCIQDW41YnDk8%2BQfdtRuax%2BTd9rpx1eQ3NDPWzGwNPjhaAkwIgYKrok4V54ywv4qiqLSJ%2BE8n2I2ozuWN6R1z4Xt9pBQEqlwQI3v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGp%2F5b6Uf%2F72WxpylSrrAyPpp2SDDoval0lGj4mpgqDnGNZVxr4c%2Fw7n9Iv0xYoin2sMOFOOZtKal9ZL60ZRFAaosU5ophQ%2FJfqYI%2BylXisa0z7m77po1TXh5coGa61%2Bh%2BqDAfs%2B6W%2FC02QaSBZjWPROvtCK8wT%2FdhTN2360HIh4rfAO5dGBqggrNoIy0lfkn2EWkGewdN%2F%2BaDZfJtFa%2FHNXUpDW3tLEEZefTvXJ6lXqbBeFH5nHz6lHUILn%2FCzgWyrYv%2F9T1zA19Lz5u%2F%2BWVxyPQ8hTFZ6P79oImPEZ3wMnTMrs1VVSWiTRkHOYQykhz70U2so3eRjLWDGRRu75mdD%2FJ67i5IJQGYuRTkw61osj5qNLe5fdsbWHd28cvj%2BkOp7r71HR%2FZnmloSEBnENVNKqOWD9a%2B6u1lw8ZXLRk3gj0K%2FpCi%2Buu4LxWyZUdO%2BD6lYllh3H7RtRMe7criJgR%2Bf%2FYESMnzmnsErKTGKAVgF%2BN3EGzY2lxVNZGjyL6TsGLn0pmeZFwyFM6sUYhIlcsOVx8XpKMU2I00TctBCKaLia6DqnuxFN9XyU4PepfZRQmT4BW7zbmt16jLpPBXYuE59UGNBQvs%2BHayqruGVylTn7t9l5MsudnHXj4caSdembZVG2q98XUOWrSHhR06qiJE5oQ2p3gwq5YfCgMPLX0NkGOpYB9sc5Gf%2BibALvWOk2Nx%2FpnJgNAjgLEH2Sa6e8AotUvqanqIM6LiNbt4YUtoBzb4Ufwri0JPOWMHi7XcZXDyiTRiflHubrn8HOHIdgu7dL8XYmm7m3CTIorm7mDrgoj25NT8Rz3VnrlcmrrH%2B0KFI3PvlqfzDJmdha9PMtjJr7zFVamAd5RbZJna2vtP88jBmLA2Qn9ZWM&X-Amz-Signature=cbf11032dcdb4856451bc56b86699b4e20b370e3677af6894a8c5f82cd8712bc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=90dbe2175766dd45&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
