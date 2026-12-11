---
title: 稿件与版本
slug: workbench-manuscript-versions
summary: 稿件的每次改动都是一条版本记录；助手的修改以提议的形式出现，接受后才写入；引用用 [@键] 插入并有引用检查。
category: workbench
status: experimental
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/workbench/资料、稿件与版本|资料、稿件与版本]]"]
scholay_related: ["[[wiki/pages/workbench/workbench-library-and-projects|资料库与项目]]", "[[wiki/pages/workbench/workbench-assistant|助手与智能体]]"]
---

# 稿件与版本

## 写作

各章是 `manuscript/` 下的 Markdown 文件，直接在 Obsidian 的编辑器里写。**Whole text** 页把整部稿件连起来读。

插入引用：输入 `[@`，再输入作者名，从列表中选择文献；可以带页码，如 `[@baddeley1992working, p. 556]`。鼠标悬停在引用上会显示来源。

## 版本

**稿件只通过版本改动。**

- **你自己的修改**：项目空闲时（开始一轮对话、一次构建或打开项目时）自动记成一个版本；也可以在命令面板运行 *Record a version now* 立刻记录。
- **助手的修改**：以**提议**的形式出现在 **Versions** 页，你逐条或全部接受后才写进稿件。
- 被拦下的改动也显示在 Versions 页，由你决定。

每个版本都可以回看和回退。

## 引用检查

**Citations** 页列出三类：已引用的文献、引用了但资料库里没有记录的、在项目里但没有被引用的。交稿前看一眼，能避免漏引和错引。
