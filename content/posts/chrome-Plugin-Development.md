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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TB2XBI66%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T112110Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIDOCUCvXceJn5FFnVLA2AWotyRkTxM6mCP6hf8B46uY5AiB6St1gHP5gKZ9pVwg0XbBjZVsCfx%2FVDh21I0VwgQ87oCqXBAj4%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2FQZHU2RlhCVSo84fKusDfMZzPoqSf9W5ZkSE7SW6L17tfPjMYOQdcdY2nwHEOs5wDhzHrZUWmYzoL7eVSqSGo%2Ba%2FS9Q3H4uNIrcd16YDhx8MNeuYHayuZxXxxU8zDJPoTP6S9CQqg59vc8cIt2FLLMN6EpdwmkzleOEo4RQBWqcEbMhpNvt56pVQZMqBDFpUCdG9XTf7B7LlYs6VA%2B%2F%2BYRjdiqhuU9ZPVJVhGIh3PBqVtzx8A1%2Ft774a7eF0qkN9wQp9LlybNIbiAoK7lCoIMu9nvRP%2BF2Y0LJmQQP74kcJSm%2B2iE6nnEDh0c1Jt81uTRZBymdhNDiWvhLIawlcAGtE4NLp4CR%2BBqnYEI2%2BuqnzXdAFYd4mgLbQf38336fzPV6UMHBJ8goyS%2Bq338FReK8F7rg6XTfTbGR4ncH9TEXLjJjDf34lZ3pMiBSW3HA%2Fjbea2XkOdV7JirArW5I25CAnFNnB5hsWZZrwiJ4ZlaoHLyGFR%2FbiBNiHvNZYcxuVUpK5nQSr7PqGP0m3akCeOyZasZjOqOHz4Eqr8N6hfRAKL38DwGNH54S%2B06XTMxOeKMV%2BSSbHPyy33us25YwI0MFdBxkla9G8oGXQPA6qHyCeXucX2v6%2FhVR%2FiwzoeNsF9MRN5Z11UrDNXJu2i7uMZm2VIzoFa5%2B2FZ%2F4wjIue2QY6lwERtkm%2BkRl8iiTSDaEafLhOXpIX5BMUYjj1%2Brni%2B%2BeYligVjiFcPCVy4Y5kf%2FirXq1eRoezG672fm9qD61n0wguZdc7DzTl6LTwMvEKGNBWFXPhSgT85s4Q6SmfayUTQympwfn%2Bw6N9vhy%2B3uUYxqzSuBLquNphhE%2F7pdAUKnfbnwsQYn3tBYlZ1hSuAAT12%2FlWKM1dzIqZ&X-Amz-Signature=c971c5e41ccabbd71c00bf9b4fc4daae619f6de973c6c0a67746869be50484dc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3bf66ec463edc149&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TB2XBI66%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T112110Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIDOCUCvXceJn5FFnVLA2AWotyRkTxM6mCP6hf8B46uY5AiB6St1gHP5gKZ9pVwg0XbBjZVsCfx%2FVDh21I0VwgQ87oCqXBAj4%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2FQZHU2RlhCVSo84fKusDfMZzPoqSf9W5ZkSE7SW6L17tfPjMYOQdcdY2nwHEOs5wDhzHrZUWmYzoL7eVSqSGo%2Ba%2FS9Q3H4uNIrcd16YDhx8MNeuYHayuZxXxxU8zDJPoTP6S9CQqg59vc8cIt2FLLMN6EpdwmkzleOEo4RQBWqcEbMhpNvt56pVQZMqBDFpUCdG9XTf7B7LlYs6VA%2B%2F%2BYRjdiqhuU9ZPVJVhGIh3PBqVtzx8A1%2Ft774a7eF0qkN9wQp9LlybNIbiAoK7lCoIMu9nvRP%2BF2Y0LJmQQP74kcJSm%2B2iE6nnEDh0c1Jt81uTRZBymdhNDiWvhLIawlcAGtE4NLp4CR%2BBqnYEI2%2BuqnzXdAFYd4mgLbQf38336fzPV6UMHBJ8goyS%2Bq338FReK8F7rg6XTfTbGR4ncH9TEXLjJjDf34lZ3pMiBSW3HA%2Fjbea2XkOdV7JirArW5I25CAnFNnB5hsWZZrwiJ4ZlaoHLyGFR%2FbiBNiHvNZYcxuVUpK5nQSr7PqGP0m3akCeOyZasZjOqOHz4Eqr8N6hfRAKL38DwGNH54S%2B06XTMxOeKMV%2BSSbHPyy33us25YwI0MFdBxkla9G8oGXQPA6qHyCeXucX2v6%2FhVR%2FiwzoeNsF9MRN5Z11UrDNXJu2i7uMZm2VIzoFa5%2B2FZ%2F4wjIue2QY6lwERtkm%2BkRl8iiTSDaEafLhOXpIX5BMUYjj1%2Brni%2B%2BeYligVjiFcPCVy4Y5kf%2FirXq1eRoezG672fm9qD61n0wguZdc7DzTl6LTwMvEKGNBWFXPhSgT85s4Q6SmfayUTQympwfn%2Bw6N9vhy%2B3uUYxqzSuBLquNphhE%2F7pdAUKnfbnwsQYn3tBYlZ1hSuAAT12%2FlWKM1dzIqZ&X-Amz-Signature=a5f0be11bc1e2cb79cf001ec0fc248e03fef9ff00fb20edac63e1bf0896be958&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=dc174824caec8241&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TB2XBI66%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T112110Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIDOCUCvXceJn5FFnVLA2AWotyRkTxM6mCP6hf8B46uY5AiB6St1gHP5gKZ9pVwg0XbBjZVsCfx%2FVDh21I0VwgQ87oCqXBAj4%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2FQZHU2RlhCVSo84fKusDfMZzPoqSf9W5ZkSE7SW6L17tfPjMYOQdcdY2nwHEOs5wDhzHrZUWmYzoL7eVSqSGo%2Ba%2FS9Q3H4uNIrcd16YDhx8MNeuYHayuZxXxxU8zDJPoTP6S9CQqg59vc8cIt2FLLMN6EpdwmkzleOEo4RQBWqcEbMhpNvt56pVQZMqBDFpUCdG9XTf7B7LlYs6VA%2B%2F%2BYRjdiqhuU9ZPVJVhGIh3PBqVtzx8A1%2Ft774a7eF0qkN9wQp9LlybNIbiAoK7lCoIMu9nvRP%2BF2Y0LJmQQP74kcJSm%2B2iE6nnEDh0c1Jt81uTRZBymdhNDiWvhLIawlcAGtE4NLp4CR%2BBqnYEI2%2BuqnzXdAFYd4mgLbQf38336fzPV6UMHBJ8goyS%2Bq338FReK8F7rg6XTfTbGR4ncH9TEXLjJjDf34lZ3pMiBSW3HA%2Fjbea2XkOdV7JirArW5I25CAnFNnB5hsWZZrwiJ4ZlaoHLyGFR%2FbiBNiHvNZYcxuVUpK5nQSr7PqGP0m3akCeOyZasZjOqOHz4Eqr8N6hfRAKL38DwGNH54S%2B06XTMxOeKMV%2BSSbHPyy33us25YwI0MFdBxkla9G8oGXQPA6qHyCeXucX2v6%2FhVR%2FiwzoeNsF9MRN5Z11UrDNXJu2i7uMZm2VIzoFa5%2B2FZ%2F4wjIue2QY6lwERtkm%2BkRl8iiTSDaEafLhOXpIX5BMUYjj1%2Brni%2B%2BeYligVjiFcPCVy4Y5kf%2FirXq1eRoezG672fm9qD61n0wguZdc7DzTl6LTwMvEKGNBWFXPhSgT85s4Q6SmfayUTQympwfn%2Bw6N9vhy%2B3uUYxqzSuBLquNphhE%2F7pdAUKnfbnwsQYn3tBYlZ1hSuAAT12%2FlWKM1dzIqZ&X-Amz-Signature=e4428e60df39be8906c0d7b77c1e19067025f66c4f4971dee9a023fbdb64dd34&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d966233d39571d96&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TB2XBI66%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T112110Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIDOCUCvXceJn5FFnVLA2AWotyRkTxM6mCP6hf8B46uY5AiB6St1gHP5gKZ9pVwg0XbBjZVsCfx%2FVDh21I0VwgQ87oCqXBAj4%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2FQZHU2RlhCVSo84fKusDfMZzPoqSf9W5ZkSE7SW6L17tfPjMYOQdcdY2nwHEOs5wDhzHrZUWmYzoL7eVSqSGo%2Ba%2FS9Q3H4uNIrcd16YDhx8MNeuYHayuZxXxxU8zDJPoTP6S9CQqg59vc8cIt2FLLMN6EpdwmkzleOEo4RQBWqcEbMhpNvt56pVQZMqBDFpUCdG9XTf7B7LlYs6VA%2B%2F%2BYRjdiqhuU9ZPVJVhGIh3PBqVtzx8A1%2Ft774a7eF0qkN9wQp9LlybNIbiAoK7lCoIMu9nvRP%2BF2Y0LJmQQP74kcJSm%2B2iE6nnEDh0c1Jt81uTRZBymdhNDiWvhLIawlcAGtE4NLp4CR%2BBqnYEI2%2BuqnzXdAFYd4mgLbQf38336fzPV6UMHBJ8goyS%2Bq338FReK8F7rg6XTfTbGR4ncH9TEXLjJjDf34lZ3pMiBSW3HA%2Fjbea2XkOdV7JirArW5I25CAnFNnB5hsWZZrwiJ4ZlaoHLyGFR%2FbiBNiHvNZYcxuVUpK5nQSr7PqGP0m3akCeOyZasZjOqOHz4Eqr8N6hfRAKL38DwGNH54S%2B06XTMxOeKMV%2BSSbHPyy33us25YwI0MFdBxkla9G8oGXQPA6qHyCeXucX2v6%2FhVR%2FiwzoeNsF9MRN5Z11UrDNXJu2i7uMZm2VIzoFa5%2B2FZ%2F4wjIue2QY6lwERtkm%2BkRl8iiTSDaEafLhOXpIX5BMUYjj1%2Brni%2B%2BeYligVjiFcPCVy4Y5kf%2FirXq1eRoezG672fm9qD61n0wguZdc7DzTl6LTwMvEKGNBWFXPhSgT85s4Q6SmfayUTQympwfn%2Bw6N9vhy%2B3uUYxqzSuBLquNphhE%2F7pdAUKnfbnwsQYn3tBYlZ1hSuAAT12%2FlWKM1dzIqZ&X-Amz-Signature=2781a226c569902a1293280aa7e2a80bd9b122bbd6ca02e2e0dba770c9a736bf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0d90e96c058ff427&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
