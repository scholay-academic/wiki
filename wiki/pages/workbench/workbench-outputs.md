---
title: PDF 与 Word 输出
slug: workbench-outputs
summary: 输出页按用途构建 PDF、可编辑的 Word、网页和幻灯片；构建在隔离环境里用固定副本运行，自动检查之外，版式由人确认后才能交付。
category: workbench
status: experimental
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/workbench/输出与助手|输出与助手]]"]
scholay_related: ["[[wiki/pages/workbench/workbench-manuscript-versions|稿件与版本]]"]
---

# PDF 与 Word 输出

## 按用途构建

**Output** 页按用途列出卡片：*PDF*、*Editable copy*（Word）、*Web page*、*Slides*。点 *Make it* 开始构建。

构建时，Workbench 按摘要值读取稿件文件，复制到项目之外，在隔离环境里运行 Pandoc 和 XeLaTeX；构建过程读不到项目文件夹，也不联网。

## 自动检查与人工确认

每次构建是一个**候选**，不是正式版本。卡片上列出自动检查的结果，例如：TeX 日志里没有未定义的引用、每个字符都有字形、所有字体都已嵌入；Word 则检查每条引用都变成了脚注。

**构建成功不等于版式合格。** 读过 PDF 或 Word 之后，用 *I reviewed the layout…* 记下你核对了什么。只有每种格式都经人确认过的候选才能交付。

学位论文要按学校的格式要求逐项核对：脚注、页码重启、字体、行距、缩进、图表标题、页眉页脚、分页和目录。

## 模板

论文和专利使用仓库自带的模板；学位论文的 Word 导出按项目自己的 LaTeX 样式生成，学校特有的页眉、声明页等从项目样式里读取。**Template** 页显示构建所用的模板。

候选文件保存在数据文件夹的 `candidates/<项目>/<构建>/` 下，卡片上的 *Open* 和 *Show in the file manager* 可以直接打开。
