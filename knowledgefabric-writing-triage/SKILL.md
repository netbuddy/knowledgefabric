---
name: knowledgefabric-writing-triage
description: FIRST STEP（写作/发布）：当用户要起草/修订/发布 blog/paper/report 等输出，但没给足 channel/year/读者/引用要求或不确定下一步 skill 时，用它选择唯一的 knowledgefabric-output-* micro-skill 与最小必填字段；不写正文、不落盘。
---

# KnowledgeFabric Writing Triage

将“写作/输出”请求分诊到具体产物（output_blog/output_paper）的 draft/update/publish micro-skill。

## Hard Rules

- 不创建/修改/移动任何文件。
- 必须先确认输出类型与基本路由字段（至少 `channel` 或 `year`）。

## Inputs（最小）

- `kb_root`
- `request`

## Output

- `operation`：
  - `output_blog_draft|output_blog_update|output_blog_publish`
  - `output_paper_draft|output_paper_update|output_paper_publish`
- `required_metadata`（例如 `year`、`citation_level`、`source_links[]`）
- `next_skills`

## Operation → Next Skill（必须唯一）

- `output_blog_draft` → `knowledgefabric-output-blog-draft`
- `output_blog_update` → `knowledgefabric-output-blog-update`
- `output_blog_publish` → `knowledgefabric-output-blog-publish`
- `output_paper_draft` → `knowledgefabric-output-paper-draft`
- `output_paper_update` → `knowledgefabric-output-paper-update`
- `output_paper_publish` → `knowledgefabric-output-paper-publish`

