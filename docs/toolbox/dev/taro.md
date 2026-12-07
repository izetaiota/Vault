---
title: Taro
description: 京东开源的跨端开发框架，一套 React/Vue 代码编译到各小程序、H5 与 React Native
---

# Taro

[Taro](https://docs.taro.zone/docs/) 是京东凹凸实验室开源的**跨端跨框架开发方案**：用 React、Vue 等熟悉的框架语法编写代码，一套代码编译运行到微信 / 京东 / 百度 / 支付宝 / 字节跳动 / QQ 小程序，以及 H5 和 React Native。37k+ star，长期活跃维护，是国内小程序多端开发的事实标准之一。

## 核心特点

| 特点 | 说明 |
| --- | --- |
| 跨端 | 一套代码 → 各家小程序 + H5 + React Native |
| 跨框架 | 支持 React、Vue 等主流框架写法 |
| 生态完善 | CLI、插件体系、UI 库（Taro UI 等）、海量社区插件 |
| 活跃维护 | 京东团队主导，版本迭代持续 |

## 快速开始

```bash
npm i -g @tarojs/cli
taro init myApp   # 按提示选择框架与编译目标
```

开发与编译按目标平台执行，例如微信小程序：`taro build --type weapp`（产物用微信开发者工具打开）。

## 适用场景

- 同一业务要覆盖多家小程序 + H5，避免多端重复开发
- 已有 React/Vue 技术栈的团队进入小程序开发

## 使用提示

- 各端能力有差异，涉及原生 API 时留意[文档的「多端差异」说明](https://docs.taro.zone/docs/)
- 升级 Taro 大版本时注意依赖与插件的配套更新

## 参考链接

- [官方文档](https://docs.taro.zone/docs/)
- [GitHub 仓库](https://github.com/NervJS/taro)
