---
name: knowledgefabric-index-update
description: 只负责更新索引页（INDEX/MOC）：把新建/更新的 note 挂到对应入口索引（Projects/Areas/Resources/Outputs 或项目内 INDEX）；不生成正文内容。
---

# KnowledgeFabric Index Update

把“新内容”接入“可导航入口”，避免知识库变成一堆孤岛文件。

## Hard Rules

- 只改索引类文件（`INDEX.md`、`*_INDEX.md`、MOC）。
- 不重写大量索引结构；最小增量更新（追加链接即可）。

## Inputs

- `kb_root`
- `note_path`（最终路径）
- `index_targets[]`（若缺失则从 manifest 推断）

## Output

- `updated_indexes[]`

## References

- `../obsidian-vault-operator/references/note-templates.md`
