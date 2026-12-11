---
title: 助手与智能体
slug: workbench-assistant
summary: Workbench 的助手是外部智能体（Codex、Claude Code、Cursor 等），通过 Scholay 的工具读资料、提修改；终端里的智能体只能在你从 Obsidian 打开的会话里使用这些工具。
category: workbench
status: experimental
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/workbench/输出与助手|输出与助手]]"]
scholay_related: ["[[wiki/pages/skills/skills-with-workbench|在 Workbench 中使用 Skills]]", "[[wiki/pages/workbench/workbench-manuscript-versions|稿件与版本]]"]
---

# 助手与智能体

## 接入一个智能体

Workbench 不自带模型。任何支持 [Agent Client Protocol](https://agentclientprotocol.com) 的智能体都可以当助手，例如：

| 智能体 | 接入方式 |
| --- | --- |
| Codex | `codex-acp` |
| Claude Code | `claude-agent-acp` |
| Cursor | `cursor-agent` |
| Antigravity | `agy` |

先安装智能体并用它自己的方式登录。**Scholay 从不读取智能体的登录凭据。** 右侧栏的 **Assistant** 页会列出找到的智能体。

## 助手能做什么

助手通过 Scholay 提供的工具工作：检索资料库、逐页阅读资料、做引用检查、运行分析、提出稿件修改。它的修改都是**提议**，你在 Versions 页接受后才会写进稿件。无论接的是哪个智能体，操作、记录和消息都一样。

助手做不同任务时会读取对应的 skill（检索、写作、图表、分析、审稿、幻灯片、专利等），见[在 Workbench 中使用 Skills](skills-with-workbench.md)。

## 在终端里用

在终端里运行的智能体（例如 Claude Code）不能直接动你的项目。它只能在**你从 Obsidian 打开的会话**里使用 Scholay 的工具，会话结束后由你在 Scholay 里审阅它的改动。配置方法见 workbench 仓库的 `integrations/claude-code/README.md`。
