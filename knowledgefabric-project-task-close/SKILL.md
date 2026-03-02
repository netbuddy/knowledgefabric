---
name: knowledgefabric-project-task-close
description: 只关闭一个 Task：在证据齐全后把 `status` 置为 done，并更新项目 INDEX 的活跃任务列表；不做实现、不补证据。
---

# Project Task Close

将 Task 从 in_progress 变为 done，并保持索引与回链一致。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `project`
- `task_ref`

## Hard Rules

- 若证据不齐全：必须返回缺失清单，禁止直接 done。
- 关闭后必须更新项目 `INDEX.md`（或 manifest 指定的项目入口索引）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
