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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WPJBDZQ5%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T221851Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCs87SsrGVIgJe5CDAordhC6DV6loCHDMmLDxybzIdbTwIhAKh2mbm8kigVYtFVNiKZUsAoOn2eFwFaUwJFWcKZQiqxKo4ECGYQABoMNjM3NDIzMTgzODA1Igxr3g4Ye9UGIhpnhSYq6wM93eORMuSWjAFS97u0izOgvyogjgNJ1cUXec8vLvUSJq9gB7XwxRrwtSnOsbrPiZEwWdgStQSh5Xq5K%2BqDu%2FiiFeJ4vUV0n7PyU5VAGpBSExjhYJn4%2FGOqq1i0uS3qZEs%2BgX1JnoAwgxCWu2b0miWF%2FYrd5mRuDcnFW9W1niDhLb7anf8dLFW46LHNaEGQYQQZIUD9X1x26fYx%2FXgYwsB6v1Xygp7Rh1AyEc0tsuUfctzGtd2CEgAWO1L9856%2FR1iJvMTBMzT03%2B%2FbAdfIW2KFf%2BpyAQVNjaAY3O1Ydhj1nZxwqXE8wL%2BaB9w91arS1Ky4GncebjdMiEM1pbow6K0jQ4T2%2FRFkdC%2B8pjVGKTwr7h9BDC19%2B4kvKfYgvfBRvV0V45T7BeEdsDlFhDKcdk3NLhVe769%2Bd5twQEGCbHteZgI6dDA2df5%2BYSVmWja9HqeOS8Ofg4RnXMeSI5gdMbbAbg%2F7IrNjLiqfSdOPPp7n4oiFClHjvIUjbQuqO%2BS6JtJ9mdxjLZwEJeVFbfph4bRtTWPvxQa4XIgnjVjxkhpgON0irTxgr3UfWZM6Ad6ZEyRdMTi0af1jJaKEY2I7juubWfDwngUCcsX4TMHzG5x%2FjRJ8eWf3OvHvQIKENTI8FpcKxYVuuNr0VygzzjDomrbZBjqVAZp0daVrMbVsRO8mLQP%2FiyAQKoVIgRWBB2tgpzu3NaqhlIHmNNgrvo%2Fua1oTyyluAKuLBLtb0%2BYEEBNtVF3vjHcCOogrRkJC%2BcueVNJA1TJ7IvaPWouvHxHQVh5%2BY%2FZHlE3jYIbMPFz7x9zhKPg4CTKjH6AupFexSMY7U5APdZd%2BbjG55%2B8SB%2FIg62GnIo1O6FX5WxLR&X-Amz-Signature=b3410659d83b9e8ba4af4b6f2b3ae29f4cd95ff4d099761df2c23374585964ee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e1cf02251da4a43a&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WPJBDZQ5%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T221851Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCs87SsrGVIgJe5CDAordhC6DV6loCHDMmLDxybzIdbTwIhAKh2mbm8kigVYtFVNiKZUsAoOn2eFwFaUwJFWcKZQiqxKo4ECGYQABoMNjM3NDIzMTgzODA1Igxr3g4Ye9UGIhpnhSYq6wM93eORMuSWjAFS97u0izOgvyogjgNJ1cUXec8vLvUSJq9gB7XwxRrwtSnOsbrPiZEwWdgStQSh5Xq5K%2BqDu%2FiiFeJ4vUV0n7PyU5VAGpBSExjhYJn4%2FGOqq1i0uS3qZEs%2BgX1JnoAwgxCWu2b0miWF%2FYrd5mRuDcnFW9W1niDhLb7anf8dLFW46LHNaEGQYQQZIUD9X1x26fYx%2FXgYwsB6v1Xygp7Rh1AyEc0tsuUfctzGtd2CEgAWO1L9856%2FR1iJvMTBMzT03%2B%2FbAdfIW2KFf%2BpyAQVNjaAY3O1Ydhj1nZxwqXE8wL%2BaB9w91arS1Ky4GncebjdMiEM1pbow6K0jQ4T2%2FRFkdC%2B8pjVGKTwr7h9BDC19%2B4kvKfYgvfBRvV0V45T7BeEdsDlFhDKcdk3NLhVe769%2Bd5twQEGCbHteZgI6dDA2df5%2BYSVmWja9HqeOS8Ofg4RnXMeSI5gdMbbAbg%2F7IrNjLiqfSdOPPp7n4oiFClHjvIUjbQuqO%2BS6JtJ9mdxjLZwEJeVFbfph4bRtTWPvxQa4XIgnjVjxkhpgON0irTxgr3UfWZM6Ad6ZEyRdMTi0af1jJaKEY2I7juubWfDwngUCcsX4TMHzG5x%2FjRJ8eWf3OvHvQIKENTI8FpcKxYVuuNr0VygzzjDomrbZBjqVAZp0daVrMbVsRO8mLQP%2FiyAQKoVIgRWBB2tgpzu3NaqhlIHmNNgrvo%2Fua1oTyyluAKuLBLtb0%2BYEEBNtVF3vjHcCOogrRkJC%2BcueVNJA1TJ7IvaPWouvHxHQVh5%2BY%2FZHlE3jYIbMPFz7x9zhKPg4CTKjH6AupFexSMY7U5APdZd%2BbjG55%2B8SB%2FIg62GnIo1O6FX5WxLR&X-Amz-Signature=b8daa3192f15af24ef080221d592ad086ab4e85c37544e0252fdf03f9619f886&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2c566bd3b3dc1c1a&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WPJBDZQ5%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T221851Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCs87SsrGVIgJe5CDAordhC6DV6loCHDMmLDxybzIdbTwIhAKh2mbm8kigVYtFVNiKZUsAoOn2eFwFaUwJFWcKZQiqxKo4ECGYQABoMNjM3NDIzMTgzODA1Igxr3g4Ye9UGIhpnhSYq6wM93eORMuSWjAFS97u0izOgvyogjgNJ1cUXec8vLvUSJq9gB7XwxRrwtSnOsbrPiZEwWdgStQSh5Xq5K%2BqDu%2FiiFeJ4vUV0n7PyU5VAGpBSExjhYJn4%2FGOqq1i0uS3qZEs%2BgX1JnoAwgxCWu2b0miWF%2FYrd5mRuDcnFW9W1niDhLb7anf8dLFW46LHNaEGQYQQZIUD9X1x26fYx%2FXgYwsB6v1Xygp7Rh1AyEc0tsuUfctzGtd2CEgAWO1L9856%2FR1iJvMTBMzT03%2B%2FbAdfIW2KFf%2BpyAQVNjaAY3O1Ydhj1nZxwqXE8wL%2BaB9w91arS1Ky4GncebjdMiEM1pbow6K0jQ4T2%2FRFkdC%2B8pjVGKTwr7h9BDC19%2B4kvKfYgvfBRvV0V45T7BeEdsDlFhDKcdk3NLhVe769%2Bd5twQEGCbHteZgI6dDA2df5%2BYSVmWja9HqeOS8Ofg4RnXMeSI5gdMbbAbg%2F7IrNjLiqfSdOPPp7n4oiFClHjvIUjbQuqO%2BS6JtJ9mdxjLZwEJeVFbfph4bRtTWPvxQa4XIgnjVjxkhpgON0irTxgr3UfWZM6Ad6ZEyRdMTi0af1jJaKEY2I7juubWfDwngUCcsX4TMHzG5x%2FjRJ8eWf3OvHvQIKENTI8FpcKxYVuuNr0VygzzjDomrbZBjqVAZp0daVrMbVsRO8mLQP%2FiyAQKoVIgRWBB2tgpzu3NaqhlIHmNNgrvo%2Fua1oTyyluAKuLBLtb0%2BYEEBNtVF3vjHcCOogrRkJC%2BcueVNJA1TJ7IvaPWouvHxHQVh5%2BY%2FZHlE3jYIbMPFz7x9zhKPg4CTKjH6AupFexSMY7U5APdZd%2BbjG55%2B8SB%2FIg62GnIo1O6FX5WxLR&X-Amz-Signature=167075ea8fc8ad635725ef2afb62c2e5d2d25e98060466f2974a20197f33fe3c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2c41b17b2c8c6800&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WPJBDZQ5%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T221851Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCs87SsrGVIgJe5CDAordhC6DV6loCHDMmLDxybzIdbTwIhAKh2mbm8kigVYtFVNiKZUsAoOn2eFwFaUwJFWcKZQiqxKo4ECGYQABoMNjM3NDIzMTgzODA1Igxr3g4Ye9UGIhpnhSYq6wM93eORMuSWjAFS97u0izOgvyogjgNJ1cUXec8vLvUSJq9gB7XwxRrwtSnOsbrPiZEwWdgStQSh5Xq5K%2BqDu%2FiiFeJ4vUV0n7PyU5VAGpBSExjhYJn4%2FGOqq1i0uS3qZEs%2BgX1JnoAwgxCWu2b0miWF%2FYrd5mRuDcnFW9W1niDhLb7anf8dLFW46LHNaEGQYQQZIUD9X1x26fYx%2FXgYwsB6v1Xygp7Rh1AyEc0tsuUfctzGtd2CEgAWO1L9856%2FR1iJvMTBMzT03%2B%2FbAdfIW2KFf%2BpyAQVNjaAY3O1Ydhj1nZxwqXE8wL%2BaB9w91arS1Ky4GncebjdMiEM1pbow6K0jQ4T2%2FRFkdC%2B8pjVGKTwr7h9BDC19%2B4kvKfYgvfBRvV0V45T7BeEdsDlFhDKcdk3NLhVe769%2Bd5twQEGCbHteZgI6dDA2df5%2BYSVmWja9HqeOS8Ofg4RnXMeSI5gdMbbAbg%2F7IrNjLiqfSdOPPp7n4oiFClHjvIUjbQuqO%2BS6JtJ9mdxjLZwEJeVFbfph4bRtTWPvxQa4XIgnjVjxkhpgON0irTxgr3UfWZM6Ad6ZEyRdMTi0af1jJaKEY2I7juubWfDwngUCcsX4TMHzG5x%2FjRJ8eWf3OvHvQIKENTI8FpcKxYVuuNr0VygzzjDomrbZBjqVAZp0daVrMbVsRO8mLQP%2FiyAQKoVIgRWBB2tgpzu3NaqhlIHmNNgrvo%2Fua1oTyyluAKuLBLtb0%2BYEEBNtVF3vjHcCOogrRkJC%2BcueVNJA1TJ7IvaPWouvHxHQVh5%2BY%2FZHlE3jYIbMPFz7x9zhKPg4CTKjH6AupFexSMY7U5APdZd%2BbjG55%2B8SB%2FIg62GnIo1O6FX5WxLR&X-Amz-Signature=d7c8faaa83d3a55e934ee78a6d96b235ec609e1cf0f2f0dd55c61f2273c83d6e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f4aca4feb94949c4&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
