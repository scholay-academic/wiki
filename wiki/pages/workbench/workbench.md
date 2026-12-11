---
title: 学术工作台 Scholay Workbench
slug: workbench
summary: 运行在 Obsidian 里的本地研究写作工作台：一个资料库，多个项目，稿件的每次改动都有版本记录，PDF 和 Word 从固定输入构建。
category: workbench
status: experimental
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/workbench/认识与安装|认识与安装]]"]
scholay_related: ["[[wiki/pages/workbench/workbench-install|安装与第一个项目]]", "[[wiki/pages/workbench/workbench-assistant|助手与智能体]]", "[[wiki/pages/skills/skills-with-workbench|在 Workbench 中使用 Skills]]"]
---

# 学术工作台 Scholay Workbench

Scholay Workbench 是一个**在自己电脑上运行**的研究写作工作台，界面是一个 Obsidian 插件。它和 scholay.com 线上服务是两个产品：线上服务在浏览器里用，Workbench 的资料、稿件和记录都留在你的电脑上。

## 它做什么

- **一个资料库，多个项目。** 文献、PDF 和数据只登记一次，每个项目按需取用。见[资料库与项目](workbench-library-and-projects.md)。
- **稿件只通过版本改动。** 你手写的修改和助手提出的修改，都会成为一条可回退的版本记录；助手的修改要你接受才会写进稿件。见[稿件与版本](workbench-manuscript-versions.md)。
- **输出从固定输入构建。** PDF 和 Word 在隔离环境里，用当时稿件的固定副本构建，并附带自动检查；版式对不对由人确认。见[PDF 与 Word 输出](workbench-outputs.md)。
- **助手可以换。** 任何支持 Agent Client Protocol 的智能体都能接入，例如 Codex、Claude Code、Cursor。见[助手与智能体](workbench-assistant.md)。

## 由哪几部分组成

| 部分 | 说明 |
| --- | --- |
| 引擎 | 一个独立的 Node 进程，保存全部规则和记录，数据在本机的数据文件夹里 |
| 界面 | Obsidian 插件是第一个界面；浏览器面板、桌面应用和 VS Code 扩展在开发中 |
| 助手 | 外部智能体，通过引擎提供的 Scholay 工具读资料、提修改 |

界面支持英文、中文和日文。资料和稿件本身不会被翻译。

## 现在的状态

Workbench 还是早期软件，作者在日常使用，按现状公开：

- 目前只能从源码安装，还没有发布安装包，也没有上架 Obsidian 社区插件列表。
- 构建 PDF 和 Word 需要隔离环境，支持 macOS 和 Linux；Windows 上引擎会拒绝构建并说明原因。日常使用主要在 macOS 上。

安装步骤见[安装与第一个项目](workbench-install.md)。源码和开发文档在 [workbench 仓库](https://github.com/scholay-academic/workbench)。
