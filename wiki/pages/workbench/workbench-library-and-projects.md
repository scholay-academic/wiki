---
title: 资料库与项目
slug: workbench-library-and-projects
summary: 所有项目共用一个资料库；项目是仓库里一个固定结构的文件夹，包含稿件、笔记、图表和数据。
category: workbench
status: experimental
updated: 2026-12-11T12:00:00+08:00
scholay_topics: ["[[wiki/topics/workbench/资料、稿件与版本|资料、稿件与版本]]"]
scholay_related: ["[[wiki/pages/workbench/workbench-manuscript-versions|稿件与版本]]", "[[wiki/pages/workbench/workbench-outputs|PDF 与 Word 输出]]"]
---

# 资料库与项目

## 资料库

所有项目共用**一个资料库**，在左侧栏的 **Library** 页打开。可以：

- 导入文件（*Import files…*），PDF 会被读取成可检索的文本；
- 按 DOI 添加文献（*Add a work by its DOI…*），没有全文也能成为一条记录，只向 DOI 的注册机构发送 DOI 本身；
- 打标签、检索、导出 BibTeX。

每条文献有一个引用键，例如 `baddeley1992working`，稿件里用它来引用。

## 项目

在左侧栏 **Project** 页选 *New project…*，选择体裁（学位论文、论文、专利或通用），Workbench 会在仓库的 `Projects/` 下建一个固定结构的文件夹：

```
Projects/<项目名>/
  manuscript/          manuscript.yaml 和各章
  notes/  figures/  data/  releases/
  scholay.project.json
  .scholay/            这个项目的记录：版本、数据集、构建
```

项目页列出各章、版本、引用、数据、输出和进度，点开就是对应的页面。

## 数据

CSV 数据在输出页的 *Datasets* 下登记（*Register a CSV…*）。登记会按 SHA-256 冻结文件当时的内容；之后文件变了，会登记成新版本，旧版本保留。分析脚本只在隔离环境里运行，读的是登记过的副本，不会改动稿件。
