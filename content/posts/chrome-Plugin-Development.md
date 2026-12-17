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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XEB7BXWM%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035122Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDzN3B%2B4HgGF%2B5dWiaDkPQu%2FzXEpBTjeM8SXRYOsQniDAiBtzCiMPeW9jckUF86kzmRsisXcnswB3Pb40YTdD4N6XyqIBAip%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM5mAeZHSa3pbMdEJrKtwDuKD1Eib0ThQmHTqmt40IJSOAXQR5hylLjOeoXlLgeSYepWQkD8BIlmnB%2B0C5UNjw6DdnWJc9EdpscwOPoQciopZDytYe%2BMgvwWNdi7ycUbwV%2FhvRIRy6hzlXj4tAHMWB7QJDQ5bN3MYFS65Da7viEQOqPNv0DreXItpvTzQD2JhOZWlpR0ozF04m%2F8JywRUEXIQmssWqaHXOv1TmgASYldIjhBLI%2FzyY0zFZFgyxwmvBoL0TAJL7xW3OHFlgm%2FsYugImvycoYtvE98PuTfVjS6dAOjnvEx2FZwJaMZiUc7wyHzFRikX7qxYqPo9pSJ0c4z%2FfanL8zi%2BNbYcI%2F2YraV1WVyh81PV6qEQTFETCBit7aEQb6S2ZQqIGGf3OOf7k3BaV3NEwSX%2FTSQBvn%2B5dfrpeUtcmZQahUmSOjed10%2F%2Bq1tlS5z3mqRQ%2FGMn62Pa%2Bcy%2BHSOng3fJBq0LbSjNCpfFTduHgmsgJi%2BrdGPLWlcrgO%2BfBkZB5AZPOkVr5MlIkWljFtnzaf91SF%2FDZN6cpk%2BXPS6LOM3mGFBIPUy6e%2Ferx468prHXN42hs0O9ovfhHCkNM%2BJYUgnL%2BAl%2BzY68pvwA222WVsJSTkheNGqix62jX5Rb6KBICsLUogJsw886M2QY6pgG9PTyKRZoAPAcuEeoMoDJPaIJNbSH5eUb%2FAdG9KMJdslsjMvjSGkay2sTsaUuDhGQ9c0B5kbO1XgcZEm3gHVheDcVbEY9XEf%2BBeQb5kmnD1oYAHvS71TUBVmjVJLAReFFrhYkPycvT2Cdlb3%2BbNdIlP83OShy4AzPdJfsbrq7QZKNYRvuiFQhhyb79e3B2dmYSpMTU1DJfPDPSjLINAe3yHTvgQG45&X-Amz-Signature=a5a157de8265fefda4cc4587732df647e4b4e74b08995f5ca322b19c5f062f9b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=19835defb43a71a8&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XEB7BXWM%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035122Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDzN3B%2B4HgGF%2B5dWiaDkPQu%2FzXEpBTjeM8SXRYOsQniDAiBtzCiMPeW9jckUF86kzmRsisXcnswB3Pb40YTdD4N6XyqIBAip%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM5mAeZHSa3pbMdEJrKtwDuKD1Eib0ThQmHTqmt40IJSOAXQR5hylLjOeoXlLgeSYepWQkD8BIlmnB%2B0C5UNjw6DdnWJc9EdpscwOPoQciopZDytYe%2BMgvwWNdi7ycUbwV%2FhvRIRy6hzlXj4tAHMWB7QJDQ5bN3MYFS65Da7viEQOqPNv0DreXItpvTzQD2JhOZWlpR0ozF04m%2F8JywRUEXIQmssWqaHXOv1TmgASYldIjhBLI%2FzyY0zFZFgyxwmvBoL0TAJL7xW3OHFlgm%2FsYugImvycoYtvE98PuTfVjS6dAOjnvEx2FZwJaMZiUc7wyHzFRikX7qxYqPo9pSJ0c4z%2FfanL8zi%2BNbYcI%2F2YraV1WVyh81PV6qEQTFETCBit7aEQb6S2ZQqIGGf3OOf7k3BaV3NEwSX%2FTSQBvn%2B5dfrpeUtcmZQahUmSOjed10%2F%2Bq1tlS5z3mqRQ%2FGMn62Pa%2Bcy%2BHSOng3fJBq0LbSjNCpfFTduHgmsgJi%2BrdGPLWlcrgO%2BfBkZB5AZPOkVr5MlIkWljFtnzaf91SF%2FDZN6cpk%2BXPS6LOM3mGFBIPUy6e%2Ferx468prHXN42hs0O9ovfhHCkNM%2BJYUgnL%2BAl%2BzY68pvwA222WVsJSTkheNGqix62jX5Rb6KBICsLUogJsw886M2QY6pgG9PTyKRZoAPAcuEeoMoDJPaIJNbSH5eUb%2FAdG9KMJdslsjMvjSGkay2sTsaUuDhGQ9c0B5kbO1XgcZEm3gHVheDcVbEY9XEf%2BBeQb5kmnD1oYAHvS71TUBVmjVJLAReFFrhYkPycvT2Cdlb3%2BbNdIlP83OShy4AzPdJfsbrq7QZKNYRvuiFQhhyb79e3B2dmYSpMTU1DJfPDPSjLINAe3yHTvgQG45&X-Amz-Signature=abe70daa928f580c42451d6413b88110f3f90f0292c035311301b74b55de7c35&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=63ce6d7eabb749bd&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XEB7BXWM%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035122Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDzN3B%2B4HgGF%2B5dWiaDkPQu%2FzXEpBTjeM8SXRYOsQniDAiBtzCiMPeW9jckUF86kzmRsisXcnswB3Pb40YTdD4N6XyqIBAip%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM5mAeZHSa3pbMdEJrKtwDuKD1Eib0ThQmHTqmt40IJSOAXQR5hylLjOeoXlLgeSYepWQkD8BIlmnB%2B0C5UNjw6DdnWJc9EdpscwOPoQciopZDytYe%2BMgvwWNdi7ycUbwV%2FhvRIRy6hzlXj4tAHMWB7QJDQ5bN3MYFS65Da7viEQOqPNv0DreXItpvTzQD2JhOZWlpR0ozF04m%2F8JywRUEXIQmssWqaHXOv1TmgASYldIjhBLI%2FzyY0zFZFgyxwmvBoL0TAJL7xW3OHFlgm%2FsYugImvycoYtvE98PuTfVjS6dAOjnvEx2FZwJaMZiUc7wyHzFRikX7qxYqPo9pSJ0c4z%2FfanL8zi%2BNbYcI%2F2YraV1WVyh81PV6qEQTFETCBit7aEQb6S2ZQqIGGf3OOf7k3BaV3NEwSX%2FTSQBvn%2B5dfrpeUtcmZQahUmSOjed10%2F%2Bq1tlS5z3mqRQ%2FGMn62Pa%2Bcy%2BHSOng3fJBq0LbSjNCpfFTduHgmsgJi%2BrdGPLWlcrgO%2BfBkZB5AZPOkVr5MlIkWljFtnzaf91SF%2FDZN6cpk%2BXPS6LOM3mGFBIPUy6e%2Ferx468prHXN42hs0O9ovfhHCkNM%2BJYUgnL%2BAl%2BzY68pvwA222WVsJSTkheNGqix62jX5Rb6KBICsLUogJsw886M2QY6pgG9PTyKRZoAPAcuEeoMoDJPaIJNbSH5eUb%2FAdG9KMJdslsjMvjSGkay2sTsaUuDhGQ9c0B5kbO1XgcZEm3gHVheDcVbEY9XEf%2BBeQb5kmnD1oYAHvS71TUBVmjVJLAReFFrhYkPycvT2Cdlb3%2BbNdIlP83OShy4AzPdJfsbrq7QZKNYRvuiFQhhyb79e3B2dmYSpMTU1DJfPDPSjLINAe3yHTvgQG45&X-Amz-Signature=f1c419e45eb1920ffd5f797520852a32eb486e81341e4d7062c599fa9a606f69&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ecf3dfc823a8713a&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XEB7BXWM%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035122Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDzN3B%2B4HgGF%2B5dWiaDkPQu%2FzXEpBTjeM8SXRYOsQniDAiBtzCiMPeW9jckUF86kzmRsisXcnswB3Pb40YTdD4N6XyqIBAip%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM5mAeZHSa3pbMdEJrKtwDuKD1Eib0ThQmHTqmt40IJSOAXQR5hylLjOeoXlLgeSYepWQkD8BIlmnB%2B0C5UNjw6DdnWJc9EdpscwOPoQciopZDytYe%2BMgvwWNdi7ycUbwV%2FhvRIRy6hzlXj4tAHMWB7QJDQ5bN3MYFS65Da7viEQOqPNv0DreXItpvTzQD2JhOZWlpR0ozF04m%2F8JywRUEXIQmssWqaHXOv1TmgASYldIjhBLI%2FzyY0zFZFgyxwmvBoL0TAJL7xW3OHFlgm%2FsYugImvycoYtvE98PuTfVjS6dAOjnvEx2FZwJaMZiUc7wyHzFRikX7qxYqPo9pSJ0c4z%2FfanL8zi%2BNbYcI%2F2YraV1WVyh81PV6qEQTFETCBit7aEQb6S2ZQqIGGf3OOf7k3BaV3NEwSX%2FTSQBvn%2B5dfrpeUtcmZQahUmSOjed10%2F%2Bq1tlS5z3mqRQ%2FGMn62Pa%2Bcy%2BHSOng3fJBq0LbSjNCpfFTduHgmsgJi%2BrdGPLWlcrgO%2BfBkZB5AZPOkVr5MlIkWljFtnzaf91SF%2FDZN6cpk%2BXPS6LOM3mGFBIPUy6e%2Ferx468prHXN42hs0O9ovfhHCkNM%2BJYUgnL%2BAl%2BzY68pvwA222WVsJSTkheNGqix62jX5Rb6KBICsLUogJsw886M2QY6pgG9PTyKRZoAPAcuEeoMoDJPaIJNbSH5eUb%2FAdG9KMJdslsjMvjSGkay2sTsaUuDhGQ9c0B5kbO1XgcZEm3gHVheDcVbEY9XEf%2BBeQb5kmnD1oYAHvS71TUBVmjVJLAReFFrhYkPycvT2Cdlb3%2BbNdIlP83OShy4AzPdJfsbrq7QZKNYRvuiFQhhyb79e3B2dmYSpMTU1DJfPDPSjLINAe3yHTvgQG45&X-Amz-Signature=6af102edb553e6d6ed21d8a7bed2f58c168f053b0108cb73426bd5aa35635981&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=57a15c34ac5d3e6b&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
