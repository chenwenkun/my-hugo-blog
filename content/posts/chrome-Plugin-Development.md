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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZEIMYDR5%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T213643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCHS1AM27dnEyH0WJ%2FLWu7YMtXkFI5erd90hD9vq6YO1AIhAMy0ul4nrb8AvKaiefx9211wRy9sjFi2ckEQ18ZcdZ8KKogECLr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyUATwhCUxhaXya86sq3APA7mgO6rrvGfJkeGTtrVfXOLKwxIQVFaoYc9r2h6MFKI6wcc3XYZT3TXKiTlcBB7uDRBbtZTQC4bS8HTPPQA4%2BrcihbtngCiYzEZVSomKZtoILbVPFdntBMwQadDm0A%2Fe7r2bvuSN7b6JrPzmBJaI51BDo9XIkKHJG7s5ZAGzmzrawACNjfG8qN%2BMtR3yScJK7sqlfpXBLYh6V%2B1WlFy3EioM990w9w3%2B5QiUFMdFvm%2BnvxV5iaJpbRoKzA6jriC8qFIxpxxB7o7x4kadKrn6ZPVXPbfLP%2B9NNCylb0r23gJWzAbsNB8%2BaCNFuRcyh5tnHw5bP2NNFljlojOuCaoZ0N9sdjPSN7ogppIVwFGLxgmcHwpA2FnSL%2B8QlBmGATovOHD%2BN0aTwT35qtSpO069ZRv%2Fj5VvuiHJ31j7vuau0qJiBMjYqUY2ih718dOkuudYmPwoEgphqGPAhJKX8HPbhxaU5%2FI7spc13gJF95t6hJYwCFUzQPKvUSmSZegBKEGeSyq6h5vR%2Fs%2FYEzrkaawZVMcPyvHRx4PZXw3D0CD7hmBj7W2dhdiPNTdZJeyhADZLmYQrlV0Pt%2Basm65eaBfHGNvVwBzN%2BwNtG18hwNAWedISthXEUKOD3Mg0TzDDZtpDZBjqkATspLNzz5qPYiHsIozWQIFBGEiJ%2BsugDux2%2FdMHic6jjz7%2B9S1rVhrIi1jCjt699vMqWPWm6hQpq%2BMY7%2Fg2VzqJEPoCLJ%2BAZIztRtCwjG6daUkhINkZEapygnMBZsXOUwfDv%2FJOZ4C85YJ6Broj4VgpK%2FBN73B6hKtYeUCBTCvC0%2FNdHV%2Fx%2FadUD9jAoAJXnk%2F0MVHwKXxr0iewzaAbHuiB59ios&X-Amz-Signature=a07b84d9c760d45bff1269f22c74e29f410171e0922777da131e852ec08a23ee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d8ad9853b3efcf92&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZEIMYDR5%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T213643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCHS1AM27dnEyH0WJ%2FLWu7YMtXkFI5erd90hD9vq6YO1AIhAMy0ul4nrb8AvKaiefx9211wRy9sjFi2ckEQ18ZcdZ8KKogECLr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyUATwhCUxhaXya86sq3APA7mgO6rrvGfJkeGTtrVfXOLKwxIQVFaoYc9r2h6MFKI6wcc3XYZT3TXKiTlcBB7uDRBbtZTQC4bS8HTPPQA4%2BrcihbtngCiYzEZVSomKZtoILbVPFdntBMwQadDm0A%2Fe7r2bvuSN7b6JrPzmBJaI51BDo9XIkKHJG7s5ZAGzmzrawACNjfG8qN%2BMtR3yScJK7sqlfpXBLYh6V%2B1WlFy3EioM990w9w3%2B5QiUFMdFvm%2BnvxV5iaJpbRoKzA6jriC8qFIxpxxB7o7x4kadKrn6ZPVXPbfLP%2B9NNCylb0r23gJWzAbsNB8%2BaCNFuRcyh5tnHw5bP2NNFljlojOuCaoZ0N9sdjPSN7ogppIVwFGLxgmcHwpA2FnSL%2B8QlBmGATovOHD%2BN0aTwT35qtSpO069ZRv%2Fj5VvuiHJ31j7vuau0qJiBMjYqUY2ih718dOkuudYmPwoEgphqGPAhJKX8HPbhxaU5%2FI7spc13gJF95t6hJYwCFUzQPKvUSmSZegBKEGeSyq6h5vR%2Fs%2FYEzrkaawZVMcPyvHRx4PZXw3D0CD7hmBj7W2dhdiPNTdZJeyhADZLmYQrlV0Pt%2Basm65eaBfHGNvVwBzN%2BwNtG18hwNAWedISthXEUKOD3Mg0TzDDZtpDZBjqkATspLNzz5qPYiHsIozWQIFBGEiJ%2BsugDux2%2FdMHic6jjz7%2B9S1rVhrIi1jCjt699vMqWPWm6hQpq%2BMY7%2Fg2VzqJEPoCLJ%2BAZIztRtCwjG6daUkhINkZEapygnMBZsXOUwfDv%2FJOZ4C85YJ6Broj4VgpK%2FBN73B6hKtYeUCBTCvC0%2FNdHV%2Fx%2FadUD9jAoAJXnk%2F0MVHwKXxr0iewzaAbHuiB59ios&X-Amz-Signature=04656db01e67b874b4847caa0189bb36737258fc46ebbc930b351545fc41bb75&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=68945d5f1f4ba132&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZEIMYDR5%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T213643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCHS1AM27dnEyH0WJ%2FLWu7YMtXkFI5erd90hD9vq6YO1AIhAMy0ul4nrb8AvKaiefx9211wRy9sjFi2ckEQ18ZcdZ8KKogECLr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyUATwhCUxhaXya86sq3APA7mgO6rrvGfJkeGTtrVfXOLKwxIQVFaoYc9r2h6MFKI6wcc3XYZT3TXKiTlcBB7uDRBbtZTQC4bS8HTPPQA4%2BrcihbtngCiYzEZVSomKZtoILbVPFdntBMwQadDm0A%2Fe7r2bvuSN7b6JrPzmBJaI51BDo9XIkKHJG7s5ZAGzmzrawACNjfG8qN%2BMtR3yScJK7sqlfpXBLYh6V%2B1WlFy3EioM990w9w3%2B5QiUFMdFvm%2BnvxV5iaJpbRoKzA6jriC8qFIxpxxB7o7x4kadKrn6ZPVXPbfLP%2B9NNCylb0r23gJWzAbsNB8%2BaCNFuRcyh5tnHw5bP2NNFljlojOuCaoZ0N9sdjPSN7ogppIVwFGLxgmcHwpA2FnSL%2B8QlBmGATovOHD%2BN0aTwT35qtSpO069ZRv%2Fj5VvuiHJ31j7vuau0qJiBMjYqUY2ih718dOkuudYmPwoEgphqGPAhJKX8HPbhxaU5%2FI7spc13gJF95t6hJYwCFUzQPKvUSmSZegBKEGeSyq6h5vR%2Fs%2FYEzrkaawZVMcPyvHRx4PZXw3D0CD7hmBj7W2dhdiPNTdZJeyhADZLmYQrlV0Pt%2Basm65eaBfHGNvVwBzN%2BwNtG18hwNAWedISthXEUKOD3Mg0TzDDZtpDZBjqkATspLNzz5qPYiHsIozWQIFBGEiJ%2BsugDux2%2FdMHic6jjz7%2B9S1rVhrIi1jCjt699vMqWPWm6hQpq%2BMY7%2Fg2VzqJEPoCLJ%2BAZIztRtCwjG6daUkhINkZEapygnMBZsXOUwfDv%2FJOZ4C85YJ6Broj4VgpK%2FBN73B6hKtYeUCBTCvC0%2FNdHV%2Fx%2FadUD9jAoAJXnk%2F0MVHwKXxr0iewzaAbHuiB59ios&X-Amz-Signature=4b7b204f1e6cfbe6faecf350269496c2cc6b3f362bcf8a21f318c827749eaee3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f6b8455c6ba7ea42&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZEIMYDR5%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T213643Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCHS1AM27dnEyH0WJ%2FLWu7YMtXkFI5erd90hD9vq6YO1AIhAMy0ul4nrb8AvKaiefx9211wRy9sjFi2ckEQ18ZcdZ8KKogECLr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyUATwhCUxhaXya86sq3APA7mgO6rrvGfJkeGTtrVfXOLKwxIQVFaoYc9r2h6MFKI6wcc3XYZT3TXKiTlcBB7uDRBbtZTQC4bS8HTPPQA4%2BrcihbtngCiYzEZVSomKZtoILbVPFdntBMwQadDm0A%2Fe7r2bvuSN7b6JrPzmBJaI51BDo9XIkKHJG7s5ZAGzmzrawACNjfG8qN%2BMtR3yScJK7sqlfpXBLYh6V%2B1WlFy3EioM990w9w3%2B5QiUFMdFvm%2BnvxV5iaJpbRoKzA6jriC8qFIxpxxB7o7x4kadKrn6ZPVXPbfLP%2B9NNCylb0r23gJWzAbsNB8%2BaCNFuRcyh5tnHw5bP2NNFljlojOuCaoZ0N9sdjPSN7ogppIVwFGLxgmcHwpA2FnSL%2B8QlBmGATovOHD%2BN0aTwT35qtSpO069ZRv%2Fj5VvuiHJ31j7vuau0qJiBMjYqUY2ih718dOkuudYmPwoEgphqGPAhJKX8HPbhxaU5%2FI7spc13gJF95t6hJYwCFUzQPKvUSmSZegBKEGeSyq6h5vR%2Fs%2FYEzrkaawZVMcPyvHRx4PZXw3D0CD7hmBj7W2dhdiPNTdZJeyhADZLmYQrlV0Pt%2Basm65eaBfHGNvVwBzN%2BwNtG18hwNAWedISthXEUKOD3Mg0TzDDZtpDZBjqkATspLNzz5qPYiHsIozWQIFBGEiJ%2BsugDux2%2FdMHic6jjz7%2B9S1rVhrIi1jCjt699vMqWPWm6hQpq%2BMY7%2Fg2VzqJEPoCLJ%2BAZIztRtCwjG6daUkhINkZEapygnMBZsXOUwfDv%2FJOZ4C85YJ6Broj4VgpK%2FBN73B6hKtYeUCBTCvC0%2FNdHV%2Fx%2FadUD9jAoAJXnk%2F0MVHwKXxr0iewzaAbHuiB59ios&X-Amz-Signature=d94590f2781e93b54ac29b689d8f129cf735d62770fef60a44a4fbe835db522c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=44c1fc42e3db56b0&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
