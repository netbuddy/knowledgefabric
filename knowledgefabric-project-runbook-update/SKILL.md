---
name: knowledgefabric-project-runbook-update
description: 项目 Runbook 更新：当用户要补充/修订发布与回滚步骤、验证清单、应急手册或操作说明时，用它在 project 的 runbook 位置创建或更新 runbook，并保持索引与质量闸门一致。
---

# KnowledgeFabric Project Runbook Update

维护项目运行手册（runbook），把“上线怎么做/怎么验证/怎么回滚”沉淀为可复用、可审计的知识资产。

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
- `changes`：要补充或修订的内容（结构化要点或 Markdown 片段）

可选：

- `runbook_ref`：目标 runbook 文件（若已存在；可用路径或名称）
- `scope`：`release|rollback|verification|incident`（便于定位要改的段落）

## Output

- `final_path`
- `updated_indexes[]`

## Rules

- 若 runbook 不存在：走两阶段写入（draft → promote）创建最小骨架，再写入内容。
- 若 runbook 已存在：在目标文件内做最小增量更新（仍需执行 `knowledgefabric-index-update` 与 `knowledgefabric-quality-gate`）。
- runbook 必须包含至少：发布步骤、验证步骤、回滚步骤（可先写占位，但不能缺失章节）。

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
