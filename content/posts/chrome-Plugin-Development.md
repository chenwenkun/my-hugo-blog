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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WOOZPVHP%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032012Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCfhFzkQ5bx9vl1fxKKUcovbbInXlwaCMPfVbFrRlZCRgIhAM4iuSdncsRSiJSpG7bH%2Bdmcr2NHS55aeibTvhb%2FI%2B8PKpcECJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw2t7EVO2q1FJ04FCIq6wM%2FTepJ76iGz1sTHsR%2B8BWGvmqyEe6pdnuR5BLMLX%2FWXfrbDNCiTC0WaZBiSiVxbq6JmHZzOXitXiU%2FJfo9ebQm5b%2FfAEah7ifKWz26NPFWYhUWWI8OwjEfRUpijQNe2M3kYLfi6h0ioqY5PAyorpQneCXA%2FXxQpONskXEmnOnoHSf3vksMGkfz6eqjdMbyazFe0RbU3%2F7H6QTW82onJp54JDhOcOjvp91%2F7VZQ621xs%2BcEAGzadiJh3WPK9BDnKPNDJa%2B%2FoVEZ82aeaDACxPuBbwOr7RXnzOM57wl6%2B07uJkg%2FRG%2BJZPS2pWb5w7bE1ltJSFWEYjRs5SAWG1iUpN2ui3NAwwAollY5n1AZ7CLT%2FwlPmyWJRLcKeeeyx%2BIVEAkjMRePSzWZ%2F6xI%2B05VVBoFGWFA1CGBD7vxX9skcKofLZDZonPkLnBUtKMOPaxknBYQeayi6hOlFJaT0YUGQIKZRPM8346H%2Fllefr%2BCbPcPdGUoD1ymu%2F%2B4kjWatn611YEgLx8d%2B972diuXr%2FldS3aD2ulGI6jObqgf0HpMaMQ4EU3ypSlXEJmZu%2B6NtcW5pzNP%2FNpI1KyRT9ljGaeu2lpiK7YUlXX8BDdowtkseeIVgAwjJUW6MZg07BM9yYUjEoR95wkVaGrxYkgJ6zC4%2BcHZBjqVAVhqKFM7D9Ip2DNZeolfkGER6zn%2BOHTDxbWPHfvXn2rxq%2BJ8WM5%2FvQR653EZ7L6hKTpXARgRkUiytumupMKTDDrgZaCtpbL2Zq47bt2X7NCq8dHOJd4ueijgNjKrLB3b1I%2F4Mh9ropkWvdvt2mOvgF4C5U%2F0Zi%2BmIx5S%2FuRl4ksCm4ABSyTQM4GRuEmxKMCdofLg67im&X-Amz-Signature=639acf7a9126436985ce547a1f1d6ee198fa7bcb5aa4a65607806ac7b9bd7150&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ff7c2c24700e2045&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WOOZPVHP%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032012Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCfhFzkQ5bx9vl1fxKKUcovbbInXlwaCMPfVbFrRlZCRgIhAM4iuSdncsRSiJSpG7bH%2Bdmcr2NHS55aeibTvhb%2FI%2B8PKpcECJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw2t7EVO2q1FJ04FCIq6wM%2FTepJ76iGz1sTHsR%2B8BWGvmqyEe6pdnuR5BLMLX%2FWXfrbDNCiTC0WaZBiSiVxbq6JmHZzOXitXiU%2FJfo9ebQm5b%2FfAEah7ifKWz26NPFWYhUWWI8OwjEfRUpijQNe2M3kYLfi6h0ioqY5PAyorpQneCXA%2FXxQpONskXEmnOnoHSf3vksMGkfz6eqjdMbyazFe0RbU3%2F7H6QTW82onJp54JDhOcOjvp91%2F7VZQ621xs%2BcEAGzadiJh3WPK9BDnKPNDJa%2B%2FoVEZ82aeaDACxPuBbwOr7RXnzOM57wl6%2B07uJkg%2FRG%2BJZPS2pWb5w7bE1ltJSFWEYjRs5SAWG1iUpN2ui3NAwwAollY5n1AZ7CLT%2FwlPmyWJRLcKeeeyx%2BIVEAkjMRePSzWZ%2F6xI%2B05VVBoFGWFA1CGBD7vxX9skcKofLZDZonPkLnBUtKMOPaxknBYQeayi6hOlFJaT0YUGQIKZRPM8346H%2Fllefr%2BCbPcPdGUoD1ymu%2F%2B4kjWatn611YEgLx8d%2B972diuXr%2FldS3aD2ulGI6jObqgf0HpMaMQ4EU3ypSlXEJmZu%2B6NtcW5pzNP%2FNpI1KyRT9ljGaeu2lpiK7YUlXX8BDdowtkseeIVgAwjJUW6MZg07BM9yYUjEoR95wkVaGrxYkgJ6zC4%2BcHZBjqVAVhqKFM7D9Ip2DNZeolfkGER6zn%2BOHTDxbWPHfvXn2rxq%2BJ8WM5%2FvQR653EZ7L6hKTpXARgRkUiytumupMKTDDrgZaCtpbL2Zq47bt2X7NCq8dHOJd4ueijgNjKrLB3b1I%2F4Mh9ropkWvdvt2mOvgF4C5U%2F0Zi%2BmIx5S%2FuRl4ksCm4ABSyTQM4GRuEmxKMCdofLg67im&X-Amz-Signature=33391e0a2eabfdc009e8efa5d54b6c716e244829ba9a2515a8015485c116db1e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e00e7eb80f686b9d&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WOOZPVHP%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032012Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCfhFzkQ5bx9vl1fxKKUcovbbInXlwaCMPfVbFrRlZCRgIhAM4iuSdncsRSiJSpG7bH%2Bdmcr2NHS55aeibTvhb%2FI%2B8PKpcECJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw2t7EVO2q1FJ04FCIq6wM%2FTepJ76iGz1sTHsR%2B8BWGvmqyEe6pdnuR5BLMLX%2FWXfrbDNCiTC0WaZBiSiVxbq6JmHZzOXitXiU%2FJfo9ebQm5b%2FfAEah7ifKWz26NPFWYhUWWI8OwjEfRUpijQNe2M3kYLfi6h0ioqY5PAyorpQneCXA%2FXxQpONskXEmnOnoHSf3vksMGkfz6eqjdMbyazFe0RbU3%2F7H6QTW82onJp54JDhOcOjvp91%2F7VZQ621xs%2BcEAGzadiJh3WPK9BDnKPNDJa%2B%2FoVEZ82aeaDACxPuBbwOr7RXnzOM57wl6%2B07uJkg%2FRG%2BJZPS2pWb5w7bE1ltJSFWEYjRs5SAWG1iUpN2ui3NAwwAollY5n1AZ7CLT%2FwlPmyWJRLcKeeeyx%2BIVEAkjMRePSzWZ%2F6xI%2B05VVBoFGWFA1CGBD7vxX9skcKofLZDZonPkLnBUtKMOPaxknBYQeayi6hOlFJaT0YUGQIKZRPM8346H%2Fllefr%2BCbPcPdGUoD1ymu%2F%2B4kjWatn611YEgLx8d%2B972diuXr%2FldS3aD2ulGI6jObqgf0HpMaMQ4EU3ypSlXEJmZu%2B6NtcW5pzNP%2FNpI1KyRT9ljGaeu2lpiK7YUlXX8BDdowtkseeIVgAwjJUW6MZg07BM9yYUjEoR95wkVaGrxYkgJ6zC4%2BcHZBjqVAVhqKFM7D9Ip2DNZeolfkGER6zn%2BOHTDxbWPHfvXn2rxq%2BJ8WM5%2FvQR653EZ7L6hKTpXARgRkUiytumupMKTDDrgZaCtpbL2Zq47bt2X7NCq8dHOJd4ueijgNjKrLB3b1I%2F4Mh9ropkWvdvt2mOvgF4C5U%2F0Zi%2BmIx5S%2FuRl4ksCm4ABSyTQM4GRuEmxKMCdofLg67im&X-Amz-Signature=0ef1171fc7d9f84ed226f851397bb6245d838ad15db933f9d5d408617c6337eb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=43b356bb47b82514&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WOOZPVHP%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032012Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCfhFzkQ5bx9vl1fxKKUcovbbInXlwaCMPfVbFrRlZCRgIhAM4iuSdncsRSiJSpG7bH%2Bdmcr2NHS55aeibTvhb%2FI%2B8PKpcECJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw2t7EVO2q1FJ04FCIq6wM%2FTepJ76iGz1sTHsR%2B8BWGvmqyEe6pdnuR5BLMLX%2FWXfrbDNCiTC0WaZBiSiVxbq6JmHZzOXitXiU%2FJfo9ebQm5b%2FfAEah7ifKWz26NPFWYhUWWI8OwjEfRUpijQNe2M3kYLfi6h0ioqY5PAyorpQneCXA%2FXxQpONskXEmnOnoHSf3vksMGkfz6eqjdMbyazFe0RbU3%2F7H6QTW82onJp54JDhOcOjvp91%2F7VZQ621xs%2BcEAGzadiJh3WPK9BDnKPNDJa%2B%2FoVEZ82aeaDACxPuBbwOr7RXnzOM57wl6%2B07uJkg%2FRG%2BJZPS2pWb5w7bE1ltJSFWEYjRs5SAWG1iUpN2ui3NAwwAollY5n1AZ7CLT%2FwlPmyWJRLcKeeeyx%2BIVEAkjMRePSzWZ%2F6xI%2B05VVBoFGWFA1CGBD7vxX9skcKofLZDZonPkLnBUtKMOPaxknBYQeayi6hOlFJaT0YUGQIKZRPM8346H%2Fllefr%2BCbPcPdGUoD1ymu%2F%2B4kjWatn611YEgLx8d%2B972diuXr%2FldS3aD2ulGI6jObqgf0HpMaMQ4EU3ypSlXEJmZu%2B6NtcW5pzNP%2FNpI1KyRT9ljGaeu2lpiK7YUlXX8BDdowtkseeIVgAwjJUW6MZg07BM9yYUjEoR95wkVaGrxYkgJ6zC4%2BcHZBjqVAVhqKFM7D9Ip2DNZeolfkGER6zn%2BOHTDxbWPHfvXn2rxq%2BJ8WM5%2FvQR653EZ7L6hKTpXARgRkUiytumupMKTDDrgZaCtpbL2Zq47bt2X7NCq8dHOJd4ueijgNjKrLB3b1I%2F4Mh9ropkWvdvt2mOvgF4C5U%2F0Zi%2BmIx5S%2FuRl4ksCm4ABSyTQM4GRuEmxKMCdofLg67im&X-Amz-Signature=469ecac792373d39ac6d8864c0050bdd8ed85cae4497eea3e157e3b72a1842c4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=01ea4855f30fffd8&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
