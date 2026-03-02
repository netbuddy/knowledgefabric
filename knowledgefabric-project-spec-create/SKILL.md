---
name: knowledgefabric-project-spec-create
description: 只创建一条 Spec（UN/PR/NFR/…）：one file per requirement，并更新对应 `20_Spec/*/INDEX.md`；不创建 BI/Task（除非用户明确要求）。
---

# Project Spec Create

把约束写成“可引用的真源文件”，让 BI/Task 只引用，不复制。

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
- `spec_kind`: `user_needs|prd|tech_requirements`
- `title_or_slug`

可选：

- `spec_id`（如 `NFR-000123`）
- `acceptance[]` / `constraints[]`

## Hard Rules

- 必须 one file per requirement（不要写成一个巨大合集文件）。
- 必须更新对应子域的 `INDEX.md`（导航聚合，正文在 spec 文件中）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
