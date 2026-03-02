---
name: knowledgefabric-project-task-evidence-update
description: 只更新 Task 的“证据与运行影响”部分：PR/commit/CI/测试报告/日志/指标/发布与回滚验证；不修改 Task 的核心验收与范围（除非用户明确要求）。
---

# Project Task Evidence Update

把“做过了”变成“可审计证据链”。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `project`
- `task_ref`（task.md 路径或 task id）
- `evidence`（结构化：PR/commit/CI/metrics/logs/rollout）

## Hard Rules

- 默认只追加/更新证据区块，不改动 Acceptance/Scope。
- 证据必须可点击（URL）或可定位（repo/path/commit）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
