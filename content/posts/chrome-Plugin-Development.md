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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XAF5VZOF%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T055301Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEA0aCXVzLXdlc3QtMiJHMEUCIQCosxHu5QGza6yeeSKGsNvVDj1mt9HTbM%2FV6%2BRxPLeCGwIgCCTi7UwofwF%2BioujI0p1GQIjhmJPMrB3crrxuU8WmjYqiAQI1v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCMi19NBvEmKaddqryrcA1pQxh5Ue1%2F%2F4ewEWXX0DbLWT53ASgv6p8P1eaznCcGAdZsmmUybA3%2FavPPaiGfCgT2Z7Yv30LXF69%2BZuJJdb13aqPu38xeqBELwNji5CP01GpCIapD%2BCT5JTKtCB8yJTB%2FA0TP3bSKxnrHzxddV0JD%2FwefHRiiMQ5%2F2WECh3E3KijG5ueJkEwURZB6dDrjPw%2F75HxYDIUvhC0BQAlxX9WRnsgFJ44BdfV1h%2BwjkiwAW21E0BbI6zeUyT7KZ7j6e0bDkULZcenayZUX08liyDde7xg0UfxvJoYsAQgBvaH31kVlAwUu7sgtfmBy%2FIkZ2BOBzcNBjjrl2OyN6VO%2BCDaQnSOmK63Y0UQaE6HeAGuXdG85N7%2FqJamU148luWqXckw0uJAGSEfSSAwugqcQzeSEv%2FE5GhmHsXEM2OkzPRhjChuXuk5aUaaxYXKP8NbukrDaKPeYUho9atVM8d6Yma0Y0Tzf8KssqDY9cTSfFH3XyTBDdROnpH%2FVakMdVipUEnUkDEwfY33xKD00KljkXeVJCs5h1Iv2ANFlX%2FEqZactIQS7CvAdcaz6cKBf2Jzhb%2BkYaCt%2FpN5RqE3SPa7il68EyISutjUahqaD2AiAEddzNI8rDljvo1Lu8I%2F6%2BMLOX3tgGOqUBvFatUev4XYrRBXnfq2cyHFfP6TzR5SXI%2F6dq04BUQ5H6i4TyvQ2rI0u%2B8nODqHXxvb0x88e9B5yEuwfryVoxL8fJDtUhiG2BpEoDl220W%2FQU1yWUJNUk1CMZR1EeG4PrY20MxPGTY7XSqZp%2Fh%2FyrLKuc5rSIyeq%2BDbCgbPriUEHFMgCLjHJaNgDkTTUC4z4tHGkK7%2FzgM%2FdPy%2B7YiZdPZtvByF6v&X-Amz-Signature=dd34c520fed83c17e9e472aa7a2c047a36c711ae0f0aa6c61465e262dabe9d59&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XAF5VZOF%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T055301Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEA0aCXVzLXdlc3QtMiJHMEUCIQCosxHu5QGza6yeeSKGsNvVDj1mt9HTbM%2FV6%2BRxPLeCGwIgCCTi7UwofwF%2BioujI0p1GQIjhmJPMrB3crrxuU8WmjYqiAQI1v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCMi19NBvEmKaddqryrcA1pQxh5Ue1%2F%2F4ewEWXX0DbLWT53ASgv6p8P1eaznCcGAdZsmmUybA3%2FavPPaiGfCgT2Z7Yv30LXF69%2BZuJJdb13aqPu38xeqBELwNji5CP01GpCIapD%2BCT5JTKtCB8yJTB%2FA0TP3bSKxnrHzxddV0JD%2FwefHRiiMQ5%2F2WECh3E3KijG5ueJkEwURZB6dDrjPw%2F75HxYDIUvhC0BQAlxX9WRnsgFJ44BdfV1h%2BwjkiwAW21E0BbI6zeUyT7KZ7j6e0bDkULZcenayZUX08liyDde7xg0UfxvJoYsAQgBvaH31kVlAwUu7sgtfmBy%2FIkZ2BOBzcNBjjrl2OyN6VO%2BCDaQnSOmK63Y0UQaE6HeAGuXdG85N7%2FqJamU148luWqXckw0uJAGSEfSSAwugqcQzeSEv%2FE5GhmHsXEM2OkzPRhjChuXuk5aUaaxYXKP8NbukrDaKPeYUho9atVM8d6Yma0Y0Tzf8KssqDY9cTSfFH3XyTBDdROnpH%2FVakMdVipUEnUkDEwfY33xKD00KljkXeVJCs5h1Iv2ANFlX%2FEqZactIQS7CvAdcaz6cKBf2Jzhb%2BkYaCt%2FpN5RqE3SPa7il68EyISutjUahqaD2AiAEddzNI8rDljvo1Lu8I%2F6%2BMLOX3tgGOqUBvFatUev4XYrRBXnfq2cyHFfP6TzR5SXI%2F6dq04BUQ5H6i4TyvQ2rI0u%2B8nODqHXxvb0x88e9B5yEuwfryVoxL8fJDtUhiG2BpEoDl220W%2FQU1yWUJNUk1CMZR1EeG4PrY20MxPGTY7XSqZp%2Fh%2FyrLKuc5rSIyeq%2BDbCgbPriUEHFMgCLjHJaNgDkTTUC4z4tHGkK7%2FzgM%2FdPy%2B7YiZdPZtvByF6v&X-Amz-Signature=d67cedcbc07210982c9190ae8669b4af73c2495ed2e6fef8201d748556f53c44&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XAF5VZOF%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T055301Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEA0aCXVzLXdlc3QtMiJHMEUCIQCosxHu5QGza6yeeSKGsNvVDj1mt9HTbM%2FV6%2BRxPLeCGwIgCCTi7UwofwF%2BioujI0p1GQIjhmJPMrB3crrxuU8WmjYqiAQI1v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCMi19NBvEmKaddqryrcA1pQxh5Ue1%2F%2F4ewEWXX0DbLWT53ASgv6p8P1eaznCcGAdZsmmUybA3%2FavPPaiGfCgT2Z7Yv30LXF69%2BZuJJdb13aqPu38xeqBELwNji5CP01GpCIapD%2BCT5JTKtCB8yJTB%2FA0TP3bSKxnrHzxddV0JD%2FwefHRiiMQ5%2F2WECh3E3KijG5ueJkEwURZB6dDrjPw%2F75HxYDIUvhC0BQAlxX9WRnsgFJ44BdfV1h%2BwjkiwAW21E0BbI6zeUyT7KZ7j6e0bDkULZcenayZUX08liyDde7xg0UfxvJoYsAQgBvaH31kVlAwUu7sgtfmBy%2FIkZ2BOBzcNBjjrl2OyN6VO%2BCDaQnSOmK63Y0UQaE6HeAGuXdG85N7%2FqJamU148luWqXckw0uJAGSEfSSAwugqcQzeSEv%2FE5GhmHsXEM2OkzPRhjChuXuk5aUaaxYXKP8NbukrDaKPeYUho9atVM8d6Yma0Y0Tzf8KssqDY9cTSfFH3XyTBDdROnpH%2FVakMdVipUEnUkDEwfY33xKD00KljkXeVJCs5h1Iv2ANFlX%2FEqZactIQS7CvAdcaz6cKBf2Jzhb%2BkYaCt%2FpN5RqE3SPa7il68EyISutjUahqaD2AiAEddzNI8rDljvo1Lu8I%2F6%2BMLOX3tgGOqUBvFatUev4XYrRBXnfq2cyHFfP6TzR5SXI%2F6dq04BUQ5H6i4TyvQ2rI0u%2B8nODqHXxvb0x88e9B5yEuwfryVoxL8fJDtUhiG2BpEoDl220W%2FQU1yWUJNUk1CMZR1EeG4PrY20MxPGTY7XSqZp%2Fh%2FyrLKuc5rSIyeq%2BDbCgbPriUEHFMgCLjHJaNgDkTTUC4z4tHGkK7%2FzgM%2FdPy%2B7YiZdPZtvByF6v&X-Amz-Signature=eb561be8afd2de7a61e6e39c237de3a3fd98c3ee2c7eb704ce863f664ba23577&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XAF5VZOF%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T055301Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEA0aCXVzLXdlc3QtMiJHMEUCIQCosxHu5QGza6yeeSKGsNvVDj1mt9HTbM%2FV6%2BRxPLeCGwIgCCTi7UwofwF%2BioujI0p1GQIjhmJPMrB3crrxuU8WmjYqiAQI1v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCMi19NBvEmKaddqryrcA1pQxh5Ue1%2F%2F4ewEWXX0DbLWT53ASgv6p8P1eaznCcGAdZsmmUybA3%2FavPPaiGfCgT2Z7Yv30LXF69%2BZuJJdb13aqPu38xeqBELwNji5CP01GpCIapD%2BCT5JTKtCB8yJTB%2FA0TP3bSKxnrHzxddV0JD%2FwefHRiiMQ5%2F2WECh3E3KijG5ueJkEwURZB6dDrjPw%2F75HxYDIUvhC0BQAlxX9WRnsgFJ44BdfV1h%2BwjkiwAW21E0BbI6zeUyT7KZ7j6e0bDkULZcenayZUX08liyDde7xg0UfxvJoYsAQgBvaH31kVlAwUu7sgtfmBy%2FIkZ2BOBzcNBjjrl2OyN6VO%2BCDaQnSOmK63Y0UQaE6HeAGuXdG85N7%2FqJamU148luWqXckw0uJAGSEfSSAwugqcQzeSEv%2FE5GhmHsXEM2OkzPRhjChuXuk5aUaaxYXKP8NbukrDaKPeYUho9atVM8d6Yma0Y0Tzf8KssqDY9cTSfFH3XyTBDdROnpH%2FVakMdVipUEnUkDEwfY33xKD00KljkXeVJCs5h1Iv2ANFlX%2FEqZactIQS7CvAdcaz6cKBf2Jzhb%2BkYaCt%2FpN5RqE3SPa7il68EyISutjUahqaD2AiAEddzNI8rDljvo1Lu8I%2F6%2BMLOX3tgGOqUBvFatUev4XYrRBXnfq2cyHFfP6TzR5SXI%2F6dq04BUQ5H6i4TyvQ2rI0u%2B8nODqHXxvb0x88e9B5yEuwfryVoxL8fJDtUhiG2BpEoDl220W%2FQU1yWUJNUk1CMZR1EeG4PrY20MxPGTY7XSqZp%2Fh%2FyrLKuc5rSIyeq%2BDbCgbPriUEHFMgCLjHJaNgDkTTUC4z4tHGkK7%2FzgM%2FdPy%2B7YiZdPZtvByF6v&X-Amz-Signature=9cc1284b89b83c78cd882a92a2295161a9e2520c0640e4a9b1a413dab1bc289e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
