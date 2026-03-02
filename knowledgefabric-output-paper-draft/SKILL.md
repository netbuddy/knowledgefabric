---
name: knowledgefabric-output-paper-draft
description: 起草论文/报告输出（output_paper）：当用户要写论文/技术报告/白皮书的草稿时，用它生成结构化 outline + draft 框架，并按两阶段写入落盘。
---

# KnowledgeFabric Output Paper Draft

创建一份 `output_paper` 草稿（论文/报告/白皮书）。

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

- `source_links[]`
- `citation_level`（minimal/zotero/bibtex）

## Output（最小内容结构）

- Abstract
- Problem / Motivation
- Related Work / Background（链接到 literature_note）
- Method / Approach
- Evaluation / Evidence（链接到 lab/project evidence）
- Limitations
- Conclusion
- References

## Rules

- `type: output_paper`，包含 `year`、`status: draft`。
- 引用必须可追溯（至少 source_url 或 doi；更高等级可接入 Zotero/BibTeX）。

