---
name: knowledgefabric-project-task-create
description: 只创建一个纵向切片 Task：生成 `30_Tasks/T-xxxx-<slug>/task.md`（或草稿等价物）并登记索引，回链到对应 BI；不负责填证据。
---

# Project Task Create

Task 是最小可交付闭环单元，必须包含“验收 + 约束引用 + 证据入口 + 发布/回滚 + 观测点”的骨架。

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
- `task_title_or_slug`

可选：

- `task_id`（如 `T-0042`）
- `bi_ref`（推荐：BI 路径或 id）
- `spec_links[]`（UN/PR/NFR/ADR/contracts）

## Output（task.md 最小结构）

必须包含：

- Entry & Constraints（BI / agreements / spec 链接）
- Scope（Do / Not do）
- Acceptance（可验证）
- Implementation Entry（Repo/PR/Commit 占位）
- Test Evidence（占位）
- Rollout/Rollback（占位或模板）
- Observability（success/failure signal 占位）

## Hard Rules

- `type: task` 且 `status: draft`（草稿阶段）。
- 必须登记到 `30_Tasks/INDEX.md`，并回链 BI（若提供）。
- 只创建骨架；不要把“证据/实现细节”写满，证据更新走 `knowledgefabric-project-task-evidence-update`。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
