---
name: knowledgefabric-output-blog-update
description: 更新博客输出（output_blog）：当用户要补充段落、替换结论、修订引用或改进结构时，用它对既有博客草稿做增量更新并执行质量闸门。
---

# KnowledgeFabric Output Blog Update

对既有 `output_blog` 做增量修订。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `output_ref`（路径或标题）
- `changes`

