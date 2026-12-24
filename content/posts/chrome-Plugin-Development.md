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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S6POSC6U%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEq311meHB%2BASeYRmpDoLj4bqqJ2rTHK6TpBOGwJrM6vAiBAcPkA5CaFskbJJFW%2BgUg3emLbNov%2BrmossMdOiZFtRSqOBAhVEAAaDDYzNzQyMzE4MzgwNSIMACvEJLioC7729RwTKusDrkplyPqWGFdDuqSTvUG9HgG07DwmAHtzWOTcQPblrK%2FuAH1bHqc4cywo4YzBLZARQcYx5PJSe1rAMFWHnSm6aVTvY6%2FMARRKd6zfAogpsvECXO7NYtk1%2BlQNcrG2c3al30VPkAiFstmBPGZIqdO9kNThRyYxfHp5%2FNUe80B32N74sYPgFtX1G9cL7lL24NWP1LlCFwr0JOjt%2FhrwluNfwcSBV5CMopUVTrHlUdvqwHbCxMAc99nz4fkCb3yHNsS9ELx2IAsYQUGXo8WxUaafjpjN%2BF5Rqv4PcwtPadavtexON3s0oF9%2FyE%2Bpqwq0F88rk%2BBG2de0O9qslOmgemrvFGQslSCARyZVmY4m%2BwS20gJiN7jR7QjIyH7nBmfwJEKJUIPUJQ1d64WoRbWBw5QoyLRQj%2B0fZvJ%2BYX1UXyMuGqwVcLw2E2GqzDkaHm7Z6f8rjZgG0N%2F5YsXjl1I8ZmBC9Hs%2Be2jUATXGcDiZKoCOQR5eOq2lFhTqWTkhDdVcuaPdc%2Fvpzf%2FLvkPgQydKGL21Tj9a6K6HlZPwoJo53%2Fn%2FWPZ6%2BSsN%2F%2Bnt6k24yEsUkuyRkqCgEZFjLkSqh9W7O37wXWyRvnPiTVQusa4rVhR9YxwuHzj898I2oB54neNLglKBpcayoICsNnRdpmAw57Cy2QY6lwGXcf7iKzThwCGcJKuO%2FWrkGk2Td27sM%2BVW8Xik2E7QsiZtaFGUICZqhuCTFlvCa0CN%2FtybGmvG%2FCnYgmvlm8eno5I5Vb7D9vBI3SgivmqxpDRgOwwaF9LPraQ9YOgQ1jopOKv0FzSfDT8fU0KbZS4UZwS1%2BRfOW4aLDHGfhBNHelSG6ezvYiGupvFjHGKyzCFNC0ii%2FtM%2F&X-Amz-Signature=992743fff91a3948e83a71cc8a78cfd9233570ea8ac400b695f58ae8e08cdfc9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0934d0181ae83570&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S6POSC6U%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEq311meHB%2BASeYRmpDoLj4bqqJ2rTHK6TpBOGwJrM6vAiBAcPkA5CaFskbJJFW%2BgUg3emLbNov%2BrmossMdOiZFtRSqOBAhVEAAaDDYzNzQyMzE4MzgwNSIMACvEJLioC7729RwTKusDrkplyPqWGFdDuqSTvUG9HgG07DwmAHtzWOTcQPblrK%2FuAH1bHqc4cywo4YzBLZARQcYx5PJSe1rAMFWHnSm6aVTvY6%2FMARRKd6zfAogpsvECXO7NYtk1%2BlQNcrG2c3al30VPkAiFstmBPGZIqdO9kNThRyYxfHp5%2FNUe80B32N74sYPgFtX1G9cL7lL24NWP1LlCFwr0JOjt%2FhrwluNfwcSBV5CMopUVTrHlUdvqwHbCxMAc99nz4fkCb3yHNsS9ELx2IAsYQUGXo8WxUaafjpjN%2BF5Rqv4PcwtPadavtexON3s0oF9%2FyE%2Bpqwq0F88rk%2BBG2de0O9qslOmgemrvFGQslSCARyZVmY4m%2BwS20gJiN7jR7QjIyH7nBmfwJEKJUIPUJQ1d64WoRbWBw5QoyLRQj%2B0fZvJ%2BYX1UXyMuGqwVcLw2E2GqzDkaHm7Z6f8rjZgG0N%2F5YsXjl1I8ZmBC9Hs%2Be2jUATXGcDiZKoCOQR5eOq2lFhTqWTkhDdVcuaPdc%2Fvpzf%2FLvkPgQydKGL21Tj9a6K6HlZPwoJo53%2Fn%2FWPZ6%2BSsN%2F%2Bnt6k24yEsUkuyRkqCgEZFjLkSqh9W7O37wXWyRvnPiTVQusa4rVhR9YxwuHzj898I2oB54neNLglKBpcayoICsNnRdpmAw57Cy2QY6lwGXcf7iKzThwCGcJKuO%2FWrkGk2Td27sM%2BVW8Xik2E7QsiZtaFGUICZqhuCTFlvCa0CN%2FtybGmvG%2FCnYgmvlm8eno5I5Vb7D9vBI3SgivmqxpDRgOwwaF9LPraQ9YOgQ1jopOKv0FzSfDT8fU0KbZS4UZwS1%2BRfOW4aLDHGfhBNHelSG6ezvYiGupvFjHGKyzCFNC0ii%2FtM%2F&X-Amz-Signature=f728fb1bab3687ada3deb8c48e4291a2fbd6ed5de86f50c09af7ca780b9ac7f8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3677ead906b306f3&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S6POSC6U%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEq311meHB%2BASeYRmpDoLj4bqqJ2rTHK6TpBOGwJrM6vAiBAcPkA5CaFskbJJFW%2BgUg3emLbNov%2BrmossMdOiZFtRSqOBAhVEAAaDDYzNzQyMzE4MzgwNSIMACvEJLioC7729RwTKusDrkplyPqWGFdDuqSTvUG9HgG07DwmAHtzWOTcQPblrK%2FuAH1bHqc4cywo4YzBLZARQcYx5PJSe1rAMFWHnSm6aVTvY6%2FMARRKd6zfAogpsvECXO7NYtk1%2BlQNcrG2c3al30VPkAiFstmBPGZIqdO9kNThRyYxfHp5%2FNUe80B32N74sYPgFtX1G9cL7lL24NWP1LlCFwr0JOjt%2FhrwluNfwcSBV5CMopUVTrHlUdvqwHbCxMAc99nz4fkCb3yHNsS9ELx2IAsYQUGXo8WxUaafjpjN%2BF5Rqv4PcwtPadavtexON3s0oF9%2FyE%2Bpqwq0F88rk%2BBG2de0O9qslOmgemrvFGQslSCARyZVmY4m%2BwS20gJiN7jR7QjIyH7nBmfwJEKJUIPUJQ1d64WoRbWBw5QoyLRQj%2B0fZvJ%2BYX1UXyMuGqwVcLw2E2GqzDkaHm7Z6f8rjZgG0N%2F5YsXjl1I8ZmBC9Hs%2Be2jUATXGcDiZKoCOQR5eOq2lFhTqWTkhDdVcuaPdc%2Fvpzf%2FLvkPgQydKGL21Tj9a6K6HlZPwoJo53%2Fn%2FWPZ6%2BSsN%2F%2Bnt6k24yEsUkuyRkqCgEZFjLkSqh9W7O37wXWyRvnPiTVQusa4rVhR9YxwuHzj898I2oB54neNLglKBpcayoICsNnRdpmAw57Cy2QY6lwGXcf7iKzThwCGcJKuO%2FWrkGk2Td27sM%2BVW8Xik2E7QsiZtaFGUICZqhuCTFlvCa0CN%2FtybGmvG%2FCnYgmvlm8eno5I5Vb7D9vBI3SgivmqxpDRgOwwaF9LPraQ9YOgQ1jopOKv0FzSfDT8fU0KbZS4UZwS1%2BRfOW4aLDHGfhBNHelSG6ezvYiGupvFjHGKyzCFNC0ii%2FtM%2F&X-Amz-Signature=06e76adbf057c6af422a3d14f3f4ec5f6409c7316c3164080a305e03cbb41ff4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=69262b82b5a7e02e&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S6POSC6U%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040112Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEq311meHB%2BASeYRmpDoLj4bqqJ2rTHK6TpBOGwJrM6vAiBAcPkA5CaFskbJJFW%2BgUg3emLbNov%2BrmossMdOiZFtRSqOBAhVEAAaDDYzNzQyMzE4MzgwNSIMACvEJLioC7729RwTKusDrkplyPqWGFdDuqSTvUG9HgG07DwmAHtzWOTcQPblrK%2FuAH1bHqc4cywo4YzBLZARQcYx5PJSe1rAMFWHnSm6aVTvY6%2FMARRKd6zfAogpsvECXO7NYtk1%2BlQNcrG2c3al30VPkAiFstmBPGZIqdO9kNThRyYxfHp5%2FNUe80B32N74sYPgFtX1G9cL7lL24NWP1LlCFwr0JOjt%2FhrwluNfwcSBV5CMopUVTrHlUdvqwHbCxMAc99nz4fkCb3yHNsS9ELx2IAsYQUGXo8WxUaafjpjN%2BF5Rqv4PcwtPadavtexON3s0oF9%2FyE%2Bpqwq0F88rk%2BBG2de0O9qslOmgemrvFGQslSCARyZVmY4m%2BwS20gJiN7jR7QjIyH7nBmfwJEKJUIPUJQ1d64WoRbWBw5QoyLRQj%2B0fZvJ%2BYX1UXyMuGqwVcLw2E2GqzDkaHm7Z6f8rjZgG0N%2F5YsXjl1I8ZmBC9Hs%2Be2jUATXGcDiZKoCOQR5eOq2lFhTqWTkhDdVcuaPdc%2Fvpzf%2FLvkPgQydKGL21Tj9a6K6HlZPwoJo53%2Fn%2FWPZ6%2BSsN%2F%2Bnt6k24yEsUkuyRkqCgEZFjLkSqh9W7O37wXWyRvnPiTVQusa4rVhR9YxwuHzj898I2oB54neNLglKBpcayoICsNnRdpmAw57Cy2QY6lwGXcf7iKzThwCGcJKuO%2FWrkGk2Td27sM%2BVW8Xik2E7QsiZtaFGUICZqhuCTFlvCa0CN%2FtybGmvG%2FCnYgmvlm8eno5I5Vb7D9vBI3SgivmqxpDRgOwwaF9LPraQ9YOgQ1jopOKv0FzSfDT8fU0KbZS4UZwS1%2BRfOW4aLDHGfhBNHelSG6ezvYiGupvFjHGKyzCFNC0ii%2FtM%2F&X-Amz-Signature=c91573ec6718cd0f490cc7553f03b0b5dfadd6529a0c7e1a0b12f540897373b4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=66ff20d7df3057fe&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
