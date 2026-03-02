---
name: knowledgefabric-evergreen-note-update
description: 更新可复用知识笔记（evergreen_note）：当用户要修订结论、补充反例/边界、或新增证据回链时，用它对既有 evergreen_note 做最小增量更新并校验证据链。
---

# KnowledgeFabric Evergreen Note Update

增量更新 `evergreen_note`，并确保证据链仍然成立。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `domain`
- `evergreen_ref`
- `changes`

