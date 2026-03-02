---
name: knowledgefabric-output-blog-draft
description: 起草博客输出（output_blog）：当用户要把项目验证/学习沉淀写成一篇博客草稿时，用它生成文章结构与引用区，并按两阶段写入落盘到输出渠道。
---

# KnowledgeFabric Output Blog Draft

创建一篇 `output_blog` 草稿。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-route`
- `knowledgefabric-draft-write`
- `knowledgefabric-promote`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `year`（YYYY）
- `title_or_slug`

可选：

- `channel`（默认 blog）
- `source_links[]`（指向 literature/evergreen/lab/project evidence）
- `citation_level`（minimal/zotero/bibtex）

## Output（最小内容结构）

- Hook / Problem
- Key Idea / Approach
- Evidence（链接到项目 Task 证据或 lab/literature）
- Steps / How-to（可操作）
- Tradeoffs / Limitations
- References（外链/DOI/内部 wiki 链接）

## Rules

- `type: output_blog`，包含 `channel: blog`、`year`、`status: draft`。
- 不复制大段来源正文：优先链接/嵌入到规范来源（evergreen/literature/task evidence）。

