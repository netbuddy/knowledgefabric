---
name: knowledgefabric-draft-write
description: 两阶段写入的阶段 1：把已生成的内容写入类型化草稿桶（`00_Inbox/...`），补齐必要 frontmatter（例如 `status: draft`），并返回 draft 路径；不做“最终落位”。
---

# KnowledgeFabric Draft Write

只负责把内容**安全落到草稿桶**，用于降低误路由与低置信写入风险。

## Hard Rules

- 只能写入 `00_Inbox/` 下的草稿桶（由 manifest 的 `routing.draft_buckets` 决定）。
- 必须保证 frontmatter 至少包含：`type`、`status: draft`、以及 `project|area|domain` 的相关字段。
- 不更新最终索引（索引更新交给 `knowledgefabric-index-update`）。

## Inputs

- `kb_root`
- `draft_bucket_kind`: `project|area|resource|output|unresolved`
- `filename`（若缺失则生成安全默认名）
- `content`（完整 Markdown，含 frontmatter）

## Output

- `draft_path`

## References

- `../obsidian-vault-operator/references/routing-policy.md`
