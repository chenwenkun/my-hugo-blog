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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667LBH5RBF%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T233534Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG2YbtdYbiaLXsVwivClK%2B2aNoSQKLUJYSDUVA3WwcQJAiEAn3lgVrJOMjSNd6%2FA6x6Ka8Qe3CyJ1rtLCH%2B%2F3buNaKYqiAQIoP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG1%2Bcv4WtKgAZxQbhCrcAyX9CUE1VHGqT4cx8A3vf2XgmeKGu3MDDgbH0a%2BRfvBYDtST6uPwdlDH5MiBEunXW%2BArSrrTelvmdu7z2%2B3VGc%2FEi4VnvUxAHXO6pAe%2FHkGn0s4%2F5wbx7idXhUXRjwQYWTdrIU%2Fq9EesDIymDN351Nf6F%2FepT38ceX44l7HOB6k0Pbip6Wxz00CiJ2Pq4kqkXs73Lcwc%2FIqz%2F3U18nPLTRnwyuwrGwFfj0nApP22G4KU3gTRafKowCXz2f1Jg4WPumkE5aLsTO2Lo5aEib%2FMsHu1RJv9%2FF42ocSMp6Lk7XFWpa%2FxLO752AKxOcmleqDblWyaB2LJAX5k1qylKZyA1dFpfzWxqWFonFee9A1Y5H%2FtHeHFd3ncgsiozt7HR3e612L4SfoxjCq%2BrB7PSDcqB2E7xQlXrZ8w27h9ea7q4eYbyE8tu5NO9lixC%2BIZzpFXiE8GjxOeCJs0g16N4aie4Vz%2FSrUZt3bK4M2T7VgI4ouNmfzkAhxiguT%2BLlklt%2FeqYQaeSzExDVu7wep9%2FYq0hN4%2FjszY7H8lS0w6fwpmIsz26mvm0CtMIPFaQfDVomySs8AvvDbSW88IqsxsFYh7Tm9VLXR9e2I7cW%2FsNb18nRNNZcWLpnCCtP76xjvsML%2B%2B0tgGOqUBXsq1ZYS%2Fl2ir8cGZ9698OrNEDDEm%2BZ7q1lj4fjoKuADEWezAZtCS8PmB7KqPG3FItubo1Be%2FJdkputBBmze9ks8ruE%2BUxHpiAyW%2F9HsVLpUrJ6seSesjD9Kn2QwK%2BoIM1LoqYfIP0XqGib6Y26dyO%2FX4z%2FCmNbBQ5%2BLKanXbDAQXgqQiirX70Bg15rSIrN%2B%2BMifL3EaiwS1RImwxeChQSqFMKYyx&X-Amz-Signature=1b16ba55636bca2c9444a9ea84c95610a852199c6a9b0943094aecf75f0fe6fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667LBH5RBF%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T233534Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG2YbtdYbiaLXsVwivClK%2B2aNoSQKLUJYSDUVA3WwcQJAiEAn3lgVrJOMjSNd6%2FA6x6Ka8Qe3CyJ1rtLCH%2B%2F3buNaKYqiAQIoP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG1%2Bcv4WtKgAZxQbhCrcAyX9CUE1VHGqT4cx8A3vf2XgmeKGu3MDDgbH0a%2BRfvBYDtST6uPwdlDH5MiBEunXW%2BArSrrTelvmdu7z2%2B3VGc%2FEi4VnvUxAHXO6pAe%2FHkGn0s4%2F5wbx7idXhUXRjwQYWTdrIU%2Fq9EesDIymDN351Nf6F%2FepT38ceX44l7HOB6k0Pbip6Wxz00CiJ2Pq4kqkXs73Lcwc%2FIqz%2F3U18nPLTRnwyuwrGwFfj0nApP22G4KU3gTRafKowCXz2f1Jg4WPumkE5aLsTO2Lo5aEib%2FMsHu1RJv9%2FF42ocSMp6Lk7XFWpa%2FxLO752AKxOcmleqDblWyaB2LJAX5k1qylKZyA1dFpfzWxqWFonFee9A1Y5H%2FtHeHFd3ncgsiozt7HR3e612L4SfoxjCq%2BrB7PSDcqB2E7xQlXrZ8w27h9ea7q4eYbyE8tu5NO9lixC%2BIZzpFXiE8GjxOeCJs0g16N4aie4Vz%2FSrUZt3bK4M2T7VgI4ouNmfzkAhxiguT%2BLlklt%2FeqYQaeSzExDVu7wep9%2FYq0hN4%2FjszY7H8lS0w6fwpmIsz26mvm0CtMIPFaQfDVomySs8AvvDbSW88IqsxsFYh7Tm9VLXR9e2I7cW%2FsNb18nRNNZcWLpnCCtP76xjvsML%2B%2B0tgGOqUBXsq1ZYS%2Fl2ir8cGZ9698OrNEDDEm%2BZ7q1lj4fjoKuADEWezAZtCS8PmB7KqPG3FItubo1Be%2FJdkputBBmze9ks8ruE%2BUxHpiAyW%2F9HsVLpUrJ6seSesjD9Kn2QwK%2BoIM1LoqYfIP0XqGib6Y26dyO%2FX4z%2FCmNbBQ5%2BLKanXbDAQXgqQiirX70Bg15rSIrN%2B%2BMifL3EaiwS1RImwxeChQSqFMKYyx&X-Amz-Signature=be1ade4d6fcbe1b14d2a07a4b3af337ecb084d195b86a42be37543527ca745cf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667LBH5RBF%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T233534Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG2YbtdYbiaLXsVwivClK%2B2aNoSQKLUJYSDUVA3WwcQJAiEAn3lgVrJOMjSNd6%2FA6x6Ka8Qe3CyJ1rtLCH%2B%2F3buNaKYqiAQIoP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG1%2Bcv4WtKgAZxQbhCrcAyX9CUE1VHGqT4cx8A3vf2XgmeKGu3MDDgbH0a%2BRfvBYDtST6uPwdlDH5MiBEunXW%2BArSrrTelvmdu7z2%2B3VGc%2FEi4VnvUxAHXO6pAe%2FHkGn0s4%2F5wbx7idXhUXRjwQYWTdrIU%2Fq9EesDIymDN351Nf6F%2FepT38ceX44l7HOB6k0Pbip6Wxz00CiJ2Pq4kqkXs73Lcwc%2FIqz%2F3U18nPLTRnwyuwrGwFfj0nApP22G4KU3gTRafKowCXz2f1Jg4WPumkE5aLsTO2Lo5aEib%2FMsHu1RJv9%2FF42ocSMp6Lk7XFWpa%2FxLO752AKxOcmleqDblWyaB2LJAX5k1qylKZyA1dFpfzWxqWFonFee9A1Y5H%2FtHeHFd3ncgsiozt7HR3e612L4SfoxjCq%2BrB7PSDcqB2E7xQlXrZ8w27h9ea7q4eYbyE8tu5NO9lixC%2BIZzpFXiE8GjxOeCJs0g16N4aie4Vz%2FSrUZt3bK4M2T7VgI4ouNmfzkAhxiguT%2BLlklt%2FeqYQaeSzExDVu7wep9%2FYq0hN4%2FjszY7H8lS0w6fwpmIsz26mvm0CtMIPFaQfDVomySs8AvvDbSW88IqsxsFYh7Tm9VLXR9e2I7cW%2FsNb18nRNNZcWLpnCCtP76xjvsML%2B%2B0tgGOqUBXsq1ZYS%2Fl2ir8cGZ9698OrNEDDEm%2BZ7q1lj4fjoKuADEWezAZtCS8PmB7KqPG3FItubo1Be%2FJdkputBBmze9ks8ruE%2BUxHpiAyW%2F9HsVLpUrJ6seSesjD9Kn2QwK%2BoIM1LoqYfIP0XqGib6Y26dyO%2FX4z%2FCmNbBQ5%2BLKanXbDAQXgqQiirX70Bg15rSIrN%2B%2BMifL3EaiwS1RImwxeChQSqFMKYyx&X-Amz-Signature=37ed5c4a13ed349c2278d07efa7e4d44051e0715626c14230bdc6344da7f0e77&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667LBH5RBF%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T233534Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIG2YbtdYbiaLXsVwivClK%2B2aNoSQKLUJYSDUVA3WwcQJAiEAn3lgVrJOMjSNd6%2FA6x6Ka8Qe3CyJ1rtLCH%2B%2F3buNaKYqiAQIoP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDG1%2Bcv4WtKgAZxQbhCrcAyX9CUE1VHGqT4cx8A3vf2XgmeKGu3MDDgbH0a%2BRfvBYDtST6uPwdlDH5MiBEunXW%2BArSrrTelvmdu7z2%2B3VGc%2FEi4VnvUxAHXO6pAe%2FHkGn0s4%2F5wbx7idXhUXRjwQYWTdrIU%2Fq9EesDIymDN351Nf6F%2FepT38ceX44l7HOB6k0Pbip6Wxz00CiJ2Pq4kqkXs73Lcwc%2FIqz%2F3U18nPLTRnwyuwrGwFfj0nApP22G4KU3gTRafKowCXz2f1Jg4WPumkE5aLsTO2Lo5aEib%2FMsHu1RJv9%2FF42ocSMp6Lk7XFWpa%2FxLO752AKxOcmleqDblWyaB2LJAX5k1qylKZyA1dFpfzWxqWFonFee9A1Y5H%2FtHeHFd3ncgsiozt7HR3e612L4SfoxjCq%2BrB7PSDcqB2E7xQlXrZ8w27h9ea7q4eYbyE8tu5NO9lixC%2BIZzpFXiE8GjxOeCJs0g16N4aie4Vz%2FSrUZt3bK4M2T7VgI4ouNmfzkAhxiguT%2BLlklt%2FeqYQaeSzExDVu7wep9%2FYq0hN4%2FjszY7H8lS0w6fwpmIsz26mvm0CtMIPFaQfDVomySs8AvvDbSW88IqsxsFYh7Tm9VLXR9e2I7cW%2FsNb18nRNNZcWLpnCCtP76xjvsML%2B%2B0tgGOqUBXsq1ZYS%2Fl2ir8cGZ9698OrNEDDEm%2BZ7q1lj4fjoKuADEWezAZtCS8PmB7KqPG3FItubo1Be%2FJdkputBBmze9ks8ruE%2BUxHpiAyW%2F9HsVLpUrJ6seSesjD9Kn2QwK%2BoIM1LoqYfIP0XqGib6Y26dyO%2FX4z%2FCmNbBQ5%2BLKanXbDAQXgqQiirX70Bg15rSIrN%2B%2BMifL3EaiwS1RImwxeChQSqFMKYyx&X-Amz-Signature=4b0dcd0eb127239a6fc412ab07ba3c8b0110ec39ce57aefb3a3515bf94a1aff4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
