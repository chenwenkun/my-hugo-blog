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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T6MGTFZX%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T144310Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJIMEYCIQCLdDcof8wyNWvLnhNHkBeBxIr2YMGLcdSXMRRe6JyWkAIhANAl8Hy7bCiBTBMlsbkBHZO4Dmnm5AtX0G%2BgzdXPThmBKogECO7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw1aefndiEF0ndAcREq3AMjU9ZnpV2w8Vf%2FKIoFZ7k3%2Fnqy89QuXFW8fgpaUSCKBawYPomB5NXhGxD4IJ8EHJKPO4x0xQBD3udjKRRbHM0ZMcZ%2BBrP8XXNW0mu9DpW%2BVtdUE4dsHjer9PH3K3G%2F70U4JvvC1ZjpxzygTYPJNN%2BpdrKwrzc5%2BA8ZGqnToq2iw9UDfEsakYjgGbika%2FJeYI97XrRAY8u3Dvrvep7kHtfZIR03JRc6YmYE0tqwiok0KEw%2FoRDhPkM%2BhevwIm4vsmqkMqfgzNI0TL0IQ38LsU7sm7o8UIJ6ZveiERtAxNj%2BtZ018RwLp%2F4sq0YXoFPViz%2BmQpY1NGoIThl7scPV53p9dEWIfZiy8Aq2igqy9oB5yKnLHZkZN7uWKRw1aKYqyw81JcxyhaqRFfI4NqIQ%2F2tQLA75jdIFHlOzVC26LdAICBjrT3ohHU6jsgfL%2FTi7CvRIHv%2B8z520Ob6jODdXcIP5s1f3%2BE55iXJ5X6o1T0UtRpuNPJCQwvKnaxTFGXdyWMxXxNsgzKgtr11NcFZVK%2FW%2F0cUhhwg8DZ2dvEUASCH3AdgfNtptnOPiMimN5XlmLZehd4i1krDqrcUCvoNysjBnu3i8u4%2BMlGfBODWKxjoGsdCGf6%2Bb88LGiJpTkjCDqKvYBjqkAYLWE2%2BtN2QP2mbPYM3zWaRQhuk37T9znvt4FQhyT5OBLy3DjQ9dDkBMVR%2Fcd2CaBcFGZNiq6B430lGmz3L%2BJeDX8G33CrDYTrsLFUQjlCss%2BKhJ490G4VnJTPSJ%2F0NcrPztUiodofgtLPgaHfAp0Tq3yagoLC4GxQ%2BfVZ0JV1pSHQbeHjjVX%2BoqrIk7Cwxyd0Iq4OsjQxUFwm4eQaBu4xiKG2P%2F&X-Amz-Signature=3b2be0403f4f0e97945b2c142ac60d48bc75993d189af6ea8378c524b00bf46c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T6MGTFZX%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T144310Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJIMEYCIQCLdDcof8wyNWvLnhNHkBeBxIr2YMGLcdSXMRRe6JyWkAIhANAl8Hy7bCiBTBMlsbkBHZO4Dmnm5AtX0G%2BgzdXPThmBKogECO7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw1aefndiEF0ndAcREq3AMjU9ZnpV2w8Vf%2FKIoFZ7k3%2Fnqy89QuXFW8fgpaUSCKBawYPomB5NXhGxD4IJ8EHJKPO4x0xQBD3udjKRRbHM0ZMcZ%2BBrP8XXNW0mu9DpW%2BVtdUE4dsHjer9PH3K3G%2F70U4JvvC1ZjpxzygTYPJNN%2BpdrKwrzc5%2BA8ZGqnToq2iw9UDfEsakYjgGbika%2FJeYI97XrRAY8u3Dvrvep7kHtfZIR03JRc6YmYE0tqwiok0KEw%2FoRDhPkM%2BhevwIm4vsmqkMqfgzNI0TL0IQ38LsU7sm7o8UIJ6ZveiERtAxNj%2BtZ018RwLp%2F4sq0YXoFPViz%2BmQpY1NGoIThl7scPV53p9dEWIfZiy8Aq2igqy9oB5yKnLHZkZN7uWKRw1aKYqyw81JcxyhaqRFfI4NqIQ%2F2tQLA75jdIFHlOzVC26LdAICBjrT3ohHU6jsgfL%2FTi7CvRIHv%2B8z520Ob6jODdXcIP5s1f3%2BE55iXJ5X6o1T0UtRpuNPJCQwvKnaxTFGXdyWMxXxNsgzKgtr11NcFZVK%2FW%2F0cUhhwg8DZ2dvEUASCH3AdgfNtptnOPiMimN5XlmLZehd4i1krDqrcUCvoNysjBnu3i8u4%2BMlGfBODWKxjoGsdCGf6%2Bb88LGiJpTkjCDqKvYBjqkAYLWE2%2BtN2QP2mbPYM3zWaRQhuk37T9znvt4FQhyT5OBLy3DjQ9dDkBMVR%2Fcd2CaBcFGZNiq6B430lGmz3L%2BJeDX8G33CrDYTrsLFUQjlCss%2BKhJ490G4VnJTPSJ%2F0NcrPztUiodofgtLPgaHfAp0Tq3yagoLC4GxQ%2BfVZ0JV1pSHQbeHjjVX%2BoqrIk7Cwxyd0Iq4OsjQxUFwm4eQaBu4xiKG2P%2F&X-Amz-Signature=f77000c72e4bb120449922fc6736bead07e4b23b7c7800505496d4a23ff77e53&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T6MGTFZX%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T144310Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJIMEYCIQCLdDcof8wyNWvLnhNHkBeBxIr2YMGLcdSXMRRe6JyWkAIhANAl8Hy7bCiBTBMlsbkBHZO4Dmnm5AtX0G%2BgzdXPThmBKogECO7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw1aefndiEF0ndAcREq3AMjU9ZnpV2w8Vf%2FKIoFZ7k3%2Fnqy89QuXFW8fgpaUSCKBawYPomB5NXhGxD4IJ8EHJKPO4x0xQBD3udjKRRbHM0ZMcZ%2BBrP8XXNW0mu9DpW%2BVtdUE4dsHjer9PH3K3G%2F70U4JvvC1ZjpxzygTYPJNN%2BpdrKwrzc5%2BA8ZGqnToq2iw9UDfEsakYjgGbika%2FJeYI97XrRAY8u3Dvrvep7kHtfZIR03JRc6YmYE0tqwiok0KEw%2FoRDhPkM%2BhevwIm4vsmqkMqfgzNI0TL0IQ38LsU7sm7o8UIJ6ZveiERtAxNj%2BtZ018RwLp%2F4sq0YXoFPViz%2BmQpY1NGoIThl7scPV53p9dEWIfZiy8Aq2igqy9oB5yKnLHZkZN7uWKRw1aKYqyw81JcxyhaqRFfI4NqIQ%2F2tQLA75jdIFHlOzVC26LdAICBjrT3ohHU6jsgfL%2FTi7CvRIHv%2B8z520Ob6jODdXcIP5s1f3%2BE55iXJ5X6o1T0UtRpuNPJCQwvKnaxTFGXdyWMxXxNsgzKgtr11NcFZVK%2FW%2F0cUhhwg8DZ2dvEUASCH3AdgfNtptnOPiMimN5XlmLZehd4i1krDqrcUCvoNysjBnu3i8u4%2BMlGfBODWKxjoGsdCGf6%2Bb88LGiJpTkjCDqKvYBjqkAYLWE2%2BtN2QP2mbPYM3zWaRQhuk37T9znvt4FQhyT5OBLy3DjQ9dDkBMVR%2Fcd2CaBcFGZNiq6B430lGmz3L%2BJeDX8G33CrDYTrsLFUQjlCss%2BKhJ490G4VnJTPSJ%2F0NcrPztUiodofgtLPgaHfAp0Tq3yagoLC4GxQ%2BfVZ0JV1pSHQbeHjjVX%2BoqrIk7Cwxyd0Iq4OsjQxUFwm4eQaBu4xiKG2P%2F&X-Amz-Signature=2bd53e67ef8c1414530235666f582f29158b74c195e348f6e3f440310ba988a6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T6MGTFZX%2F20261128%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261128T144310Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECUaCXVzLXdlc3QtMiJIMEYCIQCLdDcof8wyNWvLnhNHkBeBxIr2YMGLcdSXMRRe6JyWkAIhANAl8Hy7bCiBTBMlsbkBHZO4Dmnm5AtX0G%2BgzdXPThmBKogECO7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw1aefndiEF0ndAcREq3AMjU9ZnpV2w8Vf%2FKIoFZ7k3%2Fnqy89QuXFW8fgpaUSCKBawYPomB5NXhGxD4IJ8EHJKPO4x0xQBD3udjKRRbHM0ZMcZ%2BBrP8XXNW0mu9DpW%2BVtdUE4dsHjer9PH3K3G%2F70U4JvvC1ZjpxzygTYPJNN%2BpdrKwrzc5%2BA8ZGqnToq2iw9UDfEsakYjgGbika%2FJeYI97XrRAY8u3Dvrvep7kHtfZIR03JRc6YmYE0tqwiok0KEw%2FoRDhPkM%2BhevwIm4vsmqkMqfgzNI0TL0IQ38LsU7sm7o8UIJ6ZveiERtAxNj%2BtZ018RwLp%2F4sq0YXoFPViz%2BmQpY1NGoIThl7scPV53p9dEWIfZiy8Aq2igqy9oB5yKnLHZkZN7uWKRw1aKYqyw81JcxyhaqRFfI4NqIQ%2F2tQLA75jdIFHlOzVC26LdAICBjrT3ohHU6jsgfL%2FTi7CvRIHv%2B8z520Ob6jODdXcIP5s1f3%2BE55iXJ5X6o1T0UtRpuNPJCQwvKnaxTFGXdyWMxXxNsgzKgtr11NcFZVK%2FW%2F0cUhhwg8DZ2dvEUASCH3AdgfNtptnOPiMimN5XlmLZehd4i1krDqrcUCvoNysjBnu3i8u4%2BMlGfBODWKxjoGsdCGf6%2Bb88LGiJpTkjCDqKvYBjqkAYLWE2%2BtN2QP2mbPYM3zWaRQhuk37T9znvt4FQhyT5OBLy3DjQ9dDkBMVR%2Fcd2CaBcFGZNiq6B430lGmz3L%2BJeDX8G33CrDYTrsLFUQjlCss%2BKhJ490G4VnJTPSJ%2F0NcrPztUiodofgtLPgaHfAp0Tq3yagoLC4GxQ%2BfVZ0JV1pSHQbeHjjVX%2BoqrIk7Cwxyd0Iq4OsjQxUFwm4eQaBu4xiKG2P%2F&X-Amz-Signature=cec5cfdca53f332f13fa995877f411b9eaed89a77fb542b24d9ced3bd68a1c9e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
