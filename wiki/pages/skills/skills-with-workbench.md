---
title: 在 Workbench 中使用 Skills
slug: skills-with-workbench
summary: Workbench 的助手按任务读取 Scholay 自己的入口 skill；社区 skill 目前作为参考，引擎接入外部 skill 尚在规划。
category: skills
status: planned
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/skills/找到并使用 skills|找到并使用 skills]]"]
scholay_related: ["[[wiki/pages/skills/skills-index|科研 Skills 索引]]", "[[wiki/pages/workbench/workbench-assistant|助手与智能体]]"]
---

# 在 Workbench 中使用 Skills

## Workbench 自带的 skill

Workbench 的助手每做一类任务，都会先读对应的**入口 skill**。它们由 Scholay 编写，调用的是 Workbench 自己的工具，所以**只能配合 Workbench 使用**：

| Skill | 任务 |
| --- | --- |
| scholay-assistant | 在项目里做有证据的研究任务，把已完成的和待确认、未核实的分开 |
| scholay-search | 从资料库自己的记录和原文做文献综述，注明每句话的出处和没找到的内容 |
| scholay-writing | 写作和修改稿件，保留已认可的模板和引用规范 |
| scholay-figures | 用项目数据制作科研图表，带单位、图例和可编辑的源文件 |
| scholay-analysis | 在隔离环境里分析数据，代码、输入和结果放在一起 |
| scholay-peer-review | 投稿前审阅稿件，每条意见对应到原文位置和证据 |
| scholay-slides | 根据稿件和资料准备学术报告的内容 |
| scholay-patent | 起草、检查和修改专利申请，修改不超出原申请的范围 |

它们随 Workbench 一起安装，由引擎提供给助手，不会写进智能体自己的文件夹。[skills 仓库](https://github.com/scholay-academic/skills)里有一份同步的副本，方便阅读。

## 社区 skill

[科研 Skills 索引](skills-index.md)里的社区 skill 按 Workbench 的任务分类，你可以按任务找到相关的项目，自行安装到智能体里参考使用。

**目前 Workbench 还不会自动读取或安装社区 skill。** 让引擎接入外部 skill 是规划中的功能：它要作为引擎的一项正式操作来做，经过你的确认，并且不写进智能体自己的文件夹。在那之前，社区 skill 和 Workbench 是分开使用的。
