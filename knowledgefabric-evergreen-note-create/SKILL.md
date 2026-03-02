---
name: knowledgefabric-evergreen-note-create
description: 创建可复用知识笔记（evergreen_note）：当用户要把多条来源(literature)或实验(lab)抽象成稳定结论/模式/最佳实践时，用它生成 evergreen 并强制证据回链。
---

# KnowledgeFabric Evergreen Note Create

创建一条 `evergreen_note`（可复用结论/模式/心智模型）。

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
- `evidence_links[]`（至少 1 条：指向 literature_note 或 lab_note）

可选：

- `tags[]`

## Output（最小内容结构）

- Definition / Claim（这条知识是什么）
- Why it matters（适用场景/边界）
- How to use（步骤/建议）
- Evidence（链接列表，必须存在）
- Related（相关 evergreen）

## Rules

- `type: evergreen_note`，并包含 `domain`、`status: draft`。
- evergreen 必须能回链到至少 1 条证据（literature 或 lab），否则质量闸门应失败。

