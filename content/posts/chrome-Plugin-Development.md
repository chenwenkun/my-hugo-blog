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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664FUQUB6R%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T141120Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAwaCXVzLXdlc3QtMiJHMEUCIBtn8UODjWVdhXP8X1244uPPBpPcR4aDvRrULUfT7GuyAiEAibAMngO6mZXUpwN%2B%2BNjskCZlUVHV%2FQKJRTMg6ufrQQoqlwQI1f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEGkNRTwqGRZBZkI7CrrA%2FWmfypTBYfRtWkFzmR9waKJb4Jv8TbCncoVftr6Uxt1kQDUFjq%2FZNnMes0IhPW8r%2FKjvLfuvpR64wrNkSBCgfF5VS3hQFLczzzk%2F4t6FARoikrE%2Be6kjPDHTYyr1wJpG6TcsVR4R4lHPTvzZDQ8TVlXSD%2F%2FrfeBWzjaVbYxhuhjsHdM0aN6n%2B2hHmszyrEjBkzHItJ6HQJ8aD%2Bq5r6ypUFmzFZp4y9r7gUK%2BFUl778aN%2BH6yajkONkxcuORAif1R8HiJEipAlHSwEvEP%2FK15ove7DrfyF0Zl87fhWB9RfGNPjtSXXl%2BLwDZRvY4JAgnMvFZxNWBXVCKUIDMR4RXl1RuyH3%2FBEjJqxI7tQvTXYnEXNWKpacpw0Q2nw5G3MnE3hzIcU2gmauaKvCce4aqtsPwW9R48qr7RBlt11mVcTaFR2UtbkVS4QzSgcpDivbHzT%2BI6nRTp%2FS9AtU%2F3ySt%2FB5LKIomJMs6o8xjA45sqpK4ykaIOUB9LCle4hVSKG4nzZCy6gHbJLJG2sjjhMpFNd9Ua8Bz2vrBGiXGtBZlaHaC03jvVUahX7ekYKHrSI0iuYmU2P3o75rLfy1Wd%2FOY515Cw%2F5ICUK1d5OkQNvtEmDszPhZnJGGvawZ7EuWz0A6mTEUVSMG8wOPy20wMK%2B8ztkGOpYBOj6%2FijussUAsYAsFfk1u4KqgMXjPk%2Bv2Gujb0COHhKmhLABxErBtOsol2YOXnEJhzJRjAUNqOjJJo8hzSQ19oRNQoi9UHJsPZhB2uvsn94YgQXnvDok1KCjYDafbdZxTaJH4AlGtVqavhyc4cqhvTvp51JjdgPEXSK7DZmYSelHQjcnTOdVNmvwUTrjBgQiHEfWtp%2FtK&X-Amz-Signature=97e436e0fce3d66d893cb6fd422bdc92be30110d8d865157bd13226767af5819&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=413128c7a39522ef&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664FUQUB6R%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T141120Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAwaCXVzLXdlc3QtMiJHMEUCIBtn8UODjWVdhXP8X1244uPPBpPcR4aDvRrULUfT7GuyAiEAibAMngO6mZXUpwN%2B%2BNjskCZlUVHV%2FQKJRTMg6ufrQQoqlwQI1f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEGkNRTwqGRZBZkI7CrrA%2FWmfypTBYfRtWkFzmR9waKJb4Jv8TbCncoVftr6Uxt1kQDUFjq%2FZNnMes0IhPW8r%2FKjvLfuvpR64wrNkSBCgfF5VS3hQFLczzzk%2F4t6FARoikrE%2Be6kjPDHTYyr1wJpG6TcsVR4R4lHPTvzZDQ8TVlXSD%2F%2FrfeBWzjaVbYxhuhjsHdM0aN6n%2B2hHmszyrEjBkzHItJ6HQJ8aD%2Bq5r6ypUFmzFZp4y9r7gUK%2BFUl778aN%2BH6yajkONkxcuORAif1R8HiJEipAlHSwEvEP%2FK15ove7DrfyF0Zl87fhWB9RfGNPjtSXXl%2BLwDZRvY4JAgnMvFZxNWBXVCKUIDMR4RXl1RuyH3%2FBEjJqxI7tQvTXYnEXNWKpacpw0Q2nw5G3MnE3hzIcU2gmauaKvCce4aqtsPwW9R48qr7RBlt11mVcTaFR2UtbkVS4QzSgcpDivbHzT%2BI6nRTp%2FS9AtU%2F3ySt%2FB5LKIomJMs6o8xjA45sqpK4ykaIOUB9LCle4hVSKG4nzZCy6gHbJLJG2sjjhMpFNd9Ua8Bz2vrBGiXGtBZlaHaC03jvVUahX7ekYKHrSI0iuYmU2P3o75rLfy1Wd%2FOY515Cw%2F5ICUK1d5OkQNvtEmDszPhZnJGGvawZ7EuWz0A6mTEUVSMG8wOPy20wMK%2B8ztkGOpYBOj6%2FijussUAsYAsFfk1u4KqgMXjPk%2Bv2Gujb0COHhKmhLABxErBtOsol2YOXnEJhzJRjAUNqOjJJo8hzSQ19oRNQoi9UHJsPZhB2uvsn94YgQXnvDok1KCjYDafbdZxTaJH4AlGtVqavhyc4cqhvTvp51JjdgPEXSK7DZmYSelHQjcnTOdVNmvwUTrjBgQiHEfWtp%2FtK&X-Amz-Signature=b680eb58c81021ebc4c652c67cdb0dc219743c65d237a752388ba91eee0a16d4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3c986fae49eccc2d&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664FUQUB6R%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T141120Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAwaCXVzLXdlc3QtMiJHMEUCIBtn8UODjWVdhXP8X1244uPPBpPcR4aDvRrULUfT7GuyAiEAibAMngO6mZXUpwN%2B%2BNjskCZlUVHV%2FQKJRTMg6ufrQQoqlwQI1f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEGkNRTwqGRZBZkI7CrrA%2FWmfypTBYfRtWkFzmR9waKJb4Jv8TbCncoVftr6Uxt1kQDUFjq%2FZNnMes0IhPW8r%2FKjvLfuvpR64wrNkSBCgfF5VS3hQFLczzzk%2F4t6FARoikrE%2Be6kjPDHTYyr1wJpG6TcsVR4R4lHPTvzZDQ8TVlXSD%2F%2FrfeBWzjaVbYxhuhjsHdM0aN6n%2B2hHmszyrEjBkzHItJ6HQJ8aD%2Bq5r6ypUFmzFZp4y9r7gUK%2BFUl778aN%2BH6yajkONkxcuORAif1R8HiJEipAlHSwEvEP%2FK15ove7DrfyF0Zl87fhWB9RfGNPjtSXXl%2BLwDZRvY4JAgnMvFZxNWBXVCKUIDMR4RXl1RuyH3%2FBEjJqxI7tQvTXYnEXNWKpacpw0Q2nw5G3MnE3hzIcU2gmauaKvCce4aqtsPwW9R48qr7RBlt11mVcTaFR2UtbkVS4QzSgcpDivbHzT%2BI6nRTp%2FS9AtU%2F3ySt%2FB5LKIomJMs6o8xjA45sqpK4ykaIOUB9LCle4hVSKG4nzZCy6gHbJLJG2sjjhMpFNd9Ua8Bz2vrBGiXGtBZlaHaC03jvVUahX7ekYKHrSI0iuYmU2P3o75rLfy1Wd%2FOY515Cw%2F5ICUK1d5OkQNvtEmDszPhZnJGGvawZ7EuWz0A6mTEUVSMG8wOPy20wMK%2B8ztkGOpYBOj6%2FijussUAsYAsFfk1u4KqgMXjPk%2Bv2Gujb0COHhKmhLABxErBtOsol2YOXnEJhzJRjAUNqOjJJo8hzSQ19oRNQoi9UHJsPZhB2uvsn94YgQXnvDok1KCjYDafbdZxTaJH4AlGtVqavhyc4cqhvTvp51JjdgPEXSK7DZmYSelHQjcnTOdVNmvwUTrjBgQiHEfWtp%2FtK&X-Amz-Signature=73ca1345e19193503a14b401dd1062dcac536cc4df509a378d3bdb53961cdc32&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=db20c844de962503&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664FUQUB6R%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T141120Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAwaCXVzLXdlc3QtMiJHMEUCIBtn8UODjWVdhXP8X1244uPPBpPcR4aDvRrULUfT7GuyAiEAibAMngO6mZXUpwN%2B%2BNjskCZlUVHV%2FQKJRTMg6ufrQQoqlwQI1f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEGkNRTwqGRZBZkI7CrrA%2FWmfypTBYfRtWkFzmR9waKJb4Jv8TbCncoVftr6Uxt1kQDUFjq%2FZNnMes0IhPW8r%2FKjvLfuvpR64wrNkSBCgfF5VS3hQFLczzzk%2F4t6FARoikrE%2Be6kjPDHTYyr1wJpG6TcsVR4R4lHPTvzZDQ8TVlXSD%2F%2FrfeBWzjaVbYxhuhjsHdM0aN6n%2B2hHmszyrEjBkzHItJ6HQJ8aD%2Bq5r6ypUFmzFZp4y9r7gUK%2BFUl778aN%2BH6yajkONkxcuORAif1R8HiJEipAlHSwEvEP%2FK15ove7DrfyF0Zl87fhWB9RfGNPjtSXXl%2BLwDZRvY4JAgnMvFZxNWBXVCKUIDMR4RXl1RuyH3%2FBEjJqxI7tQvTXYnEXNWKpacpw0Q2nw5G3MnE3hzIcU2gmauaKvCce4aqtsPwW9R48qr7RBlt11mVcTaFR2UtbkVS4QzSgcpDivbHzT%2BI6nRTp%2FS9AtU%2F3ySt%2FB5LKIomJMs6o8xjA45sqpK4ykaIOUB9LCle4hVSKG4nzZCy6gHbJLJG2sjjhMpFNd9Ua8Bz2vrBGiXGtBZlaHaC03jvVUahX7ekYKHrSI0iuYmU2P3o75rLfy1Wd%2FOY515Cw%2F5ICUK1d5OkQNvtEmDszPhZnJGGvawZ7EuWz0A6mTEUVSMG8wOPy20wMK%2B8ztkGOpYBOj6%2FijussUAsYAsFfk1u4KqgMXjPk%2Bv2Gujb0COHhKmhLABxErBtOsol2YOXnEJhzJRjAUNqOjJJo8hzSQ19oRNQoi9UHJsPZhB2uvsn94YgQXnvDok1KCjYDafbdZxTaJH4AlGtVqavhyc4cqhvTvp51JjdgPEXSK7DZmYSelHQjcnTOdVNmvwUTrjBgQiHEfWtp%2FtK&X-Amz-Signature=9b7c9718bb81df6ac00e654b0e4f1478863d55aec264ae6e025b4eea111222ba&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ca2d3ff044a02eb0&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
