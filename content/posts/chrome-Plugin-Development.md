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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667TM2XFPW%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T132151Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIGxwwF6rDj0qNDFA7a2GxO%2FsKFncTGychJodtYkpwBlRAiEA5XZZQqkLajOzlslRLpJnUTqM7Hg1y8V82ho7xVgC534qlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIFDq01g5IkySXwHYCrrA06spCC8hpIj3wtvjIHfLvtdnEHZ5rR%2FQUzYpDXn%2F6WWwcqiBpsYbvZDQqk1sS6CLpgBTEpjn1HghrozkIKoxOFC6uWRaYdGJ1d7ITXbb9ViBAaXyUV99OTZV4o5KCYLGynoKr%2BJ%2Bem6RvsW2MCT%2FfaZLgjgUT%2BipUEFWbJN7Cq1LMVZo64qVL5yxLihj4eQRb0Ux1jh8KFcMhDnXU4j3M6SwWyDpzTjxQriv9o1CcA5UzsmRggBOPB3vavzo7qdvlD%2F%2BTbABxjASTjga4Tq46sCt54srbKTJUuFsyUMgns82eWJlIkwqkJMjvPogqZV8YNgjZLob3Fo8wj6hsLgQlK6TSEi2UQOpvSCFtvweV6HKeVNRNMpkkGFklJmgXSjxrn6UKr4Al0qmhmltNrLR0IXH5m757jOVh49SGQF3wM%2FFrEWor5S6whCMcvLV4JyVO7ABe5Djp6EIHHK5BeTsySnHZUXjwVIeKsvaAKZpW0troYNkI786PnkuiArIPxy9IBaIIVmpUyjjIkZ4n2XGcEPfCswrvTPcG%2F%2BiT9Zj%2BuiVCAr9SevPHdtoVPCYLD45q0m1mVVYed%2Fjvsuxib042Dlw1XGe1ivmkjvCyI4H%2F81L%2BGFEoepPMeP1a9gax3N2VF41vhCSRMGtllUMIXk09kGOpYBr7nQm%2BgRxbHsDcEogub9t2O5t11y3IClBwZ3Bst5cEI9yO%2B4kPKebVDnDC8EDWwp%2BFg9WQ2AqP%2FMRrTJosh7bsGuzT%2Bbl3PqCBdTo%2FjNGwVP2GP36Yn%2BeYTQ8I5dEK%2FGgoJe7ZKoSme2CeC7AXlEAGYnXs3KUdWHbbJ%2F8oXqvvRtJo%2FeQBT9N%2F8a9mRfoWAWcAl4D8Df&X-Amz-Signature=d29361796389692f4dc194187b62ba8a3bab6450af888c02c917df471f964efa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0fc24eccf8480d6e&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667TM2XFPW%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T132151Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIGxwwF6rDj0qNDFA7a2GxO%2FsKFncTGychJodtYkpwBlRAiEA5XZZQqkLajOzlslRLpJnUTqM7Hg1y8V82ho7xVgC534qlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIFDq01g5IkySXwHYCrrA06spCC8hpIj3wtvjIHfLvtdnEHZ5rR%2FQUzYpDXn%2F6WWwcqiBpsYbvZDQqk1sS6CLpgBTEpjn1HghrozkIKoxOFC6uWRaYdGJ1d7ITXbb9ViBAaXyUV99OTZV4o5KCYLGynoKr%2BJ%2Bem6RvsW2MCT%2FfaZLgjgUT%2BipUEFWbJN7Cq1LMVZo64qVL5yxLihj4eQRb0Ux1jh8KFcMhDnXU4j3M6SwWyDpzTjxQriv9o1CcA5UzsmRggBOPB3vavzo7qdvlD%2F%2BTbABxjASTjga4Tq46sCt54srbKTJUuFsyUMgns82eWJlIkwqkJMjvPogqZV8YNgjZLob3Fo8wj6hsLgQlK6TSEi2UQOpvSCFtvweV6HKeVNRNMpkkGFklJmgXSjxrn6UKr4Al0qmhmltNrLR0IXH5m757jOVh49SGQF3wM%2FFrEWor5S6whCMcvLV4JyVO7ABe5Djp6EIHHK5BeTsySnHZUXjwVIeKsvaAKZpW0troYNkI786PnkuiArIPxy9IBaIIVmpUyjjIkZ4n2XGcEPfCswrvTPcG%2F%2BiT9Zj%2BuiVCAr9SevPHdtoVPCYLD45q0m1mVVYed%2Fjvsuxib042Dlw1XGe1ivmkjvCyI4H%2F81L%2BGFEoepPMeP1a9gax3N2VF41vhCSRMGtllUMIXk09kGOpYBr7nQm%2BgRxbHsDcEogub9t2O5t11y3IClBwZ3Bst5cEI9yO%2B4kPKebVDnDC8EDWwp%2BFg9WQ2AqP%2FMRrTJosh7bsGuzT%2Bbl3PqCBdTo%2FjNGwVP2GP36Yn%2BeYTQ8I5dEK%2FGgoJe7ZKoSme2CeC7AXlEAGYnXs3KUdWHbbJ%2F8oXqvvRtJo%2FeQBT9N%2F8a9mRfoWAWcAl4D8Df&X-Amz-Signature=d6e7bedf597c0bb8286e0104096125cbd546a48b307742a6d85fbd897b1bed6a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=76676dccca5f194e&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667TM2XFPW%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T132151Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIGxwwF6rDj0qNDFA7a2GxO%2FsKFncTGychJodtYkpwBlRAiEA5XZZQqkLajOzlslRLpJnUTqM7Hg1y8V82ho7xVgC534qlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIFDq01g5IkySXwHYCrrA06spCC8hpIj3wtvjIHfLvtdnEHZ5rR%2FQUzYpDXn%2F6WWwcqiBpsYbvZDQqk1sS6CLpgBTEpjn1HghrozkIKoxOFC6uWRaYdGJ1d7ITXbb9ViBAaXyUV99OTZV4o5KCYLGynoKr%2BJ%2Bem6RvsW2MCT%2FfaZLgjgUT%2BipUEFWbJN7Cq1LMVZo64qVL5yxLihj4eQRb0Ux1jh8KFcMhDnXU4j3M6SwWyDpzTjxQriv9o1CcA5UzsmRggBOPB3vavzo7qdvlD%2F%2BTbABxjASTjga4Tq46sCt54srbKTJUuFsyUMgns82eWJlIkwqkJMjvPogqZV8YNgjZLob3Fo8wj6hsLgQlK6TSEi2UQOpvSCFtvweV6HKeVNRNMpkkGFklJmgXSjxrn6UKr4Al0qmhmltNrLR0IXH5m757jOVh49SGQF3wM%2FFrEWor5S6whCMcvLV4JyVO7ABe5Djp6EIHHK5BeTsySnHZUXjwVIeKsvaAKZpW0troYNkI786PnkuiArIPxy9IBaIIVmpUyjjIkZ4n2XGcEPfCswrvTPcG%2F%2BiT9Zj%2BuiVCAr9SevPHdtoVPCYLD45q0m1mVVYed%2Fjvsuxib042Dlw1XGe1ivmkjvCyI4H%2F81L%2BGFEoepPMeP1a9gax3N2VF41vhCSRMGtllUMIXk09kGOpYBr7nQm%2BgRxbHsDcEogub9t2O5t11y3IClBwZ3Bst5cEI9yO%2B4kPKebVDnDC8EDWwp%2BFg9WQ2AqP%2FMRrTJosh7bsGuzT%2Bbl3PqCBdTo%2FjNGwVP2GP36Yn%2BeYTQ8I5dEK%2FGgoJe7ZKoSme2CeC7AXlEAGYnXs3KUdWHbbJ%2F8oXqvvRtJo%2FeQBT9N%2F8a9mRfoWAWcAl4D8Df&X-Amz-Signature=dcc5730b349fc896d1c9e1578ca8ddf014ead8e4caf3460e52f6a963c1369e44&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=23da9c976e811d3b&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667TM2XFPW%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T132151Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECQaCXVzLXdlc3QtMiJHMEUCIGxwwF6rDj0qNDFA7a2GxO%2FsKFncTGychJodtYkpwBlRAiEA5XZZQqkLajOzlslRLpJnUTqM7Hg1y8V82ho7xVgC534qlwQI7f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIFDq01g5IkySXwHYCrrA06spCC8hpIj3wtvjIHfLvtdnEHZ5rR%2FQUzYpDXn%2F6WWwcqiBpsYbvZDQqk1sS6CLpgBTEpjn1HghrozkIKoxOFC6uWRaYdGJ1d7ITXbb9ViBAaXyUV99OTZV4o5KCYLGynoKr%2BJ%2Bem6RvsW2MCT%2FfaZLgjgUT%2BipUEFWbJN7Cq1LMVZo64qVL5yxLihj4eQRb0Ux1jh8KFcMhDnXU4j3M6SwWyDpzTjxQriv9o1CcA5UzsmRggBOPB3vavzo7qdvlD%2F%2BTbABxjASTjga4Tq46sCt54srbKTJUuFsyUMgns82eWJlIkwqkJMjvPogqZV8YNgjZLob3Fo8wj6hsLgQlK6TSEi2UQOpvSCFtvweV6HKeVNRNMpkkGFklJmgXSjxrn6UKr4Al0qmhmltNrLR0IXH5m757jOVh49SGQF3wM%2FFrEWor5S6whCMcvLV4JyVO7ABe5Djp6EIHHK5BeTsySnHZUXjwVIeKsvaAKZpW0troYNkI786PnkuiArIPxy9IBaIIVmpUyjjIkZ4n2XGcEPfCswrvTPcG%2F%2BiT9Zj%2BuiVCAr9SevPHdtoVPCYLD45q0m1mVVYed%2Fjvsuxib042Dlw1XGe1ivmkjvCyI4H%2F81L%2BGFEoepPMeP1a9gax3N2VF41vhCSRMGtllUMIXk09kGOpYBr7nQm%2BgRxbHsDcEogub9t2O5t11y3IClBwZ3Bst5cEI9yO%2B4kPKebVDnDC8EDWwp%2BFg9WQ2AqP%2FMRrTJosh7bsGuzT%2Bbl3PqCBdTo%2FjNGwVP2GP36Yn%2BeYTQ8I5dEK%2FGgoJe7ZKoSme2CeC7AXlEAGYnXs3KUdWHbbJ%2F8oXqvvRtJo%2FeQBT9N%2F8a9mRfoWAWcAl4D8Df&X-Amz-Signature=028aa2796da7f15051cfbc78e9f2cc21b92fcaf0f6b57ae0bfec0a07e7b35435&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=440955730de59818&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
