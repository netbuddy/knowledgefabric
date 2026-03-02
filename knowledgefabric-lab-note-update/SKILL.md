---
name: knowledgefabric-lab-note-update
description: 更新实验/复现记录（lab_note）：当用户要补充步骤、修复复现条件、追加结果/产物链接时，用它对既有 lab_note 做增量更新并保持 evidence_level 一致。
---

# KnowledgeFabric Lab Note Update

增量更新 `lab_note`，不重写整篇。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `domain`
- `lab_ref`
- `changes`

