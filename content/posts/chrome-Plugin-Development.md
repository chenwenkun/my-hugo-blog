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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XIKFWHP7%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T120442Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC1cACMTgFs6yB8Q6LbZvLGQw8WC2vt7koNYD453Jj6nwIgHFVCMNOH9d3PGXBA1H6x1z8sCaaXQcRkOVofT86GRKsqlwQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLYe%2Bgso4JlvoK7gaSrrA5JCQig8r%2FLkBbGIHI5F0qNOwmcsAwDQP2WaMPZPOBMV0roT4tlJAO5zao0Wj06tm2V2Bw4oFAXARSBUbm9fEJbRJhWcphCTZ%2Buj7YG4rGU3195YGwNd9ZstSKfV7WmRn7gsne2kE765bDIN80pGycbJ7sxgb2ofaTrqs5buB4tcVt%2B0GuYxYqFAAT0nLSsM6oKDDSl5Gxpm6wURBXbwQ%2BzTZLEVQ%2BTuAWwLKkgZhDJ3X1CGwFTBh10kjqBDztVpoBSBVOxl8qxL8VT6EilTI46fo3w15yWGPmGPPI2aBHsJtr0%2FaoyzFxbOe2xXJijoMhQLE6NRsr9acwD91HOox5%2BjnEfsCylixxc6CXydJWjsijty%2FO1E1Xcd5nW1Xt%2Bn88WXn51MVxnpctazv3Ld1HKdeQlHVGw89hb2IY312OBG%2FCu6aYGZf6SOMOXEL%2BBDB0iqyxGrNrPGWJdyzmzMeUEIEJg60QafpjVjGTChbUwPkiz2owgFQJUSUdlYUySLcUT9JKPzfdTjd9v10vYiIxsZZnqVWpvNCPapoAFpp2SssmRC%2BJU3alAKWwcyLh5wxyYjjpGM3kif6nqKz1fidvA5eed8fq05MKl6ag4adUMwP3RdqHljQWXwsgcAo%2BLDLq0x4ZtwhiN5fMuRMPqYvtkGOpYBZsSeCo27VlzVWaP6mkIuXmNxogvne6T60ZH%2BsVW%2FGms%2B6WgWCL6wkk7%2BFtvTzDjgNgFNBw9DymMb%2BkbCC778%2FYQnoh%2F3w6LjK8lF%2BTDIum559Js2vtwraIanINvHflWKvNKlNVkj79Yj4sNNOhwyR7gHMVQyJ%2BKQfG9PRL6jH9PCSC3FuYfmW%2BaCKwaNjXbm40gfO5kL&X-Amz-Signature=3b58bb6a90ee0a77f7fe615b1c37e45b03c8790e75172595aafa6360a7d5896d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1674cf1a542f0b1b&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XIKFWHP7%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T120442Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC1cACMTgFs6yB8Q6LbZvLGQw8WC2vt7koNYD453Jj6nwIgHFVCMNOH9d3PGXBA1H6x1z8sCaaXQcRkOVofT86GRKsqlwQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLYe%2Bgso4JlvoK7gaSrrA5JCQig8r%2FLkBbGIHI5F0qNOwmcsAwDQP2WaMPZPOBMV0roT4tlJAO5zao0Wj06tm2V2Bw4oFAXARSBUbm9fEJbRJhWcphCTZ%2Buj7YG4rGU3195YGwNd9ZstSKfV7WmRn7gsne2kE765bDIN80pGycbJ7sxgb2ofaTrqs5buB4tcVt%2B0GuYxYqFAAT0nLSsM6oKDDSl5Gxpm6wURBXbwQ%2BzTZLEVQ%2BTuAWwLKkgZhDJ3X1CGwFTBh10kjqBDztVpoBSBVOxl8qxL8VT6EilTI46fo3w15yWGPmGPPI2aBHsJtr0%2FaoyzFxbOe2xXJijoMhQLE6NRsr9acwD91HOox5%2BjnEfsCylixxc6CXydJWjsijty%2FO1E1Xcd5nW1Xt%2Bn88WXn51MVxnpctazv3Ld1HKdeQlHVGw89hb2IY312OBG%2FCu6aYGZf6SOMOXEL%2BBDB0iqyxGrNrPGWJdyzmzMeUEIEJg60QafpjVjGTChbUwPkiz2owgFQJUSUdlYUySLcUT9JKPzfdTjd9v10vYiIxsZZnqVWpvNCPapoAFpp2SssmRC%2BJU3alAKWwcyLh5wxyYjjpGM3kif6nqKz1fidvA5eed8fq05MKl6ag4adUMwP3RdqHljQWXwsgcAo%2BLDLq0x4ZtwhiN5fMuRMPqYvtkGOpYBZsSeCo27VlzVWaP6mkIuXmNxogvne6T60ZH%2BsVW%2FGms%2B6WgWCL6wkk7%2BFtvTzDjgNgFNBw9DymMb%2BkbCC778%2FYQnoh%2F3w6LjK8lF%2BTDIum559Js2vtwraIanINvHflWKvNKlNVkj79Yj4sNNOhwyR7gHMVQyJ%2BKQfG9PRL6jH9PCSC3FuYfmW%2BaCKwaNjXbm40gfO5kL&X-Amz-Signature=29f59158822d70d65e88b055a704ad9dcb7dc7832ddc00c5a166111d4352a075&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9987d5459b77848a&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XIKFWHP7%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T120442Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC1cACMTgFs6yB8Q6LbZvLGQw8WC2vt7koNYD453Jj6nwIgHFVCMNOH9d3PGXBA1H6x1z8sCaaXQcRkOVofT86GRKsqlwQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLYe%2Bgso4JlvoK7gaSrrA5JCQig8r%2FLkBbGIHI5F0qNOwmcsAwDQP2WaMPZPOBMV0roT4tlJAO5zao0Wj06tm2V2Bw4oFAXARSBUbm9fEJbRJhWcphCTZ%2Buj7YG4rGU3195YGwNd9ZstSKfV7WmRn7gsne2kE765bDIN80pGycbJ7sxgb2ofaTrqs5buB4tcVt%2B0GuYxYqFAAT0nLSsM6oKDDSl5Gxpm6wURBXbwQ%2BzTZLEVQ%2BTuAWwLKkgZhDJ3X1CGwFTBh10kjqBDztVpoBSBVOxl8qxL8VT6EilTI46fo3w15yWGPmGPPI2aBHsJtr0%2FaoyzFxbOe2xXJijoMhQLE6NRsr9acwD91HOox5%2BjnEfsCylixxc6CXydJWjsijty%2FO1E1Xcd5nW1Xt%2Bn88WXn51MVxnpctazv3Ld1HKdeQlHVGw89hb2IY312OBG%2FCu6aYGZf6SOMOXEL%2BBDB0iqyxGrNrPGWJdyzmzMeUEIEJg60QafpjVjGTChbUwPkiz2owgFQJUSUdlYUySLcUT9JKPzfdTjd9v10vYiIxsZZnqVWpvNCPapoAFpp2SssmRC%2BJU3alAKWwcyLh5wxyYjjpGM3kif6nqKz1fidvA5eed8fq05MKl6ag4adUMwP3RdqHljQWXwsgcAo%2BLDLq0x4ZtwhiN5fMuRMPqYvtkGOpYBZsSeCo27VlzVWaP6mkIuXmNxogvne6T60ZH%2BsVW%2FGms%2B6WgWCL6wkk7%2BFtvTzDjgNgFNBw9DymMb%2BkbCC778%2FYQnoh%2F3w6LjK8lF%2BTDIum559Js2vtwraIanINvHflWKvNKlNVkj79Yj4sNNOhwyR7gHMVQyJ%2BKQfG9PRL6jH9PCSC3FuYfmW%2BaCKwaNjXbm40gfO5kL&X-Amz-Signature=d4a1583aa9f12e17a4571599c48244b669ca66b6e71db0707d1541fa21b55602&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b57a1cd698c89d94&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XIKFWHP7%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T120442Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEML%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC1cACMTgFs6yB8Q6LbZvLGQw8WC2vt7koNYD453Jj6nwIgHFVCMNOH9d3PGXBA1H6x1z8sCaaXQcRkOVofT86GRKsqlwQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLYe%2Bgso4JlvoK7gaSrrA5JCQig8r%2FLkBbGIHI5F0qNOwmcsAwDQP2WaMPZPOBMV0roT4tlJAO5zao0Wj06tm2V2Bw4oFAXARSBUbm9fEJbRJhWcphCTZ%2Buj7YG4rGU3195YGwNd9ZstSKfV7WmRn7gsne2kE765bDIN80pGycbJ7sxgb2ofaTrqs5buB4tcVt%2B0GuYxYqFAAT0nLSsM6oKDDSl5Gxpm6wURBXbwQ%2BzTZLEVQ%2BTuAWwLKkgZhDJ3X1CGwFTBh10kjqBDztVpoBSBVOxl8qxL8VT6EilTI46fo3w15yWGPmGPPI2aBHsJtr0%2FaoyzFxbOe2xXJijoMhQLE6NRsr9acwD91HOox5%2BjnEfsCylixxc6CXydJWjsijty%2FO1E1Xcd5nW1Xt%2Bn88WXn51MVxnpctazv3Ld1HKdeQlHVGw89hb2IY312OBG%2FCu6aYGZf6SOMOXEL%2BBDB0iqyxGrNrPGWJdyzmzMeUEIEJg60QafpjVjGTChbUwPkiz2owgFQJUSUdlYUySLcUT9JKPzfdTjd9v10vYiIxsZZnqVWpvNCPapoAFpp2SssmRC%2BJU3alAKWwcyLh5wxyYjjpGM3kif6nqKz1fidvA5eed8fq05MKl6ag4adUMwP3RdqHljQWXwsgcAo%2BLDLq0x4ZtwhiN5fMuRMPqYvtkGOpYBZsSeCo27VlzVWaP6mkIuXmNxogvne6T60ZH%2BsVW%2FGms%2B6WgWCL6wkk7%2BFtvTzDjgNgFNBw9DymMb%2BkbCC778%2FYQnoh%2F3w6LjK8lF%2BTDIum559Js2vtwraIanINvHflWKvNKlNVkj79Yj4sNNOhwyR7gHMVQyJ%2BKQfG9PRL6jH9PCSC3FuYfmW%2BaCKwaNjXbm40gfO5kL&X-Amz-Signature=ae2933c1a2f94e5bc4a55ac2c198e966cc764af18d87c2a991def06b917e1cdb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8f11fa0fea054955&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
