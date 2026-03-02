---
name: knowledgefabric-lab-note-create
description: 创建实验/复现记录（lab_note）：当用户要记录一次可复现的学习/实验（环境、步骤、结果、坑）并设置证据等级时，用它生成 lab_note 并按两阶段写入落盘。
---

# KnowledgeFabric Lab Note Create

创建一条 `lab_note`（实践与复现记录）。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-route`
- `knowledgefabric-draft-write`
- `knowledgefabric-promote`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `domain`
- `title_or_slug`
- `evidence_level`（note/standard/reproducible）

可选：

- `repo_or_workspace_ref`
- `commands[]`
- `artifacts[]`（日志/截图/链接）

## Output（最小内容结构）

- Goal
- Environment（版本/平台/依赖）
- Steps（可复制）
- Results（成功/失败信号）
- Pitfalls（坑与修复）
- Links（相关 literature/evergreen/output）

## Rules

- `type: lab_note`，并包含 `domain`、`status: draft`、`evidence_level`。
- 当 `evidence_level: reproducible`：必须包含可复现入口（例如 docker compose/脚本/seed/运行说明）。

