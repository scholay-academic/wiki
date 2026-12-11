---
title: 安装与第一个项目
slug: workbench-install
summary: 从源码安装 Workbench 到一个专用的 Obsidian 仓库，设置数据文件夹，并用示例项目走一遍完整流程。
category: workbench
status: experimental
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/workbench/认识与安装|认识与安装]]"]
scholay_related: ["[[wiki/pages/workbench/workbench|学术工作台 Scholay Workbench]]", "[[wiki/pages/workbench/workbench-library-and-projects|资料库与项目]]"]
---

# 安装与第一个项目

Workbench 目前只能从源码安装。下面是概要，逐步说明见 workbench 仓库的 [A first project](https://github.com/scholay-academic/workbench/blob/main/docs/first-project.md)（英文）。

## 需要准备

- Node 23.3 或更高版本。
- Obsidian 1.10 或更高版本（桌面版）。
- 构建 PDF 和 Word 时：TeX Live（含 latexmk 和 XeLaTeX）、Pandoc；学位论文的 Word 还需要 LibreOffice。输出页会告诉你缺了哪一个。
- 读取 PDF 资料时：Poppler 和 Tesseract（以及需要的 OCR 语言包）。

## 安装

```bash
git clone https://github.com/scholay-academic/workbench.git
cd workbench
npm ci
npm run build
node scripts/install-plugin.mjs "<你的专用仓库>"
```

**请用一个专门新建的 Obsidian 仓库。** Workbench 会在里面建项目文件夹，并接管侧栏，不要装进你平时记笔记的仓库。安装后重新打开仓库；如果插件没有运行，到 设置 → 第三方插件 里关闭安全模式并启用 *Scholay Workbench*。

## 数据文件夹

引擎把记录（资料库、项目、对话、构建）存在一个数据文件夹里：

| 系统 | 默认位置 |
| --- | --- |
| macOS | `~/Library/Application Support/Scholay Workbench` |
| Linux | `~/.local/share/scholay-workbench` |
| Windows | `%APPDATA%\Scholay Workbench` |

想先试用、不动默认位置，可以给安装脚本第二个参数指定另一个文件夹。之后在 设置 → Scholay Workbench → *Data folder* 里也能查看和更改。引擎启动不了时，把 *Node* 设为 Node 23 的完整路径。

## 第一个项目

示例仓库 [workbench-examples](https://github.com/scholay-academic/workbench-examples) 里有一篇真实的在写论文，带数据和清洗脚本。按 A first project 的步骤，你会依次做到：新建一个论文项目、放入示例稿件、登记数据、运行清洗分析、插入第一条引用、构建第一份 PDF。
