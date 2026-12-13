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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663VXDSIR2%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T071107Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCXWS%2BS6MSFIxeUPOzVcbVA2EHi3oINeQMOxMaH04MRGAIgWuFJOsExl9GbPrCexvvkV86knyD%2FOV07YC17gN93kHEq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDB7x1y3vHY4zAB6srSrcA9leKAOkffQ8%2BBpZK4L%2FHwh9L703xtnt0FN8srXCQk006DsodiOQ1b0J08%2BU7ECZZqiUgm9Fg%2B7mVJovwZclhf8sJsT3VCCDVANyV5GApsQkgT%2FHexEGA4iWotFaA3jEHiZzD5o26owizSAt%2FT8PFbIFtKMbLiahP7jnCdkTu%2FKrrbMKNh0SP0nCN%2ByV9BiEyOgwqgZxi0r5yw4h9wphS4PJSXIIaSLKedjMzpQzqxP7TV01tRjlmL2noOP2o7LN%2FqfkU9XsrKokMqskFhbw3FVKy3nRpEQ41p46zmbttpRL7X4wEAGdJK6cgjYhok2xueTT9%2BEslOAlpNEe3dw7klKBtsZNwsXYuE%2FGaQPR%2FubVEi8f1KWWJSEkzcUniX6bfaVu7RD4tNTxMYGd9Y93lnt1xuwfCfemMYRmBNbqGZY6wFREJ%2Fao2TSkWTE0m378lclgIsxZxFQ3gcxI8Vn7XG7JnwHO0W1g486nAAN3iNS5KsDNgelVpLkMH4OHfD8GCaD6weMxaRd2j3aR704VYj3ijHSagLNDd202cPePk9Htg1QiKsTJvuIQpd%2Fk%2F12bRLmrW8A0tc0xRn1MPPh2gG%2FMcSZmWCH6EHyugQgecYW0xA3s7e3F2N7KXN%2BPMMCF%2BNgGOqUBw5JD4t5TpEPlLKOAGLd7gb7SO%2BuZNERehYcO8kuMc1reE%2F2OY2a%2B3v6IFRLKbigIHnc9yEd1xz2oVipU8f4ihg0wKxmQ5uyw8V9K1OPZSbNpilS5SdY%2BzVlDmQ2G0OAincuc7Ca1i4gXc3O0FVIRs3ArrXJQ7p%2FukHTXwZZiIr8xn4VWnR9L8yMlR0LG1iP1GJTBjt7QmgfvyB2lLecFCFncIp%2Fg&X-Amz-Signature=8b27663b2e3818c1f7fe32ee71bad3f446260b77ad4cdb406fd43c880a1c1c52&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3964f3d649c5e92c&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663VXDSIR2%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T071107Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCXWS%2BS6MSFIxeUPOzVcbVA2EHi3oINeQMOxMaH04MRGAIgWuFJOsExl9GbPrCexvvkV86knyD%2FOV07YC17gN93kHEq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDB7x1y3vHY4zAB6srSrcA9leKAOkffQ8%2BBpZK4L%2FHwh9L703xtnt0FN8srXCQk006DsodiOQ1b0J08%2BU7ECZZqiUgm9Fg%2B7mVJovwZclhf8sJsT3VCCDVANyV5GApsQkgT%2FHexEGA4iWotFaA3jEHiZzD5o26owizSAt%2FT8PFbIFtKMbLiahP7jnCdkTu%2FKrrbMKNh0SP0nCN%2ByV9BiEyOgwqgZxi0r5yw4h9wphS4PJSXIIaSLKedjMzpQzqxP7TV01tRjlmL2noOP2o7LN%2FqfkU9XsrKokMqskFhbw3FVKy3nRpEQ41p46zmbttpRL7X4wEAGdJK6cgjYhok2xueTT9%2BEslOAlpNEe3dw7klKBtsZNwsXYuE%2FGaQPR%2FubVEi8f1KWWJSEkzcUniX6bfaVu7RD4tNTxMYGd9Y93lnt1xuwfCfemMYRmBNbqGZY6wFREJ%2Fao2TSkWTE0m378lclgIsxZxFQ3gcxI8Vn7XG7JnwHO0W1g486nAAN3iNS5KsDNgelVpLkMH4OHfD8GCaD6weMxaRd2j3aR704VYj3ijHSagLNDd202cPePk9Htg1QiKsTJvuIQpd%2Fk%2F12bRLmrW8A0tc0xRn1MPPh2gG%2FMcSZmWCH6EHyugQgecYW0xA3s7e3F2N7KXN%2BPMMCF%2BNgGOqUBw5JD4t5TpEPlLKOAGLd7gb7SO%2BuZNERehYcO8kuMc1reE%2F2OY2a%2B3v6IFRLKbigIHnc9yEd1xz2oVipU8f4ihg0wKxmQ5uyw8V9K1OPZSbNpilS5SdY%2BzVlDmQ2G0OAincuc7Ca1i4gXc3O0FVIRs3ArrXJQ7p%2FukHTXwZZiIr8xn4VWnR9L8yMlR0LG1iP1GJTBjt7QmgfvyB2lLecFCFncIp%2Fg&X-Amz-Signature=9d26b73b481d8e4cb5a7a09c2f634e506d8bae88cf86cb7f34cd2ae07a4fccae&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=51f301f03bca4c6c&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663VXDSIR2%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T071107Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCXWS%2BS6MSFIxeUPOzVcbVA2EHi3oINeQMOxMaH04MRGAIgWuFJOsExl9GbPrCexvvkV86knyD%2FOV07YC17gN93kHEq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDB7x1y3vHY4zAB6srSrcA9leKAOkffQ8%2BBpZK4L%2FHwh9L703xtnt0FN8srXCQk006DsodiOQ1b0J08%2BU7ECZZqiUgm9Fg%2B7mVJovwZclhf8sJsT3VCCDVANyV5GApsQkgT%2FHexEGA4iWotFaA3jEHiZzD5o26owizSAt%2FT8PFbIFtKMbLiahP7jnCdkTu%2FKrrbMKNh0SP0nCN%2ByV9BiEyOgwqgZxi0r5yw4h9wphS4PJSXIIaSLKedjMzpQzqxP7TV01tRjlmL2noOP2o7LN%2FqfkU9XsrKokMqskFhbw3FVKy3nRpEQ41p46zmbttpRL7X4wEAGdJK6cgjYhok2xueTT9%2BEslOAlpNEe3dw7klKBtsZNwsXYuE%2FGaQPR%2FubVEi8f1KWWJSEkzcUniX6bfaVu7RD4tNTxMYGd9Y93lnt1xuwfCfemMYRmBNbqGZY6wFREJ%2Fao2TSkWTE0m378lclgIsxZxFQ3gcxI8Vn7XG7JnwHO0W1g486nAAN3iNS5KsDNgelVpLkMH4OHfD8GCaD6weMxaRd2j3aR704VYj3ijHSagLNDd202cPePk9Htg1QiKsTJvuIQpd%2Fk%2F12bRLmrW8A0tc0xRn1MPPh2gG%2FMcSZmWCH6EHyugQgecYW0xA3s7e3F2N7KXN%2BPMMCF%2BNgGOqUBw5JD4t5TpEPlLKOAGLd7gb7SO%2BuZNERehYcO8kuMc1reE%2F2OY2a%2B3v6IFRLKbigIHnc9yEd1xz2oVipU8f4ihg0wKxmQ5uyw8V9K1OPZSbNpilS5SdY%2BzVlDmQ2G0OAincuc7Ca1i4gXc3O0FVIRs3ArrXJQ7p%2FukHTXwZZiIr8xn4VWnR9L8yMlR0LG1iP1GJTBjt7QmgfvyB2lLecFCFncIp%2Fg&X-Amz-Signature=6dc027148a2a8a46e0c620b3ea5b0869f05f43fcd09663eb778db63731fda0a3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=20b19e0b08296a58&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663VXDSIR2%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T071107Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCXWS%2BS6MSFIxeUPOzVcbVA2EHi3oINeQMOxMaH04MRGAIgWuFJOsExl9GbPrCexvvkV86knyD%2FOV07YC17gN93kHEq%2FwMITBAAGgw2Mzc0MjMxODM4MDUiDB7x1y3vHY4zAB6srSrcA9leKAOkffQ8%2BBpZK4L%2FHwh9L703xtnt0FN8srXCQk006DsodiOQ1b0J08%2BU7ECZZqiUgm9Fg%2B7mVJovwZclhf8sJsT3VCCDVANyV5GApsQkgT%2FHexEGA4iWotFaA3jEHiZzD5o26owizSAt%2FT8PFbIFtKMbLiahP7jnCdkTu%2FKrrbMKNh0SP0nCN%2ByV9BiEyOgwqgZxi0r5yw4h9wphS4PJSXIIaSLKedjMzpQzqxP7TV01tRjlmL2noOP2o7LN%2FqfkU9XsrKokMqskFhbw3FVKy3nRpEQ41p46zmbttpRL7X4wEAGdJK6cgjYhok2xueTT9%2BEslOAlpNEe3dw7klKBtsZNwsXYuE%2FGaQPR%2FubVEi8f1KWWJSEkzcUniX6bfaVu7RD4tNTxMYGd9Y93lnt1xuwfCfemMYRmBNbqGZY6wFREJ%2Fao2TSkWTE0m378lclgIsxZxFQ3gcxI8Vn7XG7JnwHO0W1g486nAAN3iNS5KsDNgelVpLkMH4OHfD8GCaD6weMxaRd2j3aR704VYj3ijHSagLNDd202cPePk9Htg1QiKsTJvuIQpd%2Fk%2F12bRLmrW8A0tc0xRn1MPPh2gG%2FMcSZmWCH6EHyugQgecYW0xA3s7e3F2N7KXN%2BPMMCF%2BNgGOqUBw5JD4t5TpEPlLKOAGLd7gb7SO%2BuZNERehYcO8kuMc1reE%2F2OY2a%2B3v6IFRLKbigIHnc9yEd1xz2oVipU8f4ihg0wKxmQ5uyw8V9K1OPZSbNpilS5SdY%2BzVlDmQ2G0OAincuc7Ca1i4gXc3O0FVIRs3ArrXJQ7p%2FukHTXwZZiIr8xn4VWnR9L8yMlR0LG1iP1GJTBjt7QmgfvyB2lLecFCFncIp%2Fg&X-Amz-Signature=789de76df181d16e134d67e91e0f9a5a1bf4e24e6c574d6316f8afcc6664f8e3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bcd22e656f4bb3fa&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
