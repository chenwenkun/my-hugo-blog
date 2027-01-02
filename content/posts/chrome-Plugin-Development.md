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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UMBIIBTQ%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T035920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGIaCXVzLXdlc3QtMiJGMEQCIF1%2F1wXeYFnncXTiocaztcpZBbCmtYvHiwWpfZLVYKKwAiAxrQXWb%2Fp7hiIKLxF9z4XcmoJyPIQMGV3gkZEA5kogVyqOBAgqEAAaDDYzNzQyMzE4MzgwNSIMbWn7HsAdoHw14b06KusD2DLqgFusnL%2Fyvl1%2FSGUDL5AOQZopaAteCkN1MdqdHswMgyQwJSkUGUDaJf1JMlEDokScQt2bI12ZqjqXjP%2B8i5hROKF6hKDGktpQPZ2dK3q4mPiiU%2Bwx9GzW%2Fjk5iWgbK8HeSj7kQD8lxoZsZnfIsmzvHH11QH%2FLkPpL9tMHu%2Fpt%2FngB%2B8Zf9Sk35pBX3C7KuV5azI%2BI1Ryn6eQKEnwqwjUuLIU4HZNqz22zG%2FuQ%2F2hOIJVNWIx2ORXxRT%2Fq2KQ%2FSAvJ5FHOmQMAJfQQzWDbgng%2Fw8TFT%2BqKliiENp2Ieyd4UF%2FguukgW%2FiDyArywpL4ZAWmPuKbDOeYyY%2BSJb%2BEHvyoxYPKRvaIKUXhfFOkKzy69qlmW6o%2FtccdLjTxvwPNJD001zk1n4ENeU8T98gq63U6RXjKuMSZDmTJYewvhLZ2pkvYkDFBi%2B152%2BSKzKYBCT4CuFFRJA%2FytNYaIkpfn5JTJ1dSgdMi2av%2BT4ltE5Azpi1f%2FkS1A%2FwhZguXENvd4lamiKuclQEh7d7koD6gaYgurolnnQ%2B2hO%2FW0d17ejGA7%2BV6pv0keQ3enUnHlJRVVyZRVqISmptFViD17rJrJdjayZD7DBuB8eIkh%2F4IbMlhLJM6EGNzHAHl52s3Ycnrm6cjUh%2BvEKkMzIgwvavh2QY6lwHT5%2BgGvlhznZ1KwSM8t8%2ByMk9qtJsSk4LGkt%2FS88lpg2jJ3PsZhXcVe2DFpegudFiLEMfyeDvcapk%2F7iaQwlrH1sGtY2SFqvNVhQPMd2cE6Mewrrn3G52t8HCzvods%2B5V6GL0aE1%2BKDUADbDJGGShju0CFVUGTFyn00toIjB56RHW1tTkdeGve9LwesjyPqn8txzmlskH2&X-Amz-Signature=c234793bee810ea32ea33cf49b0b5590db98df6321a590c923d67eefea8238f4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9c0a1ee926e82728&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UMBIIBTQ%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T035920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGIaCXVzLXdlc3QtMiJGMEQCIF1%2F1wXeYFnncXTiocaztcpZBbCmtYvHiwWpfZLVYKKwAiAxrQXWb%2Fp7hiIKLxF9z4XcmoJyPIQMGV3gkZEA5kogVyqOBAgqEAAaDDYzNzQyMzE4MzgwNSIMbWn7HsAdoHw14b06KusD2DLqgFusnL%2Fyvl1%2FSGUDL5AOQZopaAteCkN1MdqdHswMgyQwJSkUGUDaJf1JMlEDokScQt2bI12ZqjqXjP%2B8i5hROKF6hKDGktpQPZ2dK3q4mPiiU%2Bwx9GzW%2Fjk5iWgbK8HeSj7kQD8lxoZsZnfIsmzvHH11QH%2FLkPpL9tMHu%2Fpt%2FngB%2B8Zf9Sk35pBX3C7KuV5azI%2BI1Ryn6eQKEnwqwjUuLIU4HZNqz22zG%2FuQ%2F2hOIJVNWIx2ORXxRT%2Fq2KQ%2FSAvJ5FHOmQMAJfQQzWDbgng%2Fw8TFT%2BqKliiENp2Ieyd4UF%2FguukgW%2FiDyArywpL4ZAWmPuKbDOeYyY%2BSJb%2BEHvyoxYPKRvaIKUXhfFOkKzy69qlmW6o%2FtccdLjTxvwPNJD001zk1n4ENeU8T98gq63U6RXjKuMSZDmTJYewvhLZ2pkvYkDFBi%2B152%2BSKzKYBCT4CuFFRJA%2FytNYaIkpfn5JTJ1dSgdMi2av%2BT4ltE5Azpi1f%2FkS1A%2FwhZguXENvd4lamiKuclQEh7d7koD6gaYgurolnnQ%2B2hO%2FW0d17ejGA7%2BV6pv0keQ3enUnHlJRVVyZRVqISmptFViD17rJrJdjayZD7DBuB8eIkh%2F4IbMlhLJM6EGNzHAHl52s3Ycnrm6cjUh%2BvEKkMzIgwvavh2QY6lwHT5%2BgGvlhznZ1KwSM8t8%2ByMk9qtJsSk4LGkt%2FS88lpg2jJ3PsZhXcVe2DFpegudFiLEMfyeDvcapk%2F7iaQwlrH1sGtY2SFqvNVhQPMd2cE6Mewrrn3G52t8HCzvods%2B5V6GL0aE1%2BKDUADbDJGGShju0CFVUGTFyn00toIjB56RHW1tTkdeGve9LwesjyPqn8txzmlskH2&X-Amz-Signature=eafe9b1b09861e81869f6c42c0c4073bf55138846695939754badef3c73ee8e3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5aff0e4961827a77&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UMBIIBTQ%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T035920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGIaCXVzLXdlc3QtMiJGMEQCIF1%2F1wXeYFnncXTiocaztcpZBbCmtYvHiwWpfZLVYKKwAiAxrQXWb%2Fp7hiIKLxF9z4XcmoJyPIQMGV3gkZEA5kogVyqOBAgqEAAaDDYzNzQyMzE4MzgwNSIMbWn7HsAdoHw14b06KusD2DLqgFusnL%2Fyvl1%2FSGUDL5AOQZopaAteCkN1MdqdHswMgyQwJSkUGUDaJf1JMlEDokScQt2bI12ZqjqXjP%2B8i5hROKF6hKDGktpQPZ2dK3q4mPiiU%2Bwx9GzW%2Fjk5iWgbK8HeSj7kQD8lxoZsZnfIsmzvHH11QH%2FLkPpL9tMHu%2Fpt%2FngB%2B8Zf9Sk35pBX3C7KuV5azI%2BI1Ryn6eQKEnwqwjUuLIU4HZNqz22zG%2FuQ%2F2hOIJVNWIx2ORXxRT%2Fq2KQ%2FSAvJ5FHOmQMAJfQQzWDbgng%2Fw8TFT%2BqKliiENp2Ieyd4UF%2FguukgW%2FiDyArywpL4ZAWmPuKbDOeYyY%2BSJb%2BEHvyoxYPKRvaIKUXhfFOkKzy69qlmW6o%2FtccdLjTxvwPNJD001zk1n4ENeU8T98gq63U6RXjKuMSZDmTJYewvhLZ2pkvYkDFBi%2B152%2BSKzKYBCT4CuFFRJA%2FytNYaIkpfn5JTJ1dSgdMi2av%2BT4ltE5Azpi1f%2FkS1A%2FwhZguXENvd4lamiKuclQEh7d7koD6gaYgurolnnQ%2B2hO%2FW0d17ejGA7%2BV6pv0keQ3enUnHlJRVVyZRVqISmptFViD17rJrJdjayZD7DBuB8eIkh%2F4IbMlhLJM6EGNzHAHl52s3Ycnrm6cjUh%2BvEKkMzIgwvavh2QY6lwHT5%2BgGvlhznZ1KwSM8t8%2ByMk9qtJsSk4LGkt%2FS88lpg2jJ3PsZhXcVe2DFpegudFiLEMfyeDvcapk%2F7iaQwlrH1sGtY2SFqvNVhQPMd2cE6Mewrrn3G52t8HCzvods%2B5V6GL0aE1%2BKDUADbDJGGShju0CFVUGTFyn00toIjB56RHW1tTkdeGve9LwesjyPqn8txzmlskH2&X-Amz-Signature=0a83c95d3c9685a00f1a5a293b1d7d0b51ef4a710a96fa37af4f9d2ddbc6ac5f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ec04e45716912c44&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UMBIIBTQ%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T035920Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGIaCXVzLXdlc3QtMiJGMEQCIF1%2F1wXeYFnncXTiocaztcpZBbCmtYvHiwWpfZLVYKKwAiAxrQXWb%2Fp7hiIKLxF9z4XcmoJyPIQMGV3gkZEA5kogVyqOBAgqEAAaDDYzNzQyMzE4MzgwNSIMbWn7HsAdoHw14b06KusD2DLqgFusnL%2Fyvl1%2FSGUDL5AOQZopaAteCkN1MdqdHswMgyQwJSkUGUDaJf1JMlEDokScQt2bI12ZqjqXjP%2B8i5hROKF6hKDGktpQPZ2dK3q4mPiiU%2Bwx9GzW%2Fjk5iWgbK8HeSj7kQD8lxoZsZnfIsmzvHH11QH%2FLkPpL9tMHu%2Fpt%2FngB%2B8Zf9Sk35pBX3C7KuV5azI%2BI1Ryn6eQKEnwqwjUuLIU4HZNqz22zG%2FuQ%2F2hOIJVNWIx2ORXxRT%2Fq2KQ%2FSAvJ5FHOmQMAJfQQzWDbgng%2Fw8TFT%2BqKliiENp2Ieyd4UF%2FguukgW%2FiDyArywpL4ZAWmPuKbDOeYyY%2BSJb%2BEHvyoxYPKRvaIKUXhfFOkKzy69qlmW6o%2FtccdLjTxvwPNJD001zk1n4ENeU8T98gq63U6RXjKuMSZDmTJYewvhLZ2pkvYkDFBi%2B152%2BSKzKYBCT4CuFFRJA%2FytNYaIkpfn5JTJ1dSgdMi2av%2BT4ltE5Azpi1f%2FkS1A%2FwhZguXENvd4lamiKuclQEh7d7koD6gaYgurolnnQ%2B2hO%2FW0d17ejGA7%2BV6pv0keQ3enUnHlJRVVyZRVqISmptFViD17rJrJdjayZD7DBuB8eIkh%2F4IbMlhLJM6EGNzHAHl52s3Ycnrm6cjUh%2BvEKkMzIgwvavh2QY6lwHT5%2BgGvlhznZ1KwSM8t8%2ByMk9qtJsSk4LGkt%2FS88lpg2jJ3PsZhXcVe2DFpegudFiLEMfyeDvcapk%2F7iaQwlrH1sGtY2SFqvNVhQPMd2cE6Mewrrn3G52t8HCzvods%2B5V6GL0aE1%2BKDUADbDJGGShju0CFVUGTFyn00toIjB56RHW1tTkdeGve9LwesjyPqn8txzmlskH2&X-Amz-Signature=76a570dd83327766fd480b10afb0d2b9e60056e8c2b477ab528c8a9afba43a3e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8be5fd9cb7e90d5e&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
