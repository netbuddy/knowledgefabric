---
name: knowledgefabric-project-backlog-update
description: 只更新一个 Backlog Item（BI）：修改验收/约束/状态/关联 Task 链接，并保持索引一致；不创建新的 Task（除非用户明确要求）。
---

# Project Backlog Update

对既有 BI 做最小增量更新。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `project`
- `bi_ref`（BI 文件路径或 BI id）
- `changes`（结构化变更：字段/段落）

## Hard Rules

- 不重写整篇 BI；保持变更可审计。
- 若 BI 关联了 Task，必须维护互链一致性（BI <-> Task）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
