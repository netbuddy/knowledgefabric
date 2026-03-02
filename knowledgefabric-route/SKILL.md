---
name: knowledgefabric-route
description: 将已确定的 `note_type + 元数据` 映射为目标目录与文件名：优先使用 `AGENT_MANIFEST.yaml` 的 `routing.type_map`；歧义时输出 2-3 个候选并要求确认。
---

# KnowledgeFabric Route

把“内容是什么（type）”稳定映射为“写到哪里（path）”。

## Hard Rules

- 必须优先使用 `99_System/AGENT_MANIFEST.yaml` 的路由映射；缺失时再用最小默认规则。
- 歧义时必须给出候选路径并等待用户确认后再落盘。

## Inputs

- `kb_root`
- `note_type`
- `metadata`：至少包含 `project|area|domain|year` 中的相关字段

## Output

- `target_dir`
- `target_filename`
- `routing_confidence`（0~1）
- `candidates[]`（若歧义）

## Default Heuristics（manifest 缺失时）

- 若存在 `project`：`10_Projects/{project}/...`（BI→`10_Backlog`，Task→`30_Tasks`，Spec/ADR→`20_Spec`）
- 否则：
  - 标准/流程/清单 => `20_Areas/{area}/...`
  - 可复用知识/来源 => `30_Resources/{domain}/...`
  - 成品输出 => `40_Outputs/{channel}/{year}/...`
- 不确定 => `00_Inbox/90_Untriaged/`

## References

- `../obsidian-vault-operator/references/routing-policy.md`
