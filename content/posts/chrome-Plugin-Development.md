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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZU4ZL3QP%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040402Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJHMEUCIBtMelMpaMNgh6ZPSUod%2FMemsD5%2Bic4dIZJBvtnFIb8gAiEAyEC8v0H7%2FVMltg2Jd7pA%2FKply9YfGwQBnsQkclGgcs4qlwQI4f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDM5YwY%2BiybfrEdtZsSrrA9pS5%2BxFnkKIxnq7ckRy24ZNGyGxb67naqqAFap20adU88%2FUpDeqrODT5i6eUAIDI%2BZEvdyoZI4F%2Fq77mAnRe%2FPE626EkeilKN9JqOKoSn7APDski%2Fdn9SpRgBiE5BGeJSIn11P2e9mHp7TuMt5H6TUKKDDJhdPcSkNjlbjWiPxtlWL1vX%2Fac2p0QgYHeL9laWcwdCVH8mOiHN%2Bdu17S8ZjggNFn9qrLLYfJS1lcnIoUwV6Is4c5%2BmPNgJUqrbkE%2BWFRcXd8I8%2Fdrg43AOoPFd1ax72l6pxsroNEArUq0w1VzMd75hW9sLMvzB4bM5xKyXiKs2B531FknGvAE797cvpHetk5Pg414bqXpb4wMTYPP9XUyFDCKL5WZSA5L5hJWbE8R5gY2nrDKMYxTEyOnkwIwdM75FhSQk2PJ%2FKuzMPpHO1uq%2Fb5iRflDFtOJEG5kDTrAPUmlbt0omy8vr4oJ7b1Bccf63u7XmhDPqxLgHaIRZ7R81Rp5mjIwKs9UmxIWIIacYQ3JszyosBaoM%2FDDyb6BvvG7nS%2F9DzKY%2FMQNwnB6hhCEixokB6E7%2FAKtLspuP%2BNhbCpdhCOEwIPTxwzG2LNyLJeBn%2Fg%2B18lE9%2Bd%2BvPqcfU010LEjlwRzXHjxRx19WPJBBmGRM%2FsB79DMK2U0dkGOpYBMl15Vb6ttdSquR%2FtnU2ii%2ByjbVA1UhgnKuusRVhHy%2BW2JaU8Mzp405A8CcvztgCHaZDuGXMYsxSRNQAUVUeVPHLzUnXitchE010PVv%2BtkwTJwFIyuB7bwIg8wK1HzR64J5QhDQnnLYeQM5T%2FCXnKFskTn6a43aWFpxwEbAdLjoIEwwuOwr%2BcjauzLpq8rgSz%2Fh2geAgN&X-Amz-Signature=4358f8d86376a7e9c1651f743a52d6ad09d8bc02cf677eed40c848d9e04eb7e2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f6cef869a7b1ebac&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZU4ZL3QP%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040402Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJHMEUCIBtMelMpaMNgh6ZPSUod%2FMemsD5%2Bic4dIZJBvtnFIb8gAiEAyEC8v0H7%2FVMltg2Jd7pA%2FKply9YfGwQBnsQkclGgcs4qlwQI4f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDM5YwY%2BiybfrEdtZsSrrA9pS5%2BxFnkKIxnq7ckRy24ZNGyGxb67naqqAFap20adU88%2FUpDeqrODT5i6eUAIDI%2BZEvdyoZI4F%2Fq77mAnRe%2FPE626EkeilKN9JqOKoSn7APDski%2Fdn9SpRgBiE5BGeJSIn11P2e9mHp7TuMt5H6TUKKDDJhdPcSkNjlbjWiPxtlWL1vX%2Fac2p0QgYHeL9laWcwdCVH8mOiHN%2Bdu17S8ZjggNFn9qrLLYfJS1lcnIoUwV6Is4c5%2BmPNgJUqrbkE%2BWFRcXd8I8%2Fdrg43AOoPFd1ax72l6pxsroNEArUq0w1VzMd75hW9sLMvzB4bM5xKyXiKs2B531FknGvAE797cvpHetk5Pg414bqXpb4wMTYPP9XUyFDCKL5WZSA5L5hJWbE8R5gY2nrDKMYxTEyOnkwIwdM75FhSQk2PJ%2FKuzMPpHO1uq%2Fb5iRflDFtOJEG5kDTrAPUmlbt0omy8vr4oJ7b1Bccf63u7XmhDPqxLgHaIRZ7R81Rp5mjIwKs9UmxIWIIacYQ3JszyosBaoM%2FDDyb6BvvG7nS%2F9DzKY%2FMQNwnB6hhCEixokB6E7%2FAKtLspuP%2BNhbCpdhCOEwIPTxwzG2LNyLJeBn%2Fg%2B18lE9%2Bd%2BvPqcfU010LEjlwRzXHjxRx19WPJBBmGRM%2FsB79DMK2U0dkGOpYBMl15Vb6ttdSquR%2FtnU2ii%2ByjbVA1UhgnKuusRVhHy%2BW2JaU8Mzp405A8CcvztgCHaZDuGXMYsxSRNQAUVUeVPHLzUnXitchE010PVv%2BtkwTJwFIyuB7bwIg8wK1HzR64J5QhDQnnLYeQM5T%2FCXnKFskTn6a43aWFpxwEbAdLjoIEwwuOwr%2BcjauzLpq8rgSz%2Fh2geAgN&X-Amz-Signature=4fa358422b1eda16201a2000176718663aa6f89534b91c8e9dd6cd6cd2d8e6d8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=90502d3991200d49&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZU4ZL3QP%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040402Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJHMEUCIBtMelMpaMNgh6ZPSUod%2FMemsD5%2Bic4dIZJBvtnFIb8gAiEAyEC8v0H7%2FVMltg2Jd7pA%2FKply9YfGwQBnsQkclGgcs4qlwQI4f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDM5YwY%2BiybfrEdtZsSrrA9pS5%2BxFnkKIxnq7ckRy24ZNGyGxb67naqqAFap20adU88%2FUpDeqrODT5i6eUAIDI%2BZEvdyoZI4F%2Fq77mAnRe%2FPE626EkeilKN9JqOKoSn7APDski%2Fdn9SpRgBiE5BGeJSIn11P2e9mHp7TuMt5H6TUKKDDJhdPcSkNjlbjWiPxtlWL1vX%2Fac2p0QgYHeL9laWcwdCVH8mOiHN%2Bdu17S8ZjggNFn9qrLLYfJS1lcnIoUwV6Is4c5%2BmPNgJUqrbkE%2BWFRcXd8I8%2Fdrg43AOoPFd1ax72l6pxsroNEArUq0w1VzMd75hW9sLMvzB4bM5xKyXiKs2B531FknGvAE797cvpHetk5Pg414bqXpb4wMTYPP9XUyFDCKL5WZSA5L5hJWbE8R5gY2nrDKMYxTEyOnkwIwdM75FhSQk2PJ%2FKuzMPpHO1uq%2Fb5iRflDFtOJEG5kDTrAPUmlbt0omy8vr4oJ7b1Bccf63u7XmhDPqxLgHaIRZ7R81Rp5mjIwKs9UmxIWIIacYQ3JszyosBaoM%2FDDyb6BvvG7nS%2F9DzKY%2FMQNwnB6hhCEixokB6E7%2FAKtLspuP%2BNhbCpdhCOEwIPTxwzG2LNyLJeBn%2Fg%2B18lE9%2Bd%2BvPqcfU010LEjlwRzXHjxRx19WPJBBmGRM%2FsB79DMK2U0dkGOpYBMl15Vb6ttdSquR%2FtnU2ii%2ByjbVA1UhgnKuusRVhHy%2BW2JaU8Mzp405A8CcvztgCHaZDuGXMYsxSRNQAUVUeVPHLzUnXitchE010PVv%2BtkwTJwFIyuB7bwIg8wK1HzR64J5QhDQnnLYeQM5T%2FCXnKFskTn6a43aWFpxwEbAdLjoIEwwuOwr%2BcjauzLpq8rgSz%2Fh2geAgN&X-Amz-Signature=89ca8c918fd8eaca8e8002ee5fd8653aef5a6322e1e32fbf6e55b44ee3f1d3a6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4ab03afae258de8c&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZU4ZL3QP%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040402Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJHMEUCIBtMelMpaMNgh6ZPSUod%2FMemsD5%2Bic4dIZJBvtnFIb8gAiEAyEC8v0H7%2FVMltg2Jd7pA%2FKply9YfGwQBnsQkclGgcs4qlwQI4f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDM5YwY%2BiybfrEdtZsSrrA9pS5%2BxFnkKIxnq7ckRy24ZNGyGxb67naqqAFap20adU88%2FUpDeqrODT5i6eUAIDI%2BZEvdyoZI4F%2Fq77mAnRe%2FPE626EkeilKN9JqOKoSn7APDski%2Fdn9SpRgBiE5BGeJSIn11P2e9mHp7TuMt5H6TUKKDDJhdPcSkNjlbjWiPxtlWL1vX%2Fac2p0QgYHeL9laWcwdCVH8mOiHN%2Bdu17S8ZjggNFn9qrLLYfJS1lcnIoUwV6Is4c5%2BmPNgJUqrbkE%2BWFRcXd8I8%2Fdrg43AOoPFd1ax72l6pxsroNEArUq0w1VzMd75hW9sLMvzB4bM5xKyXiKs2B531FknGvAE797cvpHetk5Pg414bqXpb4wMTYPP9XUyFDCKL5WZSA5L5hJWbE8R5gY2nrDKMYxTEyOnkwIwdM75FhSQk2PJ%2FKuzMPpHO1uq%2Fb5iRflDFtOJEG5kDTrAPUmlbt0omy8vr4oJ7b1Bccf63u7XmhDPqxLgHaIRZ7R81Rp5mjIwKs9UmxIWIIacYQ3JszyosBaoM%2FDDyb6BvvG7nS%2F9DzKY%2FMQNwnB6hhCEixokB6E7%2FAKtLspuP%2BNhbCpdhCOEwIPTxwzG2LNyLJeBn%2Fg%2B18lE9%2Bd%2BvPqcfU010LEjlwRzXHjxRx19WPJBBmGRM%2FsB79DMK2U0dkGOpYBMl15Vb6ttdSquR%2FtnU2ii%2ByjbVA1UhgnKuusRVhHy%2BW2JaU8Mzp405A8CcvztgCHaZDuGXMYsxSRNQAUVUeVPHLzUnXitchE010PVv%2BtkwTJwFIyuB7bwIg8wK1HzR64J5QhDQnnLYeQM5T%2FCXnKFskTn6a43aWFpxwEbAdLjoIEwwuOwr%2BcjauzLpq8rgSz%2Fh2geAgN&X-Amz-Signature=f459aa5801e617b4cc70846721d4db475385f505bdb5b18d26f341cd52750ba5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b37946f537c6561c&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
