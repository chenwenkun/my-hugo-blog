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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZXJ2F66%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T204116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECMaCXVzLXdlc3QtMiJGMEQCICNQw3pvaGJTSRtkBWr6fqdEnPqZsqTjOj%2BH0t5LKTjrAiAkdZuO3hFlHCPewwVSAVVARtGQIwnEa7K5tHz3GIYopyqXBAjs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM8VTM2rf1zpXf68nAKusD%2F%2FMHE%2BlY3sHpX6NJp%2FsnB8ERaxTNOZRJ29%2B%2FWU6uuucBC9mzGCE3VGzSRcPce1%2BCT11uVfwLT2c2STsaoVtI%2BHBlsxB0ArUoYwtU0WuS3yAmnL9w6mPFQLpVHe4G2gKwEcqgHnmbTRiTrteqCB9A25%2B7dt3DxE5ZPo6WEO9G0K1007P3WCsGDvi3YqbSXoiHkQ%2BMjoL1SwdLwl1AO52mAmhneiKaA4BSo5A1aPGpnwGeOUMfI9hTVkagVa08popjrVCvmCxbHEVPJWbi85TKexzca7rGncS9ENb170CY04pd6SiSQqtMR6lVxMVyxWB3ZCjRYYYbYA3m5v0ArL2ZvcHFTkmXCwr%2Bt70irzb9MeqyiPQGL30yu51XLLplEmz2Q8WzKmQrzLWmY%2FpUF9KAbhEXDb6Z3pyFvkFIQVufYf9krrqqlJRTe2ZDcOm4EYTOmREf2LsI3IlnwSB5OYB4zi7gv8kuEjQF2eQIRbWvJGAMrKT7aI%2FXI%2F4HyGU9tojBLCPCau0kgT%2BHQ9WgJJTKn7Cb7qwf%2FmntzIEcQ3Y%2BWfHqZmJ%2BtKfLSpStQdA6TjMjDwBgCuGNiOiDItzGLSdnVDFnKkHUD423eEzN0fERguOaZbhiy%2BElduruTsNBVWXMtwuEzYvrVjbgkJEwwKKb2QY6lwE9KbQWfTaxE39yhq4flrVh9vOL1a%2FijJ%2BmuiNHOH0sveoI8oob6ck3JHBQUbPQFcGwozr1Uofii3hMZz14zkgQAJfzGZXRVXSoofIqmxalQkVXVFCm67ZsGiHFb2m00D2PvRjzQmZXzcwMYw%2FojakDl6qGJSe5DauwwYGrSHt900u8ggcoe%2BKMhfBUH%2BY%2Fz8p0WcRly677&X-Amz-Signature=63f3802974c158913e63c8b9afa222fa99353f204e3353a51b1427e89b71fb79&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ea19d9d1ae355eb7&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZXJ2F66%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T204116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECMaCXVzLXdlc3QtMiJGMEQCICNQw3pvaGJTSRtkBWr6fqdEnPqZsqTjOj%2BH0t5LKTjrAiAkdZuO3hFlHCPewwVSAVVARtGQIwnEa7K5tHz3GIYopyqXBAjs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM8VTM2rf1zpXf68nAKusD%2F%2FMHE%2BlY3sHpX6NJp%2FsnB8ERaxTNOZRJ29%2B%2FWU6uuucBC9mzGCE3VGzSRcPce1%2BCT11uVfwLT2c2STsaoVtI%2BHBlsxB0ArUoYwtU0WuS3yAmnL9w6mPFQLpVHe4G2gKwEcqgHnmbTRiTrteqCB9A25%2B7dt3DxE5ZPo6WEO9G0K1007P3WCsGDvi3YqbSXoiHkQ%2BMjoL1SwdLwl1AO52mAmhneiKaA4BSo5A1aPGpnwGeOUMfI9hTVkagVa08popjrVCvmCxbHEVPJWbi85TKexzca7rGncS9ENb170CY04pd6SiSQqtMR6lVxMVyxWB3ZCjRYYYbYA3m5v0ArL2ZvcHFTkmXCwr%2Bt70irzb9MeqyiPQGL30yu51XLLplEmz2Q8WzKmQrzLWmY%2FpUF9KAbhEXDb6Z3pyFvkFIQVufYf9krrqqlJRTe2ZDcOm4EYTOmREf2LsI3IlnwSB5OYB4zi7gv8kuEjQF2eQIRbWvJGAMrKT7aI%2FXI%2F4HyGU9tojBLCPCau0kgT%2BHQ9WgJJTKn7Cb7qwf%2FmntzIEcQ3Y%2BWfHqZmJ%2BtKfLSpStQdA6TjMjDwBgCuGNiOiDItzGLSdnVDFnKkHUD423eEzN0fERguOaZbhiy%2BElduruTsNBVWXMtwuEzYvrVjbgkJEwwKKb2QY6lwE9KbQWfTaxE39yhq4flrVh9vOL1a%2FijJ%2BmuiNHOH0sveoI8oob6ck3JHBQUbPQFcGwozr1Uofii3hMZz14zkgQAJfzGZXRVXSoofIqmxalQkVXVFCm67ZsGiHFb2m00D2PvRjzQmZXzcwMYw%2FojakDl6qGJSe5DauwwYGrSHt900u8ggcoe%2BKMhfBUH%2BY%2Fz8p0WcRly677&X-Amz-Signature=459c84342754ef197e72f47640242e260f96564cd334ddff739775bc46568392&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7f0e681a732272f4&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZXJ2F66%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T204116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECMaCXVzLXdlc3QtMiJGMEQCICNQw3pvaGJTSRtkBWr6fqdEnPqZsqTjOj%2BH0t5LKTjrAiAkdZuO3hFlHCPewwVSAVVARtGQIwnEa7K5tHz3GIYopyqXBAjs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM8VTM2rf1zpXf68nAKusD%2F%2FMHE%2BlY3sHpX6NJp%2FsnB8ERaxTNOZRJ29%2B%2FWU6uuucBC9mzGCE3VGzSRcPce1%2BCT11uVfwLT2c2STsaoVtI%2BHBlsxB0ArUoYwtU0WuS3yAmnL9w6mPFQLpVHe4G2gKwEcqgHnmbTRiTrteqCB9A25%2B7dt3DxE5ZPo6WEO9G0K1007P3WCsGDvi3YqbSXoiHkQ%2BMjoL1SwdLwl1AO52mAmhneiKaA4BSo5A1aPGpnwGeOUMfI9hTVkagVa08popjrVCvmCxbHEVPJWbi85TKexzca7rGncS9ENb170CY04pd6SiSQqtMR6lVxMVyxWB3ZCjRYYYbYA3m5v0ArL2ZvcHFTkmXCwr%2Bt70irzb9MeqyiPQGL30yu51XLLplEmz2Q8WzKmQrzLWmY%2FpUF9KAbhEXDb6Z3pyFvkFIQVufYf9krrqqlJRTe2ZDcOm4EYTOmREf2LsI3IlnwSB5OYB4zi7gv8kuEjQF2eQIRbWvJGAMrKT7aI%2FXI%2F4HyGU9tojBLCPCau0kgT%2BHQ9WgJJTKn7Cb7qwf%2FmntzIEcQ3Y%2BWfHqZmJ%2BtKfLSpStQdA6TjMjDwBgCuGNiOiDItzGLSdnVDFnKkHUD423eEzN0fERguOaZbhiy%2BElduruTsNBVWXMtwuEzYvrVjbgkJEwwKKb2QY6lwE9KbQWfTaxE39yhq4flrVh9vOL1a%2FijJ%2BmuiNHOH0sveoI8oob6ck3JHBQUbPQFcGwozr1Uofii3hMZz14zkgQAJfzGZXRVXSoofIqmxalQkVXVFCm67ZsGiHFb2m00D2PvRjzQmZXzcwMYw%2FojakDl6qGJSe5DauwwYGrSHt900u8ggcoe%2BKMhfBUH%2BY%2Fz8p0WcRly677&X-Amz-Signature=a2930f0b181534de5e09544df0b0a743bd83335ee5b73162b9653396936674fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=459fb589298b711f&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZXJ2F66%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T204116Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECMaCXVzLXdlc3QtMiJGMEQCICNQw3pvaGJTSRtkBWr6fqdEnPqZsqTjOj%2BH0t5LKTjrAiAkdZuO3hFlHCPewwVSAVVARtGQIwnEa7K5tHz3GIYopyqXBAjs%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM8VTM2rf1zpXf68nAKusD%2F%2FMHE%2BlY3sHpX6NJp%2FsnB8ERaxTNOZRJ29%2B%2FWU6uuucBC9mzGCE3VGzSRcPce1%2BCT11uVfwLT2c2STsaoVtI%2BHBlsxB0ArUoYwtU0WuS3yAmnL9w6mPFQLpVHe4G2gKwEcqgHnmbTRiTrteqCB9A25%2B7dt3DxE5ZPo6WEO9G0K1007P3WCsGDvi3YqbSXoiHkQ%2BMjoL1SwdLwl1AO52mAmhneiKaA4BSo5A1aPGpnwGeOUMfI9hTVkagVa08popjrVCvmCxbHEVPJWbi85TKexzca7rGncS9ENb170CY04pd6SiSQqtMR6lVxMVyxWB3ZCjRYYYbYA3m5v0ArL2ZvcHFTkmXCwr%2Bt70irzb9MeqyiPQGL30yu51XLLplEmz2Q8WzKmQrzLWmY%2FpUF9KAbhEXDb6Z3pyFvkFIQVufYf9krrqqlJRTe2ZDcOm4EYTOmREf2LsI3IlnwSB5OYB4zi7gv8kuEjQF2eQIRbWvJGAMrKT7aI%2FXI%2F4HyGU9tojBLCPCau0kgT%2BHQ9WgJJTKn7Cb7qwf%2FmntzIEcQ3Y%2BWfHqZmJ%2BtKfLSpStQdA6TjMjDwBgCuGNiOiDItzGLSdnVDFnKkHUD423eEzN0fERguOaZbhiy%2BElduruTsNBVWXMtwuEzYvrVjbgkJEwwKKb2QY6lwE9KbQWfTaxE39yhq4flrVh9vOL1a%2FijJ%2BmuiNHOH0sveoI8oob6ck3JHBQUbPQFcGwozr1Uofii3hMZz14zkgQAJfzGZXRVXSoofIqmxalQkVXVFCm67ZsGiHFb2m00D2PvRjzQmZXzcwMYw%2FojakDl6qGJSe5DauwwYGrSHt900u8ggcoe%2BKMhfBUH%2BY%2Fz8p0WcRly677&X-Amz-Signature=bdb3744fda43acc0394a24750af4a8e049f3767c7893f4d7df65dbb950bf56f6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fdecf892cc2a962e&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
