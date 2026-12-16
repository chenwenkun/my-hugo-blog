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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SR4WKSQD%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T203312Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCMwyuXmWr1Q24%2Byr880T4iGy8dXLipec91v9KImptR8QIgT%2FgH95PLIdaC4XH0S5oMPlkr7ZWa77smnTb92%2BlJHPgqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDvdSIRH8Dgc4RoeaircA%2F8m3mxXWHyLUqBnPdChjQM%2F3Domu25IaXhs6J6LLoS4ZmB%2F57bR2XrB%2FVKCvd9sG8wsM3tWx9s7mfzNcMCdkB7KoPm6mZ2118KoGnBHuT7wGrz847I%2FzswT%2FmQbs2Xj0hTAezpeGIU3fiIw%2F36hKNpj4nxll0TaJcCXz7xNsu2aJhNmJu6qW8V3hLE5z79Fw9BVFnYxLzmKWBIrakfvVOAeRDKrbM7V9Z9PHY%2FpC%2BGUHTJ6ZwelLNgnuHDShKPsLK6m8ttYstHj8HSTXxkKwCeyDR9O2up3X7OqTyQygpbnoWpSsnQpkYnbPouo2fO9QI%2Fi4nCk0FsC3BB%2FNCDsmMjGUc2EMFHMH0qjtuaUAn8lcI4fLX3FC52z3cwRjAx6n5mMKK8gL9VOctp9rBB%2F1QkD7clnOLFR659H4Mn1ByJ9vR8Asz9raBHqA04YX6DP3NO9VSw4d9bvXjj9vjY08d%2F7FaxatcwCxhTsQPnSiPfUL2xztDiwgfaACfukbemXBe8OzombJH%2BG%2FlBLd7Gckpp%2FSHyRPfjVfI93H92%2BFRM4et3J1GSYuJA2dHfBgX1nhm8NQjBnaZyoNNqJKTD5iTIMCNMVcmhC6S4Igzr5XArz7%2BfqnFuZfyOV8Eg9MO%2BKi9kGOqUBOQ9y185ttApH6UGyKJ0rc6gpfQ8ySTfKSSFV4Jp9dNu1BgdPFvyNECvloKhiIuaKWlfhKfh3Qsll2KNzY3Ex009zNDXYQxCI%2BqUII41Mmgyz8dxZbk7HxbR1DkgLycAXoPpY6QpjKMWeDbg9%2BIsq0TObUh9TB%2FHyqr3XgcXvyH%2FgoeaWdxjlyNgOo84pKLQIhQpsdnqnIodHQvelnpM4rQlUOGS%2B&X-Amz-Signature=ba56a88431bdd8b7ec9af97473e1a5e6c3988531afd9308a7043f9054d1b66f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=360cf5ede805e27f&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SR4WKSQD%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T203312Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCMwyuXmWr1Q24%2Byr880T4iGy8dXLipec91v9KImptR8QIgT%2FgH95PLIdaC4XH0S5oMPlkr7ZWa77smnTb92%2BlJHPgqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDvdSIRH8Dgc4RoeaircA%2F8m3mxXWHyLUqBnPdChjQM%2F3Domu25IaXhs6J6LLoS4ZmB%2F57bR2XrB%2FVKCvd9sG8wsM3tWx9s7mfzNcMCdkB7KoPm6mZ2118KoGnBHuT7wGrz847I%2FzswT%2FmQbs2Xj0hTAezpeGIU3fiIw%2F36hKNpj4nxll0TaJcCXz7xNsu2aJhNmJu6qW8V3hLE5z79Fw9BVFnYxLzmKWBIrakfvVOAeRDKrbM7V9Z9PHY%2FpC%2BGUHTJ6ZwelLNgnuHDShKPsLK6m8ttYstHj8HSTXxkKwCeyDR9O2up3X7OqTyQygpbnoWpSsnQpkYnbPouo2fO9QI%2Fi4nCk0FsC3BB%2FNCDsmMjGUc2EMFHMH0qjtuaUAn8lcI4fLX3FC52z3cwRjAx6n5mMKK8gL9VOctp9rBB%2F1QkD7clnOLFR659H4Mn1ByJ9vR8Asz9raBHqA04YX6DP3NO9VSw4d9bvXjj9vjY08d%2F7FaxatcwCxhTsQPnSiPfUL2xztDiwgfaACfukbemXBe8OzombJH%2BG%2FlBLd7Gckpp%2FSHyRPfjVfI93H92%2BFRM4et3J1GSYuJA2dHfBgX1nhm8NQjBnaZyoNNqJKTD5iTIMCNMVcmhC6S4Igzr5XArz7%2BfqnFuZfyOV8Eg9MO%2BKi9kGOqUBOQ9y185ttApH6UGyKJ0rc6gpfQ8ySTfKSSFV4Jp9dNu1BgdPFvyNECvloKhiIuaKWlfhKfh3Qsll2KNzY3Ex009zNDXYQxCI%2BqUII41Mmgyz8dxZbk7HxbR1DkgLycAXoPpY6QpjKMWeDbg9%2BIsq0TObUh9TB%2FHyqr3XgcXvyH%2FgoeaWdxjlyNgOo84pKLQIhQpsdnqnIodHQvelnpM4rQlUOGS%2B&X-Amz-Signature=5b56ffe3474c1982b7a171130d57b4cb2468ad61d5d710c89c7222a496b42cfc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=321947c5d204a534&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SR4WKSQD%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T203312Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCMwyuXmWr1Q24%2Byr880T4iGy8dXLipec91v9KImptR8QIgT%2FgH95PLIdaC4XH0S5oMPlkr7ZWa77smnTb92%2BlJHPgqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDvdSIRH8Dgc4RoeaircA%2F8m3mxXWHyLUqBnPdChjQM%2F3Domu25IaXhs6J6LLoS4ZmB%2F57bR2XrB%2FVKCvd9sG8wsM3tWx9s7mfzNcMCdkB7KoPm6mZ2118KoGnBHuT7wGrz847I%2FzswT%2FmQbs2Xj0hTAezpeGIU3fiIw%2F36hKNpj4nxll0TaJcCXz7xNsu2aJhNmJu6qW8V3hLE5z79Fw9BVFnYxLzmKWBIrakfvVOAeRDKrbM7V9Z9PHY%2FpC%2BGUHTJ6ZwelLNgnuHDShKPsLK6m8ttYstHj8HSTXxkKwCeyDR9O2up3X7OqTyQygpbnoWpSsnQpkYnbPouo2fO9QI%2Fi4nCk0FsC3BB%2FNCDsmMjGUc2EMFHMH0qjtuaUAn8lcI4fLX3FC52z3cwRjAx6n5mMKK8gL9VOctp9rBB%2F1QkD7clnOLFR659H4Mn1ByJ9vR8Asz9raBHqA04YX6DP3NO9VSw4d9bvXjj9vjY08d%2F7FaxatcwCxhTsQPnSiPfUL2xztDiwgfaACfukbemXBe8OzombJH%2BG%2FlBLd7Gckpp%2FSHyRPfjVfI93H92%2BFRM4et3J1GSYuJA2dHfBgX1nhm8NQjBnaZyoNNqJKTD5iTIMCNMVcmhC6S4Igzr5XArz7%2BfqnFuZfyOV8Eg9MO%2BKi9kGOqUBOQ9y185ttApH6UGyKJ0rc6gpfQ8ySTfKSSFV4Jp9dNu1BgdPFvyNECvloKhiIuaKWlfhKfh3Qsll2KNzY3Ex009zNDXYQxCI%2BqUII41Mmgyz8dxZbk7HxbR1DkgLycAXoPpY6QpjKMWeDbg9%2BIsq0TObUh9TB%2FHyqr3XgcXvyH%2FgoeaWdxjlyNgOo84pKLQIhQpsdnqnIodHQvelnpM4rQlUOGS%2B&X-Amz-Signature=93682922db1a5823371cbddd11602b1ebb9049ea04ab79ecfe95474611ceea8e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=69d9d4c1813ab4ce&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SR4WKSQD%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T203312Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCMwyuXmWr1Q24%2Byr880T4iGy8dXLipec91v9KImptR8QIgT%2FgH95PLIdaC4XH0S5oMPlkr7ZWa77smnTb92%2BlJHPgqiAQIov%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDDvdSIRH8Dgc4RoeaircA%2F8m3mxXWHyLUqBnPdChjQM%2F3Domu25IaXhs6J6LLoS4ZmB%2F57bR2XrB%2FVKCvd9sG8wsM3tWx9s7mfzNcMCdkB7KoPm6mZ2118KoGnBHuT7wGrz847I%2FzswT%2FmQbs2Xj0hTAezpeGIU3fiIw%2F36hKNpj4nxll0TaJcCXz7xNsu2aJhNmJu6qW8V3hLE5z79Fw9BVFnYxLzmKWBIrakfvVOAeRDKrbM7V9Z9PHY%2FpC%2BGUHTJ6ZwelLNgnuHDShKPsLK6m8ttYstHj8HSTXxkKwCeyDR9O2up3X7OqTyQygpbnoWpSsnQpkYnbPouo2fO9QI%2Fi4nCk0FsC3BB%2FNCDsmMjGUc2EMFHMH0qjtuaUAn8lcI4fLX3FC52z3cwRjAx6n5mMKK8gL9VOctp9rBB%2F1QkD7clnOLFR659H4Mn1ByJ9vR8Asz9raBHqA04YX6DP3NO9VSw4d9bvXjj9vjY08d%2F7FaxatcwCxhTsQPnSiPfUL2xztDiwgfaACfukbemXBe8OzombJH%2BG%2FlBLd7Gckpp%2FSHyRPfjVfI93H92%2BFRM4et3J1GSYuJA2dHfBgX1nhm8NQjBnaZyoNNqJKTD5iTIMCNMVcmhC6S4Igzr5XArz7%2BfqnFuZfyOV8Eg9MO%2BKi9kGOqUBOQ9y185ttApH6UGyKJ0rc6gpfQ8ySTfKSSFV4Jp9dNu1BgdPFvyNECvloKhiIuaKWlfhKfh3Qsll2KNzY3Ex009zNDXYQxCI%2BqUII41Mmgyz8dxZbk7HxbR1DkgLycAXoPpY6QpjKMWeDbg9%2BIsq0TObUh9TB%2FHyqr3XgcXvyH%2FgoeaWdxjlyNgOo84pKLQIhQpsdnqnIodHQvelnpM4rQlUOGS%2B&X-Amz-Signature=1dfdda14cde1bc3926a7f4c058e1ffa050bdd6e762f4b0cf41fec2cf70401b1d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=71f6992ec3e595f1&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
