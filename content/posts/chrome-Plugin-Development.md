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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662QLFFWLP%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T145125Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIB%2B5qribw4QU30Tf5%2BYDjwdxA2zf7l2bQbnKfwsxXKz1AiEA8evjAdwraN08IvPkWkBfBFegyc8BWanbdqkXJzrQYgsqiAQIrP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDINIQfYbJEjhyApQvCrcA2s9obrUs6xhxKJQyw4GSZLM37SMFgBudl3HWxAZrBaOu28FeRWgi4fsDK8kvRCKysBKPoozJm5hqeMrtQQfuEsla4u5AIT8XiG7cJhxvjI7VQjjvGz40%2Bed%2FBBrc%2FLvWrdIL5w230kSeqNqLo1q5bAm7OKK49YGy1Ru4ZZtCLKIk6FavEEpQ0%2F5FlfYmiwg9uQsUsF8TgJoTvbYA5ZkxoybT%2FGvUEbLGMOPU54mHBP9OdLXskSH%2FJm3YkFwwUSXIVOb5iRFBPTtpJ3%2F5x6MoQzBLVpGzfbwO60snPY4A0m9MbenOhFGOf1SqBBp%2FQzBbn1hchn2exkwq9yLhpoKKavG7kqMCMTjawf%2FLt5hgJdV%2F6M%2BIh1Z2423S%2FWYsAkauMccrI%2BSTt8Sz7n0bPyb3D2lI0V%2FWFE0OtBeCPrVn3I0M%2FPsHFdhGXMR5ws8%2BJF50WnkluEZpbLJun3QYaFd%2Bzm8DaxtE5acGul9qu6wz%2FRmel1dML1sB65tDWmiaKAFDdE1sV%2BpO%2BYfgE%2FewbzAhXtGpEWK5HTAhZ%2FxgGyHCE8WebcYUNYBtR0STbxqIdhmMcBba1prCYjxFiSqh%2FjdSD1adJYhNnxVIVJMgrk6vajyZljGKjB9NZimLPpdMKSh1dgGOqUBHr%2FMIvLCxigqJrfCmnsm43z2ELvIjbakUmglL89hANILYAO925%2FtjwKLblIp8YUZ%2FYDQvrznBB1kuq%2BHgtu18twfOGq%2BanQc9q2286t%2FsYTnRX7NiGt4ltM88niCQqSYnfB78TwD%2FHbQ47Tl5KBiHN6TBao1u2bh%2FCq3eJtQIw38dn1T%2Fy1OjtUwwyqAcXIuhVEiymRIUekXUPpDWTuJlnXx6kPt&X-Amz-Signature=7127b4b2009bf0f109b18761113f0eb3dfa9f645379ab7ab3be86e9f75599459&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662QLFFWLP%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T145125Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIB%2B5qribw4QU30Tf5%2BYDjwdxA2zf7l2bQbnKfwsxXKz1AiEA8evjAdwraN08IvPkWkBfBFegyc8BWanbdqkXJzrQYgsqiAQIrP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDINIQfYbJEjhyApQvCrcA2s9obrUs6xhxKJQyw4GSZLM37SMFgBudl3HWxAZrBaOu28FeRWgi4fsDK8kvRCKysBKPoozJm5hqeMrtQQfuEsla4u5AIT8XiG7cJhxvjI7VQjjvGz40%2Bed%2FBBrc%2FLvWrdIL5w230kSeqNqLo1q5bAm7OKK49YGy1Ru4ZZtCLKIk6FavEEpQ0%2F5FlfYmiwg9uQsUsF8TgJoTvbYA5ZkxoybT%2FGvUEbLGMOPU54mHBP9OdLXskSH%2FJm3YkFwwUSXIVOb5iRFBPTtpJ3%2F5x6MoQzBLVpGzfbwO60snPY4A0m9MbenOhFGOf1SqBBp%2FQzBbn1hchn2exkwq9yLhpoKKavG7kqMCMTjawf%2FLt5hgJdV%2F6M%2BIh1Z2423S%2FWYsAkauMccrI%2BSTt8Sz7n0bPyb3D2lI0V%2FWFE0OtBeCPrVn3I0M%2FPsHFdhGXMR5ws8%2BJF50WnkluEZpbLJun3QYaFd%2Bzm8DaxtE5acGul9qu6wz%2FRmel1dML1sB65tDWmiaKAFDdE1sV%2BpO%2BYfgE%2FewbzAhXtGpEWK5HTAhZ%2FxgGyHCE8WebcYUNYBtR0STbxqIdhmMcBba1prCYjxFiSqh%2FjdSD1adJYhNnxVIVJMgrk6vajyZljGKjB9NZimLPpdMKSh1dgGOqUBHr%2FMIvLCxigqJrfCmnsm43z2ELvIjbakUmglL89hANILYAO925%2FtjwKLblIp8YUZ%2FYDQvrznBB1kuq%2BHgtu18twfOGq%2BanQc9q2286t%2FsYTnRX7NiGt4ltM88niCQqSYnfB78TwD%2FHbQ47Tl5KBiHN6TBao1u2bh%2FCq3eJtQIw38dn1T%2Fy1OjtUwwyqAcXIuhVEiymRIUekXUPpDWTuJlnXx6kPt&X-Amz-Signature=5aa9b586513cd885e742684270a32ea1c0c1db1ea98aff05b8e91ab73889c593&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662QLFFWLP%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T145125Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIB%2B5qribw4QU30Tf5%2BYDjwdxA2zf7l2bQbnKfwsxXKz1AiEA8evjAdwraN08IvPkWkBfBFegyc8BWanbdqkXJzrQYgsqiAQIrP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDINIQfYbJEjhyApQvCrcA2s9obrUs6xhxKJQyw4GSZLM37SMFgBudl3HWxAZrBaOu28FeRWgi4fsDK8kvRCKysBKPoozJm5hqeMrtQQfuEsla4u5AIT8XiG7cJhxvjI7VQjjvGz40%2Bed%2FBBrc%2FLvWrdIL5w230kSeqNqLo1q5bAm7OKK49YGy1Ru4ZZtCLKIk6FavEEpQ0%2F5FlfYmiwg9uQsUsF8TgJoTvbYA5ZkxoybT%2FGvUEbLGMOPU54mHBP9OdLXskSH%2FJm3YkFwwUSXIVOb5iRFBPTtpJ3%2F5x6MoQzBLVpGzfbwO60snPY4A0m9MbenOhFGOf1SqBBp%2FQzBbn1hchn2exkwq9yLhpoKKavG7kqMCMTjawf%2FLt5hgJdV%2F6M%2BIh1Z2423S%2FWYsAkauMccrI%2BSTt8Sz7n0bPyb3D2lI0V%2FWFE0OtBeCPrVn3I0M%2FPsHFdhGXMR5ws8%2BJF50WnkluEZpbLJun3QYaFd%2Bzm8DaxtE5acGul9qu6wz%2FRmel1dML1sB65tDWmiaKAFDdE1sV%2BpO%2BYfgE%2FewbzAhXtGpEWK5HTAhZ%2FxgGyHCE8WebcYUNYBtR0STbxqIdhmMcBba1prCYjxFiSqh%2FjdSD1adJYhNnxVIVJMgrk6vajyZljGKjB9NZimLPpdMKSh1dgGOqUBHr%2FMIvLCxigqJrfCmnsm43z2ELvIjbakUmglL89hANILYAO925%2FtjwKLblIp8YUZ%2FYDQvrznBB1kuq%2BHgtu18twfOGq%2BanQc9q2286t%2FsYTnRX7NiGt4ltM88niCQqSYnfB78TwD%2FHbQ47Tl5KBiHN6TBao1u2bh%2FCq3eJtQIw38dn1T%2Fy1OjtUwwyqAcXIuhVEiymRIUekXUPpDWTuJlnXx6kPt&X-Amz-Signature=8b01aed19320396370f4858234ffb072c07e9a4a441dd8a8e9be2077512fdda0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662QLFFWLP%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T145125Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIB%2B5qribw4QU30Tf5%2BYDjwdxA2zf7l2bQbnKfwsxXKz1AiEA8evjAdwraN08IvPkWkBfBFegyc8BWanbdqkXJzrQYgsqiAQIrP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDINIQfYbJEjhyApQvCrcA2s9obrUs6xhxKJQyw4GSZLM37SMFgBudl3HWxAZrBaOu28FeRWgi4fsDK8kvRCKysBKPoozJm5hqeMrtQQfuEsla4u5AIT8XiG7cJhxvjI7VQjjvGz40%2Bed%2FBBrc%2FLvWrdIL5w230kSeqNqLo1q5bAm7OKK49YGy1Ru4ZZtCLKIk6FavEEpQ0%2F5FlfYmiwg9uQsUsF8TgJoTvbYA5ZkxoybT%2FGvUEbLGMOPU54mHBP9OdLXskSH%2FJm3YkFwwUSXIVOb5iRFBPTtpJ3%2F5x6MoQzBLVpGzfbwO60snPY4A0m9MbenOhFGOf1SqBBp%2FQzBbn1hchn2exkwq9yLhpoKKavG7kqMCMTjawf%2FLt5hgJdV%2F6M%2BIh1Z2423S%2FWYsAkauMccrI%2BSTt8Sz7n0bPyb3D2lI0V%2FWFE0OtBeCPrVn3I0M%2FPsHFdhGXMR5ws8%2BJF50WnkluEZpbLJun3QYaFd%2Bzm8DaxtE5acGul9qu6wz%2FRmel1dML1sB65tDWmiaKAFDdE1sV%2BpO%2BYfgE%2FewbzAhXtGpEWK5HTAhZ%2FxgGyHCE8WebcYUNYBtR0STbxqIdhmMcBba1prCYjxFiSqh%2FjdSD1adJYhNnxVIVJMgrk6vajyZljGKjB9NZimLPpdMKSh1dgGOqUBHr%2FMIvLCxigqJrfCmnsm43z2ELvIjbakUmglL89hANILYAO925%2FtjwKLblIp8YUZ%2FYDQvrznBB1kuq%2BHgtu18twfOGq%2BanQc9q2286t%2FsYTnRX7NiGt4ltM88niCQqSYnfB78TwD%2FHbQ47Tl5KBiHN6TBao1u2bh%2FCq3eJtQIw38dn1T%2Fy1OjtUwwyqAcXIuhVEiymRIUekXUPpDWTuJlnXx6kPt&X-Amz-Signature=c294c9627b2fba8615dc3a86ac42612e050227ab2fd60eefc2125d4510a6b421&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
