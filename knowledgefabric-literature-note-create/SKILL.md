---
name: knowledgefabric-literature-note-create
description: 创建文献/来源笔记（literature_note）：当用户提供文章/论文/标准/书籍链接或引用信息，需要把来源沉淀为可追溯笔记时，用它生成结构化阅读笔记并按两阶段写入落盘与索引。
---

# KnowledgeFabric Literature Note Create

创建一条 `literature_note`，目标是“可追溯来源 + 可复用摘录/结论 + 可回链到 evergreen/lab/output”。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-route`
- `knowledgefabric-draft-write`
- `knowledgefabric-promote`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `domain`
- `title_or_slug`
- `source_url` 或 `doi`（至少一个）

可选：

- `citation_level`（minimal/zotero/bibtex）
- `citekey`
- `tags[]`

## Output（最小内容结构）

必须生成带 frontmatter 的 Markdown，且包含：

- Summary（3-7 行）
- Key Claims（要点列表）
- Evidence / Quotes（可选，但建议）
- Notes（你自己的理解/疑问）
- Links（指向将要创建/已存在的 evergreen/lab/output）

## Rules

- `type: literature_note`，并包含 `domain`、`status: draft`、`source_url|doi`。
- 目标是“来源笔记”，不要把可复用结论写成大量 evergreen；evergreen 由 `knowledgefabric-evergreen-note-create` 承接。

