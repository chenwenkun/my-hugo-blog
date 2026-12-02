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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S7ZAUSZD%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T094238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBlBUZ9LcRiQhdgots5leTKj0VtNdyUc7abpKgdpc2HtAiEAvRHgCBS38dfVSdIL8OTW6q3pP62ADg%2F5WxmJ2VXSwI0q%2FwMIShAAGgw2Mzc0MjMxODM4MDUiDEXcAwOOSoij2YRHLyrcA%2Bk88Q7Agzl3VIHImSaDdLVkencv3f1oM%2Bu9gThBd90NkfznaXCc9OAJrnnR51l9ZnTdghPeSeu6iDeWS5YZZdZNTRF3U0pOD%2B31RrsN%2BPCjM1%2FBkPUuuvX%2B6md9sdpM5IMKCim2NVptaQekBwMI7fxc%2FkgfTmAg5PdVqa%2B4%2B8mymuPizs7M0HsrNycC%2FD7uckxApKsuiNFqRXyj4Et4Xkr5WUr1xZF2YLJFW2owAmbmlP9OQUwI%2BfnvaMyRpttZjqwmH6Cc1plRQL7aAbZA76OzkWs%2Fz9G5ISNoXUdteKf7KPl1BL3mCEw1BYvlif9yNzn9%2FhSgtiH3tElIdeFdE1gtEoaiPhY97VE%2FcbHVgy918c5QUFv2rQW39MUTbtH63lh8LKMaxJ9VFHp1%2BIZAsm7JRHJIvIDbgcmkupECXkdXwGVwu9pz0p4cdDhHEFLnB64IoOz%2BWyO%2FybELS3PZHKU6QD%2B1t33qyahROn52T4bCbOHeFanY%2BeqiK2KuIRSGFm%2BPYRYsOtTjN64M8FWphjPf8BVFq4Taclrk5kcTihRIziUu8q6GTUX0cHemyEyDFhKXIyg5p2xkFbeVL3i30IX572fva7xea37NMZPbMiqIXdWZJsYVBG8t%2BmjkMP%2FIv9gGOqUBXTuZOVShP3neYSoy4XnO%2FX5zipB5Zn%2FwXlCzaUMQb0AyU2rKd6VtHfRJNc6jj1PoHdoBS4xy4nzQ4c%2Fil7Arh1v1oHvhBN%2FcSVxdiNylw9xccTiiTpUx1HJ%2FAlHCiAV%2B8HEvpJ5DMpgoTpsbmL1JacXobOqGyG5h7e%2FAH9U3ZTPxIFWsC%2FX7P%2FxHT6GMecVWRpO1gsxsh0uMnJEigzR9cJg7LUXz&X-Amz-Signature=7e6292da004ed24d476ca3497828de751bdfb94812bc253ba7b3293e19e8fabc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S7ZAUSZD%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T094238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBlBUZ9LcRiQhdgots5leTKj0VtNdyUc7abpKgdpc2HtAiEAvRHgCBS38dfVSdIL8OTW6q3pP62ADg%2F5WxmJ2VXSwI0q%2FwMIShAAGgw2Mzc0MjMxODM4MDUiDEXcAwOOSoij2YRHLyrcA%2Bk88Q7Agzl3VIHImSaDdLVkencv3f1oM%2Bu9gThBd90NkfznaXCc9OAJrnnR51l9ZnTdghPeSeu6iDeWS5YZZdZNTRF3U0pOD%2B31RrsN%2BPCjM1%2FBkPUuuvX%2B6md9sdpM5IMKCim2NVptaQekBwMI7fxc%2FkgfTmAg5PdVqa%2B4%2B8mymuPizs7M0HsrNycC%2FD7uckxApKsuiNFqRXyj4Et4Xkr5WUr1xZF2YLJFW2owAmbmlP9OQUwI%2BfnvaMyRpttZjqwmH6Cc1plRQL7aAbZA76OzkWs%2Fz9G5ISNoXUdteKf7KPl1BL3mCEw1BYvlif9yNzn9%2FhSgtiH3tElIdeFdE1gtEoaiPhY97VE%2FcbHVgy918c5QUFv2rQW39MUTbtH63lh8LKMaxJ9VFHp1%2BIZAsm7JRHJIvIDbgcmkupECXkdXwGVwu9pz0p4cdDhHEFLnB64IoOz%2BWyO%2FybELS3PZHKU6QD%2B1t33qyahROn52T4bCbOHeFanY%2BeqiK2KuIRSGFm%2BPYRYsOtTjN64M8FWphjPf8BVFq4Taclrk5kcTihRIziUu8q6GTUX0cHemyEyDFhKXIyg5p2xkFbeVL3i30IX572fva7xea37NMZPbMiqIXdWZJsYVBG8t%2BmjkMP%2FIv9gGOqUBXTuZOVShP3neYSoy4XnO%2FX5zipB5Zn%2FwXlCzaUMQb0AyU2rKd6VtHfRJNc6jj1PoHdoBS4xy4nzQ4c%2Fil7Arh1v1oHvhBN%2FcSVxdiNylw9xccTiiTpUx1HJ%2FAlHCiAV%2B8HEvpJ5DMpgoTpsbmL1JacXobOqGyG5h7e%2FAH9U3ZTPxIFWsC%2FX7P%2FxHT6GMecVWRpO1gsxsh0uMnJEigzR9cJg7LUXz&X-Amz-Signature=ffc0ca01bf445cff8d430d523ce5493cff39604791e47f6e7a55d0f55eddcd2d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S7ZAUSZD%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T094238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBlBUZ9LcRiQhdgots5leTKj0VtNdyUc7abpKgdpc2HtAiEAvRHgCBS38dfVSdIL8OTW6q3pP62ADg%2F5WxmJ2VXSwI0q%2FwMIShAAGgw2Mzc0MjMxODM4MDUiDEXcAwOOSoij2YRHLyrcA%2Bk88Q7Agzl3VIHImSaDdLVkencv3f1oM%2Bu9gThBd90NkfznaXCc9OAJrnnR51l9ZnTdghPeSeu6iDeWS5YZZdZNTRF3U0pOD%2B31RrsN%2BPCjM1%2FBkPUuuvX%2B6md9sdpM5IMKCim2NVptaQekBwMI7fxc%2FkgfTmAg5PdVqa%2B4%2B8mymuPizs7M0HsrNycC%2FD7uckxApKsuiNFqRXyj4Et4Xkr5WUr1xZF2YLJFW2owAmbmlP9OQUwI%2BfnvaMyRpttZjqwmH6Cc1plRQL7aAbZA76OzkWs%2Fz9G5ISNoXUdteKf7KPl1BL3mCEw1BYvlif9yNzn9%2FhSgtiH3tElIdeFdE1gtEoaiPhY97VE%2FcbHVgy918c5QUFv2rQW39MUTbtH63lh8LKMaxJ9VFHp1%2BIZAsm7JRHJIvIDbgcmkupECXkdXwGVwu9pz0p4cdDhHEFLnB64IoOz%2BWyO%2FybELS3PZHKU6QD%2B1t33qyahROn52T4bCbOHeFanY%2BeqiK2KuIRSGFm%2BPYRYsOtTjN64M8FWphjPf8BVFq4Taclrk5kcTihRIziUu8q6GTUX0cHemyEyDFhKXIyg5p2xkFbeVL3i30IX572fva7xea37NMZPbMiqIXdWZJsYVBG8t%2BmjkMP%2FIv9gGOqUBXTuZOVShP3neYSoy4XnO%2FX5zipB5Zn%2FwXlCzaUMQb0AyU2rKd6VtHfRJNc6jj1PoHdoBS4xy4nzQ4c%2Fil7Arh1v1oHvhBN%2FcSVxdiNylw9xccTiiTpUx1HJ%2FAlHCiAV%2B8HEvpJ5DMpgoTpsbmL1JacXobOqGyG5h7e%2FAH9U3ZTPxIFWsC%2FX7P%2FxHT6GMecVWRpO1gsxsh0uMnJEigzR9cJg7LUXz&X-Amz-Signature=f2394bf77fae7511a98db9f7abf59c906349deb0aca647eea3b7675fc70ac841&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S7ZAUSZD%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T094238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBlBUZ9LcRiQhdgots5leTKj0VtNdyUc7abpKgdpc2HtAiEAvRHgCBS38dfVSdIL8OTW6q3pP62ADg%2F5WxmJ2VXSwI0q%2FwMIShAAGgw2Mzc0MjMxODM4MDUiDEXcAwOOSoij2YRHLyrcA%2Bk88Q7Agzl3VIHImSaDdLVkencv3f1oM%2Bu9gThBd90NkfznaXCc9OAJrnnR51l9ZnTdghPeSeu6iDeWS5YZZdZNTRF3U0pOD%2B31RrsN%2BPCjM1%2FBkPUuuvX%2B6md9sdpM5IMKCim2NVptaQekBwMI7fxc%2FkgfTmAg5PdVqa%2B4%2B8mymuPizs7M0HsrNycC%2FD7uckxApKsuiNFqRXyj4Et4Xkr5WUr1xZF2YLJFW2owAmbmlP9OQUwI%2BfnvaMyRpttZjqwmH6Cc1plRQL7aAbZA76OzkWs%2Fz9G5ISNoXUdteKf7KPl1BL3mCEw1BYvlif9yNzn9%2FhSgtiH3tElIdeFdE1gtEoaiPhY97VE%2FcbHVgy918c5QUFv2rQW39MUTbtH63lh8LKMaxJ9VFHp1%2BIZAsm7JRHJIvIDbgcmkupECXkdXwGVwu9pz0p4cdDhHEFLnB64IoOz%2BWyO%2FybELS3PZHKU6QD%2B1t33qyahROn52T4bCbOHeFanY%2BeqiK2KuIRSGFm%2BPYRYsOtTjN64M8FWphjPf8BVFq4Taclrk5kcTihRIziUu8q6GTUX0cHemyEyDFhKXIyg5p2xkFbeVL3i30IX572fva7xea37NMZPbMiqIXdWZJsYVBG8t%2BmjkMP%2FIv9gGOqUBXTuZOVShP3neYSoy4XnO%2FX5zipB5Zn%2FwXlCzaUMQb0AyU2rKd6VtHfRJNc6jj1PoHdoBS4xy4nzQ4c%2Fil7Arh1v1oHvhBN%2FcSVxdiNylw9xccTiiTpUx1HJ%2FAlHCiAV%2B8HEvpJ5DMpgoTpsbmL1JacXobOqGyG5h7e%2FAH9U3ZTPxIFWsC%2FX7P%2FxHT6GMecVWRpO1gsxsh0uMnJEigzR9cJg7LUXz&X-Amz-Signature=9b0e67526afff76dbaeea729fdf1e6591d8d4eab757fe67ebbdc13b48f8698e3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
