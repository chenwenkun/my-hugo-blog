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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SFLIGI2R%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T124629Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGkaCXVzLXdlc3QtMiJHMEUCIFJ1fvCVm4zhZPTnDO0S5sZ0PARP5qy66a%2FA0IAIeBAiAiEApAjCEicpmBIW5mgwZWnmRY6aE%2Fq1s6GohkbXdceOfc4qjgQIMhAAGgw2Mzc0MjMxODM4MDUiDINv7wXHTONMXBxpUirrA2xBLDaqy3goQI7nQRw4hvo5urrPBSRU%2B8lWIXm7TJyGKhzfyKVQo0yGoSj2ZviQMaQ%2FnWLU%2BXwrf%2BYkPm4qERzzPvczpFQtl9S6oVT8bc02DLq05p2uyNIr91sh8omtCmqHtPZlM5k8h86mdUrdXK%2F%2BGMjx522PzhiBa2jnjcICVKd8PWkaJg2yOAVioxem9IqJMVQSU8uHZ3GM0mG11xOguZSW5ezRRLMfliWX%2FG3KvPiNuzfTgIHFtbJYs%2BvX%2B5SapcrmRoBgCMZEsrY66j6whxGoAmfKCYoTZPjKNvilSwKXAF7WbHPFB7Ey1j00gRF5vhLySNA%2FUDn73afuO%2FoGY%2By4qwCH9Ht3yfQR%2FxG5gGWp4qVWnb68gtMVf%2FatCH00NzJ%2BJerXnybN9MqrQeQfwuNosmW0OKVQnZDX6Z5pwnramOZiGqNV6C5jE3pSfODdyVZKl%2B9aqPhipT%2BiqbrA1ENG5Vq9jZZ0xw%2BEXXO%2FYz4zvF0FR70t8SviKQ4Vz7Wb8tfFRAuEdAM2XPzuqMazAyUA54j%2F57s8f94ZCn462FX0YBQBVjIy2P5f9lIJIVRF4WN7oHCay6%2FuDIYVDgwO2sWN%2F5gmwwvnrj3mTvJRB70mrUztOX25U0dMJR0De%2Bv%2FRJjjdT5lFr%2BvMOL94tkGOpYBxewI4OpAC%2BPRJxWRNEY%2F3U%2BqT%2BJ6B0IpOs0y7REd7m3tKfq%2BbxfZjEukM49eIZkKXjKIqV%2BzWea%2FaGQvtDiMK5TmGVfLnlFTtJNv4gFLajGWfSpriYE%2BdvPRDeucJmv1ix0qYtNz9weyC3eFzjgHMr6OMQ8FjoBCR10me%2FIz5DFH4%2FaHOVPpOxt7jaRiUfBjzgWolNsL&X-Amz-Signature=b4203a5fdb0baf7765d52fe1b22d0e34a22553daa88c623abe172263016ee203&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=48f2e07fc399affe&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SFLIGI2R%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T124629Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGkaCXVzLXdlc3QtMiJHMEUCIFJ1fvCVm4zhZPTnDO0S5sZ0PARP5qy66a%2FA0IAIeBAiAiEApAjCEicpmBIW5mgwZWnmRY6aE%2Fq1s6GohkbXdceOfc4qjgQIMhAAGgw2Mzc0MjMxODM4MDUiDINv7wXHTONMXBxpUirrA2xBLDaqy3goQI7nQRw4hvo5urrPBSRU%2B8lWIXm7TJyGKhzfyKVQo0yGoSj2ZviQMaQ%2FnWLU%2BXwrf%2BYkPm4qERzzPvczpFQtl9S6oVT8bc02DLq05p2uyNIr91sh8omtCmqHtPZlM5k8h86mdUrdXK%2F%2BGMjx522PzhiBa2jnjcICVKd8PWkaJg2yOAVioxem9IqJMVQSU8uHZ3GM0mG11xOguZSW5ezRRLMfliWX%2FG3KvPiNuzfTgIHFtbJYs%2BvX%2B5SapcrmRoBgCMZEsrY66j6whxGoAmfKCYoTZPjKNvilSwKXAF7WbHPFB7Ey1j00gRF5vhLySNA%2FUDn73afuO%2FoGY%2By4qwCH9Ht3yfQR%2FxG5gGWp4qVWnb68gtMVf%2FatCH00NzJ%2BJerXnybN9MqrQeQfwuNosmW0OKVQnZDX6Z5pwnramOZiGqNV6C5jE3pSfODdyVZKl%2B9aqPhipT%2BiqbrA1ENG5Vq9jZZ0xw%2BEXXO%2FYz4zvF0FR70t8SviKQ4Vz7Wb8tfFRAuEdAM2XPzuqMazAyUA54j%2F57s8f94ZCn462FX0YBQBVjIy2P5f9lIJIVRF4WN7oHCay6%2FuDIYVDgwO2sWN%2F5gmwwvnrj3mTvJRB70mrUztOX25U0dMJR0De%2Bv%2FRJjjdT5lFr%2BvMOL94tkGOpYBxewI4OpAC%2BPRJxWRNEY%2F3U%2BqT%2BJ6B0IpOs0y7REd7m3tKfq%2BbxfZjEukM49eIZkKXjKIqV%2BzWea%2FaGQvtDiMK5TmGVfLnlFTtJNv4gFLajGWfSpriYE%2BdvPRDeucJmv1ix0qYtNz9weyC3eFzjgHMr6OMQ8FjoBCR10me%2FIz5DFH4%2FaHOVPpOxt7jaRiUfBjzgWolNsL&X-Amz-Signature=3d5fe687460b0676c5a03ed3e27f25a4c45b4dd373df58b49631eaef265d4c40&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bbddcdb9dc5641eb&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SFLIGI2R%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T124629Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGkaCXVzLXdlc3QtMiJHMEUCIFJ1fvCVm4zhZPTnDO0S5sZ0PARP5qy66a%2FA0IAIeBAiAiEApAjCEicpmBIW5mgwZWnmRY6aE%2Fq1s6GohkbXdceOfc4qjgQIMhAAGgw2Mzc0MjMxODM4MDUiDINv7wXHTONMXBxpUirrA2xBLDaqy3goQI7nQRw4hvo5urrPBSRU%2B8lWIXm7TJyGKhzfyKVQo0yGoSj2ZviQMaQ%2FnWLU%2BXwrf%2BYkPm4qERzzPvczpFQtl9S6oVT8bc02DLq05p2uyNIr91sh8omtCmqHtPZlM5k8h86mdUrdXK%2F%2BGMjx522PzhiBa2jnjcICVKd8PWkaJg2yOAVioxem9IqJMVQSU8uHZ3GM0mG11xOguZSW5ezRRLMfliWX%2FG3KvPiNuzfTgIHFtbJYs%2BvX%2B5SapcrmRoBgCMZEsrY66j6whxGoAmfKCYoTZPjKNvilSwKXAF7WbHPFB7Ey1j00gRF5vhLySNA%2FUDn73afuO%2FoGY%2By4qwCH9Ht3yfQR%2FxG5gGWp4qVWnb68gtMVf%2FatCH00NzJ%2BJerXnybN9MqrQeQfwuNosmW0OKVQnZDX6Z5pwnramOZiGqNV6C5jE3pSfODdyVZKl%2B9aqPhipT%2BiqbrA1ENG5Vq9jZZ0xw%2BEXXO%2FYz4zvF0FR70t8SviKQ4Vz7Wb8tfFRAuEdAM2XPzuqMazAyUA54j%2F57s8f94ZCn462FX0YBQBVjIy2P5f9lIJIVRF4WN7oHCay6%2FuDIYVDgwO2sWN%2F5gmwwvnrj3mTvJRB70mrUztOX25U0dMJR0De%2Bv%2FRJjjdT5lFr%2BvMOL94tkGOpYBxewI4OpAC%2BPRJxWRNEY%2F3U%2BqT%2BJ6B0IpOs0y7REd7m3tKfq%2BbxfZjEukM49eIZkKXjKIqV%2BzWea%2FaGQvtDiMK5TmGVfLnlFTtJNv4gFLajGWfSpriYE%2BdvPRDeucJmv1ix0qYtNz9weyC3eFzjgHMr6OMQ8FjoBCR10me%2FIz5DFH4%2FaHOVPpOxt7jaRiUfBjzgWolNsL&X-Amz-Signature=83be385cb0b9704f43aeabf3a22f632913c11bbc5752badd06522f5f730444ef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3017be1d8763118d&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SFLIGI2R%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T124629Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGkaCXVzLXdlc3QtMiJHMEUCIFJ1fvCVm4zhZPTnDO0S5sZ0PARP5qy66a%2FA0IAIeBAiAiEApAjCEicpmBIW5mgwZWnmRY6aE%2Fq1s6GohkbXdceOfc4qjgQIMhAAGgw2Mzc0MjMxODM4MDUiDINv7wXHTONMXBxpUirrA2xBLDaqy3goQI7nQRw4hvo5urrPBSRU%2B8lWIXm7TJyGKhzfyKVQo0yGoSj2ZviQMaQ%2FnWLU%2BXwrf%2BYkPm4qERzzPvczpFQtl9S6oVT8bc02DLq05p2uyNIr91sh8omtCmqHtPZlM5k8h86mdUrdXK%2F%2BGMjx522PzhiBa2jnjcICVKd8PWkaJg2yOAVioxem9IqJMVQSU8uHZ3GM0mG11xOguZSW5ezRRLMfliWX%2FG3KvPiNuzfTgIHFtbJYs%2BvX%2B5SapcrmRoBgCMZEsrY66j6whxGoAmfKCYoTZPjKNvilSwKXAF7WbHPFB7Ey1j00gRF5vhLySNA%2FUDn73afuO%2FoGY%2By4qwCH9Ht3yfQR%2FxG5gGWp4qVWnb68gtMVf%2FatCH00NzJ%2BJerXnybN9MqrQeQfwuNosmW0OKVQnZDX6Z5pwnramOZiGqNV6C5jE3pSfODdyVZKl%2B9aqPhipT%2BiqbrA1ENG5Vq9jZZ0xw%2BEXXO%2FYz4zvF0FR70t8SviKQ4Vz7Wb8tfFRAuEdAM2XPzuqMazAyUA54j%2F57s8f94ZCn462FX0YBQBVjIy2P5f9lIJIVRF4WN7oHCay6%2FuDIYVDgwO2sWN%2F5gmwwvnrj3mTvJRB70mrUztOX25U0dMJR0De%2Bv%2FRJjjdT5lFr%2BvMOL94tkGOpYBxewI4OpAC%2BPRJxWRNEY%2F3U%2BqT%2BJ6B0IpOs0y7REd7m3tKfq%2BbxfZjEukM49eIZkKXjKIqV%2BzWea%2FaGQvtDiMK5TmGVfLnlFTtJNv4gFLajGWfSpriYE%2BdvPRDeucJmv1ix0qYtNz9weyC3eFzjgHMr6OMQ8FjoBCR10me%2FIz5DFH4%2FaHOVPpOxt7jaRiUfBjzgWolNsL&X-Amz-Signature=040e8e19e3adc648994bb6f0be0e5dda554cb7193cf79a0801f7aa1c14b69954&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=108f9d2b42d2973d&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
