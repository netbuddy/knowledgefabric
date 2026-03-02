---
name: knowledgefabric-literature-note-update
description: 更新文献/来源笔记（literature_note）：当用户要补充摘要、关键结论、引用信息或回链关系时，用它对既有 literature_note 做最小增量更新并执行质量闸门。
---

# KnowledgeFabric Literature Note Update

对既有 `literature_note` 做增量修订（避免重写整篇）。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `domain`
- `literature_ref`（路径或 note id/标题）
- `changes`（结构化变更要点）

## Rules

- 默认只追加/修订相关章节（Summary/Key Claims/Links），不重排全文结构。

