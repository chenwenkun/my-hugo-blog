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
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/7ca8990d-2ef0-4ad6-8256-c807dbb8b3d5/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664S4EY2UV%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T230351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCDUBoMfT9NX5RLzaOVXq66%2BSdA5AmcWtnu%2FwzgeA8p4QIhALK6Yyr3cPtcjilCmc1YcB0d3NthssWUr3obv9zQi4JaKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgybWUNmeO37GRPC7Jgq6wMqspYzfmBae%2FAEvS1MHYrcd0tqhSbyg6HF%2BjccyrgQyjWPqJMlOAO7SdsBOjWxZYwSqjWgHceRHkOnwdwzJFBWJWxKknP29AaAp8LgCWuCEx3coHJMXOh%2F%2FpI8gpMI2iovYRvsSuNJbGUunwgrDf%2BvyLdM416%2BzxFS9JKa0fE90qgFJhJAZIjjxHxmJ9ZiyK5uG2Rok%2FOdhUvhkcyiN2sMZtX0rv2m18NHgALk7iQVL9iFpEJjVgwS18BBFhsfQ6PDTLK9jjK8FE5eBGEyDsAMmZWzVHO9bVSPEDXI%2F3VEd2nOEYQ0ynji7wdWTaRsUOFgao0hH1m%2F9b09s9%2B1Adr3By4vuQegTeLJP2qb2NEIl%2Fta8zDYd0qe5L5Avg%2FmD0W4cobhlgNLMxIpt0pX%2BszPkdbwnZQ9Ik6tVUCmjkasoU9O%2BrgoXggxqkbE5D9g%2FGIxGxAIy06gfJDjFl0mDzXeS8amhp9FcfaZCY8ny02H5lLAN8YAWx8rMuGDfq8F7MxDYJIJHCz8EnBUQuSX8uYVXw8ObQc1esD1jaxGOCODtb0aLCi%2BQjYdQ6Xur245dq4Mjs%2FUPdjemo6eN%2BYeNbUm%2FrLDQmsS3og03UjqYnsBkKAh3KjcK2IJo%2F9iGVTSg45xrbto%2Bpmd4rG4jzDDidXZBjqVAbDRckGNKj%2B1JbwSQMYWY0%2FdmYdd7%2BaASdEisdr%2FF4MJaBA71bj%2F3RynfrtP0oc0OgUuaf6esOnvA39RcS2QAbNPK3Qa2SzJMoPyeDpK5yPPtu88TxoxTKBPVOVpYOZYBWmxNnACP0hXhbkfRMLNjUrY%2FVaj%2FIabQuzGfdbZ8LvT55Bwwia21KqHBAcVgNrKvEqhkAb9&X-Amz-Signature=c35c4db4ed7873bcbf8d21a5887ad9a87b8be9726778adcd02a1b3e6c18d805e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=63029425f727c420&x-notion-source=api)

---

## 4）禅道测试单自动获取对应字段，批量创建测试单

**用途：**

- 从禅道页面/接口读取字段
- 批量生成测试单，减少人工复制粘贴
![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/1ea39b01-dd1c-4a56-bb09-4fe87447f5c7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664S4EY2UV%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T230351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCDUBoMfT9NX5RLzaOVXq66%2BSdA5AmcWtnu%2FwzgeA8p4QIhALK6Yyr3cPtcjilCmc1YcB0d3NthssWUr3obv9zQi4JaKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgybWUNmeO37GRPC7Jgq6wMqspYzfmBae%2FAEvS1MHYrcd0tqhSbyg6HF%2BjccyrgQyjWPqJMlOAO7SdsBOjWxZYwSqjWgHceRHkOnwdwzJFBWJWxKknP29AaAp8LgCWuCEx3coHJMXOh%2F%2FpI8gpMI2iovYRvsSuNJbGUunwgrDf%2BvyLdM416%2BzxFS9JKa0fE90qgFJhJAZIjjxHxmJ9ZiyK5uG2Rok%2FOdhUvhkcyiN2sMZtX0rv2m18NHgALk7iQVL9iFpEJjVgwS18BBFhsfQ6PDTLK9jjK8FE5eBGEyDsAMmZWzVHO9bVSPEDXI%2F3VEd2nOEYQ0ynji7wdWTaRsUOFgao0hH1m%2F9b09s9%2B1Adr3By4vuQegTeLJP2qb2NEIl%2Fta8zDYd0qe5L5Avg%2FmD0W4cobhlgNLMxIpt0pX%2BszPkdbwnZQ9Ik6tVUCmjkasoU9O%2BrgoXggxqkbE5D9g%2FGIxGxAIy06gfJDjFl0mDzXeS8amhp9FcfaZCY8ny02H5lLAN8YAWx8rMuGDfq8F7MxDYJIJHCz8EnBUQuSX8uYVXw8ObQc1esD1jaxGOCODtb0aLCi%2BQjYdQ6Xur245dq4Mjs%2FUPdjemo6eN%2BYeNbUm%2FrLDQmsS3og03UjqYnsBkKAh3KjcK2IJo%2F9iGVTSg45xrbto%2Bpmd4rG4jzDDidXZBjqVAbDRckGNKj%2B1JbwSQMYWY0%2FdmYdd7%2BaASdEisdr%2FF4MJaBA71bj%2F3RynfrtP0oc0OgUuaf6esOnvA39RcS2QAbNPK3Qa2SzJMoPyeDpK5yPPtu88TxoxTKBPVOVpYOZYBWmxNnACP0hXhbkfRMLNjUrY%2FVaj%2FIabQuzGfdbZ8LvT55Bwwia21KqHBAcVgNrKvEqhkAb9&X-Amz-Signature=7864def3b731b7cbae1b0f682208c8b1d96ef7200d6a097ccd60797dc6eeba86&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=af5640bf3acecc0f&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/fa727f1d-546c-42aa-9508-d8d3d1275bcd/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664S4EY2UV%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T230351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCDUBoMfT9NX5RLzaOVXq66%2BSdA5AmcWtnu%2FwzgeA8p4QIhALK6Yyr3cPtcjilCmc1YcB0d3NthssWUr3obv9zQi4JaKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgybWUNmeO37GRPC7Jgq6wMqspYzfmBae%2FAEvS1MHYrcd0tqhSbyg6HF%2BjccyrgQyjWPqJMlOAO7SdsBOjWxZYwSqjWgHceRHkOnwdwzJFBWJWxKknP29AaAp8LgCWuCEx3coHJMXOh%2F%2FpI8gpMI2iovYRvsSuNJbGUunwgrDf%2BvyLdM416%2BzxFS9JKa0fE90qgFJhJAZIjjxHxmJ9ZiyK5uG2Rok%2FOdhUvhkcyiN2sMZtX0rv2m18NHgALk7iQVL9iFpEJjVgwS18BBFhsfQ6PDTLK9jjK8FE5eBGEyDsAMmZWzVHO9bVSPEDXI%2F3VEd2nOEYQ0ynji7wdWTaRsUOFgao0hH1m%2F9b09s9%2B1Adr3By4vuQegTeLJP2qb2NEIl%2Fta8zDYd0qe5L5Avg%2FmD0W4cobhlgNLMxIpt0pX%2BszPkdbwnZQ9Ik6tVUCmjkasoU9O%2BrgoXggxqkbE5D9g%2FGIxGxAIy06gfJDjFl0mDzXeS8amhp9FcfaZCY8ny02H5lLAN8YAWx8rMuGDfq8F7MxDYJIJHCz8EnBUQuSX8uYVXw8ObQc1esD1jaxGOCODtb0aLCi%2BQjYdQ6Xur245dq4Mjs%2FUPdjemo6eN%2BYeNbUm%2FrLDQmsS3og03UjqYnsBkKAh3KjcK2IJo%2F9iGVTSg45xrbto%2Bpmd4rG4jzDDidXZBjqVAbDRckGNKj%2B1JbwSQMYWY0%2FdmYdd7%2BaASdEisdr%2FF4MJaBA71bj%2F3RynfrtP0oc0OgUuaf6esOnvA39RcS2QAbNPK3Qa2SzJMoPyeDpK5yPPtu88TxoxTKBPVOVpYOZYBWmxNnACP0hXhbkfRMLNjUrY%2FVaj%2FIabQuzGfdbZ8LvT55Bwwia21KqHBAcVgNrKvEqhkAb9&X-Amz-Signature=66e2088048f1f136a89c26f199b50ec1b90d6366de347efe525c243519aef569&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f3771a936b7b88a3&x-notion-source=api)

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/c205fb54-92b2-4987-8be3-972b67d27acc/2a374ca8-3be3-4978-8ee1-2331f1db0267/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664S4EY2UV%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T230351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJIMEYCIQCDUBoMfT9NX5RLzaOVXq66%2BSdA5AmcWtnu%2FwzgeA8p4QIhALK6Yyr3cPtcjilCmc1YcB0d3NthssWUr3obv9zQi4JaKpcECPL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgybWUNmeO37GRPC7Jgq6wMqspYzfmBae%2FAEvS1MHYrcd0tqhSbyg6HF%2BjccyrgQyjWPqJMlOAO7SdsBOjWxZYwSqjWgHceRHkOnwdwzJFBWJWxKknP29AaAp8LgCWuCEx3coHJMXOh%2F%2FpI8gpMI2iovYRvsSuNJbGUunwgrDf%2BvyLdM416%2BzxFS9JKa0fE90qgFJhJAZIjjxHxmJ9ZiyK5uG2Rok%2FOdhUvhkcyiN2sMZtX0rv2m18NHgALk7iQVL9iFpEJjVgwS18BBFhsfQ6PDTLK9jjK8FE5eBGEyDsAMmZWzVHO9bVSPEDXI%2F3VEd2nOEYQ0ynji7wdWTaRsUOFgao0hH1m%2F9b09s9%2B1Adr3By4vuQegTeLJP2qb2NEIl%2Fta8zDYd0qe5L5Avg%2FmD0W4cobhlgNLMxIpt0pX%2BszPkdbwnZQ9Ik6tVUCmjkasoU9O%2BrgoXggxqkbE5D9g%2FGIxGxAIy06gfJDjFl0mDzXeS8amhp9FcfaZCY8ny02H5lLAN8YAWx8rMuGDfq8F7MxDYJIJHCz8EnBUQuSX8uYVXw8ObQc1esD1jaxGOCODtb0aLCi%2BQjYdQ6Xur245dq4Mjs%2FUPdjemo6eN%2BYeNbUm%2FrLDQmsS3og03UjqYnsBkKAh3KjcK2IJo%2F9iGVTSg45xrbto%2Bpmd4rG4jzDDidXZBjqVAbDRckGNKj%2B1JbwSQMYWY0%2FdmYdd7%2BaASdEisdr%2FF4MJaBA71bj%2F3RynfrtP0oc0OgUuaf6esOnvA39RcS2QAbNPK3Qa2SzJMoPyeDpK5yPPtu88TxoxTKBPVOVpYOZYBWmxNnACP0hXhbkfRMLNjUrY%2FVaj%2FIabQuzGfdbZ8LvT55Bwwia21KqHBAcVgNrKvEqhkAb9&X-Amz-Signature=6da6aaaf79522a9eb2931bcb70a04bbd5226efd94fd3dc32e42c5c149b64f2f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=892aeedf40fff96b&x-notion-source=api)

---

## 待补充（可选）

如果你希望“更像作品展示页”，我可以继续补 2 个部分（需要你提供信息）：

- 插件的安装方式（Chrome Web Store / 手动加载 / 企业分发）
- 每个插件的适用场景与注意事项（例如权限、与公司内网的兼容性）
