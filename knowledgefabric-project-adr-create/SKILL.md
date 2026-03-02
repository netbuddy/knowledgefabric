---
name: knowledgefabric-project-adr-create
description: 只创建一个 ADR（架构决策记录）：写清 context/decision/consequences/alternatives，并与 Spec/Task 建立互链；不做实现。
---

# Project ADR Create

用最小结构记录关键决策，保证未来可追溯。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-route`
- `knowledgefabric-draft-write`
- `knowledgefabric-promote`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `project`
- `title_or_slug`

可选：

- `adr_id`（如 `ADR-0012` 或 `0012`）
- `related_spec_links[]`
- `related_task_links[]`

## Hard Rules

- ADR 必须写 alternatives（至少 1 个）与 tradeoffs。
- ADR 必须能被 Task 引用（链接稳定、路径稳定）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
