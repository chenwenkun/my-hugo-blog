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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666BXJEXWY%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T214005Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCmMmSCJiNUAesr5m7Mgy6TqSrkiigxKSRVYLbp%2FMSiXwIgBNGafbJAEpbPEgm0UJEmxZhVVRZl4KuRgYaeOHfsyDMqlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEe0Hi%2B2zEpGooYv%2BSrrA08BYu9mTrO5dtZoaAnvHrTImfbzZsrv9qBgqTXSK6b6EbjLjc%2Fs5IjW68BcXoC9cGOtLGppPQcD1zDchMlQ42s9IXAP2Z8B8qvRGPl2JeM6ukCAKwxeJIGVXFNfn9T%2BnuDyejV52QHa3yut321Db%2F%2F3AhI5HNFMG0Uvn%2BOlC9nj7mPcVH78%2BlXrnb4%2F8lrYoeZjENFKfPqPDIBlax%2FhnIb08dKSvv%2F4ur%2BXw%2F2djAY5RX%2FBuf0Je%2B65eNBb8Vm68xbMgS6R%2BKRk34qtxfxRA%2BidS490pJMsV6erWaNCZdae%2Fi3PWvVLhscFJy0LUeA5kxXAGdSWxMTn8Xylo4pFZfOB6c%2BGcejzAjIAW39pQ%2BAlLeEF3i1wCjVLKwaNbLIPeHRCuLJQVNMK8w89ew95WnT%2BrP6Hdx%2B0LM%2BbyBwjWyqxIv4IWRr5CFRUX86GeseTTuafJEFPI3IUNos0d%2Bw3jKWoZfCIEw1DV0mt2PpPeMMBJsAKgrnIAFwy%2BHRF4v8RAQRljjDDKd4iAEdDw95eDl0ADro2Omf5fr%2Fzz%2B0WQAp%2BSvcrPtABjgcOC5bzSfBxQtw4%2BHVvY%2Fd%2FYNPjSpC1dBxf0X%2BneMiCaqdM%2BWQc9F6eZtB%2F2HvdWc4oFOr8c5C9SJXsmiOcgLVU9od8MIzsxdkGOpYBGkEO3xv0Kw5IIR0ugGHkNh%2FKy9kmeMJZysLxR5IPv1uNsex6bYc%2B%2Fuexs0NW4jJWJ%2BuVWAthJDMuhl5Kpcv3Obos0V0ygCS88cTVDsdFrcCmj4gWRiyTnC8FYVpc1YgYg1YO3ur%2BKFSxP3fifjovdK%2B3DMJdOiT%2FjgMRQyJB0b7BofXfUStwP7AOP2D5DOPd5iZHxSVl&X-Amz-Signature=e639faa9e9ea00a4828203f23bcf920afdb35b252a7b472786df092353c2f33c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b2a795275c9d8c42&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666BXJEXWY%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T214005Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCmMmSCJiNUAesr5m7Mgy6TqSrkiigxKSRVYLbp%2FMSiXwIgBNGafbJAEpbPEgm0UJEmxZhVVRZl4KuRgYaeOHfsyDMqlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEe0Hi%2B2zEpGooYv%2BSrrA08BYu9mTrO5dtZoaAnvHrTImfbzZsrv9qBgqTXSK6b6EbjLjc%2Fs5IjW68BcXoC9cGOtLGppPQcD1zDchMlQ42s9IXAP2Z8B8qvRGPl2JeM6ukCAKwxeJIGVXFNfn9T%2BnuDyejV52QHa3yut321Db%2F%2F3AhI5HNFMG0Uvn%2BOlC9nj7mPcVH78%2BlXrnb4%2F8lrYoeZjENFKfPqPDIBlax%2FhnIb08dKSvv%2F4ur%2BXw%2F2djAY5RX%2FBuf0Je%2B65eNBb8Vm68xbMgS6R%2BKRk34qtxfxRA%2BidS490pJMsV6erWaNCZdae%2Fi3PWvVLhscFJy0LUeA5kxXAGdSWxMTn8Xylo4pFZfOB6c%2BGcejzAjIAW39pQ%2BAlLeEF3i1wCjVLKwaNbLIPeHRCuLJQVNMK8w89ew95WnT%2BrP6Hdx%2B0LM%2BbyBwjWyqxIv4IWRr5CFRUX86GeseTTuafJEFPI3IUNos0d%2Bw3jKWoZfCIEw1DV0mt2PpPeMMBJsAKgrnIAFwy%2BHRF4v8RAQRljjDDKd4iAEdDw95eDl0ADro2Omf5fr%2Fzz%2B0WQAp%2BSvcrPtABjgcOC5bzSfBxQtw4%2BHVvY%2Fd%2FYNPjSpC1dBxf0X%2BneMiCaqdM%2BWQc9F6eZtB%2F2HvdWc4oFOr8c5C9SJXsmiOcgLVU9od8MIzsxdkGOpYBGkEO3xv0Kw5IIR0ugGHkNh%2FKy9kmeMJZysLxR5IPv1uNsex6bYc%2B%2Fuexs0NW4jJWJ%2BuVWAthJDMuhl5Kpcv3Obos0V0ygCS88cTVDsdFrcCmj4gWRiyTnC8FYVpc1YgYg1YO3ur%2BKFSxP3fifjovdK%2B3DMJdOiT%2FjgMRQyJB0b7BofXfUStwP7AOP2D5DOPd5iZHxSVl&X-Amz-Signature=a17e463fbc8c5fe45f73bf5a007a6510c97412197db40476eda5bd93929dd111&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7e113ef58f70b760&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666BXJEXWY%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T214005Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCmMmSCJiNUAesr5m7Mgy6TqSrkiigxKSRVYLbp%2FMSiXwIgBNGafbJAEpbPEgm0UJEmxZhVVRZl4KuRgYaeOHfsyDMqlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEe0Hi%2B2zEpGooYv%2BSrrA08BYu9mTrO5dtZoaAnvHrTImfbzZsrv9qBgqTXSK6b6EbjLjc%2Fs5IjW68BcXoC9cGOtLGppPQcD1zDchMlQ42s9IXAP2Z8B8qvRGPl2JeM6ukCAKwxeJIGVXFNfn9T%2BnuDyejV52QHa3yut321Db%2F%2F3AhI5HNFMG0Uvn%2BOlC9nj7mPcVH78%2BlXrnb4%2F8lrYoeZjENFKfPqPDIBlax%2FhnIb08dKSvv%2F4ur%2BXw%2F2djAY5RX%2FBuf0Je%2B65eNBb8Vm68xbMgS6R%2BKRk34qtxfxRA%2BidS490pJMsV6erWaNCZdae%2Fi3PWvVLhscFJy0LUeA5kxXAGdSWxMTn8Xylo4pFZfOB6c%2BGcejzAjIAW39pQ%2BAlLeEF3i1wCjVLKwaNbLIPeHRCuLJQVNMK8w89ew95WnT%2BrP6Hdx%2B0LM%2BbyBwjWyqxIv4IWRr5CFRUX86GeseTTuafJEFPI3IUNos0d%2Bw3jKWoZfCIEw1DV0mt2PpPeMMBJsAKgrnIAFwy%2BHRF4v8RAQRljjDDKd4iAEdDw95eDl0ADro2Omf5fr%2Fzz%2B0WQAp%2BSvcrPtABjgcOC5bzSfBxQtw4%2BHVvY%2Fd%2FYNPjSpC1dBxf0X%2BneMiCaqdM%2BWQc9F6eZtB%2F2HvdWc4oFOr8c5C9SJXsmiOcgLVU9od8MIzsxdkGOpYBGkEO3xv0Kw5IIR0ugGHkNh%2FKy9kmeMJZysLxR5IPv1uNsex6bYc%2B%2Fuexs0NW4jJWJ%2BuVWAthJDMuhl5Kpcv3Obos0V0ygCS88cTVDsdFrcCmj4gWRiyTnC8FYVpc1YgYg1YO3ur%2BKFSxP3fifjovdK%2B3DMJdOiT%2FjgMRQyJB0b7BofXfUStwP7AOP2D5DOPd5iZHxSVl&X-Amz-Signature=79bbac936e68ef59ce987c2c4e53d42b67911b3aff7c89f1054bfa0079af3e3e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cbee1966b103bbd9&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666BXJEXWY%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T214005Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCmMmSCJiNUAesr5m7Mgy6TqSrkiigxKSRVYLbp%2FMSiXwIgBNGafbJAEpbPEgm0UJEmxZhVVRZl4KuRgYaeOHfsyDMqlwQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEe0Hi%2B2zEpGooYv%2BSrrA08BYu9mTrO5dtZoaAnvHrTImfbzZsrv9qBgqTXSK6b6EbjLjc%2Fs5IjW68BcXoC9cGOtLGppPQcD1zDchMlQ42s9IXAP2Z8B8qvRGPl2JeM6ukCAKwxeJIGVXFNfn9T%2BnuDyejV52QHa3yut321Db%2F%2F3AhI5HNFMG0Uvn%2BOlC9nj7mPcVH78%2BlXrnb4%2F8lrYoeZjENFKfPqPDIBlax%2FhnIb08dKSvv%2F4ur%2BXw%2F2djAY5RX%2FBuf0Je%2B65eNBb8Vm68xbMgS6R%2BKRk34qtxfxRA%2BidS490pJMsV6erWaNCZdae%2Fi3PWvVLhscFJy0LUeA5kxXAGdSWxMTn8Xylo4pFZfOB6c%2BGcejzAjIAW39pQ%2BAlLeEF3i1wCjVLKwaNbLIPeHRCuLJQVNMK8w89ew95WnT%2BrP6Hdx%2B0LM%2BbyBwjWyqxIv4IWRr5CFRUX86GeseTTuafJEFPI3IUNos0d%2Bw3jKWoZfCIEw1DV0mt2PpPeMMBJsAKgrnIAFwy%2BHRF4v8RAQRljjDDKd4iAEdDw95eDl0ADro2Omf5fr%2Fzz%2B0WQAp%2BSvcrPtABjgcOC5bzSfBxQtw4%2BHVvY%2Fd%2FYNPjSpC1dBxf0X%2BneMiCaqdM%2BWQc9F6eZtB%2F2HvdWc4oFOr8c5C9SJXsmiOcgLVU9od8MIzsxdkGOpYBGkEO3xv0Kw5IIR0ugGHkNh%2FKy9kmeMJZysLxR5IPv1uNsex6bYc%2B%2Fuexs0NW4jJWJ%2BuVWAthJDMuhl5Kpcv3Obos0V0ygCS88cTVDsdFrcCmj4gWRiyTnC8FYVpc1YgYg1YO3ur%2BKFSxP3fifjovdK%2B3DMJdOiT%2FjgMRQyJB0b7BofXfUStwP7AOP2D5DOPd5iZHxSVl&X-Amz-Signature=88162c0f44227e22da2aa4dcbecf1ffed5373af87d6ea73e9a1a3c9d3052b019&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4e233f83e6686706&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
