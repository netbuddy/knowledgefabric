---
name: knowledgefabric-output-blog-publish
description: 发布博客输出（output_blog）：当用户确认内容已完成并要“发布/定稿”时，用它将 status 推进到 published、补齐 References/证据链，并更新 Outputs 索引。
---

# KnowledgeFabric Output Blog Publish

将 `output_blog` 从草稿推进到发布态（不负责对外发布到网站，只负责知识库内“定稿/可交付”）。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `output_ref`

可选：

- `citation_level`

## Rules

- 发布前必须确保至少一条证据链（链接到 literature/evergreen/lab 或 project task evidence）。
- 将 `status` 更新为 `published`，并在索引中标注为已发布。

