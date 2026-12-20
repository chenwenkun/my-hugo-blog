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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664H453FDA%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024628Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCZlq1BaTo75tYuUTSdLXXmFL88NAcBo5AdTho2zEnC6AIhAL92LAHKXe4rC1xjsaoXQIrysMVAC8Yjl5F5CdF%2BOPEkKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx7pDICx0LsJuLuZLEq6wMrrIvbI742xlGe7l6XPKBoZlACAquAAz%2FolDGFislORxN24TvaR7M2MwRR0%2BvIoDCRV5F17GBM657zFQez2sG4pqfqCppWOuBi%2BAVFLws09JpSzsC8%2F69EW2JGq89Y%2FamAI3vCeAwIkwYfMOprzCQ%2FEcljLlRVdRMD3MossHAYXWXrSX6O2nbxMsrBTwrQsqYBv7DqnR%2BQxN%2BxCzIXj7JjRfywAzKc6UkrE1xzJkd7gvXKjUNs6aGUgFYdcxKnh%2FQR6WRJhZ6qRz8OoWcNwuLTr3yS40ZQE7XhDL7HKRWR5QSqajob5vdr4EsMq43r%2B61NmciR3m4ALcNCQsBHny44SUAYCP6OrVhVNApUCNkfSU600%2FvCDpKxDGorMkmFQWmUgRUjFOhrKyHHdFryLzLU7DDSHAbl6RohTU7qVTXu9L3zffhBEp1kyO%2FkbtbObNS1jzsmct6%2BBBhs2EyiO5ZQqA8KLTDo8%2BNE60Vzo7%2FAvmBJtOdCAjn1QR2Yw8yaWFJyFpNYDuWkVZ%2FfU%2FYe1P3WhGZSLSpECiIUkBQVMfcxHYzv5vzajpLLX%2FlVpky0KBC%2FzV5Xjx3VayXbtu0Zg4cYm%2BOfJPNPT934SujfXGSahYEWBpOPysXxULJwQROR2YRe%2F25LvTktO1GeDTCk3JzZBjqVAbZV5xGGE7H7jy%2B%2BzftQhzpChuqwssRDgHCMnbSFJBVgLSGqVo9NkilwEefTr4Yv0TVDu%2FbHIROBZVMS6SUdAU%2B%2BExhjq7fICCH4X3GkN8jLqW3XjhM0abv%2B18mtHFQVJnjWHtB2dQs1NP4f%2B0wtEK5sjf1pOnD%2Fub%2B81e5rWzkTlrAjFhpOAYREjVF1TTeE%2FB3K5nYo&X-Amz-Signature=eee12115051772d958484e1b24430116b8a2111347618672a361480186e7fb61&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b2eabc941602729c&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664H453FDA%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024628Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCZlq1BaTo75tYuUTSdLXXmFL88NAcBo5AdTho2zEnC6AIhAL92LAHKXe4rC1xjsaoXQIrysMVAC8Yjl5F5CdF%2BOPEkKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx7pDICx0LsJuLuZLEq6wMrrIvbI742xlGe7l6XPKBoZlACAquAAz%2FolDGFislORxN24TvaR7M2MwRR0%2BvIoDCRV5F17GBM657zFQez2sG4pqfqCppWOuBi%2BAVFLws09JpSzsC8%2F69EW2JGq89Y%2FamAI3vCeAwIkwYfMOprzCQ%2FEcljLlRVdRMD3MossHAYXWXrSX6O2nbxMsrBTwrQsqYBv7DqnR%2BQxN%2BxCzIXj7JjRfywAzKc6UkrE1xzJkd7gvXKjUNs6aGUgFYdcxKnh%2FQR6WRJhZ6qRz8OoWcNwuLTr3yS40ZQE7XhDL7HKRWR5QSqajob5vdr4EsMq43r%2B61NmciR3m4ALcNCQsBHny44SUAYCP6OrVhVNApUCNkfSU600%2FvCDpKxDGorMkmFQWmUgRUjFOhrKyHHdFryLzLU7DDSHAbl6RohTU7qVTXu9L3zffhBEp1kyO%2FkbtbObNS1jzsmct6%2BBBhs2EyiO5ZQqA8KLTDo8%2BNE60Vzo7%2FAvmBJtOdCAjn1QR2Yw8yaWFJyFpNYDuWkVZ%2FfU%2FYe1P3WhGZSLSpECiIUkBQVMfcxHYzv5vzajpLLX%2FlVpky0KBC%2FzV5Xjx3VayXbtu0Zg4cYm%2BOfJPNPT934SujfXGSahYEWBpOPysXxULJwQROR2YRe%2F25LvTktO1GeDTCk3JzZBjqVAbZV5xGGE7H7jy%2B%2BzftQhzpChuqwssRDgHCMnbSFJBVgLSGqVo9NkilwEefTr4Yv0TVDu%2FbHIROBZVMS6SUdAU%2B%2BExhjq7fICCH4X3GkN8jLqW3XjhM0abv%2B18mtHFQVJnjWHtB2dQs1NP4f%2B0wtEK5sjf1pOnD%2Fub%2B81e5rWzkTlrAjFhpOAYREjVF1TTeE%2FB3K5nYo&X-Amz-Signature=1bdf0a45face6d8091b471ad4abd30fd2fabb34339d8f4bfc8b7cc3dc008a406&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=84b8baf277338d6f&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664H453FDA%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024628Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCZlq1BaTo75tYuUTSdLXXmFL88NAcBo5AdTho2zEnC6AIhAL92LAHKXe4rC1xjsaoXQIrysMVAC8Yjl5F5CdF%2BOPEkKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx7pDICx0LsJuLuZLEq6wMrrIvbI742xlGe7l6XPKBoZlACAquAAz%2FolDGFislORxN24TvaR7M2MwRR0%2BvIoDCRV5F17GBM657zFQez2sG4pqfqCppWOuBi%2BAVFLws09JpSzsC8%2F69EW2JGq89Y%2FamAI3vCeAwIkwYfMOprzCQ%2FEcljLlRVdRMD3MossHAYXWXrSX6O2nbxMsrBTwrQsqYBv7DqnR%2BQxN%2BxCzIXj7JjRfywAzKc6UkrE1xzJkd7gvXKjUNs6aGUgFYdcxKnh%2FQR6WRJhZ6qRz8OoWcNwuLTr3yS40ZQE7XhDL7HKRWR5QSqajob5vdr4EsMq43r%2B61NmciR3m4ALcNCQsBHny44SUAYCP6OrVhVNApUCNkfSU600%2FvCDpKxDGorMkmFQWmUgRUjFOhrKyHHdFryLzLU7DDSHAbl6RohTU7qVTXu9L3zffhBEp1kyO%2FkbtbObNS1jzsmct6%2BBBhs2EyiO5ZQqA8KLTDo8%2BNE60Vzo7%2FAvmBJtOdCAjn1QR2Yw8yaWFJyFpNYDuWkVZ%2FfU%2FYe1P3WhGZSLSpECiIUkBQVMfcxHYzv5vzajpLLX%2FlVpky0KBC%2FzV5Xjx3VayXbtu0Zg4cYm%2BOfJPNPT934SujfXGSahYEWBpOPysXxULJwQROR2YRe%2F25LvTktO1GeDTCk3JzZBjqVAbZV5xGGE7H7jy%2B%2BzftQhzpChuqwssRDgHCMnbSFJBVgLSGqVo9NkilwEefTr4Yv0TVDu%2FbHIROBZVMS6SUdAU%2B%2BExhjq7fICCH4X3GkN8jLqW3XjhM0abv%2B18mtHFQVJnjWHtB2dQs1NP4f%2B0wtEK5sjf1pOnD%2Fub%2B81e5rWzkTlrAjFhpOAYREjVF1TTeE%2FB3K5nYo&X-Amz-Signature=8ac829d61f3b62e3f64d969bf80c08cdcae3c97d6cfba1792ef7c10a5bc39d32&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=52b3431dd3e74b54&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664H453FDA%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024628Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCZlq1BaTo75tYuUTSdLXXmFL88NAcBo5AdTho2zEnC6AIhAL92LAHKXe4rC1xjsaoXQIrysMVAC8Yjl5F5CdF%2BOPEkKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx7pDICx0LsJuLuZLEq6wMrrIvbI742xlGe7l6XPKBoZlACAquAAz%2FolDGFislORxN24TvaR7M2MwRR0%2BvIoDCRV5F17GBM657zFQez2sG4pqfqCppWOuBi%2BAVFLws09JpSzsC8%2F69EW2JGq89Y%2FamAI3vCeAwIkwYfMOprzCQ%2FEcljLlRVdRMD3MossHAYXWXrSX6O2nbxMsrBTwrQsqYBv7DqnR%2BQxN%2BxCzIXj7JjRfywAzKc6UkrE1xzJkd7gvXKjUNs6aGUgFYdcxKnh%2FQR6WRJhZ6qRz8OoWcNwuLTr3yS40ZQE7XhDL7HKRWR5QSqajob5vdr4EsMq43r%2B61NmciR3m4ALcNCQsBHny44SUAYCP6OrVhVNApUCNkfSU600%2FvCDpKxDGorMkmFQWmUgRUjFOhrKyHHdFryLzLU7DDSHAbl6RohTU7qVTXu9L3zffhBEp1kyO%2FkbtbObNS1jzsmct6%2BBBhs2EyiO5ZQqA8KLTDo8%2BNE60Vzo7%2FAvmBJtOdCAjn1QR2Yw8yaWFJyFpNYDuWkVZ%2FfU%2FYe1P3WhGZSLSpECiIUkBQVMfcxHYzv5vzajpLLX%2FlVpky0KBC%2FzV5Xjx3VayXbtu0Zg4cYm%2BOfJPNPT934SujfXGSahYEWBpOPysXxULJwQROR2YRe%2F25LvTktO1GeDTCk3JzZBjqVAbZV5xGGE7H7jy%2B%2BzftQhzpChuqwssRDgHCMnbSFJBVgLSGqVo9NkilwEefTr4Yv0TVDu%2FbHIROBZVMS6SUdAU%2B%2BExhjq7fICCH4X3GkN8jLqW3XjhM0abv%2B18mtHFQVJnjWHtB2dQs1NP4f%2B0wtEK5sjf1pOnD%2Fub%2B81e5rWzkTlrAjFhpOAYREjVF1TTeE%2FB3K5nYo&X-Amz-Signature=0a55236edde9c53a3256e3254b312098bd9e52a1559fb15a163584ba8f710157&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0ccca1dee0b0e3a4&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
