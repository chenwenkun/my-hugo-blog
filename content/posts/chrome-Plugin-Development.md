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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TEG65YT5%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T223736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQD4jTxDigYa2NWu8eLy7Kc0Q9ItWcYqLN1aTycdtop2NwIgbje9AmR%2BpgJvH6BSOZnZVwVqrdcqQ0fjXOTW%2FZUGfJcq%2FwMILhAAGgw2Mzc0MjMxODM4MDUiDOQDBh9NAKk9C9Bo8CrcAwd3mVo28JOCbOPNf%2BlLlqOOHQ7Ji%2Fl%2FkQvDvg3wlgyhrKZngUdrs3SeRd6qiyoUejNeTNpgxaUjBq2%2BF7AIFBjoE%2B9IkyzVjOjqlk6zaVsOSPwM2cI4fZ248kU4R0IMzz2Z%2BN78SY30wEbEpBjRxorkF70xRJs0g%2F%2FKEUhB0VzEQz%2F6I3idMCGK0vNVTwjeTuXeg8zwa4ff83svaM0FVb0X0Q%2FDgOt5BeM52D1Du%2BqObsPba9y0PHz2GgSbiuzjLztOtvQ1wrPAnlN2%2B4y%2BF6r%2FO%2B89IjGvf%2BBHPT1qIJDy%2Bn%2B%2F5868oV2ihhw9BmxAkLDqwnaZTyPRilbxlRIgNRd10zs%2FwiE1oheUzJEQnJkwgIQfph%2FvteiWpkH8mawSJmZDalnV77y8inpnOvFIJWQFB0hA9l%2FAXanO493CjlzUSQ2g%2BYP5noy0qxtdst5vXJ6Z067RNbKigu8mSb3bNdND7WRu8JXmaJcH6Cz23lUHfgjWZTV01rL21IQu%2F9SQm1Dx%2FclSgVUF9ylnSVWHoc69233yq%2FEFXKjJJPBnQ6DjudJE3pWb7X4n5TjqjYVW8u%2FKDADsHXVuHT%2Bdvym4xc%2BZhzxEBP8tnfCXRI8tYnOnAGqNKRxcLChgLBDbMOzZ8dgGOqUBgweLaDcyjESZFzP0sn2lZYSgEndvoIjPUXw%2FqtwHsDa7m2d7iXbgalWS%2BRodNWcloMHKHmvOsN15VaX%2BXR4MDPDrJPHcv99zCumeNvbJ4sw9t1zyEH9d8o39cEgvRmlX1p0Qo%2FNpc%2BEd6zJu14AJFEOh6fJYHuBHp0UrIjxuDXqvVEU5RPPdcWvhSr8eVDNZgkAruSZ5TO5ljVx%2B7gIc2oT%2BVd5B&X-Amz-Signature=533f19be7bfdd77b51b10a7dd0c0b611de71e648c576da63ac4978b453e65622&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=22b2a1ae473f9b7e&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TEG65YT5%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T223736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQD4jTxDigYa2NWu8eLy7Kc0Q9ItWcYqLN1aTycdtop2NwIgbje9AmR%2BpgJvH6BSOZnZVwVqrdcqQ0fjXOTW%2FZUGfJcq%2FwMILhAAGgw2Mzc0MjMxODM4MDUiDOQDBh9NAKk9C9Bo8CrcAwd3mVo28JOCbOPNf%2BlLlqOOHQ7Ji%2Fl%2FkQvDvg3wlgyhrKZngUdrs3SeRd6qiyoUejNeTNpgxaUjBq2%2BF7AIFBjoE%2B9IkyzVjOjqlk6zaVsOSPwM2cI4fZ248kU4R0IMzz2Z%2BN78SY30wEbEpBjRxorkF70xRJs0g%2F%2FKEUhB0VzEQz%2F6I3idMCGK0vNVTwjeTuXeg8zwa4ff83svaM0FVb0X0Q%2FDgOt5BeM52D1Du%2BqObsPba9y0PHz2GgSbiuzjLztOtvQ1wrPAnlN2%2B4y%2BF6r%2FO%2B89IjGvf%2BBHPT1qIJDy%2Bn%2B%2F5868oV2ihhw9BmxAkLDqwnaZTyPRilbxlRIgNRd10zs%2FwiE1oheUzJEQnJkwgIQfph%2FvteiWpkH8mawSJmZDalnV77y8inpnOvFIJWQFB0hA9l%2FAXanO493CjlzUSQ2g%2BYP5noy0qxtdst5vXJ6Z067RNbKigu8mSb3bNdND7WRu8JXmaJcH6Cz23lUHfgjWZTV01rL21IQu%2F9SQm1Dx%2FclSgVUF9ylnSVWHoc69233yq%2FEFXKjJJPBnQ6DjudJE3pWb7X4n5TjqjYVW8u%2FKDADsHXVuHT%2Bdvym4xc%2BZhzxEBP8tnfCXRI8tYnOnAGqNKRxcLChgLBDbMOzZ8dgGOqUBgweLaDcyjESZFzP0sn2lZYSgEndvoIjPUXw%2FqtwHsDa7m2d7iXbgalWS%2BRodNWcloMHKHmvOsN15VaX%2BXR4MDPDrJPHcv99zCumeNvbJ4sw9t1zyEH9d8o39cEgvRmlX1p0Qo%2FNpc%2BEd6zJu14AJFEOh6fJYHuBHp0UrIjxuDXqvVEU5RPPdcWvhSr8eVDNZgkAruSZ5TO5ljVx%2B7gIc2oT%2BVd5B&X-Amz-Signature=dc1be77101248ece3a5af62eb10eb06030090962237c9a23b2c9a2755d426122&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bb9c38fb68705608&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TEG65YT5%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T223736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQD4jTxDigYa2NWu8eLy7Kc0Q9ItWcYqLN1aTycdtop2NwIgbje9AmR%2BpgJvH6BSOZnZVwVqrdcqQ0fjXOTW%2FZUGfJcq%2FwMILhAAGgw2Mzc0MjMxODM4MDUiDOQDBh9NAKk9C9Bo8CrcAwd3mVo28JOCbOPNf%2BlLlqOOHQ7Ji%2Fl%2FkQvDvg3wlgyhrKZngUdrs3SeRd6qiyoUejNeTNpgxaUjBq2%2BF7AIFBjoE%2B9IkyzVjOjqlk6zaVsOSPwM2cI4fZ248kU4R0IMzz2Z%2BN78SY30wEbEpBjRxorkF70xRJs0g%2F%2FKEUhB0VzEQz%2F6I3idMCGK0vNVTwjeTuXeg8zwa4ff83svaM0FVb0X0Q%2FDgOt5BeM52D1Du%2BqObsPba9y0PHz2GgSbiuzjLztOtvQ1wrPAnlN2%2B4y%2BF6r%2FO%2B89IjGvf%2BBHPT1qIJDy%2Bn%2B%2F5868oV2ihhw9BmxAkLDqwnaZTyPRilbxlRIgNRd10zs%2FwiE1oheUzJEQnJkwgIQfph%2FvteiWpkH8mawSJmZDalnV77y8inpnOvFIJWQFB0hA9l%2FAXanO493CjlzUSQ2g%2BYP5noy0qxtdst5vXJ6Z067RNbKigu8mSb3bNdND7WRu8JXmaJcH6Cz23lUHfgjWZTV01rL21IQu%2F9SQm1Dx%2FclSgVUF9ylnSVWHoc69233yq%2FEFXKjJJPBnQ6DjudJE3pWb7X4n5TjqjYVW8u%2FKDADsHXVuHT%2Bdvym4xc%2BZhzxEBP8tnfCXRI8tYnOnAGqNKRxcLChgLBDbMOzZ8dgGOqUBgweLaDcyjESZFzP0sn2lZYSgEndvoIjPUXw%2FqtwHsDa7m2d7iXbgalWS%2BRodNWcloMHKHmvOsN15VaX%2BXR4MDPDrJPHcv99zCumeNvbJ4sw9t1zyEH9d8o39cEgvRmlX1p0Qo%2FNpc%2BEd6zJu14AJFEOh6fJYHuBHp0UrIjxuDXqvVEU5RPPdcWvhSr8eVDNZgkAruSZ5TO5ljVx%2B7gIc2oT%2BVd5B&X-Amz-Signature=63ea4ba0d6f2a8bfb233948a52abd279bddedd77656b0099eea62f8cc35e80cb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6820a9c01d3b7354&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TEG65YT5%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T223736Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGYaCXVzLXdlc3QtMiJHMEUCIQD4jTxDigYa2NWu8eLy7Kc0Q9ItWcYqLN1aTycdtop2NwIgbje9AmR%2BpgJvH6BSOZnZVwVqrdcqQ0fjXOTW%2FZUGfJcq%2FwMILhAAGgw2Mzc0MjMxODM4MDUiDOQDBh9NAKk9C9Bo8CrcAwd3mVo28JOCbOPNf%2BlLlqOOHQ7Ji%2Fl%2FkQvDvg3wlgyhrKZngUdrs3SeRd6qiyoUejNeTNpgxaUjBq2%2BF7AIFBjoE%2B9IkyzVjOjqlk6zaVsOSPwM2cI4fZ248kU4R0IMzz2Z%2BN78SY30wEbEpBjRxorkF70xRJs0g%2F%2FKEUhB0VzEQz%2F6I3idMCGK0vNVTwjeTuXeg8zwa4ff83svaM0FVb0X0Q%2FDgOt5BeM52D1Du%2BqObsPba9y0PHz2GgSbiuzjLztOtvQ1wrPAnlN2%2B4y%2BF6r%2FO%2B89IjGvf%2BBHPT1qIJDy%2Bn%2B%2F5868oV2ihhw9BmxAkLDqwnaZTyPRilbxlRIgNRd10zs%2FwiE1oheUzJEQnJkwgIQfph%2FvteiWpkH8mawSJmZDalnV77y8inpnOvFIJWQFB0hA9l%2FAXanO493CjlzUSQ2g%2BYP5noy0qxtdst5vXJ6Z067RNbKigu8mSb3bNdND7WRu8JXmaJcH6Cz23lUHfgjWZTV01rL21IQu%2F9SQm1Dx%2FclSgVUF9ylnSVWHoc69233yq%2FEFXKjJJPBnQ6DjudJE3pWb7X4n5TjqjYVW8u%2FKDADsHXVuHT%2Bdvym4xc%2BZhzxEBP8tnfCXRI8tYnOnAGqNKRxcLChgLBDbMOzZ8dgGOqUBgweLaDcyjESZFzP0sn2lZYSgEndvoIjPUXw%2FqtwHsDa7m2d7iXbgalWS%2BRodNWcloMHKHmvOsN15VaX%2BXR4MDPDrJPHcv99zCumeNvbJ4sw9t1zyEH9d8o39cEgvRmlX1p0Qo%2FNpc%2BEd6zJu14AJFEOh6fJYHuBHp0UrIjxuDXqvVEU5RPPdcWvhSr8eVDNZgkAruSZ5TO5ljVx%2B7gIc2oT%2BVd5B&X-Amz-Signature=7432fa9e9e52e4c60cc1671af9083efe76b5d0fc0f9acf25788d69ba8c3aeac6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=097e7d99ad41c9ae&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
