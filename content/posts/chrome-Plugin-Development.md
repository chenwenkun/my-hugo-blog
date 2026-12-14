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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YVDFS7VY%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T235046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDqiI6P%2FxPSrzZy53Tdfj3YF6WLFFBZAfD5viGis%2F7%2FIgIhAItvo8eMBydCzP1toe2VSqgJEieIV6A%2BIZ6efGKZtI10Kv8DCHcQABoMNjM3NDIzMTgzODA1Igx91fq7%2BE%2Bu56bgP%2F4q3ANLmNGo0QezOT88YSJCCygztY3hg6w7v5X2gZkQXHMrX%2BHvK67zp%2FuYl0x9AipWCOJ4X7mT4QYE0pOJQX2JANmP%2BoKy1A9qgAuwGbOFBsn4zS199fPZqkCRctLuxZI8nVaov5G9Wm%2BiDQfcIGDleiWooczmfFUwcLotp8u7LG3wx91in3wza6fEnVwj%2BrlCWvaGfcPmynAwD2Bn9O4fAfRA%2BZdUyr53%2Fq6HqD0IXZPoWOKiIhHPalq%2FfGvDq6wSUj%2BvUQzCLasRfU9FYf%2BBUXMUaHkSVWkIS3xZCLbBFrXnqahsB4Rq2k%2Fe8C90m9G5FeriKBEU1LX05vL3HymNp9ljIb15k3dKRaOrfPB%2FUlZ3iexsqL4HhIoqyZUubk%2BzXOhrga9cbN0hIoLZ5L3kcxMo4inkiTkc8VnJsCdHvELtlP9FigFnooid88%2BWkSstQtQmEQnxjzj%2F78OHioEZyqLvvJ9UvOcfQ9iKRygem3lNiuAxS9NT3uIDaraQLCLokK0%2FdBHim2J7XgYKgeh%2FxD1%2FIHoAnBwMPI%2BIeG4OaU8EmnDdw1TeILEUsoPbmK9UQbOGxMH9kXPkQ93%2FFtIYgqpDPzOGPCc7IG1d98sqJzMyoljp3vFGGMDA1HcG6zCU14HZBjqkAV9gyb81EFvs8Q71p0oP2UViXPim4cL03o4NAdc4c3ecDsD7p1OYwvMZScoGP2HjlAy%2BTuPfmMZk3zQ2y%2F%2BJBhiiT20bhoImXDLApaMMHIL6Y2gfByLabdxnA%2FLL4nPnjA0ccf3WSk72JDGbIFDzCgH0EGWbT3YWfHdxhgD5XqxufJNG6VV3hz0X2bCHbnlS563fo1UZQYSE4hTmfEEh5%2BWz1BJm&X-Amz-Signature=cec7bf40ce87a5b973cc1dbe1e1e964c4eb7c668013aa3c65a7a2dc0576c876c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2946ac4becb2f21f&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YVDFS7VY%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T235046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDqiI6P%2FxPSrzZy53Tdfj3YF6WLFFBZAfD5viGis%2F7%2FIgIhAItvo8eMBydCzP1toe2VSqgJEieIV6A%2BIZ6efGKZtI10Kv8DCHcQABoMNjM3NDIzMTgzODA1Igx91fq7%2BE%2Bu56bgP%2F4q3ANLmNGo0QezOT88YSJCCygztY3hg6w7v5X2gZkQXHMrX%2BHvK67zp%2FuYl0x9AipWCOJ4X7mT4QYE0pOJQX2JANmP%2BoKy1A9qgAuwGbOFBsn4zS199fPZqkCRctLuxZI8nVaov5G9Wm%2BiDQfcIGDleiWooczmfFUwcLotp8u7LG3wx91in3wza6fEnVwj%2BrlCWvaGfcPmynAwD2Bn9O4fAfRA%2BZdUyr53%2Fq6HqD0IXZPoWOKiIhHPalq%2FfGvDq6wSUj%2BvUQzCLasRfU9FYf%2BBUXMUaHkSVWkIS3xZCLbBFrXnqahsB4Rq2k%2Fe8C90m9G5FeriKBEU1LX05vL3HymNp9ljIb15k3dKRaOrfPB%2FUlZ3iexsqL4HhIoqyZUubk%2BzXOhrga9cbN0hIoLZ5L3kcxMo4inkiTkc8VnJsCdHvELtlP9FigFnooid88%2BWkSstQtQmEQnxjzj%2F78OHioEZyqLvvJ9UvOcfQ9iKRygem3lNiuAxS9NT3uIDaraQLCLokK0%2FdBHim2J7XgYKgeh%2FxD1%2FIHoAnBwMPI%2BIeG4OaU8EmnDdw1TeILEUsoPbmK9UQbOGxMH9kXPkQ93%2FFtIYgqpDPzOGPCc7IG1d98sqJzMyoljp3vFGGMDA1HcG6zCU14HZBjqkAV9gyb81EFvs8Q71p0oP2UViXPim4cL03o4NAdc4c3ecDsD7p1OYwvMZScoGP2HjlAy%2BTuPfmMZk3zQ2y%2F%2BJBhiiT20bhoImXDLApaMMHIL6Y2gfByLabdxnA%2FLL4nPnjA0ccf3WSk72JDGbIFDzCgH0EGWbT3YWfHdxhgD5XqxufJNG6VV3hz0X2bCHbnlS563fo1UZQYSE4hTmfEEh5%2BWz1BJm&X-Amz-Signature=40f4b9ab6bc4584c1b439908af56daa80ca29aa84c3a37cc3b6e91fe062b6152&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=601dd3bbe81be21e&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YVDFS7VY%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T235046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDqiI6P%2FxPSrzZy53Tdfj3YF6WLFFBZAfD5viGis%2F7%2FIgIhAItvo8eMBydCzP1toe2VSqgJEieIV6A%2BIZ6efGKZtI10Kv8DCHcQABoMNjM3NDIzMTgzODA1Igx91fq7%2BE%2Bu56bgP%2F4q3ANLmNGo0QezOT88YSJCCygztY3hg6w7v5X2gZkQXHMrX%2BHvK67zp%2FuYl0x9AipWCOJ4X7mT4QYE0pOJQX2JANmP%2BoKy1A9qgAuwGbOFBsn4zS199fPZqkCRctLuxZI8nVaov5G9Wm%2BiDQfcIGDleiWooczmfFUwcLotp8u7LG3wx91in3wza6fEnVwj%2BrlCWvaGfcPmynAwD2Bn9O4fAfRA%2BZdUyr53%2Fq6HqD0IXZPoWOKiIhHPalq%2FfGvDq6wSUj%2BvUQzCLasRfU9FYf%2BBUXMUaHkSVWkIS3xZCLbBFrXnqahsB4Rq2k%2Fe8C90m9G5FeriKBEU1LX05vL3HymNp9ljIb15k3dKRaOrfPB%2FUlZ3iexsqL4HhIoqyZUubk%2BzXOhrga9cbN0hIoLZ5L3kcxMo4inkiTkc8VnJsCdHvELtlP9FigFnooid88%2BWkSstQtQmEQnxjzj%2F78OHioEZyqLvvJ9UvOcfQ9iKRygem3lNiuAxS9NT3uIDaraQLCLokK0%2FdBHim2J7XgYKgeh%2FxD1%2FIHoAnBwMPI%2BIeG4OaU8EmnDdw1TeILEUsoPbmK9UQbOGxMH9kXPkQ93%2FFtIYgqpDPzOGPCc7IG1d98sqJzMyoljp3vFGGMDA1HcG6zCU14HZBjqkAV9gyb81EFvs8Q71p0oP2UViXPim4cL03o4NAdc4c3ecDsD7p1OYwvMZScoGP2HjlAy%2BTuPfmMZk3zQ2y%2F%2BJBhiiT20bhoImXDLApaMMHIL6Y2gfByLabdxnA%2FLL4nPnjA0ccf3WSk72JDGbIFDzCgH0EGWbT3YWfHdxhgD5XqxufJNG6VV3hz0X2bCHbnlS563fo1UZQYSE4hTmfEEh5%2BWz1BJm&X-Amz-Signature=d0eb459ad3bab941162a4f1917d97f3e2e456327981ac0a8bd20fb59ccf564b3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=73e907fca4ab1d5b&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YVDFS7VY%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T235046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDqiI6P%2FxPSrzZy53Tdfj3YF6WLFFBZAfD5viGis%2F7%2FIgIhAItvo8eMBydCzP1toe2VSqgJEieIV6A%2BIZ6efGKZtI10Kv8DCHcQABoMNjM3NDIzMTgzODA1Igx91fq7%2BE%2Bu56bgP%2F4q3ANLmNGo0QezOT88YSJCCygztY3hg6w7v5X2gZkQXHMrX%2BHvK67zp%2FuYl0x9AipWCOJ4X7mT4QYE0pOJQX2JANmP%2BoKy1A9qgAuwGbOFBsn4zS199fPZqkCRctLuxZI8nVaov5G9Wm%2BiDQfcIGDleiWooczmfFUwcLotp8u7LG3wx91in3wza6fEnVwj%2BrlCWvaGfcPmynAwD2Bn9O4fAfRA%2BZdUyr53%2Fq6HqD0IXZPoWOKiIhHPalq%2FfGvDq6wSUj%2BvUQzCLasRfU9FYf%2BBUXMUaHkSVWkIS3xZCLbBFrXnqahsB4Rq2k%2Fe8C90m9G5FeriKBEU1LX05vL3HymNp9ljIb15k3dKRaOrfPB%2FUlZ3iexsqL4HhIoqyZUubk%2BzXOhrga9cbN0hIoLZ5L3kcxMo4inkiTkc8VnJsCdHvELtlP9FigFnooid88%2BWkSstQtQmEQnxjzj%2F78OHioEZyqLvvJ9UvOcfQ9iKRygem3lNiuAxS9NT3uIDaraQLCLokK0%2FdBHim2J7XgYKgeh%2FxD1%2FIHoAnBwMPI%2BIeG4OaU8EmnDdw1TeILEUsoPbmK9UQbOGxMH9kXPkQ93%2FFtIYgqpDPzOGPCc7IG1d98sqJzMyoljp3vFGGMDA1HcG6zCU14HZBjqkAV9gyb81EFvs8Q71p0oP2UViXPim4cL03o4NAdc4c3ecDsD7p1OYwvMZScoGP2HjlAy%2BTuPfmMZk3zQ2y%2F%2BJBhiiT20bhoImXDLApaMMHIL6Y2gfByLabdxnA%2FLL4nPnjA0ccf3WSk72JDGbIFDzCgH0EGWbT3YWfHdxhgD5XqxufJNG6VV3hz0X2bCHbnlS563fo1UZQYSE4hTmfEEh5%2BWz1BJm&X-Amz-Signature=6559739bc8eefe17a448952156ab1ef0a26a299921eb8dc9045c1893a687b7b9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=21ae11728445da43&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
