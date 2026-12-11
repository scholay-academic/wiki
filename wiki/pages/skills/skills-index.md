---
title: 科研 Skills 索引
slug: skills-index
summary: Scholay 整理的开源科研 agent skills 索引：只放链接、注明原项目和许可证，按科研任务分类，每周检查链接。
category: skills
status: current
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/skills/找到并使用 skills|找到并使用 skills]]"]
scholay_related: ["[[wiki/pages/skills/skills-with-workbench|在 Workbench 中使用 Skills]]"]
---

# 科研 Skills 索引

Skill 是写给 AI 智能体（Claude Code、Codex 等）的一份操作说明，告诉它某类任务该怎么做。做科研的 skill 越来越多，但散落在各处，质量也参差不齐。

[scholay-academic/skills](https://github.com/scholay-academic/skills) 把它们按科研任务整理成一份索引：

- **只放链接，不放代码。** 每条指向原项目，安装、许可证和更新都以原项目为准。
- **注明来源。** 每条写明原仓库和许可证；没有声明许可证的，默认保留所有权利。
- **按任务分类。** 分类和 Workbench 助手的任务一一对应：检索与综述、写作、图表、分析、审稿、幻灯片等。
- **长期更新。** 每周自动检查一次链接，失效、改名或归档的条目会被标出。
- **收录不等于推荐。** skill 能让智能体执行命令、读写文件，安装前请自己读一遍它的 `SKILL.md`。

## 推荐与自荐

发现好用的科研 skill，可以在仓库里用「推荐 skill」模板开 issue，作者也可以自荐。收录标准见仓库的 CONTRIBUTING.md。

## 机器可读的索引

除了 README，仓库里还有一份 `index.json`，每条记录写明仓库、`SKILL.md` 的位置、许可证和对应的 Workbench 任务，方便工具读取。
