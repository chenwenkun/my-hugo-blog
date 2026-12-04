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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TBDVOGJB%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T092219Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGCgPgkASHI6F%2FwjDGC%2BkkBTenZocryqwYPv5zj16ZNfAiEA4LL9zy2PxKP4qTCHD5iTXFfPUtpmmpRsE5fNQSyXitAq%2FwMIehAAGgw2Mzc0MjMxODM4MDUiDH3moQUPYJ%2Fu19uInyrcA4pyvEGREBuM%2FNx2lQ%2F%2FAedyYLZgNemm70jIj6jrM5%2B2AXSTrV1HbAU7b%2FWPozX3IUJ2G6fFU6AE2WY4NOZbNfAYeAfv%2FgxMcwdHT%2FPw3j8w3FKa5s8mimdOlSWnScMY8tVM2%2FLuZnIYBgbiUJoLbuQMUs7PsoBOGpNs0UHbdc%2BaXVq22u8j%2Ft%2B0Dmei7Rhakmge%2B3yrjKhWF73C9bn49dTGCLM0BKNtvxDAXagYo40D%2BiqHawuUppZauDNyqaD71bBoNkKOOSHFf0PIAx3XqZSqkAmK1%2FMCgozadDaJq6e73qxddt6B8hyls4yKu1%2BayQpiN%2Bpk6XuHXa3mIXzJbUrnydhuYfVFSjxYidDP43yV3Qbcmq7qh09H3gadITZLuXKHI%2FiHSYZYFMCUFVsQEB%2BDNI6K%2FHKmcZmOFVxK1AEXejDlZ3wQQoFUCIRq2losYsStbrhIfCH2H29zTPxbG5lDaSRuMbrjxfzbwqtw%2FgZ4AH9nqR52iKLzDOaQnwYk6tyBM5VHrZWOS4Ffi94R9TiFwiqgpo5Ytk7a%2FskstMWfhrXAnJRQ1zQa9QtdRSaq%2FFIOnnzDb1fsklqOyYNcWcHzFEQpNZ7vk6xzBn0nDsy9QbR9kV8Jn1Armg52MJuLytgGOqUBOqEMm%2FN4FYj7yUQD3z7nD9d4L2RksAPH5zL6lvW6SjTjMVuJcG%2FxyfoCPSjvThv%2Fv7oh8QZ4LfFlMYkhgpoam8Y72bynjv3TdFzOzp6hDFwOA0LhQZoHiRbcoWAqEt3SzV4mIwBvLGiyBx0p8s%2FvkbtQaF9Clg%2BhzWdE7RG3nyY425mBsuwcCAh9kRm%2FcZbOjjc%2FYVEC7lSrk2rHWltBuFme6QZG&X-Amz-Signature=5a6659f1359fd4862a5eaac45d05aa751c2ffb82e172c616294f482d31dc1bb1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TBDVOGJB%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T092219Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGCgPgkASHI6F%2FwjDGC%2BkkBTenZocryqwYPv5zj16ZNfAiEA4LL9zy2PxKP4qTCHD5iTXFfPUtpmmpRsE5fNQSyXitAq%2FwMIehAAGgw2Mzc0MjMxODM4MDUiDH3moQUPYJ%2Fu19uInyrcA4pyvEGREBuM%2FNx2lQ%2F%2FAedyYLZgNemm70jIj6jrM5%2B2AXSTrV1HbAU7b%2FWPozX3IUJ2G6fFU6AE2WY4NOZbNfAYeAfv%2FgxMcwdHT%2FPw3j8w3FKa5s8mimdOlSWnScMY8tVM2%2FLuZnIYBgbiUJoLbuQMUs7PsoBOGpNs0UHbdc%2BaXVq22u8j%2Ft%2B0Dmei7Rhakmge%2B3yrjKhWF73C9bn49dTGCLM0BKNtvxDAXagYo40D%2BiqHawuUppZauDNyqaD71bBoNkKOOSHFf0PIAx3XqZSqkAmK1%2FMCgozadDaJq6e73qxddt6B8hyls4yKu1%2BayQpiN%2Bpk6XuHXa3mIXzJbUrnydhuYfVFSjxYidDP43yV3Qbcmq7qh09H3gadITZLuXKHI%2FiHSYZYFMCUFVsQEB%2BDNI6K%2FHKmcZmOFVxK1AEXejDlZ3wQQoFUCIRq2losYsStbrhIfCH2H29zTPxbG5lDaSRuMbrjxfzbwqtw%2FgZ4AH9nqR52iKLzDOaQnwYk6tyBM5VHrZWOS4Ffi94R9TiFwiqgpo5Ytk7a%2FskstMWfhrXAnJRQ1zQa9QtdRSaq%2FFIOnnzDb1fsklqOyYNcWcHzFEQpNZ7vk6xzBn0nDsy9QbR9kV8Jn1Armg52MJuLytgGOqUBOqEMm%2FN4FYj7yUQD3z7nD9d4L2RksAPH5zL6lvW6SjTjMVuJcG%2FxyfoCPSjvThv%2Fv7oh8QZ4LfFlMYkhgpoam8Y72bynjv3TdFzOzp6hDFwOA0LhQZoHiRbcoWAqEt3SzV4mIwBvLGiyBx0p8s%2FvkbtQaF9Clg%2BhzWdE7RG3nyY425mBsuwcCAh9kRm%2FcZbOjjc%2FYVEC7lSrk2rHWltBuFme6QZG&X-Amz-Signature=c4a1038462970d2e166634c3b2189ecf1d8e88f6a70c378b528665b7191ee70a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TBDVOGJB%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T092219Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGCgPgkASHI6F%2FwjDGC%2BkkBTenZocryqwYPv5zj16ZNfAiEA4LL9zy2PxKP4qTCHD5iTXFfPUtpmmpRsE5fNQSyXitAq%2FwMIehAAGgw2Mzc0MjMxODM4MDUiDH3moQUPYJ%2Fu19uInyrcA4pyvEGREBuM%2FNx2lQ%2F%2FAedyYLZgNemm70jIj6jrM5%2B2AXSTrV1HbAU7b%2FWPozX3IUJ2G6fFU6AE2WY4NOZbNfAYeAfv%2FgxMcwdHT%2FPw3j8w3FKa5s8mimdOlSWnScMY8tVM2%2FLuZnIYBgbiUJoLbuQMUs7PsoBOGpNs0UHbdc%2BaXVq22u8j%2Ft%2B0Dmei7Rhakmge%2B3yrjKhWF73C9bn49dTGCLM0BKNtvxDAXagYo40D%2BiqHawuUppZauDNyqaD71bBoNkKOOSHFf0PIAx3XqZSqkAmK1%2FMCgozadDaJq6e73qxddt6B8hyls4yKu1%2BayQpiN%2Bpk6XuHXa3mIXzJbUrnydhuYfVFSjxYidDP43yV3Qbcmq7qh09H3gadITZLuXKHI%2FiHSYZYFMCUFVsQEB%2BDNI6K%2FHKmcZmOFVxK1AEXejDlZ3wQQoFUCIRq2losYsStbrhIfCH2H29zTPxbG5lDaSRuMbrjxfzbwqtw%2FgZ4AH9nqR52iKLzDOaQnwYk6tyBM5VHrZWOS4Ffi94R9TiFwiqgpo5Ytk7a%2FskstMWfhrXAnJRQ1zQa9QtdRSaq%2FFIOnnzDb1fsklqOyYNcWcHzFEQpNZ7vk6xzBn0nDsy9QbR9kV8Jn1Armg52MJuLytgGOqUBOqEMm%2FN4FYj7yUQD3z7nD9d4L2RksAPH5zL6lvW6SjTjMVuJcG%2FxyfoCPSjvThv%2Fv7oh8QZ4LfFlMYkhgpoam8Y72bynjv3TdFzOzp6hDFwOA0LhQZoHiRbcoWAqEt3SzV4mIwBvLGiyBx0p8s%2FvkbtQaF9Clg%2BhzWdE7RG3nyY425mBsuwcCAh9kRm%2FcZbOjjc%2FYVEC7lSrk2rHWltBuFme6QZG&X-Amz-Signature=ccb22f260d29f9cdd8fdcd518b6ff9edf96288326979ffdacd0d5438428d843f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TBDVOGJB%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T092219Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGCgPgkASHI6F%2FwjDGC%2BkkBTenZocryqwYPv5zj16ZNfAiEA4LL9zy2PxKP4qTCHD5iTXFfPUtpmmpRsE5fNQSyXitAq%2FwMIehAAGgw2Mzc0MjMxODM4MDUiDH3moQUPYJ%2Fu19uInyrcA4pyvEGREBuM%2FNx2lQ%2F%2FAedyYLZgNemm70jIj6jrM5%2B2AXSTrV1HbAU7b%2FWPozX3IUJ2G6fFU6AE2WY4NOZbNfAYeAfv%2FgxMcwdHT%2FPw3j8w3FKa5s8mimdOlSWnScMY8tVM2%2FLuZnIYBgbiUJoLbuQMUs7PsoBOGpNs0UHbdc%2BaXVq22u8j%2Ft%2B0Dmei7Rhakmge%2B3yrjKhWF73C9bn49dTGCLM0BKNtvxDAXagYo40D%2BiqHawuUppZauDNyqaD71bBoNkKOOSHFf0PIAx3XqZSqkAmK1%2FMCgozadDaJq6e73qxddt6B8hyls4yKu1%2BayQpiN%2Bpk6XuHXa3mIXzJbUrnydhuYfVFSjxYidDP43yV3Qbcmq7qh09H3gadITZLuXKHI%2FiHSYZYFMCUFVsQEB%2BDNI6K%2FHKmcZmOFVxK1AEXejDlZ3wQQoFUCIRq2losYsStbrhIfCH2H29zTPxbG5lDaSRuMbrjxfzbwqtw%2FgZ4AH9nqR52iKLzDOaQnwYk6tyBM5VHrZWOS4Ffi94R9TiFwiqgpo5Ytk7a%2FskstMWfhrXAnJRQ1zQa9QtdRSaq%2FFIOnnzDb1fsklqOyYNcWcHzFEQpNZ7vk6xzBn0nDsy9QbR9kV8Jn1Armg52MJuLytgGOqUBOqEMm%2FN4FYj7yUQD3z7nD9d4L2RksAPH5zL6lvW6SjTjMVuJcG%2FxyfoCPSjvThv%2Fv7oh8QZ4LfFlMYkhgpoam8Y72bynjv3TdFzOzp6hDFwOA0LhQZoHiRbcoWAqEt3SzV4mIwBvLGiyBx0p8s%2FvkbtQaF9Clg%2BhzWdE7RG3nyY425mBsuwcCAh9kRm%2FcZbOjjc%2FYVEC7lSrk2rHWltBuFme6QZG&X-Amz-Signature=d7ed30163bfb5b6579659ece863471f445e2950e44b0eba11617d4460f665b4f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
