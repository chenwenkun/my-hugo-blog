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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46677JN5FCE%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T044801Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCICUtoHZRwN0XGQsKr%2BVwFZOb2SCiVad4OtEEs0G8QFePAiEAh79YLoelA8D1Sl%2BIjTWFKRaIdc6gYdP8qsF%2FiiBeL1sqjgQIJBAAGgw2Mzc0MjMxODM4MDUiDGw%2BQxByMR%2FrpxBs5irrA7oCnJsbLHwn6R9EO64N15Oxq0WvHdiZD2DsCT1DyMDH2LBnjkdMp4QBYI2OLqOk5ZKtO%2FMD8MdztCHr1p32t022noCmJdzC00U6ZBqHjKZoO666gjxxgShf0noVacpV%2FETDm7BofNjbp17RuDJy3kAfRDOIRPkQ94u8Iv9EdPRc%2FAJldk92nKU96ulSS%2BJBImexHkKZYEWSZD%2Br2cmJDA6TjtWEt%2BdtbpaTpXV0XI5Ktj2h7OEcCWKKa5NZSOv8xwnXlfyLqjwG7yTulGZuYPsF%2FtlZ%2F%2FSz%2B%2Bg%2B%2Btz9ytyjVAWt%2F3htMGoFAix8a%2FgqkjyZmmILWU%2FwRunR7Md8nv5eh8uzW%2By%2FU%2FS%2Bk7BJDbqyguOxegRhqjiGGXWnLJGaRsKoyODReSwmMyBVS%2FMxo8LhZ6PkS706rK9TNGhw%2BObsWmQdR%2FL8sqH6Td24XX%2F1t4vpQOyjrOD8NNvTZKTNETp%2BH%2BHwyzY2JO9NI%2BfRM%2BWNW78amXV4NsrDijtVi2J2tRIdsRGFBvVcQLMNioGPHIrz14h1VvZq0RhcUZx7eqWkncqYsA9RbioccuIny13IGtgUQYa56wRH%2B3iwGEptID%2Bm7zwVL9FDG1IXCMeATtjX%2B6hOuLbVHcPTJQnlOIWSbXHTpa2QMD9vYgeiMM7lp9kGOpYBJzv%2BvXOziJiYITbCMj62ZliC88aIs597ErMd9I1eMFkODADAzO3hZ%2BDyp%2FWIzPn026RIofRBK4ZWBCJlAOwRyVLAUymz%2FRIZ0DntVT53oBAi%2F5S5WclDvv5i14u54lhU0JaeuhlsfrGMNPmEu5YIlXOl3U8XKsuMhkLZipSilRSGCpSJQfeV24tP%2Fwef8UlOLVnUKz7b&X-Amz-Signature=9f53757178bbb14be430d960da31eac70872d78be545e42b0b96b4803241bd81&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6652ca34097cffae&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46677JN5FCE%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T044801Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCICUtoHZRwN0XGQsKr%2BVwFZOb2SCiVad4OtEEs0G8QFePAiEAh79YLoelA8D1Sl%2BIjTWFKRaIdc6gYdP8qsF%2FiiBeL1sqjgQIJBAAGgw2Mzc0MjMxODM4MDUiDGw%2BQxByMR%2FrpxBs5irrA7oCnJsbLHwn6R9EO64N15Oxq0WvHdiZD2DsCT1DyMDH2LBnjkdMp4QBYI2OLqOk5ZKtO%2FMD8MdztCHr1p32t022noCmJdzC00U6ZBqHjKZoO666gjxxgShf0noVacpV%2FETDm7BofNjbp17RuDJy3kAfRDOIRPkQ94u8Iv9EdPRc%2FAJldk92nKU96ulSS%2BJBImexHkKZYEWSZD%2Br2cmJDA6TjtWEt%2BdtbpaTpXV0XI5Ktj2h7OEcCWKKa5NZSOv8xwnXlfyLqjwG7yTulGZuYPsF%2FtlZ%2F%2FSz%2B%2Bg%2B%2Btz9ytyjVAWt%2F3htMGoFAix8a%2FgqkjyZmmILWU%2FwRunR7Md8nv5eh8uzW%2By%2FU%2FS%2Bk7BJDbqyguOxegRhqjiGGXWnLJGaRsKoyODReSwmMyBVS%2FMxo8LhZ6PkS706rK9TNGhw%2BObsWmQdR%2FL8sqH6Td24XX%2F1t4vpQOyjrOD8NNvTZKTNETp%2BH%2BHwyzY2JO9NI%2BfRM%2BWNW78amXV4NsrDijtVi2J2tRIdsRGFBvVcQLMNioGPHIrz14h1VvZq0RhcUZx7eqWkncqYsA9RbioccuIny13IGtgUQYa56wRH%2B3iwGEptID%2Bm7zwVL9FDG1IXCMeATtjX%2B6hOuLbVHcPTJQnlOIWSbXHTpa2QMD9vYgeiMM7lp9kGOpYBJzv%2BvXOziJiYITbCMj62ZliC88aIs597ErMd9I1eMFkODADAzO3hZ%2BDyp%2FWIzPn026RIofRBK4ZWBCJlAOwRyVLAUymz%2FRIZ0DntVT53oBAi%2F5S5WclDvv5i14u54lhU0JaeuhlsfrGMNPmEu5YIlXOl3U8XKsuMhkLZipSilRSGCpSJQfeV24tP%2Fwef8UlOLVnUKz7b&X-Amz-Signature=dae6d38cc4bdab826f247376d71aac3c28a8c84b12b7452f3ebd90b283e480fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=327c4566b1145cf9&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46677JN5FCE%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T044801Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCICUtoHZRwN0XGQsKr%2BVwFZOb2SCiVad4OtEEs0G8QFePAiEAh79YLoelA8D1Sl%2BIjTWFKRaIdc6gYdP8qsF%2FiiBeL1sqjgQIJBAAGgw2Mzc0MjMxODM4MDUiDGw%2BQxByMR%2FrpxBs5irrA7oCnJsbLHwn6R9EO64N15Oxq0WvHdiZD2DsCT1DyMDH2LBnjkdMp4QBYI2OLqOk5ZKtO%2FMD8MdztCHr1p32t022noCmJdzC00U6ZBqHjKZoO666gjxxgShf0noVacpV%2FETDm7BofNjbp17RuDJy3kAfRDOIRPkQ94u8Iv9EdPRc%2FAJldk92nKU96ulSS%2BJBImexHkKZYEWSZD%2Br2cmJDA6TjtWEt%2BdtbpaTpXV0XI5Ktj2h7OEcCWKKa5NZSOv8xwnXlfyLqjwG7yTulGZuYPsF%2FtlZ%2F%2FSz%2B%2Bg%2B%2Btz9ytyjVAWt%2F3htMGoFAix8a%2FgqkjyZmmILWU%2FwRunR7Md8nv5eh8uzW%2By%2FU%2FS%2Bk7BJDbqyguOxegRhqjiGGXWnLJGaRsKoyODReSwmMyBVS%2FMxo8LhZ6PkS706rK9TNGhw%2BObsWmQdR%2FL8sqH6Td24XX%2F1t4vpQOyjrOD8NNvTZKTNETp%2BH%2BHwyzY2JO9NI%2BfRM%2BWNW78amXV4NsrDijtVi2J2tRIdsRGFBvVcQLMNioGPHIrz14h1VvZq0RhcUZx7eqWkncqYsA9RbioccuIny13IGtgUQYa56wRH%2B3iwGEptID%2Bm7zwVL9FDG1IXCMeATtjX%2B6hOuLbVHcPTJQnlOIWSbXHTpa2QMD9vYgeiMM7lp9kGOpYBJzv%2BvXOziJiYITbCMj62ZliC88aIs597ErMd9I1eMFkODADAzO3hZ%2BDyp%2FWIzPn026RIofRBK4ZWBCJlAOwRyVLAUymz%2FRIZ0DntVT53oBAi%2F5S5WclDvv5i14u54lhU0JaeuhlsfrGMNPmEu5YIlXOl3U8XKsuMhkLZipSilRSGCpSJQfeV24tP%2Fwef8UlOLVnUKz7b&X-Amz-Signature=3e2617db4eabf9b649b281b171af7df1b14acc1522995072dd25c2be1f29429e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=48a4eb5c2247f397&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46677JN5FCE%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T044801Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCICUtoHZRwN0XGQsKr%2BVwFZOb2SCiVad4OtEEs0G8QFePAiEAh79YLoelA8D1Sl%2BIjTWFKRaIdc6gYdP8qsF%2FiiBeL1sqjgQIJBAAGgw2Mzc0MjMxODM4MDUiDGw%2BQxByMR%2FrpxBs5irrA7oCnJsbLHwn6R9EO64N15Oxq0WvHdiZD2DsCT1DyMDH2LBnjkdMp4QBYI2OLqOk5ZKtO%2FMD8MdztCHr1p32t022noCmJdzC00U6ZBqHjKZoO666gjxxgShf0noVacpV%2FETDm7BofNjbp17RuDJy3kAfRDOIRPkQ94u8Iv9EdPRc%2FAJldk92nKU96ulSS%2BJBImexHkKZYEWSZD%2Br2cmJDA6TjtWEt%2BdtbpaTpXV0XI5Ktj2h7OEcCWKKa5NZSOv8xwnXlfyLqjwG7yTulGZuYPsF%2FtlZ%2F%2FSz%2B%2Bg%2B%2Btz9ytyjVAWt%2F3htMGoFAix8a%2FgqkjyZmmILWU%2FwRunR7Md8nv5eh8uzW%2By%2FU%2FS%2Bk7BJDbqyguOxegRhqjiGGXWnLJGaRsKoyODReSwmMyBVS%2FMxo8LhZ6PkS706rK9TNGhw%2BObsWmQdR%2FL8sqH6Td24XX%2F1t4vpQOyjrOD8NNvTZKTNETp%2BH%2BHwyzY2JO9NI%2BfRM%2BWNW78amXV4NsrDijtVi2J2tRIdsRGFBvVcQLMNioGPHIrz14h1VvZq0RhcUZx7eqWkncqYsA9RbioccuIny13IGtgUQYa56wRH%2B3iwGEptID%2Bm7zwVL9FDG1IXCMeATtjX%2B6hOuLbVHcPTJQnlOIWSbXHTpa2QMD9vYgeiMM7lp9kGOpYBJzv%2BvXOziJiYITbCMj62ZliC88aIs597ErMd9I1eMFkODADAzO3hZ%2BDyp%2FWIzPn026RIofRBK4ZWBCJlAOwRyVLAUymz%2FRIZ0DntVT53oBAi%2F5S5WclDvv5i14u54lhU0JaeuhlsfrGMNPmEu5YIlXOl3U8XKsuMhkLZipSilRSGCpSJQfeV24tP%2Fwef8UlOLVnUKz7b&X-Amz-Signature=282efdaed226ca16d56b71ad6aaf1fd79960490478c83a158faff202cee092f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=de641c69c04609d4&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
