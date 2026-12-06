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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RTNNTXN4%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDaL0QXhVAWYwFgix4Ez6uzSK3CrEcaB33vBDKRfnd8HgIhALNRSvVqvdICkXw49ZgMSFXf4PZuTgyYV42TXXIinpEkKogECKD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw76lgOc8UwibVXmUcq3APaHkKPEvAeD6rh7%2BIAlfgqt8pkg7cBNGZMBDzInFzcXfAhVnruBmGXhUsYjM9Or64n%2FrulmqZUGT%2FZ9Mr6VyMY3S5sQGl3y1c3oXdWHuBhPGvTqk9pebw0aFNf8pyQ8dAstMYFdIGb38S1nXqmcfjrIzBPN%2FGSK0sEh%2BZ5XDWxcFX6k7cpLuOjX0i1RIpsXRKP1jyvAl%2BdzVD6hW%2BYLQhZaJ7fnT0nwDtIuU5jFoBZ9DP9Bs7P2AzCC9RTwO10Qqb01eU4XfV66AGIRacxdomsc3wmAoVpZxAeRnoKQUNWy5d15Ds4GdshEq%2FSZd3ZmxKI%2FSDDhuMq5GhH9pGJhyq2CCLw%2F1tiiaIIYE%2Bv3zgZYmrV5VXMq%2F%2FlTW0e7OJBlCI29KdPmil3JZumMZEAYZBNrWWpShPjNWVICnKhWxNudLL0vlObDIzPamr99UI6m%2FykUQAk2qgqJukElZ%2BhShj%2BAz9yv8X7MSO9I09f%2F8jsSi3ZAUz8%2BC6P%2BtCFx8iS9QXJnGFxRhx0aABCG89x1Xpj7jGm0aKFBD%2FYOMj2vTuOkSvwAEJ7HSINajd8a%2F2%2FD0J5BX%2F2dXkbrsBMMf8UmpVLjeqsPFZflWabk7klCwSXMJCnfYBdIeyFeT7t8jDgvNLYBjqkASmTFgprXHeavpcD5pF4o8K5NyAbMeVSsslypv2r8MwWWfDcBz9JR6yEUOcV%2FVPu8WQtt%2BuQ%2FyljSsPM0oXsZR7gGo0gCmdzTcqAVnxbtwkthe2c5OmJhjqv3YjaSGSSKUZDzb5ruRFJ5jRqRNbNXuJnEgQs4VkW932qi2x4R27t12Znp2CRFMIM70IOmIGbQCEjxUTkwbDtH9A%2BSFHJIad67iXH&X-Amz-Signature=5f6c071a25d47acbefa036571c3cada875305f0cb017c0b522ce666776a2f408&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RTNNTXN4%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDaL0QXhVAWYwFgix4Ez6uzSK3CrEcaB33vBDKRfnd8HgIhALNRSvVqvdICkXw49ZgMSFXf4PZuTgyYV42TXXIinpEkKogECKD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw76lgOc8UwibVXmUcq3APaHkKPEvAeD6rh7%2BIAlfgqt8pkg7cBNGZMBDzInFzcXfAhVnruBmGXhUsYjM9Or64n%2FrulmqZUGT%2FZ9Mr6VyMY3S5sQGl3y1c3oXdWHuBhPGvTqk9pebw0aFNf8pyQ8dAstMYFdIGb38S1nXqmcfjrIzBPN%2FGSK0sEh%2BZ5XDWxcFX6k7cpLuOjX0i1RIpsXRKP1jyvAl%2BdzVD6hW%2BYLQhZaJ7fnT0nwDtIuU5jFoBZ9DP9Bs7P2AzCC9RTwO10Qqb01eU4XfV66AGIRacxdomsc3wmAoVpZxAeRnoKQUNWy5d15Ds4GdshEq%2FSZd3ZmxKI%2FSDDhuMq5GhH9pGJhyq2CCLw%2F1tiiaIIYE%2Bv3zgZYmrV5VXMq%2F%2FlTW0e7OJBlCI29KdPmil3JZumMZEAYZBNrWWpShPjNWVICnKhWxNudLL0vlObDIzPamr99UI6m%2FykUQAk2qgqJukElZ%2BhShj%2BAz9yv8X7MSO9I09f%2F8jsSi3ZAUz8%2BC6P%2BtCFx8iS9QXJnGFxRhx0aABCG89x1Xpj7jGm0aKFBD%2FYOMj2vTuOkSvwAEJ7HSINajd8a%2F2%2FD0J5BX%2F2dXkbrsBMMf8UmpVLjeqsPFZflWabk7klCwSXMJCnfYBdIeyFeT7t8jDgvNLYBjqkASmTFgprXHeavpcD5pF4o8K5NyAbMeVSsslypv2r8MwWWfDcBz9JR6yEUOcV%2FVPu8WQtt%2BuQ%2FyljSsPM0oXsZR7gGo0gCmdzTcqAVnxbtwkthe2c5OmJhjqv3YjaSGSSKUZDzb5ruRFJ5jRqRNbNXuJnEgQs4VkW932qi2x4R27t12Znp2CRFMIM70IOmIGbQCEjxUTkwbDtH9A%2BSFHJIad67iXH&X-Amz-Signature=97be0de76279bc856019ef613f5ccdd92ea8e5d8fea0168aa78205990a5b7e70&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RTNNTXN4%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDaL0QXhVAWYwFgix4Ez6uzSK3CrEcaB33vBDKRfnd8HgIhALNRSvVqvdICkXw49ZgMSFXf4PZuTgyYV42TXXIinpEkKogECKD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw76lgOc8UwibVXmUcq3APaHkKPEvAeD6rh7%2BIAlfgqt8pkg7cBNGZMBDzInFzcXfAhVnruBmGXhUsYjM9Or64n%2FrulmqZUGT%2FZ9Mr6VyMY3S5sQGl3y1c3oXdWHuBhPGvTqk9pebw0aFNf8pyQ8dAstMYFdIGb38S1nXqmcfjrIzBPN%2FGSK0sEh%2BZ5XDWxcFX6k7cpLuOjX0i1RIpsXRKP1jyvAl%2BdzVD6hW%2BYLQhZaJ7fnT0nwDtIuU5jFoBZ9DP9Bs7P2AzCC9RTwO10Qqb01eU4XfV66AGIRacxdomsc3wmAoVpZxAeRnoKQUNWy5d15Ds4GdshEq%2FSZd3ZmxKI%2FSDDhuMq5GhH9pGJhyq2CCLw%2F1tiiaIIYE%2Bv3zgZYmrV5VXMq%2F%2FlTW0e7OJBlCI29KdPmil3JZumMZEAYZBNrWWpShPjNWVICnKhWxNudLL0vlObDIzPamr99UI6m%2FykUQAk2qgqJukElZ%2BhShj%2BAz9yv8X7MSO9I09f%2F8jsSi3ZAUz8%2BC6P%2BtCFx8iS9QXJnGFxRhx0aABCG89x1Xpj7jGm0aKFBD%2FYOMj2vTuOkSvwAEJ7HSINajd8a%2F2%2FD0J5BX%2F2dXkbrsBMMf8UmpVLjeqsPFZflWabk7klCwSXMJCnfYBdIeyFeT7t8jDgvNLYBjqkASmTFgprXHeavpcD5pF4o8K5NyAbMeVSsslypv2r8MwWWfDcBz9JR6yEUOcV%2FVPu8WQtt%2BuQ%2FyljSsPM0oXsZR7gGo0gCmdzTcqAVnxbtwkthe2c5OmJhjqv3YjaSGSSKUZDzb5ruRFJ5jRqRNbNXuJnEgQs4VkW932qi2x4R27t12Znp2CRFMIM70IOmIGbQCEjxUTkwbDtH9A%2BSFHJIad67iXH&X-Amz-Signature=d2ed535f9357526f5372a64c38ce4468ca2854e8aac1970f3d828df7335ae8c3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RTNNTXN4%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDaL0QXhVAWYwFgix4Ez6uzSK3CrEcaB33vBDKRfnd8HgIhALNRSvVqvdICkXw49ZgMSFXf4PZuTgyYV42TXXIinpEkKogECKD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw76lgOc8UwibVXmUcq3APaHkKPEvAeD6rh7%2BIAlfgqt8pkg7cBNGZMBDzInFzcXfAhVnruBmGXhUsYjM9Or64n%2FrulmqZUGT%2FZ9Mr6VyMY3S5sQGl3y1c3oXdWHuBhPGvTqk9pebw0aFNf8pyQ8dAstMYFdIGb38S1nXqmcfjrIzBPN%2FGSK0sEh%2BZ5XDWxcFX6k7cpLuOjX0i1RIpsXRKP1jyvAl%2BdzVD6hW%2BYLQhZaJ7fnT0nwDtIuU5jFoBZ9DP9Bs7P2AzCC9RTwO10Qqb01eU4XfV66AGIRacxdomsc3wmAoVpZxAeRnoKQUNWy5d15Ds4GdshEq%2FSZd3ZmxKI%2FSDDhuMq5GhH9pGJhyq2CCLw%2F1tiiaIIYE%2Bv3zgZYmrV5VXMq%2F%2FlTW0e7OJBlCI29KdPmil3JZumMZEAYZBNrWWpShPjNWVICnKhWxNudLL0vlObDIzPamr99UI6m%2FykUQAk2qgqJukElZ%2BhShj%2BAz9yv8X7MSO9I09f%2F8jsSi3ZAUz8%2BC6P%2BtCFx8iS9QXJnGFxRhx0aABCG89x1Xpj7jGm0aKFBD%2FYOMj2vTuOkSvwAEJ7HSINajd8a%2F2%2FD0J5BX%2F2dXkbrsBMMf8UmpVLjeqsPFZflWabk7klCwSXMJCnfYBdIeyFeT7t8jDgvNLYBjqkASmTFgprXHeavpcD5pF4o8K5NyAbMeVSsslypv2r8MwWWfDcBz9JR6yEUOcV%2FVPu8WQtt%2BuQ%2FyljSsPM0oXsZR7gGo0gCmdzTcqAVnxbtwkthe2c5OmJhjqv3YjaSGSSKUZDzb5ruRFJ5jRqRNbNXuJnEgQs4VkW932qi2x4R27t12Znp2CRFMIM70IOmIGbQCEjxUTkwbDtH9A%2BSFHJIad67iXH&X-Amz-Signature=9d72c78ac821e5d8293396ad02b39216b69042d1dd90c9d8ee5197be9ef63618&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
