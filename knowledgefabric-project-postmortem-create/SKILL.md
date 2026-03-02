---
name: knowledgefabric-project-postmortem-create
description: 项目复盘创建：当用户要为事故/重大故障/重大回滚创建 postmortem，并把行动项回流到 backlog 时，用它创建 postmortem 文档、建立互链，并输出需要创建的 BI 列表。
---

# KnowledgeFabric Project Postmortem Create

把事故从“口头总结”变成“可追溯证据 + 可执行行动项”。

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
- `incident_summary`：发生了什么（1-3 段）

可选：

- `incident_id`
- `timeline[]`
- `root_cause`（初步）
- `impact`
- `action_items[]`（会回流成 BI 的候选）

## Output

- `postmortem_path`
- `backlog_items_to_create[]`（标题/slug/验收要点）

## Rules

- postmortem 必须包含：impact、timeline、root cause（可先写 “suspected”）、lessons、action items。
- action items 默认不直接写成 Task：应回流为 BI（由 `knowledgefabric-project-backlog-create` 承接）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
