---
name: knowledgefabric-project-slo-update
description: 项目 SLO/可观测更新：当用户要定义或修订成功/失败信号、指标阈值、告警规则、仪表盘链接时，用它创建或更新项目的 SLO/observability 文档，并回链到相关 Task/Runbook。
---

# KnowledgeFabric Project SLO Update

把“如何判断成功/失败”写成机器与人都能执行的观测契约。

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
- `signals`：成功/失败信号（指标/日志/告警/链路追踪），可结构化列点

可选：

- `slo_ref`：目标 SLO 文件（若已存在）
- `related_task_refs[]`
- `dashboards[]` / `alerts[]`（URL）

## Rules

- 若 SLO 文档不存在：走两阶段写入创建并补齐最小结构（success/failure signals）。
- 若已存在：增量更新（避免重写整篇）。
- 至少包含：success signal、failure signal、measurement source（例如 dashboard/alert 链接）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
