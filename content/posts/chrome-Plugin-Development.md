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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662EBAJDNS%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T232826Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIQCwIWMS2ia0xEshQ4es%2BuYQxZieFYGVGZFZbRGBJR%2FfnwIgMHImR7ATouXCWR3Le1FrmB7uHHPA734ZkjcaPqBtr8Iq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDMBNMJd5cuV%2BtKCCnCrcA5l7bj%2B5by69HONphHHDJ%2BzVJUyF34ILqBdOQJX0zLI%2BJ02R1F8s%2Fqx5%2FB%2BfUY2Ap%2BIWaqDexNGzBdv9Eg7vFS7zHfqKNl897%2F2ZhhmgI%2B%2F4NT%2B2DjPdlay68lHorecQINcIH%2BS%2FZqafSp73hNHbaxyX1yLXwBwSwqf%2BqJtJUYuJDHgHr7ln6%2FZj5yY11iu8KISeqdpfa3RHs6k7LuX%2FLMOgakoc1YuxSww7iaN%2Ff%2B3cn43lHPlcgSLy2zTQDmTyXIFW9tyuHp8eTNqKX1Ls1Zir4nVC11JtwBwl2QSL6Vz3nxQpQ%2BJolYw8iH1KY0FFCnwujBqySdd7Wuby9HMpdMRyNyrBP%2BAtkQQSnQfZgJDZq7yj4OtgOde2mld%2F9kQcg4FBQjkHdVlUlPIAfwIQk90B9qt92hk0BGrrkTDKl4M6l2WecZMw8LY8e9rctwGHxjMTHiv3e%2FRs89foGBuAq%2BvZ3aF9NmSqL9ePkjH%2Fay1G5njLnJbS7z04q5m3wa9Y9VK%2FHz4cmJC6ydOoQxHNxKnu%2BiL%2FA6NGMK1BJeVfdwgfWZeyZ%2BXPF09UJPRwFkE3pRcxFi3%2BFujpcQFcNx7GzMsdbZleIxtet7PYK%2BXvQOgWEmteroXStZT%2Fp5ElMNTUsdgGOqUBZDyTBuiofJuV2zcTpf%2FKjiOML%2FIYNhTxFRurnYNFFw%2Fl3SArNTvYxLpcc82ZMH6yIxJQbdpEIzy2dGTzRV8ZNRsKh%2FzMICJyo1B6dBAH6RRRaaoDXCHRXuxid3CcUoxzx9xLRhQCkDdSh0BIeTr2YIlhUYJ4I7ApU7PzqSkYWpPkD5SwQkB9CmZPH0Mssr1AB7EyazXy4MITCL%2B7hncg2WnXvG%2F8&X-Amz-Signature=e4a638b71e81302422765bb9bb27e353766e195665809a9b95e57927acd3cd51&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662EBAJDNS%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T232826Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIQCwIWMS2ia0xEshQ4es%2BuYQxZieFYGVGZFZbRGBJR%2FfnwIgMHImR7ATouXCWR3Le1FrmB7uHHPA734ZkjcaPqBtr8Iq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDMBNMJd5cuV%2BtKCCnCrcA5l7bj%2B5by69HONphHHDJ%2BzVJUyF34ILqBdOQJX0zLI%2BJ02R1F8s%2Fqx5%2FB%2BfUY2Ap%2BIWaqDexNGzBdv9Eg7vFS7zHfqKNl897%2F2ZhhmgI%2B%2F4NT%2B2DjPdlay68lHorecQINcIH%2BS%2FZqafSp73hNHbaxyX1yLXwBwSwqf%2BqJtJUYuJDHgHr7ln6%2FZj5yY11iu8KISeqdpfa3RHs6k7LuX%2FLMOgakoc1YuxSww7iaN%2Ff%2B3cn43lHPlcgSLy2zTQDmTyXIFW9tyuHp8eTNqKX1Ls1Zir4nVC11JtwBwl2QSL6Vz3nxQpQ%2BJolYw8iH1KY0FFCnwujBqySdd7Wuby9HMpdMRyNyrBP%2BAtkQQSnQfZgJDZq7yj4OtgOde2mld%2F9kQcg4FBQjkHdVlUlPIAfwIQk90B9qt92hk0BGrrkTDKl4M6l2WecZMw8LY8e9rctwGHxjMTHiv3e%2FRs89foGBuAq%2BvZ3aF9NmSqL9ePkjH%2Fay1G5njLnJbS7z04q5m3wa9Y9VK%2FHz4cmJC6ydOoQxHNxKnu%2BiL%2FA6NGMK1BJeVfdwgfWZeyZ%2BXPF09UJPRwFkE3pRcxFi3%2BFujpcQFcNx7GzMsdbZleIxtet7PYK%2BXvQOgWEmteroXStZT%2Fp5ElMNTUsdgGOqUBZDyTBuiofJuV2zcTpf%2FKjiOML%2FIYNhTxFRurnYNFFw%2Fl3SArNTvYxLpcc82ZMH6yIxJQbdpEIzy2dGTzRV8ZNRsKh%2FzMICJyo1B6dBAH6RRRaaoDXCHRXuxid3CcUoxzx9xLRhQCkDdSh0BIeTr2YIlhUYJ4I7ApU7PzqSkYWpPkD5SwQkB9CmZPH0Mssr1AB7EyazXy4MITCL%2B7hncg2WnXvG%2F8&X-Amz-Signature=0463796a6cbdd83bc5844f0566828a5da48fbe5dea093a3048cdf5fb96e70027&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662EBAJDNS%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T232826Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIQCwIWMS2ia0xEshQ4es%2BuYQxZieFYGVGZFZbRGBJR%2FfnwIgMHImR7ATouXCWR3Le1FrmB7uHHPA734ZkjcaPqBtr8Iq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDMBNMJd5cuV%2BtKCCnCrcA5l7bj%2B5by69HONphHHDJ%2BzVJUyF34ILqBdOQJX0zLI%2BJ02R1F8s%2Fqx5%2FB%2BfUY2Ap%2BIWaqDexNGzBdv9Eg7vFS7zHfqKNl897%2F2ZhhmgI%2B%2F4NT%2B2DjPdlay68lHorecQINcIH%2BS%2FZqafSp73hNHbaxyX1yLXwBwSwqf%2BqJtJUYuJDHgHr7ln6%2FZj5yY11iu8KISeqdpfa3RHs6k7LuX%2FLMOgakoc1YuxSww7iaN%2Ff%2B3cn43lHPlcgSLy2zTQDmTyXIFW9tyuHp8eTNqKX1Ls1Zir4nVC11JtwBwl2QSL6Vz3nxQpQ%2BJolYw8iH1KY0FFCnwujBqySdd7Wuby9HMpdMRyNyrBP%2BAtkQQSnQfZgJDZq7yj4OtgOde2mld%2F9kQcg4FBQjkHdVlUlPIAfwIQk90B9qt92hk0BGrrkTDKl4M6l2WecZMw8LY8e9rctwGHxjMTHiv3e%2FRs89foGBuAq%2BvZ3aF9NmSqL9ePkjH%2Fay1G5njLnJbS7z04q5m3wa9Y9VK%2FHz4cmJC6ydOoQxHNxKnu%2BiL%2FA6NGMK1BJeVfdwgfWZeyZ%2BXPF09UJPRwFkE3pRcxFi3%2BFujpcQFcNx7GzMsdbZleIxtet7PYK%2BXvQOgWEmteroXStZT%2Fp5ElMNTUsdgGOqUBZDyTBuiofJuV2zcTpf%2FKjiOML%2FIYNhTxFRurnYNFFw%2Fl3SArNTvYxLpcc82ZMH6yIxJQbdpEIzy2dGTzRV8ZNRsKh%2FzMICJyo1B6dBAH6RRRaaoDXCHRXuxid3CcUoxzx9xLRhQCkDdSh0BIeTr2YIlhUYJ4I7ApU7PzqSkYWpPkD5SwQkB9CmZPH0Mssr1AB7EyazXy4MITCL%2B7hncg2WnXvG%2F8&X-Amz-Signature=73c0f14d28dc0e3742bec4c59453b44d22e90af20a31be7f6ef674dbe45bb0c0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662EBAJDNS%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T232826Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIQCwIWMS2ia0xEshQ4es%2BuYQxZieFYGVGZFZbRGBJR%2FfnwIgMHImR7ATouXCWR3Le1FrmB7uHHPA734ZkjcaPqBtr8Iq%2FwMIChAAGgw2Mzc0MjMxODM4MDUiDMBNMJd5cuV%2BtKCCnCrcA5l7bj%2B5by69HONphHHDJ%2BzVJUyF34ILqBdOQJX0zLI%2BJ02R1F8s%2Fqx5%2FB%2BfUY2Ap%2BIWaqDexNGzBdv9Eg7vFS7zHfqKNl897%2F2ZhhmgI%2B%2F4NT%2B2DjPdlay68lHorecQINcIH%2BS%2FZqafSp73hNHbaxyX1yLXwBwSwqf%2BqJtJUYuJDHgHr7ln6%2FZj5yY11iu8KISeqdpfa3RHs6k7LuX%2FLMOgakoc1YuxSww7iaN%2Ff%2B3cn43lHPlcgSLy2zTQDmTyXIFW9tyuHp8eTNqKX1Ls1Zir4nVC11JtwBwl2QSL6Vz3nxQpQ%2BJolYw8iH1KY0FFCnwujBqySdd7Wuby9HMpdMRyNyrBP%2BAtkQQSnQfZgJDZq7yj4OtgOde2mld%2F9kQcg4FBQjkHdVlUlPIAfwIQk90B9qt92hk0BGrrkTDKl4M6l2WecZMw8LY8e9rctwGHxjMTHiv3e%2FRs89foGBuAq%2BvZ3aF9NmSqL9ePkjH%2Fay1G5njLnJbS7z04q5m3wa9Y9VK%2FHz4cmJC6ydOoQxHNxKnu%2BiL%2FA6NGMK1BJeVfdwgfWZeyZ%2BXPF09UJPRwFkE3pRcxFi3%2BFujpcQFcNx7GzMsdbZleIxtet7PYK%2BXvQOgWEmteroXStZT%2Fp5ElMNTUsdgGOqUBZDyTBuiofJuV2zcTpf%2FKjiOML%2FIYNhTxFRurnYNFFw%2Fl3SArNTvYxLpcc82ZMH6yIxJQbdpEIzy2dGTzRV8ZNRsKh%2FzMICJyo1B6dBAH6RRRaaoDXCHRXuxid3CcUoxzx9xLRhQCkDdSh0BIeTr2YIlhUYJ4I7ApU7PzqSkYWpPkD5SwQkB9CmZPH0Mssr1AB7EyazXy4MITCL%2B7hncg2WnXvG%2F8&X-Amz-Signature=0857a3fc9bd1d70ff8ecc59348d0088447f3ecaf59fb9a0e593ec7f8101c3efb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
