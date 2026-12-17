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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEP74AMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD%2FPppIWyK7kE8%2ByiFQxH3Z74646%2B2nr88w7ElDRGWlvgIhAObIHsouUGP1ZCcaLQaZ0zNM%2FERWCSUulzFr8JVKer9%2BKogECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwdS53Sod80ZcEHB0wq3APjKHYermoH52ebODKZ%2Ff8%2FLtnCn8riyl9roHjEEP%2BTD2dcKBgd3iGjZRJ2Ml6%2BP%2BEzLEsG8Ig7GhgYnr5tpylcwDlU6ndai6z%2F4UZ8Z8AQsseRrDllEZJhce%2F%2Fst8YS8b31kjG6YvTqA5khJuFBr7CvQkpWrqxSpBnf3U5Hol8jtF4Di2vuovh3JzU%2Fs%2FM8XVGqS32%2BKim7TTxPwirNO3nNyI6fMDDPAfFbEwH1uheZKqA96psy1derDQwoDv%2BQt2AJYPW10OAiGB%2FrT8OepYUj0N%2BC2NpTsJY2TYAuhkm4TMLbESsYroxZuiQKvUmEVr1ENuXRpHVRcoTPrqQ8vFFTBxhKNCPdP%2FqCi5nF%2BOVeXkLOL9mlE9Q6n2ytATCWu4zjnwVWbY8aDm7EfcIJKNKcaDNLgEZlSyaca3Ztf1iJeoHbggSzeledHMYfTXfU8al18%2BBhHCqCp6UO0v1U6ZlClBgb7Dc%2FSBRcY9rp79rNsqfqAPGQb79cz9YSAWiZJkm5NPxUhh7Au6Xb%2BplYBsYmW%2FjpNDUvtvq%2FmN7HOgJuK7xwwkPExdPTiDCg%2Bwg6nzTLcacrv2doZuz6ZcAE4ah%2FMol9hBuQEzwpNaQr9635u9ocivf7S235j6FhDCS%2BY7ZBjqkAaNkEWmOw29c0GgVE%2FISGxpJMd3mHi70oZ%2FfNXg9xJTUvoYXCi17PxQFz%2BC5tQ%2FlUBeOeOoSez8H9BWFN0lnOIy7T4JzLiUxHCvOveFjwlc%2BGcFlhSFpgYpFh3q9nwTNX5o%2FulCEtL5tieZpy5v9UyfbdlFgcSktTpRklU6mwo1Lj4nrNF%2BAsQZlGuWV8a95vvA0T59lQn%2BTN11mF9YFHhp4fGxD&X-Amz-Signature=470e24d7cb5b2c680c39dddf55f5d69997d23bdef44e906131ab3f690ff1bd71&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7400523ebbcecd7e&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEP74AMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD%2FPppIWyK7kE8%2ByiFQxH3Z74646%2B2nr88w7ElDRGWlvgIhAObIHsouUGP1ZCcaLQaZ0zNM%2FERWCSUulzFr8JVKer9%2BKogECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwdS53Sod80ZcEHB0wq3APjKHYermoH52ebODKZ%2Ff8%2FLtnCn8riyl9roHjEEP%2BTD2dcKBgd3iGjZRJ2Ml6%2BP%2BEzLEsG8Ig7GhgYnr5tpylcwDlU6ndai6z%2F4UZ8Z8AQsseRrDllEZJhce%2F%2Fst8YS8b31kjG6YvTqA5khJuFBr7CvQkpWrqxSpBnf3U5Hol8jtF4Di2vuovh3JzU%2Fs%2FM8XVGqS32%2BKim7TTxPwirNO3nNyI6fMDDPAfFbEwH1uheZKqA96psy1derDQwoDv%2BQt2AJYPW10OAiGB%2FrT8OepYUj0N%2BC2NpTsJY2TYAuhkm4TMLbESsYroxZuiQKvUmEVr1ENuXRpHVRcoTPrqQ8vFFTBxhKNCPdP%2FqCi5nF%2BOVeXkLOL9mlE9Q6n2ytATCWu4zjnwVWbY8aDm7EfcIJKNKcaDNLgEZlSyaca3Ztf1iJeoHbggSzeledHMYfTXfU8al18%2BBhHCqCp6UO0v1U6ZlClBgb7Dc%2FSBRcY9rp79rNsqfqAPGQb79cz9YSAWiZJkm5NPxUhh7Au6Xb%2BplYBsYmW%2FjpNDUvtvq%2FmN7HOgJuK7xwwkPExdPTiDCg%2Bwg6nzTLcacrv2doZuz6ZcAE4ah%2FMol9hBuQEzwpNaQr9635u9ocivf7S235j6FhDCS%2BY7ZBjqkAaNkEWmOw29c0GgVE%2FISGxpJMd3mHi70oZ%2FfNXg9xJTUvoYXCi17PxQFz%2BC5tQ%2FlUBeOeOoSez8H9BWFN0lnOIy7T4JzLiUxHCvOveFjwlc%2BGcFlhSFpgYpFh3q9nwTNX5o%2FulCEtL5tieZpy5v9UyfbdlFgcSktTpRklU6mwo1Lj4nrNF%2BAsQZlGuWV8a95vvA0T59lQn%2BTN11mF9YFHhp4fGxD&X-Amz-Signature=ad23078c125de8565749e9600c2e3ee6f555ad3811e486673006de9eb97832f8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b0de0473d55b2b76&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEP74AMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD%2FPppIWyK7kE8%2ByiFQxH3Z74646%2B2nr88w7ElDRGWlvgIhAObIHsouUGP1ZCcaLQaZ0zNM%2FERWCSUulzFr8JVKer9%2BKogECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwdS53Sod80ZcEHB0wq3APjKHYermoH52ebODKZ%2Ff8%2FLtnCn8riyl9roHjEEP%2BTD2dcKBgd3iGjZRJ2Ml6%2BP%2BEzLEsG8Ig7GhgYnr5tpylcwDlU6ndai6z%2F4UZ8Z8AQsseRrDllEZJhce%2F%2Fst8YS8b31kjG6YvTqA5khJuFBr7CvQkpWrqxSpBnf3U5Hol8jtF4Di2vuovh3JzU%2Fs%2FM8XVGqS32%2BKim7TTxPwirNO3nNyI6fMDDPAfFbEwH1uheZKqA96psy1derDQwoDv%2BQt2AJYPW10OAiGB%2FrT8OepYUj0N%2BC2NpTsJY2TYAuhkm4TMLbESsYroxZuiQKvUmEVr1ENuXRpHVRcoTPrqQ8vFFTBxhKNCPdP%2FqCi5nF%2BOVeXkLOL9mlE9Q6n2ytATCWu4zjnwVWbY8aDm7EfcIJKNKcaDNLgEZlSyaca3Ztf1iJeoHbggSzeledHMYfTXfU8al18%2BBhHCqCp6UO0v1U6ZlClBgb7Dc%2FSBRcY9rp79rNsqfqAPGQb79cz9YSAWiZJkm5NPxUhh7Au6Xb%2BplYBsYmW%2FjpNDUvtvq%2FmN7HOgJuK7xwwkPExdPTiDCg%2Bwg6nzTLcacrv2doZuz6ZcAE4ah%2FMol9hBuQEzwpNaQr9635u9ocivf7S235j6FhDCS%2BY7ZBjqkAaNkEWmOw29c0GgVE%2FISGxpJMd3mHi70oZ%2FfNXg9xJTUvoYXCi17PxQFz%2BC5tQ%2FlUBeOeOoSez8H9BWFN0lnOIy7T4JzLiUxHCvOveFjwlc%2BGcFlhSFpgYpFh3q9nwTNX5o%2FulCEtL5tieZpy5v9UyfbdlFgcSktTpRklU6mwo1Lj4nrNF%2BAsQZlGuWV8a95vvA0T59lQn%2BTN11mF9YFHhp4fGxD&X-Amz-Signature=92d95f4f0fea5f3a1c018dd6ebd3e12f266b1eb66c7ca9af7fc881cc245990dd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=52594232d9c9d46b&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEP74AMK%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T120228Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD%2FPppIWyK7kE8%2ByiFQxH3Z74646%2B2nr88w7ElDRGWlvgIhAObIHsouUGP1ZCcaLQaZ0zNM%2FERWCSUulzFr8JVKer9%2BKogECLP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwdS53Sod80ZcEHB0wq3APjKHYermoH52ebODKZ%2Ff8%2FLtnCn8riyl9roHjEEP%2BTD2dcKBgd3iGjZRJ2Ml6%2BP%2BEzLEsG8Ig7GhgYnr5tpylcwDlU6ndai6z%2F4UZ8Z8AQsseRrDllEZJhce%2F%2Fst8YS8b31kjG6YvTqA5khJuFBr7CvQkpWrqxSpBnf3U5Hol8jtF4Di2vuovh3JzU%2Fs%2FM8XVGqS32%2BKim7TTxPwirNO3nNyI6fMDDPAfFbEwH1uheZKqA96psy1derDQwoDv%2BQt2AJYPW10OAiGB%2FrT8OepYUj0N%2BC2NpTsJY2TYAuhkm4TMLbESsYroxZuiQKvUmEVr1ENuXRpHVRcoTPrqQ8vFFTBxhKNCPdP%2FqCi5nF%2BOVeXkLOL9mlE9Q6n2ytATCWu4zjnwVWbY8aDm7EfcIJKNKcaDNLgEZlSyaca3Ztf1iJeoHbggSzeledHMYfTXfU8al18%2BBhHCqCp6UO0v1U6ZlClBgb7Dc%2FSBRcY9rp79rNsqfqAPGQb79cz9YSAWiZJkm5NPxUhh7Au6Xb%2BplYBsYmW%2FjpNDUvtvq%2FmN7HOgJuK7xwwkPExdPTiDCg%2Bwg6nzTLcacrv2doZuz6ZcAE4ah%2FMol9hBuQEzwpNaQr9635u9ocivf7S235j6FhDCS%2BY7ZBjqkAaNkEWmOw29c0GgVE%2FISGxpJMd3mHi70oZ%2FfNXg9xJTUvoYXCi17PxQFz%2BC5tQ%2FlUBeOeOoSez8H9BWFN0lnOIy7T4JzLiUxHCvOveFjwlc%2BGcFlhSFpgYpFh3q9nwTNX5o%2FulCEtL5tieZpy5v9UyfbdlFgcSktTpRklU6mwo1Lj4nrNF%2BAsQZlGuWV8a95vvA0T59lQn%2BTN11mF9YFHhp4fGxD&X-Amz-Signature=32ac34af05f385295c883e2b3f37eef05ff543de9e21b4df76abbb426acb0007&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aabecb6a949c6e43&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
