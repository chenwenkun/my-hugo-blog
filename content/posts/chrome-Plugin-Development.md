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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJWZQ67E%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035031Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAMX%2FBwdig2tl8h8fczJmu%2F%2F73F%2BOt1zkzgDYybbktKhAiAQ9x1RlL0lmtQt2EPqMolrXpNscfYiw%2FT1RRheUe8ECyqXBAiy%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNr1os7H8j777b6LxKusD%2FgtEiKEy7NkoYl39n1bNkVxYXbca%2FUSyZMA5IOU3v4BfClnJYZJDJqrvpEPbwvd%2BrgB3gHZs%2BwqddqQmKuj4twvSMI4CWVxBoSUQMAF4p%2B2B3C723jz0M8HLOF4alvh%2BrtZPL7mgOBDLpvp82gAKUckotmJZ6J9mMxsqXWS8vwz4153VWNdz8hKYGpDAXjVLz7xTiNJG5KLGvMnQrjwFcImdiZ7s1N%2BV7END74XMGugxP4M%2F8SYC%2BzoFFMxRVpHPU35Q4OEP8vfNnnaji36SqarqJY%2Fc%2FXJ1gnRQSJuzj%2BuZPwv4apAqyzWMUpEugPpTEG5Q5cLpi4Eiu%2BVP271zMDEZmlpmonrrGxq7olvkg66IooOWxbFvnbQMH2%2BOjIuLAkFCHwI6qIM4qdL01OgyvRCXn9qkgcD99QBZJowOeJ8JebRiJEORqG2kxg4Y1zlvDcFLFeZZ3ZzrOS3dwMf3cshY25zRvwXvqb1WiLNqJ%2Bb%2BiRQYt93lT8WRb8hYqHuzaSz8lzOFHCaRBv47X7fidP7eoT0yTipn5Lpv7V%2FDPx7%2BjkLvwlxTZn5XX6p0banHTqTNjT%2F4E6kSXzYvB%2FDvviJbnV2QxRB1EWR%2FbAd7F9CxaYQvZwJEguAcIUGorYgpl0r23J0PAeJfTqAw%2FPnG2QY6lwG8g6MDE%2BxJsStuHPJHNntnXa8GSkK1%2FWsfQNE7QNQjRE7Q5%2Fn%2BIGdze1UggPmQhkKgwpXjyk9Kmyq%2FE38fbcanPXydPO5onVFffekbstEBXwIWNYKf9coXLszatYw5WEuWOn8oObfpD7j2oA1DBaAL0zaAm8VeM19UKHIZLjuStxFCUe%2FrT7h4n54yKY8R3XUqVoFI7YQC&X-Amz-Signature=2039957a983da42343db932ed7fc0c30908da7ea2ce18f7d95acc2c2a685fec0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=adc491a0c4fa7b10&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJWZQ67E%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035031Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAMX%2FBwdig2tl8h8fczJmu%2F%2F73F%2BOt1zkzgDYybbktKhAiAQ9x1RlL0lmtQt2EPqMolrXpNscfYiw%2FT1RRheUe8ECyqXBAiy%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNr1os7H8j777b6LxKusD%2FgtEiKEy7NkoYl39n1bNkVxYXbca%2FUSyZMA5IOU3v4BfClnJYZJDJqrvpEPbwvd%2BrgB3gHZs%2BwqddqQmKuj4twvSMI4CWVxBoSUQMAF4p%2B2B3C723jz0M8HLOF4alvh%2BrtZPL7mgOBDLpvp82gAKUckotmJZ6J9mMxsqXWS8vwz4153VWNdz8hKYGpDAXjVLz7xTiNJG5KLGvMnQrjwFcImdiZ7s1N%2BV7END74XMGugxP4M%2F8SYC%2BzoFFMxRVpHPU35Q4OEP8vfNnnaji36SqarqJY%2Fc%2FXJ1gnRQSJuzj%2BuZPwv4apAqyzWMUpEugPpTEG5Q5cLpi4Eiu%2BVP271zMDEZmlpmonrrGxq7olvkg66IooOWxbFvnbQMH2%2BOjIuLAkFCHwI6qIM4qdL01OgyvRCXn9qkgcD99QBZJowOeJ8JebRiJEORqG2kxg4Y1zlvDcFLFeZZ3ZzrOS3dwMf3cshY25zRvwXvqb1WiLNqJ%2Bb%2BiRQYt93lT8WRb8hYqHuzaSz8lzOFHCaRBv47X7fidP7eoT0yTipn5Lpv7V%2FDPx7%2BjkLvwlxTZn5XX6p0banHTqTNjT%2F4E6kSXzYvB%2FDvviJbnV2QxRB1EWR%2FbAd7F9CxaYQvZwJEguAcIUGorYgpl0r23J0PAeJfTqAw%2FPnG2QY6lwG8g6MDE%2BxJsStuHPJHNntnXa8GSkK1%2FWsfQNE7QNQjRE7Q5%2Fn%2BIGdze1UggPmQhkKgwpXjyk9Kmyq%2FE38fbcanPXydPO5onVFffekbstEBXwIWNYKf9coXLszatYw5WEuWOn8oObfpD7j2oA1DBaAL0zaAm8VeM19UKHIZLjuStxFCUe%2FrT7h4n54yKY8R3XUqVoFI7YQC&X-Amz-Signature=9302cd3708cc21ad4b991d7e1e53c9ebbafe55d4cad4987b81340c0c06b78bba&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bc814d11cfcef6bd&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJWZQ67E%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035031Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAMX%2FBwdig2tl8h8fczJmu%2F%2F73F%2BOt1zkzgDYybbktKhAiAQ9x1RlL0lmtQt2EPqMolrXpNscfYiw%2FT1RRheUe8ECyqXBAiy%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNr1os7H8j777b6LxKusD%2FgtEiKEy7NkoYl39n1bNkVxYXbca%2FUSyZMA5IOU3v4BfClnJYZJDJqrvpEPbwvd%2BrgB3gHZs%2BwqddqQmKuj4twvSMI4CWVxBoSUQMAF4p%2B2B3C723jz0M8HLOF4alvh%2BrtZPL7mgOBDLpvp82gAKUckotmJZ6J9mMxsqXWS8vwz4153VWNdz8hKYGpDAXjVLz7xTiNJG5KLGvMnQrjwFcImdiZ7s1N%2BV7END74XMGugxP4M%2F8SYC%2BzoFFMxRVpHPU35Q4OEP8vfNnnaji36SqarqJY%2Fc%2FXJ1gnRQSJuzj%2BuZPwv4apAqyzWMUpEugPpTEG5Q5cLpi4Eiu%2BVP271zMDEZmlpmonrrGxq7olvkg66IooOWxbFvnbQMH2%2BOjIuLAkFCHwI6qIM4qdL01OgyvRCXn9qkgcD99QBZJowOeJ8JebRiJEORqG2kxg4Y1zlvDcFLFeZZ3ZzrOS3dwMf3cshY25zRvwXvqb1WiLNqJ%2Bb%2BiRQYt93lT8WRb8hYqHuzaSz8lzOFHCaRBv47X7fidP7eoT0yTipn5Lpv7V%2FDPx7%2BjkLvwlxTZn5XX6p0banHTqTNjT%2F4E6kSXzYvB%2FDvviJbnV2QxRB1EWR%2FbAd7F9CxaYQvZwJEguAcIUGorYgpl0r23J0PAeJfTqAw%2FPnG2QY6lwG8g6MDE%2BxJsStuHPJHNntnXa8GSkK1%2FWsfQNE7QNQjRE7Q5%2Fn%2BIGdze1UggPmQhkKgwpXjyk9Kmyq%2FE38fbcanPXydPO5onVFffekbstEBXwIWNYKf9coXLszatYw5WEuWOn8oObfpD7j2oA1DBaAL0zaAm8VeM19UKHIZLjuStxFCUe%2FrT7h4n54yKY8R3XUqVoFI7YQC&X-Amz-Signature=d6473bba646ccc7ce9c4016af2ced053cd68f5463acef273553006fc92147eef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a634628fd3bd8ed4&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJWZQ67E%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035031Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIAMX%2FBwdig2tl8h8fczJmu%2F%2F73F%2BOt1zkzgDYybbktKhAiAQ9x1RlL0lmtQt2EPqMolrXpNscfYiw%2FT1RRheUe8ECyqXBAiy%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNr1os7H8j777b6LxKusD%2FgtEiKEy7NkoYl39n1bNkVxYXbca%2FUSyZMA5IOU3v4BfClnJYZJDJqrvpEPbwvd%2BrgB3gHZs%2BwqddqQmKuj4twvSMI4CWVxBoSUQMAF4p%2B2B3C723jz0M8HLOF4alvh%2BrtZPL7mgOBDLpvp82gAKUckotmJZ6J9mMxsqXWS8vwz4153VWNdz8hKYGpDAXjVLz7xTiNJG5KLGvMnQrjwFcImdiZ7s1N%2BV7END74XMGugxP4M%2F8SYC%2BzoFFMxRVpHPU35Q4OEP8vfNnnaji36SqarqJY%2Fc%2FXJ1gnRQSJuzj%2BuZPwv4apAqyzWMUpEugPpTEG5Q5cLpi4Eiu%2BVP271zMDEZmlpmonrrGxq7olvkg66IooOWxbFvnbQMH2%2BOjIuLAkFCHwI6qIM4qdL01OgyvRCXn9qkgcD99QBZJowOeJ8JebRiJEORqG2kxg4Y1zlvDcFLFeZZ3ZzrOS3dwMf3cshY25zRvwXvqb1WiLNqJ%2Bb%2BiRQYt93lT8WRb8hYqHuzaSz8lzOFHCaRBv47X7fidP7eoT0yTipn5Lpv7V%2FDPx7%2BjkLvwlxTZn5XX6p0banHTqTNjT%2F4E6kSXzYvB%2FDvviJbnV2QxRB1EWR%2FbAd7F9CxaYQvZwJEguAcIUGorYgpl0r23J0PAeJfTqAw%2FPnG2QY6lwG8g6MDE%2BxJsStuHPJHNntnXa8GSkK1%2FWsfQNE7QNQjRE7Q5%2Fn%2BIGdze1UggPmQhkKgwpXjyk9Kmyq%2FE38fbcanPXydPO5onVFffekbstEBXwIWNYKf9coXLszatYw5WEuWOn8oObfpD7j2oA1DBaAL0zaAm8VeM19UKHIZLjuStxFCUe%2FrT7h4n54yKY8R3XUqVoFI7YQC&X-Amz-Signature=c88b642e1accecbf6799a115d6611238820cad4c18ffaf5a490e62de143acd8a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6bc4fac917c022eb&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
