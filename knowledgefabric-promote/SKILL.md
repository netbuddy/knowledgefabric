---
name: knowledgefabric-promote
description: 两阶段写入的阶段 2：把草稿（文件或目录）提升到目标路径；执行必要的重命名/移动；并触发索引更新与质量闸门。
---

# KnowledgeFabric Promote

将草稿从 `00_Inbox/...` 提升到正式目录（Projects/Areas/Resources/Outputs）。

## Hard Rules

- 升级前必须确保目标路径已确认（用户确认或 `routing_confidence` 足够高）。
- 升级后必须调用：
  - `knowledgefabric-index-update`（最少加链接）
  - `knowledgefabric-quality-gate`（schema/path/link 校验）

## Inputs

- `kb_root`
- `draft_path`
- `target_path`

## Output

- `final_path`
- `updated_indexes[]`

## References

- `../obsidian-vault-operator/references/routing-policy.md`
