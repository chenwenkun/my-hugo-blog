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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YN35XLCV%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T144325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJGMEQCIGW7k8FilWtZByKnX6B%2Fz2Gfcng%2F2mebUrAbcA7rmxmCAiBMOzrjlfFNu8HUjtvjFqxKQptUkAudgfGLslR4YWufoir%2FAwgEEAAaDDYzNzQyMzE4MzgwNSIMY2mjOLIMdOn%2B4HnlKtwDuvhckxMJPMeFbqBiKtMt%2BLddaVnuFdZxZsuGAiAF4j4kPRYYq0zD%2FtcQD6sQN3wRgLep2jM%2BuM9Mhg4K2dtDFtOEE4VffAAAcRbBSmQqn8H0fwZh3WSOgpVK5bKatVdc4fIkG%2BIZ%2FCPkotmK7qbwT8rhyb1tiXAJ16eP8DGbT%2BNBkEQiwPFDSNwgm5chfseDnX1VWfSr9%2BHmndpZVANoX7F4aWuZvsFmq9bHMbzJRq%2BNQ8k7oq3dBMpPVQM1QnR3R1e5S1xdOu95DRefxfQr6M3%2F3D0hfdx9WQv%2ByG2EpeeAGIhsOYbiZDk5J1ZQetXQXac4y%2BvG%2B1vk0RjtjScLacez6zjGX1WfWvdTl5AhLIfsM71pa4ViJdxiCEcrAMPkB%2BXYLKFrN9AahVC4k%2Fo50DkRljg39eZHGlDjjmIjr0WPfiJ%2BsaINhXTO2X3ni9mnh8pU6Ep0%2Bw4DsbSO%2FbCzsRYD%2FMy3KfnFLCA80LjiqUdI5bbCDE%2BtfXXP%2F7a5Q96B7uRtQvQVQSD19rghHwTjA10L1j3ZdZrmol%2BG8RP%2BdLEYSi6QCU%2Bh24JMD3AZ44SOfYIaExKQQJ4R2WRA%2FlXYvLRxX0Sn3Qq6nMBYjl1ljXmCz03OwIk84rvu9S8w%2Bo2w2AY6pgEjouQ4F%2BNFTlQALjq9YI3t2u28jFUZIZjHdK%2BiTts%2FOgJnPpyAJ2SQlzngkXdMJlHYIPNPWJevFM0G4lXxh9Z%2BduBetNo94%2BjLDuw3Pae7MVPXQEQnBYaLbs5iL2j0kWq%2BGa0%2B5zuixDr3IuK%2F%2Bmz%2FLTLYeGC7TUJ6Lc2yXHVjdlXSQgg%2BTVHn4vJxcM%2Fx13kEhxXYyvVeIX3PWK2eE3IoPdqQG0iw&X-Amz-Signature=744dacb0732ba3dcbf5d40a0e1dd775b910e07fade77e60ed7687fcc3db989e2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YN35XLCV%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T144325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJGMEQCIGW7k8FilWtZByKnX6B%2Fz2Gfcng%2F2mebUrAbcA7rmxmCAiBMOzrjlfFNu8HUjtvjFqxKQptUkAudgfGLslR4YWufoir%2FAwgEEAAaDDYzNzQyMzE4MzgwNSIMY2mjOLIMdOn%2B4HnlKtwDuvhckxMJPMeFbqBiKtMt%2BLddaVnuFdZxZsuGAiAF4j4kPRYYq0zD%2FtcQD6sQN3wRgLep2jM%2BuM9Mhg4K2dtDFtOEE4VffAAAcRbBSmQqn8H0fwZh3WSOgpVK5bKatVdc4fIkG%2BIZ%2FCPkotmK7qbwT8rhyb1tiXAJ16eP8DGbT%2BNBkEQiwPFDSNwgm5chfseDnX1VWfSr9%2BHmndpZVANoX7F4aWuZvsFmq9bHMbzJRq%2BNQ8k7oq3dBMpPVQM1QnR3R1e5S1xdOu95DRefxfQr6M3%2F3D0hfdx9WQv%2ByG2EpeeAGIhsOYbiZDk5J1ZQetXQXac4y%2BvG%2B1vk0RjtjScLacez6zjGX1WfWvdTl5AhLIfsM71pa4ViJdxiCEcrAMPkB%2BXYLKFrN9AahVC4k%2Fo50DkRljg39eZHGlDjjmIjr0WPfiJ%2BsaINhXTO2X3ni9mnh8pU6Ep0%2Bw4DsbSO%2FbCzsRYD%2FMy3KfnFLCA80LjiqUdI5bbCDE%2BtfXXP%2F7a5Q96B7uRtQvQVQSD19rghHwTjA10L1j3ZdZrmol%2BG8RP%2BdLEYSi6QCU%2Bh24JMD3AZ44SOfYIaExKQQJ4R2WRA%2FlXYvLRxX0Sn3Qq6nMBYjl1ljXmCz03OwIk84rvu9S8w%2Bo2w2AY6pgEjouQ4F%2BNFTlQALjq9YI3t2u28jFUZIZjHdK%2BiTts%2FOgJnPpyAJ2SQlzngkXdMJlHYIPNPWJevFM0G4lXxh9Z%2BduBetNo94%2BjLDuw3Pae7MVPXQEQnBYaLbs5iL2j0kWq%2BGa0%2B5zuixDr3IuK%2F%2Bmz%2FLTLYeGC7TUJ6Lc2yXHVjdlXSQgg%2BTVHn4vJxcM%2Fx13kEhxXYyvVeIX3PWK2eE3IoPdqQG0iw&X-Amz-Signature=5986ca18adff5569ec1eef92d3d8f678939cf09403ca10d480d7295acb3f79c6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YN35XLCV%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T144325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJGMEQCIGW7k8FilWtZByKnX6B%2Fz2Gfcng%2F2mebUrAbcA7rmxmCAiBMOzrjlfFNu8HUjtvjFqxKQptUkAudgfGLslR4YWufoir%2FAwgEEAAaDDYzNzQyMzE4MzgwNSIMY2mjOLIMdOn%2B4HnlKtwDuvhckxMJPMeFbqBiKtMt%2BLddaVnuFdZxZsuGAiAF4j4kPRYYq0zD%2FtcQD6sQN3wRgLep2jM%2BuM9Mhg4K2dtDFtOEE4VffAAAcRbBSmQqn8H0fwZh3WSOgpVK5bKatVdc4fIkG%2BIZ%2FCPkotmK7qbwT8rhyb1tiXAJ16eP8DGbT%2BNBkEQiwPFDSNwgm5chfseDnX1VWfSr9%2BHmndpZVANoX7F4aWuZvsFmq9bHMbzJRq%2BNQ8k7oq3dBMpPVQM1QnR3R1e5S1xdOu95DRefxfQr6M3%2F3D0hfdx9WQv%2ByG2EpeeAGIhsOYbiZDk5J1ZQetXQXac4y%2BvG%2B1vk0RjtjScLacez6zjGX1WfWvdTl5AhLIfsM71pa4ViJdxiCEcrAMPkB%2BXYLKFrN9AahVC4k%2Fo50DkRljg39eZHGlDjjmIjr0WPfiJ%2BsaINhXTO2X3ni9mnh8pU6Ep0%2Bw4DsbSO%2FbCzsRYD%2FMy3KfnFLCA80LjiqUdI5bbCDE%2BtfXXP%2F7a5Q96B7uRtQvQVQSD19rghHwTjA10L1j3ZdZrmol%2BG8RP%2BdLEYSi6QCU%2Bh24JMD3AZ44SOfYIaExKQQJ4R2WRA%2FlXYvLRxX0Sn3Qq6nMBYjl1ljXmCz03OwIk84rvu9S8w%2Bo2w2AY6pgEjouQ4F%2BNFTlQALjq9YI3t2u28jFUZIZjHdK%2BiTts%2FOgJnPpyAJ2SQlzngkXdMJlHYIPNPWJevFM0G4lXxh9Z%2BduBetNo94%2BjLDuw3Pae7MVPXQEQnBYaLbs5iL2j0kWq%2BGa0%2B5zuixDr3IuK%2F%2Bmz%2FLTLYeGC7TUJ6Lc2yXHVjdlXSQgg%2BTVHn4vJxcM%2Fx13kEhxXYyvVeIX3PWK2eE3IoPdqQG0iw&X-Amz-Signature=e89ad328782854d4bf66ce64f717cff059fe8e075eb1c982f5897679238b62ff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YN35XLCV%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T144325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJGMEQCIGW7k8FilWtZByKnX6B%2Fz2Gfcng%2F2mebUrAbcA7rmxmCAiBMOzrjlfFNu8HUjtvjFqxKQptUkAudgfGLslR4YWufoir%2FAwgEEAAaDDYzNzQyMzE4MzgwNSIMY2mjOLIMdOn%2B4HnlKtwDuvhckxMJPMeFbqBiKtMt%2BLddaVnuFdZxZsuGAiAF4j4kPRYYq0zD%2FtcQD6sQN3wRgLep2jM%2BuM9Mhg4K2dtDFtOEE4VffAAAcRbBSmQqn8H0fwZh3WSOgpVK5bKatVdc4fIkG%2BIZ%2FCPkotmK7qbwT8rhyb1tiXAJ16eP8DGbT%2BNBkEQiwPFDSNwgm5chfseDnX1VWfSr9%2BHmndpZVANoX7F4aWuZvsFmq9bHMbzJRq%2BNQ8k7oq3dBMpPVQM1QnR3R1e5S1xdOu95DRefxfQr6M3%2F3D0hfdx9WQv%2ByG2EpeeAGIhsOYbiZDk5J1ZQetXQXac4y%2BvG%2B1vk0RjtjScLacez6zjGX1WfWvdTl5AhLIfsM71pa4ViJdxiCEcrAMPkB%2BXYLKFrN9AahVC4k%2Fo50DkRljg39eZHGlDjjmIjr0WPfiJ%2BsaINhXTO2X3ni9mnh8pU6Ep0%2Bw4DsbSO%2FbCzsRYD%2FMy3KfnFLCA80LjiqUdI5bbCDE%2BtfXXP%2F7a5Q96B7uRtQvQVQSD19rghHwTjA10L1j3ZdZrmol%2BG8RP%2BdLEYSi6QCU%2Bh24JMD3AZ44SOfYIaExKQQJ4R2WRA%2FlXYvLRxX0Sn3Qq6nMBYjl1ljXmCz03OwIk84rvu9S8w%2Bo2w2AY6pgEjouQ4F%2BNFTlQALjq9YI3t2u28jFUZIZjHdK%2BiTts%2FOgJnPpyAJ2SQlzngkXdMJlHYIPNPWJevFM0G4lXxh9Z%2BduBetNo94%2BjLDuw3Pae7MVPXQEQnBYaLbs5iL2j0kWq%2BGa0%2B5zuixDr3IuK%2F%2Bmz%2FLTLYeGC7TUJ6Lc2yXHVjdlXSQgg%2BTVHn4vJxcM%2Fx13kEhxXYyvVeIX3PWK2eE3IoPdqQG0iw&X-Amz-Signature=959ee4458f7178ad2e7c6dd390dd8e61ebc7fb9016f1ac8ae529fbaf83bf7226&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
