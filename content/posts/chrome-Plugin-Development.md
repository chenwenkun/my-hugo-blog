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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662LQFCR4N%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T111238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJGMEQCIDya9xG43JCEOpG7Rs%2F5yfmI1wq3MOWpibhc%2B%2By%2B6cjoAiBERbgDeM%2B6b9XdNKx%2Fx8qY7z2xN95T5FUKXmbgC%2FFelSqXBAjj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMluc%2BMAa5z7t41IXRKusDfyr4MPXiJQEVtJvnuvR3ZaOTHCVriIHNbpxce38k3oPrKHyJn1GezYR4t2auJeqlvi7ksez9A1hY9nZul8mg%2FfGR1yd2vE2RCtn6lvjvjGMEc%2BU9EgT2N8e1pFc2n2eBYQa0CrOHXUaqTOcp16PFRy1YXcxo4nmAzSNqP3YQwd2ux6QsquSLlrazA8jOTH77O5Y8OZ6K05jkWijIhTtM4f%2Fb5PBNhJ9%2BWNA54pV1nNQHCwvWepTbIeAJf3LZOxLLmVDk2k7n5Vj8Pb9iVs0sWiPZeoTnGru6Bq4W5Fa%2F%2FZU37KhcSUcWI2SJwJPpOEkD1m%2FtP%2FbDuLlrpxI%2FGDg04czlVGZNqKbKBWHBw3Zoxy9ZHje3S%2BYPS8i3sZKxIyJoAsulhFqJtXIsd4Y7z6NijP4n%2B6jhOlSElDOXmHa6mWyHJTziTbso75oQJe3Uvg18RSdbbsyAYCAIHXAiyrAOfnBpnM4X6Ufdzj8GOLAhLMsgfITrQGoCg2VCAaU9BRdF0rVPu0eW%2BUU25wgBrsF4HfXDzLEjSKuvch%2FxOQIT03jt0XbFwvnmOfgGOwXZATvV%2BcXb3WvZtRvB7XzpDY8FvTe%2B3Y4EiEfhMrJPO7qZFjoObyGA5cOt7pEKP80t2Cg%2BvHR5HIer6OKpFZkw6KuZ2QY6lwG9L1K8PZkd4A0yeM32OdkDesruBXCsNFI%2Bomt5xDcIFkmrFiPM0YV3oHA5v7EHjj2VdKEcFE9w%2FY1XHNzeqk%2BAyPKtkHRN9evewl6mWLUWOp3vVfpuEEPbC2qEjhyehzb8kV0NYjhJqkftd00TZuA11kjdfXsIkS1wakhBiTgU3kYl4atVdvg9fLe6mLAucAPn2vQRjBKD&X-Amz-Signature=872eae6b667cc22852fe750cef307f74a78584343a70ea8ecb9c7efc29df5627&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ef37e239d42a1ac3&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662LQFCR4N%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T111238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJGMEQCIDya9xG43JCEOpG7Rs%2F5yfmI1wq3MOWpibhc%2B%2By%2B6cjoAiBERbgDeM%2B6b9XdNKx%2Fx8qY7z2xN95T5FUKXmbgC%2FFelSqXBAjj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMluc%2BMAa5z7t41IXRKusDfyr4MPXiJQEVtJvnuvR3ZaOTHCVriIHNbpxce38k3oPrKHyJn1GezYR4t2auJeqlvi7ksez9A1hY9nZul8mg%2FfGR1yd2vE2RCtn6lvjvjGMEc%2BU9EgT2N8e1pFc2n2eBYQa0CrOHXUaqTOcp16PFRy1YXcxo4nmAzSNqP3YQwd2ux6QsquSLlrazA8jOTH77O5Y8OZ6K05jkWijIhTtM4f%2Fb5PBNhJ9%2BWNA54pV1nNQHCwvWepTbIeAJf3LZOxLLmVDk2k7n5Vj8Pb9iVs0sWiPZeoTnGru6Bq4W5Fa%2F%2FZU37KhcSUcWI2SJwJPpOEkD1m%2FtP%2FbDuLlrpxI%2FGDg04czlVGZNqKbKBWHBw3Zoxy9ZHje3S%2BYPS8i3sZKxIyJoAsulhFqJtXIsd4Y7z6NijP4n%2B6jhOlSElDOXmHa6mWyHJTziTbso75oQJe3Uvg18RSdbbsyAYCAIHXAiyrAOfnBpnM4X6Ufdzj8GOLAhLMsgfITrQGoCg2VCAaU9BRdF0rVPu0eW%2BUU25wgBrsF4HfXDzLEjSKuvch%2FxOQIT03jt0XbFwvnmOfgGOwXZATvV%2BcXb3WvZtRvB7XzpDY8FvTe%2B3Y4EiEfhMrJPO7qZFjoObyGA5cOt7pEKP80t2Cg%2BvHR5HIer6OKpFZkw6KuZ2QY6lwG9L1K8PZkd4A0yeM32OdkDesruBXCsNFI%2Bomt5xDcIFkmrFiPM0YV3oHA5v7EHjj2VdKEcFE9w%2FY1XHNzeqk%2BAyPKtkHRN9evewl6mWLUWOp3vVfpuEEPbC2qEjhyehzb8kV0NYjhJqkftd00TZuA11kjdfXsIkS1wakhBiTgU3kYl4atVdvg9fLe6mLAucAPn2vQRjBKD&X-Amz-Signature=83e207856a7b68e7329e30efdc978749619f11701fff2fe86be8f04a010ad4ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7981046e5c461fac&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662LQFCR4N%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T111238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJGMEQCIDya9xG43JCEOpG7Rs%2F5yfmI1wq3MOWpibhc%2B%2By%2B6cjoAiBERbgDeM%2B6b9XdNKx%2Fx8qY7z2xN95T5FUKXmbgC%2FFelSqXBAjj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMluc%2BMAa5z7t41IXRKusDfyr4MPXiJQEVtJvnuvR3ZaOTHCVriIHNbpxce38k3oPrKHyJn1GezYR4t2auJeqlvi7ksez9A1hY9nZul8mg%2FfGR1yd2vE2RCtn6lvjvjGMEc%2BU9EgT2N8e1pFc2n2eBYQa0CrOHXUaqTOcp16PFRy1YXcxo4nmAzSNqP3YQwd2ux6QsquSLlrazA8jOTH77O5Y8OZ6K05jkWijIhTtM4f%2Fb5PBNhJ9%2BWNA54pV1nNQHCwvWepTbIeAJf3LZOxLLmVDk2k7n5Vj8Pb9iVs0sWiPZeoTnGru6Bq4W5Fa%2F%2FZU37KhcSUcWI2SJwJPpOEkD1m%2FtP%2FbDuLlrpxI%2FGDg04czlVGZNqKbKBWHBw3Zoxy9ZHje3S%2BYPS8i3sZKxIyJoAsulhFqJtXIsd4Y7z6NijP4n%2B6jhOlSElDOXmHa6mWyHJTziTbso75oQJe3Uvg18RSdbbsyAYCAIHXAiyrAOfnBpnM4X6Ufdzj8GOLAhLMsgfITrQGoCg2VCAaU9BRdF0rVPu0eW%2BUU25wgBrsF4HfXDzLEjSKuvch%2FxOQIT03jt0XbFwvnmOfgGOwXZATvV%2BcXb3WvZtRvB7XzpDY8FvTe%2B3Y4EiEfhMrJPO7qZFjoObyGA5cOt7pEKP80t2Cg%2BvHR5HIer6OKpFZkw6KuZ2QY6lwG9L1K8PZkd4A0yeM32OdkDesruBXCsNFI%2Bomt5xDcIFkmrFiPM0YV3oHA5v7EHjj2VdKEcFE9w%2FY1XHNzeqk%2BAyPKtkHRN9evewl6mWLUWOp3vVfpuEEPbC2qEjhyehzb8kV0NYjhJqkftd00TZuA11kjdfXsIkS1wakhBiTgU3kYl4atVdvg9fLe6mLAucAPn2vQRjBKD&X-Amz-Signature=1894857561fa36c2dc9a735531ffaa58898b3907a5f74c786ea73f65aceda904&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d9e211ed5026efe5&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662LQFCR4N%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T111238Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBoaCXVzLXdlc3QtMiJGMEQCIDya9xG43JCEOpG7Rs%2F5yfmI1wq3MOWpibhc%2B%2By%2B6cjoAiBERbgDeM%2B6b9XdNKx%2Fx8qY7z2xN95T5FUKXmbgC%2FFelSqXBAjj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMluc%2BMAa5z7t41IXRKusDfyr4MPXiJQEVtJvnuvR3ZaOTHCVriIHNbpxce38k3oPrKHyJn1GezYR4t2auJeqlvi7ksez9A1hY9nZul8mg%2FfGR1yd2vE2RCtn6lvjvjGMEc%2BU9EgT2N8e1pFc2n2eBYQa0CrOHXUaqTOcp16PFRy1YXcxo4nmAzSNqP3YQwd2ux6QsquSLlrazA8jOTH77O5Y8OZ6K05jkWijIhTtM4f%2Fb5PBNhJ9%2BWNA54pV1nNQHCwvWepTbIeAJf3LZOxLLmVDk2k7n5Vj8Pb9iVs0sWiPZeoTnGru6Bq4W5Fa%2F%2FZU37KhcSUcWI2SJwJPpOEkD1m%2FtP%2FbDuLlrpxI%2FGDg04czlVGZNqKbKBWHBw3Zoxy9ZHje3S%2BYPS8i3sZKxIyJoAsulhFqJtXIsd4Y7z6NijP4n%2B6jhOlSElDOXmHa6mWyHJTziTbso75oQJe3Uvg18RSdbbsyAYCAIHXAiyrAOfnBpnM4X6Ufdzj8GOLAhLMsgfITrQGoCg2VCAaU9BRdF0rVPu0eW%2BUU25wgBrsF4HfXDzLEjSKuvch%2FxOQIT03jt0XbFwvnmOfgGOwXZATvV%2BcXb3WvZtRvB7XzpDY8FvTe%2B3Y4EiEfhMrJPO7qZFjoObyGA5cOt7pEKP80t2Cg%2BvHR5HIer6OKpFZkw6KuZ2QY6lwG9L1K8PZkd4A0yeM32OdkDesruBXCsNFI%2Bomt5xDcIFkmrFiPM0YV3oHA5v7EHjj2VdKEcFE9w%2FY1XHNzeqk%2BAyPKtkHRN9evewl6mWLUWOp3vVfpuEEPbC2qEjhyehzb8kV0NYjhJqkftd00TZuA11kjdfXsIkS1wakhBiTgU3kYl4atVdvg9fLe6mLAucAPn2vQRjBKD&X-Amz-Signature=5673a4fd20554373823222f127de03fa7c7fdf06eb5941a50065d25ff523966e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=26fcfc4c117aa4fb&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
