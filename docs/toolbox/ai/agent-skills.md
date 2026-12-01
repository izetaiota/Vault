---
title: Agent Skills 合集
description: 八个高星 AI 编程智能体技能包：UI/UX 设计、省 token、工程规范、设计审查、架构图、近 30 天调研、去 AI 味、跨端组件集
---

# Agent Skills 合集

Agent Skill（技能包）是给 Claude Code、Codex CLI、Cursor 等编程智能体装载的「能力模块」：一个 Markdown 规范 + 可选脚本，让智能体在特定任务上按专家流程工作。以下八个均为社区高星、久经使用的精选技能包。

| Skill | 定位 | 星标 |
| --- | --- | --- |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 专业级 UI/UX 设计智能 | 156k |
| [caveman](https://github.com/JuliusBrussee/caveman) | 省 token：更短回答、更小工具输出 | 124k |
| [agent-skills](https://github.com/addyosmani/agent-skills) | 生产级工程规范技能集 | 121k |
| [impeccable](https://github.com/pbakaus/impeccable) | 设计词汇表，专治「AI 味」界面 | 119k |
| [Archify](https://github.com/tt-a1i/archify) | 想法/代码库 → 交互式架构图 | 101k |
| [last30days](https://github.com/mvanhorn/last30days-skill) | 近 30 天话题多源调研综述 | 78k |
| [humanizer](https://github.com/blader/humanizer) | 去除文本的 AI 生成痕迹 | 75k |
| [agents](https://github.com/wshobson/agents) | 一套组件适配全部编程智能体 | 43k |

## UI UX Pro Max

为多平台、多框架构建专业 UI/UX 提供「设计智能」的技能包，v2.0 引入智能设计系统推理。适合让智能体产出不土、有设计章法的界面。

- 仓库：<https://github.com/nextlevelbuilder/ui-ux-pro-max-skill> · 主页：<https://uupm.cc>

## caveman

「why use many token when few token do trick」——技能包 + 本地代理，让编程智能体回答更短、工具输出更小，原文随时可恢复；实测单任务成本比 Codex 低约 21%（Terminal-Bench 4）。另发布了 Mac 客户端 Caveman Code，把各家编程智能体装进一个窗口。

- 仓库：<https://github.com/JuliusBrussee/caveman>

## agent-skills（Addy Osmani）

Google 工程师 Addy Osmani 出品的生产级工程技能集：把资深工程师的工作流、质量门禁与最佳实践打包，覆盖 **DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP** 全周期，让智能体在开发的每个阶段都按规矩办事。

- 仓库：<https://github.com/addyosmani/agent-skills>

## impeccable

给编程智能体一套「设计词汇表」：用 `polish` / `bolder` 控制风格方向，用 `critique` / `audit` 审查产出，在上线前抓住「AI slop」（AI 味的平庸设计）。支持 Claude Code、Cursor、Codex、Copilot 等二十余种工具。

```bash
npx impeccable install
```

- 仓库：<https://github.com/pbakaus/impeccable> · 文档：<https://impeccable.style/docs>

## Archify

把想法、计划或整个代码库变成**交互式 HTML 图**：10 种图类型、一页式回答（4 种风格）、架构诊断、Story 讲解视频与 PR/MR 走查。读懂复杂系统、给同事讲解方案都好用。

- 仓库：<https://github.com/tt-a1i/archify> · 主页：<https://archify.si>

## last30days

`/last30days`：智能体驱动的搜索引擎，跨 Reddit、X、YouTube、Hacker News、Polymarket 与普通网页调研任意话题的**近 30 天动态**，按点赞/真金白银投票加权，产出有依据的综述——补足模型训练截止后的信息盲区。

```bash
# Claude Code（推荐，经 marketplace 自动更新）
/plugin marketplace add mvanhorn/last30days-skill
/plugin install last30days
```

- 仓库：<https://github.com/mvanhorn/last30days-skill>

## humanizer

让 AI 写的文本读起来像人写的，且不改变原意。基于维基百科编辑用来识别 AI 文本的《Signs of AI writing》指南构建，专治「I'm thrilled to announce」式的机器腔。支持 Claude Code、Codex 及一切支持技能包的智能体。

- 仓库：<https://github.com/blader/humanizer>

## agents（Wes Shobson）

「写一次 Markdown，适配所有编程智能体」：一套插件、智能体、技能与命令集合，通过生成器自动转换成 Claude Code、Codex CLI、Cursor、OpenCode、Copilot、Pi 各家的格式，带校验与评测（evals），CI 自动重生成。

- 仓库：<https://github.com/wshobson/agents>

## 使用提示

- 各技能包的安装方式以仓库 README 为准（多数支持 Claude Code 的 `/plugin marketplace add` 或 skills.sh 一键安装）
- 技能包是「提示词工程的产品化」，效果依赖所用模型，先在小任务上试跑再入生产流程
- 同类功能（如 impeccable 与 UI UX Pro Max 都管设计）按需择一，避免指令互相打架

## 参考链接

- [Agent Skills 规范](https://agentskills.io) · [skills.sh 技能索引](https://skills.sh)
