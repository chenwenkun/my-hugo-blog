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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YNQM3ARH%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050526Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDcznzmJVK8UIwMrmZmZknjRSt6ikwZsuHF%2BCQHczhMigIgTH4pMSqWGggJXNClJM8fPADe1dTmDH9yI0uU%2Fyo41sYqiAQIu%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ%2FDTGKA%2FogMOYes5CrcA5q%2F4E5GBfQ8PNKocFCr%2F9WR8DRus%2BcQ1DtDqpQQ0rQ%2FyGSg8Sim%2FVUhbgQaAh7LlmbNxy2bf%2FFURxNQwfjzlNwO2lr2FTH5A8TasF%2BirZ6af1rDaQKdJscZVALP%2Bjs5tsok3i2ftrOzkzS3VkqNsZH1D8Ci%2BRDn0iRQ0UpC371QUqc0852DAd4xCOwbfJ827QAFhW33pel%2BuHCGmw0bDK72hK%2BTJnqga%2FATM8y6L49aYUgYxwcHNooTqL0iTdbqnkB6wzxQBQ0xC5rF%2BItSH%2FyNszEwng%2BPtoLpl7GzQ04Pady4j%2FgvwkUcM%2FAJEC8q0tjPaUMI6svrjUncPdqsSNLpP6t3pa2YGlIpEZVyB%2FBd%2F0ONHOOXQwbmFStAnuLOyK65Xzi7alp95vjyFw7vcqye%2FbXMKtOT1Z4T3ZmdO6Yb3VrY1W9TaqU%2Fs1CNqmSb6L%2FBIu4E63Q1rDw6X0GfrqgJqvAfoo%2Bd0UhRprL4Q63yRY1n%2FEB3xhWDevowJbbuYSqEHUauuxw1d%2BVBTrGRgBqzJ%2F7YW8SJp00%2FcL%2FtdJkgsp0ozzgTMzELlX3DnHJneeT0JRJcpMKAIHnuQ7Ni8hSd1MOMVlHk%2Ff6IujhIs54bw8UCaw8zQSGArai4MPW02NgGOqUBLXqxDK2e7%2B2bUmgZQTS3dFpAJc66JPDykFJanN1LA7UYiKeoq%2BEN6JFujiwMUQZnzgsc%2B8VLSqov71pd71dQc9v3gyfkP2mLQ2HRaSkJkjPlnGG%2FEI5nnCwvkrKnCOz4VZPZ4dyIhVOo1uIl3kCuUNa8HfhvWmSVt9jRXQWvl5wYEOgqvn9LosL%2B4L9AH8eschPFmEL5tX38zolOU3lBeEiiy5aG&X-Amz-Signature=c7e318de59a3f66d991d95a80585cc4f90571b863bc0b7c1641dc58a27bc96b1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YNQM3ARH%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050526Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDcznzmJVK8UIwMrmZmZknjRSt6ikwZsuHF%2BCQHczhMigIgTH4pMSqWGggJXNClJM8fPADe1dTmDH9yI0uU%2Fyo41sYqiAQIu%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ%2FDTGKA%2FogMOYes5CrcA5q%2F4E5GBfQ8PNKocFCr%2F9WR8DRus%2BcQ1DtDqpQQ0rQ%2FyGSg8Sim%2FVUhbgQaAh7LlmbNxy2bf%2FFURxNQwfjzlNwO2lr2FTH5A8TasF%2BirZ6af1rDaQKdJscZVALP%2Bjs5tsok3i2ftrOzkzS3VkqNsZH1D8Ci%2BRDn0iRQ0UpC371QUqc0852DAd4xCOwbfJ827QAFhW33pel%2BuHCGmw0bDK72hK%2BTJnqga%2FATM8y6L49aYUgYxwcHNooTqL0iTdbqnkB6wzxQBQ0xC5rF%2BItSH%2FyNszEwng%2BPtoLpl7GzQ04Pady4j%2FgvwkUcM%2FAJEC8q0tjPaUMI6svrjUncPdqsSNLpP6t3pa2YGlIpEZVyB%2FBd%2F0ONHOOXQwbmFStAnuLOyK65Xzi7alp95vjyFw7vcqye%2FbXMKtOT1Z4T3ZmdO6Yb3VrY1W9TaqU%2Fs1CNqmSb6L%2FBIu4E63Q1rDw6X0GfrqgJqvAfoo%2Bd0UhRprL4Q63yRY1n%2FEB3xhWDevowJbbuYSqEHUauuxw1d%2BVBTrGRgBqzJ%2F7YW8SJp00%2FcL%2FtdJkgsp0ozzgTMzELlX3DnHJneeT0JRJcpMKAIHnuQ7Ni8hSd1MOMVlHk%2Ff6IujhIs54bw8UCaw8zQSGArai4MPW02NgGOqUBLXqxDK2e7%2B2bUmgZQTS3dFpAJc66JPDykFJanN1LA7UYiKeoq%2BEN6JFujiwMUQZnzgsc%2B8VLSqov71pd71dQc9v3gyfkP2mLQ2HRaSkJkjPlnGG%2FEI5nnCwvkrKnCOz4VZPZ4dyIhVOo1uIl3kCuUNa8HfhvWmSVt9jRXQWvl5wYEOgqvn9LosL%2B4L9AH8eschPFmEL5tX38zolOU3lBeEiiy5aG&X-Amz-Signature=fa03e9e38d3b4ed30bc65c7ac43d65afcc8fe85d02095189c48f13b6bc654c2b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YNQM3ARH%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050526Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDcznzmJVK8UIwMrmZmZknjRSt6ikwZsuHF%2BCQHczhMigIgTH4pMSqWGggJXNClJM8fPADe1dTmDH9yI0uU%2Fyo41sYqiAQIu%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ%2FDTGKA%2FogMOYes5CrcA5q%2F4E5GBfQ8PNKocFCr%2F9WR8DRus%2BcQ1DtDqpQQ0rQ%2FyGSg8Sim%2FVUhbgQaAh7LlmbNxy2bf%2FFURxNQwfjzlNwO2lr2FTH5A8TasF%2BirZ6af1rDaQKdJscZVALP%2Bjs5tsok3i2ftrOzkzS3VkqNsZH1D8Ci%2BRDn0iRQ0UpC371QUqc0852DAd4xCOwbfJ827QAFhW33pel%2BuHCGmw0bDK72hK%2BTJnqga%2FATM8y6L49aYUgYxwcHNooTqL0iTdbqnkB6wzxQBQ0xC5rF%2BItSH%2FyNszEwng%2BPtoLpl7GzQ04Pady4j%2FgvwkUcM%2FAJEC8q0tjPaUMI6svrjUncPdqsSNLpP6t3pa2YGlIpEZVyB%2FBd%2F0ONHOOXQwbmFStAnuLOyK65Xzi7alp95vjyFw7vcqye%2FbXMKtOT1Z4T3ZmdO6Yb3VrY1W9TaqU%2Fs1CNqmSb6L%2FBIu4E63Q1rDw6X0GfrqgJqvAfoo%2Bd0UhRprL4Q63yRY1n%2FEB3xhWDevowJbbuYSqEHUauuxw1d%2BVBTrGRgBqzJ%2F7YW8SJp00%2FcL%2FtdJkgsp0ozzgTMzELlX3DnHJneeT0JRJcpMKAIHnuQ7Ni8hSd1MOMVlHk%2Ff6IujhIs54bw8UCaw8zQSGArai4MPW02NgGOqUBLXqxDK2e7%2B2bUmgZQTS3dFpAJc66JPDykFJanN1LA7UYiKeoq%2BEN6JFujiwMUQZnzgsc%2B8VLSqov71pd71dQc9v3gyfkP2mLQ2HRaSkJkjPlnGG%2FEI5nnCwvkrKnCOz4VZPZ4dyIhVOo1uIl3kCuUNa8HfhvWmSVt9jRXQWvl5wYEOgqvn9LosL%2B4L9AH8eschPFmEL5tX38zolOU3lBeEiiy5aG&X-Amz-Signature=539fdbd6b716176c205134516389e35821b668bffa71d4c6605e6b919d384249&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YNQM3ARH%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050526Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDcznzmJVK8UIwMrmZmZknjRSt6ikwZsuHF%2BCQHczhMigIgTH4pMSqWGggJXNClJM8fPADe1dTmDH9yI0uU%2Fyo41sYqiAQIu%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ%2FDTGKA%2FogMOYes5CrcA5q%2F4E5GBfQ8PNKocFCr%2F9WR8DRus%2BcQ1DtDqpQQ0rQ%2FyGSg8Sim%2FVUhbgQaAh7LlmbNxy2bf%2FFURxNQwfjzlNwO2lr2FTH5A8TasF%2BirZ6af1rDaQKdJscZVALP%2Bjs5tsok3i2ftrOzkzS3VkqNsZH1D8Ci%2BRDn0iRQ0UpC371QUqc0852DAd4xCOwbfJ827QAFhW33pel%2BuHCGmw0bDK72hK%2BTJnqga%2FATM8y6L49aYUgYxwcHNooTqL0iTdbqnkB6wzxQBQ0xC5rF%2BItSH%2FyNszEwng%2BPtoLpl7GzQ04Pady4j%2FgvwkUcM%2FAJEC8q0tjPaUMI6svrjUncPdqsSNLpP6t3pa2YGlIpEZVyB%2FBd%2F0ONHOOXQwbmFStAnuLOyK65Xzi7alp95vjyFw7vcqye%2FbXMKtOT1Z4T3ZmdO6Yb3VrY1W9TaqU%2Fs1CNqmSb6L%2FBIu4E63Q1rDw6X0GfrqgJqvAfoo%2Bd0UhRprL4Q63yRY1n%2FEB3xhWDevowJbbuYSqEHUauuxw1d%2BVBTrGRgBqzJ%2F7YW8SJp00%2FcL%2FtdJkgsp0ozzgTMzELlX3DnHJneeT0JRJcpMKAIHnuQ7Ni8hSd1MOMVlHk%2Ff6IujhIs54bw8UCaw8zQSGArai4MPW02NgGOqUBLXqxDK2e7%2B2bUmgZQTS3dFpAJc66JPDykFJanN1LA7UYiKeoq%2BEN6JFujiwMUQZnzgsc%2B8VLSqov71pd71dQc9v3gyfkP2mLQ2HRaSkJkjPlnGG%2FEI5nnCwvkrKnCOz4VZPZ4dyIhVOo1uIl3kCuUNa8HfhvWmSVt9jRXQWvl5wYEOgqvn9LosL%2B4L9AH8eschPFmEL5tX38zolOU3lBeEiiy5aG&X-Amz-Signature=d58f48cf03d74cc488a079b6d2dacfc5bd8fb14dccb67d8fea4efb931199a102&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
