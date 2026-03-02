---
name: knowledgefabric-project-backlog-create
description: 只创建一个 Backlog Item（BI）：生成 `backlog_item` 正文与 frontmatter，并登记到 `10_Backlog/INDEX.md`；写入必须走两阶段（draft -> promote）。
---

# Project Backlog Create

创建一个 BI（入口清单项），用于描述“目标 + 可验证验收 + 约束引用”，不承诺实现细节。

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

- `bi_id`（若缺失可生成，如 `BI-0042`）
- `acceptance[]`
- `constraints_links[]`（Spec/ADR/agreements）

## Output（要写入的 note 内容）

必须生成一个符合 schema 的 Markdown（含 frontmatter），最小结构：

- Goal
- Acceptance（可验证）
- Constraints（链接到 Spec/ADR/agreements）
- Links（回链 Task/PR/证据入口）

## Hard Rules

- BI 必须是 `type: backlog_item`，且必须包含 `project` 与 `status: draft`（草稿阶段）。
- 必须把 BI 登记到 `10_Backlog/INDEX.md`（通过 `knowledgefabric-index-update`）。
- 不把实现细节塞进 BI；实现证据放在 Task。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
