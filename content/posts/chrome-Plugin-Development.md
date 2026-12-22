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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666M5PUNWZ%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T223659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJGMEQCICs7N4sNCeN2Kmc6N5DQXCmW%2BTD8x%2FSrdphH%2FtQSgWlaAiAFCKopIVDp0f0G%2FgCPAyyA1qGiBNTZhf7u%2F172gIAhtCqOBAg2EAAaDDYzNzQyMzE4MzgwNSIMOYS0PELL8pMqhPG4KusDxR7x2BueNzHDUs7W16G19%2BlHhKj07re0FW%2F5De3tiPReXTc9%2BwrfuZKt9YoB8ubAKZbwHW2NiNwEcOrpsM966B01eHIo0NGzAMBlUBuT%2BPd0UayKrwzYXChkUABFi8AB6E4VY5reIWWccg61KJ%2B3TMv3ttz%2Fm95wZRcUDcvdju2X2rDrjVd4KvfUri4iVWhETfrg%2BWtvRuccLn7%2BDDQBD%2FU1A2jE83Vc4Kw%2FefM2ehSnYkbArxy8xGZrRFUJ8yEFPS1zDCbyeFXbG2bfhKafE2p9RSUbWvswn2L%2FQpSI2N%2F40LZk9FM%2Fc4SoGQ4f%2F2%2FQIeY1LyQSaHC6LEb8LPv1Ge6z5waqPNGdfAGoUgE7fK9cVtONaCirIwFD2MWiBGhvEUC5pWAOcQ%2Foo37gUYjDDUNVxYoHLXIDcsDPHWR3jJOGf7ul%2F%2BOwvNDGKxV3%2BpR%2FB%2B2iEusZ0r6yx4oSdGFTfBdLoba0%2B04Q8z%2F0Cmb8jTWIi8hnGYvRva4SOhQxgExdCTuIUSTlHjx02eZ9Yj%2FiWgOgEfmooky%2FSqyMW92wTstC3WN6aRE91VRaDSl%2BOqYSA7pA6Zg1dQujDt6K2Z3KPIRE7xM7VPvp9Y5D8prDzoQzXT%2BiR7rkDZ2A7bK%2BnEsFJGcl8CfEqXYEgFowlNCr2QY6lwFIO9jt6DENuW3uU1YHklgb0hWpKD%2B946ZGLA7h1FryAzwu7AW%2Fco4btoplfqfWZqRgPv23vcJpjlfYplObOfluAS9RK8sF%2Bo%2FDptaYQMQ0rr5Zd5oEmcaZ9jLBAD8su1o4TzNcqF02QYOlI1ZWV1BzCNSSuz9vw7lIAyu0sliYQqbuDx8i4AkIj7HJroTwbeGor1itxLCP&X-Amz-Signature=93a3ff0f450be0e3ef21528a6d7c062a05eb60d280ccfdfa8c1539cbad133b4c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3a47812195a3e074&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666M5PUNWZ%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T223659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJGMEQCICs7N4sNCeN2Kmc6N5DQXCmW%2BTD8x%2FSrdphH%2FtQSgWlaAiAFCKopIVDp0f0G%2FgCPAyyA1qGiBNTZhf7u%2F172gIAhtCqOBAg2EAAaDDYzNzQyMzE4MzgwNSIMOYS0PELL8pMqhPG4KusDxR7x2BueNzHDUs7W16G19%2BlHhKj07re0FW%2F5De3tiPReXTc9%2BwrfuZKt9YoB8ubAKZbwHW2NiNwEcOrpsM966B01eHIo0NGzAMBlUBuT%2BPd0UayKrwzYXChkUABFi8AB6E4VY5reIWWccg61KJ%2B3TMv3ttz%2Fm95wZRcUDcvdju2X2rDrjVd4KvfUri4iVWhETfrg%2BWtvRuccLn7%2BDDQBD%2FU1A2jE83Vc4Kw%2FefM2ehSnYkbArxy8xGZrRFUJ8yEFPS1zDCbyeFXbG2bfhKafE2p9RSUbWvswn2L%2FQpSI2N%2F40LZk9FM%2Fc4SoGQ4f%2F2%2FQIeY1LyQSaHC6LEb8LPv1Ge6z5waqPNGdfAGoUgE7fK9cVtONaCirIwFD2MWiBGhvEUC5pWAOcQ%2Foo37gUYjDDUNVxYoHLXIDcsDPHWR3jJOGf7ul%2F%2BOwvNDGKxV3%2BpR%2FB%2B2iEusZ0r6yx4oSdGFTfBdLoba0%2B04Q8z%2F0Cmb8jTWIi8hnGYvRva4SOhQxgExdCTuIUSTlHjx02eZ9Yj%2FiWgOgEfmooky%2FSqyMW92wTstC3WN6aRE91VRaDSl%2BOqYSA7pA6Zg1dQujDt6K2Z3KPIRE7xM7VPvp9Y5D8prDzoQzXT%2BiR7rkDZ2A7bK%2BnEsFJGcl8CfEqXYEgFowlNCr2QY6lwFIO9jt6DENuW3uU1YHklgb0hWpKD%2B946ZGLA7h1FryAzwu7AW%2Fco4btoplfqfWZqRgPv23vcJpjlfYplObOfluAS9RK8sF%2Bo%2FDptaYQMQ0rr5Zd5oEmcaZ9jLBAD8su1o4TzNcqF02QYOlI1ZWV1BzCNSSuz9vw7lIAyu0sliYQqbuDx8i4AkIj7HJroTwbeGor1itxLCP&X-Amz-Signature=457d523b2ce0fc491d101214f979e3006c9ebbff50b2bb4ab2e2b4dc476e2823&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1231588855d198d9&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666M5PUNWZ%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T223659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJGMEQCICs7N4sNCeN2Kmc6N5DQXCmW%2BTD8x%2FSrdphH%2FtQSgWlaAiAFCKopIVDp0f0G%2FgCPAyyA1qGiBNTZhf7u%2F172gIAhtCqOBAg2EAAaDDYzNzQyMzE4MzgwNSIMOYS0PELL8pMqhPG4KusDxR7x2BueNzHDUs7W16G19%2BlHhKj07re0FW%2F5De3tiPReXTc9%2BwrfuZKt9YoB8ubAKZbwHW2NiNwEcOrpsM966B01eHIo0NGzAMBlUBuT%2BPd0UayKrwzYXChkUABFi8AB6E4VY5reIWWccg61KJ%2B3TMv3ttz%2Fm95wZRcUDcvdju2X2rDrjVd4KvfUri4iVWhETfrg%2BWtvRuccLn7%2BDDQBD%2FU1A2jE83Vc4Kw%2FefM2ehSnYkbArxy8xGZrRFUJ8yEFPS1zDCbyeFXbG2bfhKafE2p9RSUbWvswn2L%2FQpSI2N%2F40LZk9FM%2Fc4SoGQ4f%2F2%2FQIeY1LyQSaHC6LEb8LPv1Ge6z5waqPNGdfAGoUgE7fK9cVtONaCirIwFD2MWiBGhvEUC5pWAOcQ%2Foo37gUYjDDUNVxYoHLXIDcsDPHWR3jJOGf7ul%2F%2BOwvNDGKxV3%2BpR%2FB%2B2iEusZ0r6yx4oSdGFTfBdLoba0%2B04Q8z%2F0Cmb8jTWIi8hnGYvRva4SOhQxgExdCTuIUSTlHjx02eZ9Yj%2FiWgOgEfmooky%2FSqyMW92wTstC3WN6aRE91VRaDSl%2BOqYSA7pA6Zg1dQujDt6K2Z3KPIRE7xM7VPvp9Y5D8prDzoQzXT%2BiR7rkDZ2A7bK%2BnEsFJGcl8CfEqXYEgFowlNCr2QY6lwFIO9jt6DENuW3uU1YHklgb0hWpKD%2B946ZGLA7h1FryAzwu7AW%2Fco4btoplfqfWZqRgPv23vcJpjlfYplObOfluAS9RK8sF%2Bo%2FDptaYQMQ0rr5Zd5oEmcaZ9jLBAD8su1o4TzNcqF02QYOlI1ZWV1BzCNSSuz9vw7lIAyu0sliYQqbuDx8i4AkIj7HJroTwbeGor1itxLCP&X-Amz-Signature=2592c7139c832b75d3505c4698995192831c760a63a80ce3ff7541a4eb7e49a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ef1dd1d6931a473e&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666M5PUNWZ%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T223659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJGMEQCICs7N4sNCeN2Kmc6N5DQXCmW%2BTD8x%2FSrdphH%2FtQSgWlaAiAFCKopIVDp0f0G%2FgCPAyyA1qGiBNTZhf7u%2F172gIAhtCqOBAg2EAAaDDYzNzQyMzE4MzgwNSIMOYS0PELL8pMqhPG4KusDxR7x2BueNzHDUs7W16G19%2BlHhKj07re0FW%2F5De3tiPReXTc9%2BwrfuZKt9YoB8ubAKZbwHW2NiNwEcOrpsM966B01eHIo0NGzAMBlUBuT%2BPd0UayKrwzYXChkUABFi8AB6E4VY5reIWWccg61KJ%2B3TMv3ttz%2Fm95wZRcUDcvdju2X2rDrjVd4KvfUri4iVWhETfrg%2BWtvRuccLn7%2BDDQBD%2FU1A2jE83Vc4Kw%2FefM2ehSnYkbArxy8xGZrRFUJ8yEFPS1zDCbyeFXbG2bfhKafE2p9RSUbWvswn2L%2FQpSI2N%2F40LZk9FM%2Fc4SoGQ4f%2F2%2FQIeY1LyQSaHC6LEb8LPv1Ge6z5waqPNGdfAGoUgE7fK9cVtONaCirIwFD2MWiBGhvEUC5pWAOcQ%2Foo37gUYjDDUNVxYoHLXIDcsDPHWR3jJOGf7ul%2F%2BOwvNDGKxV3%2BpR%2FB%2B2iEusZ0r6yx4oSdGFTfBdLoba0%2B04Q8z%2F0Cmb8jTWIi8hnGYvRva4SOhQxgExdCTuIUSTlHjx02eZ9Yj%2FiWgOgEfmooky%2FSqyMW92wTstC3WN6aRE91VRaDSl%2BOqYSA7pA6Zg1dQujDt6K2Z3KPIRE7xM7VPvp9Y5D8prDzoQzXT%2BiR7rkDZ2A7bK%2BnEsFJGcl8CfEqXYEgFowlNCr2QY6lwFIO9jt6DENuW3uU1YHklgb0hWpKD%2B946ZGLA7h1FryAzwu7AW%2Fco4btoplfqfWZqRgPv23vcJpjlfYplObOfluAS9RK8sF%2Bo%2FDptaYQMQ0rr5Zd5oEmcaZ9jLBAD8su1o4TzNcqF02QYOlI1ZWV1BzCNSSuz9vw7lIAyu0sliYQqbuDx8i4AkIj7HJroTwbeGor1itxLCP&X-Amz-Signature=f98a4e4ffb5aba3c46389e74d22e81834ead0b83c55d2c2cce675a00013af005&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=21a01d553e01ea3b&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
