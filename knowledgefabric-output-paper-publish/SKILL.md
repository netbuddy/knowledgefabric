---
name: knowledgefabric-output-paper-publish
description: 发布论文/报告输出（output_paper）：当用户确认稿件已定稿/可投稿/可交付时，用它将 status 推进到 published、补齐 References/证据链，并更新 Outputs 索引。
---

# KnowledgeFabric Output Paper Publish

将 `output_paper` 置为发布态（知识库内的“定稿/可交付”）。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `output_ref`

## Rules

- 发布前必须保证 References 完整且可追溯。
- 将 `status` 更新为 `published`，并更新索引。

