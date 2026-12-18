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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SOUUBNLK%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T030707Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCxny9k%2F8TrCrol5NowVm9rgUK1LRj3TkYxaJCzI4aH%2FAIhAMpN2Z1lBlZbAga%2BEKoz7wI1lFeQ1razXVzT%2BkxTzHbcKogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy6OoVmSEVh6kXWiiMq3AOJUy6%2BHrxO5CwyioFZfk4mXD84qyl8ozutvYlAvhb2EzFY%2BNrRCsaH1krgHlilFAdrGDxuNTDpWtUNvSMT7VLtrJR2AsyxfYMz1THBdm1%2BK4whEJcD0hhKeGbg3XjBGa3CGOeK%2BkfRhv9lVg7hh3HnmmW5YsKDeNdhHFxLpaNw%2Bawgjo%2FNb8YynXDknyFbcb99JHJRU9l5nZIayi6WMdLxsa%2BzTtkuNQ2NCaIr2L4c2bBYDFnVaLPiTFEm6W6mIdY7Oe8feaArxuSw%2FE3usXMwRkkqJ740T3pnMojPgqVtX3R0fwq7cyUPYWe5z7%2BgjTpjB5J86mt3vMsoQV%2BasfaqXMiWMccB4gUTnY5skRguenYfYqpQi89ElP4XkaXGxWicnZ%2BH6eaiLcM3ep5PurW3BZ6gtaaiLso9V%2BiZ4NEdCxXioZB%2BDJnF7vFGQjYBt1FSwli3EAmo028i3YR7gwgpHUr5uZ7aESbOBCbWx3ytSZHb%2FONOiMIK3JvwpUTzd0dXC4MFGmsHhKn%2FCbLUPSlaggUKMBEkFoSKE1kLTseLq9ZmK%2BzqzTAp0%2F2%2FWFHuMm%2Bv2JuKZFbCs6RjQADMLPU7FnMt5%2F0vKpqiyK8p3C2jJzeqOEI7BNWCivRbtTDRqJLZBjqkAcR%2FLdjJ3owi1XKTm5AQeq2MgIPbMxJ%2FiAZtDo4KSiKorwyC1d%2F1QMB%2FXW28UuaZ1J%2BBWLZnWRptXeGBQkLRbyN3bwP%2FTxfciC8z4cpIxki2FbQGLLMb0FSFqHtwtQ0l4Wa7%2BwQ%2FNI1sCFOUxcgXJCPUZIFmUFdIQyZeZPRjZ7xLAj8Kl38HuK0dXiWSJX9LouTx%2FFOkgP644YHvxboT0kLL9YRM&X-Amz-Signature=916a5fcdef4b8ca893ea8697b325905a5ce1c56f16be91c8d27d178249b74b5a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=609cadf5be67276f&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SOUUBNLK%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T030707Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCxny9k%2F8TrCrol5NowVm9rgUK1LRj3TkYxaJCzI4aH%2FAIhAMpN2Z1lBlZbAga%2BEKoz7wI1lFeQ1razXVzT%2BkxTzHbcKogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy6OoVmSEVh6kXWiiMq3AOJUy6%2BHrxO5CwyioFZfk4mXD84qyl8ozutvYlAvhb2EzFY%2BNrRCsaH1krgHlilFAdrGDxuNTDpWtUNvSMT7VLtrJR2AsyxfYMz1THBdm1%2BK4whEJcD0hhKeGbg3XjBGa3CGOeK%2BkfRhv9lVg7hh3HnmmW5YsKDeNdhHFxLpaNw%2Bawgjo%2FNb8YynXDknyFbcb99JHJRU9l5nZIayi6WMdLxsa%2BzTtkuNQ2NCaIr2L4c2bBYDFnVaLPiTFEm6W6mIdY7Oe8feaArxuSw%2FE3usXMwRkkqJ740T3pnMojPgqVtX3R0fwq7cyUPYWe5z7%2BgjTpjB5J86mt3vMsoQV%2BasfaqXMiWMccB4gUTnY5skRguenYfYqpQi89ElP4XkaXGxWicnZ%2BH6eaiLcM3ep5PurW3BZ6gtaaiLso9V%2BiZ4NEdCxXioZB%2BDJnF7vFGQjYBt1FSwli3EAmo028i3YR7gwgpHUr5uZ7aESbOBCbWx3ytSZHb%2FONOiMIK3JvwpUTzd0dXC4MFGmsHhKn%2FCbLUPSlaggUKMBEkFoSKE1kLTseLq9ZmK%2BzqzTAp0%2F2%2FWFHuMm%2Bv2JuKZFbCs6RjQADMLPU7FnMt5%2F0vKpqiyK8p3C2jJzeqOEI7BNWCivRbtTDRqJLZBjqkAcR%2FLdjJ3owi1XKTm5AQeq2MgIPbMxJ%2FiAZtDo4KSiKorwyC1d%2F1QMB%2FXW28UuaZ1J%2BBWLZnWRptXeGBQkLRbyN3bwP%2FTxfciC8z4cpIxki2FbQGLLMb0FSFqHtwtQ0l4Wa7%2BwQ%2FNI1sCFOUxcgXJCPUZIFmUFdIQyZeZPRjZ7xLAj8Kl38HuK0dXiWSJX9LouTx%2FFOkgP644YHvxboT0kLL9YRM&X-Amz-Signature=3ad95ed2176ad9e20ab0fbfdcef7f4fb850577c920e0011b0206d48d747bb363&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=40e08c58d89803ee&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SOUUBNLK%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T030707Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCxny9k%2F8TrCrol5NowVm9rgUK1LRj3TkYxaJCzI4aH%2FAIhAMpN2Z1lBlZbAga%2BEKoz7wI1lFeQ1razXVzT%2BkxTzHbcKogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy6OoVmSEVh6kXWiiMq3AOJUy6%2BHrxO5CwyioFZfk4mXD84qyl8ozutvYlAvhb2EzFY%2BNrRCsaH1krgHlilFAdrGDxuNTDpWtUNvSMT7VLtrJR2AsyxfYMz1THBdm1%2BK4whEJcD0hhKeGbg3XjBGa3CGOeK%2BkfRhv9lVg7hh3HnmmW5YsKDeNdhHFxLpaNw%2Bawgjo%2FNb8YynXDknyFbcb99JHJRU9l5nZIayi6WMdLxsa%2BzTtkuNQ2NCaIr2L4c2bBYDFnVaLPiTFEm6W6mIdY7Oe8feaArxuSw%2FE3usXMwRkkqJ740T3pnMojPgqVtX3R0fwq7cyUPYWe5z7%2BgjTpjB5J86mt3vMsoQV%2BasfaqXMiWMccB4gUTnY5skRguenYfYqpQi89ElP4XkaXGxWicnZ%2BH6eaiLcM3ep5PurW3BZ6gtaaiLso9V%2BiZ4NEdCxXioZB%2BDJnF7vFGQjYBt1FSwli3EAmo028i3YR7gwgpHUr5uZ7aESbOBCbWx3ytSZHb%2FONOiMIK3JvwpUTzd0dXC4MFGmsHhKn%2FCbLUPSlaggUKMBEkFoSKE1kLTseLq9ZmK%2BzqzTAp0%2F2%2FWFHuMm%2Bv2JuKZFbCs6RjQADMLPU7FnMt5%2F0vKpqiyK8p3C2jJzeqOEI7BNWCivRbtTDRqJLZBjqkAcR%2FLdjJ3owi1XKTm5AQeq2MgIPbMxJ%2FiAZtDo4KSiKorwyC1d%2F1QMB%2FXW28UuaZ1J%2BBWLZnWRptXeGBQkLRbyN3bwP%2FTxfciC8z4cpIxki2FbQGLLMb0FSFqHtwtQ0l4Wa7%2BwQ%2FNI1sCFOUxcgXJCPUZIFmUFdIQyZeZPRjZ7xLAj8Kl38HuK0dXiWSJX9LouTx%2FFOkgP644YHvxboT0kLL9YRM&X-Amz-Signature=ada910b6b9613b0ca9030868c0474f819fc1bca826ce315694c5453525f464c6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=58394b7040777165&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SOUUBNLK%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T030707Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCxny9k%2F8TrCrol5NowVm9rgUK1LRj3TkYxaJCzI4aH%2FAIhAMpN2Z1lBlZbAga%2BEKoz7wI1lFeQ1razXVzT%2BkxTzHbcKogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy6OoVmSEVh6kXWiiMq3AOJUy6%2BHrxO5CwyioFZfk4mXD84qyl8ozutvYlAvhb2EzFY%2BNrRCsaH1krgHlilFAdrGDxuNTDpWtUNvSMT7VLtrJR2AsyxfYMz1THBdm1%2BK4whEJcD0hhKeGbg3XjBGa3CGOeK%2BkfRhv9lVg7hh3HnmmW5YsKDeNdhHFxLpaNw%2Bawgjo%2FNb8YynXDknyFbcb99JHJRU9l5nZIayi6WMdLxsa%2BzTtkuNQ2NCaIr2L4c2bBYDFnVaLPiTFEm6W6mIdY7Oe8feaArxuSw%2FE3usXMwRkkqJ740T3pnMojPgqVtX3R0fwq7cyUPYWe5z7%2BgjTpjB5J86mt3vMsoQV%2BasfaqXMiWMccB4gUTnY5skRguenYfYqpQi89ElP4XkaXGxWicnZ%2BH6eaiLcM3ep5PurW3BZ6gtaaiLso9V%2BiZ4NEdCxXioZB%2BDJnF7vFGQjYBt1FSwli3EAmo028i3YR7gwgpHUr5uZ7aESbOBCbWx3ytSZHb%2FONOiMIK3JvwpUTzd0dXC4MFGmsHhKn%2FCbLUPSlaggUKMBEkFoSKE1kLTseLq9ZmK%2BzqzTAp0%2F2%2FWFHuMm%2Bv2JuKZFbCs6RjQADMLPU7FnMt5%2F0vKpqiyK8p3C2jJzeqOEI7BNWCivRbtTDRqJLZBjqkAcR%2FLdjJ3owi1XKTm5AQeq2MgIPbMxJ%2FiAZtDo4KSiKorwyC1d%2F1QMB%2FXW28UuaZ1J%2BBWLZnWRptXeGBQkLRbyN3bwP%2FTxfciC8z4cpIxki2FbQGLLMb0FSFqHtwtQ0l4Wa7%2BwQ%2FNI1sCFOUxcgXJCPUZIFmUFdIQyZeZPRjZ7xLAj8Kl38HuK0dXiWSJX9LouTx%2FFOkgP644YHvxboT0kLL9YRM&X-Amz-Signature=5f489ba65a71f1c1fbc5c6088917b0e81ca79183063f40db54ff5a8304b8ee9d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a443909952b77aae&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
