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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGBLL22M%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T150248Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDY0GIhcJnUQfhMWLmOmVoioY2s9ooxmb4MKabknV62DwIgBO7yYxvTRhPd6rU7yOGyId5lkbRd9AUV6sX3wBvpBGwqlwQIvf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEB4NsOU8rYXnX4fRCrrA7pr87m2axfFX0IGgKgKboMJQ%2FmsMx37%2F1myHh49vChnFAt3%2B9MLsTypYWrMez5kMGS71GRYCRStdyYZijM0Cag%2FnXJZpj348jEhLPXyeSR6x2Bnk48Of4KC2Uy%2BScGm9kWQlLlsdKOHKvbPdETTxNdvZUSvXROuGCEST2bxDt1Uuur26p5rParGSGPUG1tbOdEP6wcVA7D2AA%2FJoAwA1cjs6%2BEmCEvOCPAM3kcmR2zVwRm39S9aZeTD9rMhk06q6B8jlz2UK5bYoHUQMC8Mf3TFPW0AP7h0EkQfqHEfoWHHlOkgRGCkR9PSv0x6vLCuf4NWy26Rm%2BLOGZY0F205RPx0O6NKlVZhIvG0fPlEpmkoJRs0wOnOi%2BiRUiW2YHeBZoURIi2kUff%2Bz2HHoCiEZSfOazKN%2Bx15yM8dOj932%2BqAnpKmW2phKM7dXg0oFdHECyNjYiI1o8PMsUPCXQD%2FF4hlWFTabioZY7l6OMqEb4QkPQr0aWkG4t5091AG6fKnKuDyM7kAd3vAJPFvdJVKwvKZ9MoJVYuNmQQaA%2F2UmwAhEUI1gPY9Mtpn3Pi463TSzd4pPTqllCtljHj5wSTmsyPNgI8B2bKdnSgB8fhUd3gHafhrnX7u5Oy8rJgPeKYSZhLiKBj%2F4ovn7QR1MNavydkGOpYBGw4Mf7fy1WRf%2BN%2FU7Ph0Hk94%2BIA2up25m2E56KiYDcRV0pZ70VKuziNY%2BrFmetRL1AWgvqZ4tf9AH0XX9HHWX3lMLuZdAU1rzfJVf75TsVatAQjs2lSneBSS0Nz3a0p6hsz%2BG3lPjAiffJGFfAyujNXZVJrOomOiu0nzDdbSqHRJhj3cyYUrIq9aWgf4jlJNAJ1KKgYt&X-Amz-Signature=0ff18915d49b5daa9c7d6551df19c0d5e9d02df33c1f9752885db92a338bd73d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a7c0670d5af716fc&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGBLL22M%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T150248Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDY0GIhcJnUQfhMWLmOmVoioY2s9ooxmb4MKabknV62DwIgBO7yYxvTRhPd6rU7yOGyId5lkbRd9AUV6sX3wBvpBGwqlwQIvf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEB4NsOU8rYXnX4fRCrrA7pr87m2axfFX0IGgKgKboMJQ%2FmsMx37%2F1myHh49vChnFAt3%2B9MLsTypYWrMez5kMGS71GRYCRStdyYZijM0Cag%2FnXJZpj348jEhLPXyeSR6x2Bnk48Of4KC2Uy%2BScGm9kWQlLlsdKOHKvbPdETTxNdvZUSvXROuGCEST2bxDt1Uuur26p5rParGSGPUG1tbOdEP6wcVA7D2AA%2FJoAwA1cjs6%2BEmCEvOCPAM3kcmR2zVwRm39S9aZeTD9rMhk06q6B8jlz2UK5bYoHUQMC8Mf3TFPW0AP7h0EkQfqHEfoWHHlOkgRGCkR9PSv0x6vLCuf4NWy26Rm%2BLOGZY0F205RPx0O6NKlVZhIvG0fPlEpmkoJRs0wOnOi%2BiRUiW2YHeBZoURIi2kUff%2Bz2HHoCiEZSfOazKN%2Bx15yM8dOj932%2BqAnpKmW2phKM7dXg0oFdHECyNjYiI1o8PMsUPCXQD%2FF4hlWFTabioZY7l6OMqEb4QkPQr0aWkG4t5091AG6fKnKuDyM7kAd3vAJPFvdJVKwvKZ9MoJVYuNmQQaA%2F2UmwAhEUI1gPY9Mtpn3Pi463TSzd4pPTqllCtljHj5wSTmsyPNgI8B2bKdnSgB8fhUd3gHafhrnX7u5Oy8rJgPeKYSZhLiKBj%2F4ovn7QR1MNavydkGOpYBGw4Mf7fy1WRf%2BN%2FU7Ph0Hk94%2BIA2up25m2E56KiYDcRV0pZ70VKuziNY%2BrFmetRL1AWgvqZ4tf9AH0XX9HHWX3lMLuZdAU1rzfJVf75TsVatAQjs2lSneBSS0Nz3a0p6hsz%2BG3lPjAiffJGFfAyujNXZVJrOomOiu0nzDdbSqHRJhj3cyYUrIq9aWgf4jlJNAJ1KKgYt&X-Amz-Signature=bf8fd20539146119985a96448078fc123a39241542703eeadda8d4c3513308c7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2021cb9059bb53b3&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGBLL22M%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T150248Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDY0GIhcJnUQfhMWLmOmVoioY2s9ooxmb4MKabknV62DwIgBO7yYxvTRhPd6rU7yOGyId5lkbRd9AUV6sX3wBvpBGwqlwQIvf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEB4NsOU8rYXnX4fRCrrA7pr87m2axfFX0IGgKgKboMJQ%2FmsMx37%2F1myHh49vChnFAt3%2B9MLsTypYWrMez5kMGS71GRYCRStdyYZijM0Cag%2FnXJZpj348jEhLPXyeSR6x2Bnk48Of4KC2Uy%2BScGm9kWQlLlsdKOHKvbPdETTxNdvZUSvXROuGCEST2bxDt1Uuur26p5rParGSGPUG1tbOdEP6wcVA7D2AA%2FJoAwA1cjs6%2BEmCEvOCPAM3kcmR2zVwRm39S9aZeTD9rMhk06q6B8jlz2UK5bYoHUQMC8Mf3TFPW0AP7h0EkQfqHEfoWHHlOkgRGCkR9PSv0x6vLCuf4NWy26Rm%2BLOGZY0F205RPx0O6NKlVZhIvG0fPlEpmkoJRs0wOnOi%2BiRUiW2YHeBZoURIi2kUff%2Bz2HHoCiEZSfOazKN%2Bx15yM8dOj932%2BqAnpKmW2phKM7dXg0oFdHECyNjYiI1o8PMsUPCXQD%2FF4hlWFTabioZY7l6OMqEb4QkPQr0aWkG4t5091AG6fKnKuDyM7kAd3vAJPFvdJVKwvKZ9MoJVYuNmQQaA%2F2UmwAhEUI1gPY9Mtpn3Pi463TSzd4pPTqllCtljHj5wSTmsyPNgI8B2bKdnSgB8fhUd3gHafhrnX7u5Oy8rJgPeKYSZhLiKBj%2F4ovn7QR1MNavydkGOpYBGw4Mf7fy1WRf%2BN%2FU7Ph0Hk94%2BIA2up25m2E56KiYDcRV0pZ70VKuziNY%2BrFmetRL1AWgvqZ4tf9AH0XX9HHWX3lMLuZdAU1rzfJVf75TsVatAQjs2lSneBSS0Nz3a0p6hsz%2BG3lPjAiffJGFfAyujNXZVJrOomOiu0nzDdbSqHRJhj3cyYUrIq9aWgf4jlJNAJ1KKgYt&X-Amz-Signature=3f6079a002ebb735a1a0d01fec7f1f32ce0435967ba13acd8f9f88ab6cb3218d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a9439ac99715933a&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XGBLL22M%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T150248Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDY0GIhcJnUQfhMWLmOmVoioY2s9ooxmb4MKabknV62DwIgBO7yYxvTRhPd6rU7yOGyId5lkbRd9AUV6sX3wBvpBGwqlwQIvf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEB4NsOU8rYXnX4fRCrrA7pr87m2axfFX0IGgKgKboMJQ%2FmsMx37%2F1myHh49vChnFAt3%2B9MLsTypYWrMez5kMGS71GRYCRStdyYZijM0Cag%2FnXJZpj348jEhLPXyeSR6x2Bnk48Of4KC2Uy%2BScGm9kWQlLlsdKOHKvbPdETTxNdvZUSvXROuGCEST2bxDt1Uuur26p5rParGSGPUG1tbOdEP6wcVA7D2AA%2FJoAwA1cjs6%2BEmCEvOCPAM3kcmR2zVwRm39S9aZeTD9rMhk06q6B8jlz2UK5bYoHUQMC8Mf3TFPW0AP7h0EkQfqHEfoWHHlOkgRGCkR9PSv0x6vLCuf4NWy26Rm%2BLOGZY0F205RPx0O6NKlVZhIvG0fPlEpmkoJRs0wOnOi%2BiRUiW2YHeBZoURIi2kUff%2Bz2HHoCiEZSfOazKN%2Bx15yM8dOj932%2BqAnpKmW2phKM7dXg0oFdHECyNjYiI1o8PMsUPCXQD%2FF4hlWFTabioZY7l6OMqEb4QkPQr0aWkG4t5091AG6fKnKuDyM7kAd3vAJPFvdJVKwvKZ9MoJVYuNmQQaA%2F2UmwAhEUI1gPY9Mtpn3Pi463TSzd4pPTqllCtljHj5wSTmsyPNgI8B2bKdnSgB8fhUd3gHafhrnX7u5Oy8rJgPeKYSZhLiKBj%2F4ovn7QR1MNavydkGOpYBGw4Mf7fy1WRf%2BN%2FU7Ph0Hk94%2BIA2up25m2E56KiYDcRV0pZ70VKuziNY%2BrFmetRL1AWgvqZ4tf9AH0XX9HHWX3lMLuZdAU1rzfJVf75TsVatAQjs2lSneBSS0Nz3a0p6hsz%2BG3lPjAiffJGFfAyujNXZVJrOomOiu0nzDdbSqHRJhj3cyYUrIq9aWgf4jlJNAJ1KKgYt&X-Amz-Signature=162aed62abf81c52cc62ba84fdb0e3ead2b82ad91956cd0452971211efd8f497&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0ec435f1ae271c83&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
