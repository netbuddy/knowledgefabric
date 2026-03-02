---
name: knowledgefabric-learning-triage
description: FIRST STEP（学习/研究沉淀）：当用户要做阅读笔记(literature)、沉淀可复用知识(evergreen)、记录实验复现(lab)，但没给足 domain/source/url 或不确定下一步 skill 时，用它选择唯一的 knowledgefabric-* micro-skill 与最小必填字段；不写正文、不落盘。
---

# KnowledgeFabric Learning Triage

将“学习/研究”请求分诊到具体产物（literature/evergreen/lab）的创建或更新 micro-skill。

## Hard Rules

- 不创建/修改/移动任何文件。
- 不在缺少知识域上下文时继续：若用户未给 `domain`，必须输出 `domain_candidates[]` 并要求用户确认其一后再落盘。

## Inputs（最小）

- `kb_root`
- `request`

## Output

- `domain`（若用户已确认；否则留空）
- `domain_candidates[]`（当 `domain` 缺失或不确定时必须给出 2-3 个候选）
- `domain_confidence`（0~1，基于 request 与现有 domain 的匹配置信度）
- `domain_action`: `use_existing | suggest_create | needs_confirmation`
- `operation`：
  - `research_note_create|research_note_update`
  - `literature_note_create|literature_note_update`
  - `evergreen_note_create|evergreen_note_update`
  - `lab_note_create|lab_note_update`
- `required_metadata`（例如 `source_url|doi`、`title_or_slug`、`evidence_level`）
- `next_skills`

## Domain Resolution（推荐规则）

> 目标：降低自然语言触发难度（允许模糊表达），但把“结构性变更（新 domain）”推迟到用户确认。

1) **若用户显式提供 domain**：优先使用，`domain_action: use_existing`（除非与 request 明显冲突）。

2) **若 request 明显是“深度研究/拆解/源码走读某个 AI Agent 框架”**：
   - 默认建议 stable domain：`agent-frameworks`
   - 将具体框架名写入笔记元数据（如 `subject`）与目录 slug（例如 `15_Research/{framework_slug}/`）
   - `domain_action: needs_confirmation`（若用户未确认 domain）

3) **若无法判定 domain 或现有 domain 不匹配**：
   - 输出 `domain_candidates[]`（2-3 个）
   - 同时给出 “创建新 domain” 的建议项，但必须标注为 `suggest_create` 且等待用户确认后再落盘

## 常见候选 domain（示例）

- `agent-frameworks`：深度研究 AI Agent 框架（编排/状态/工具/记忆/观测/评测）
- `software-architecture`：学习架构方法论（C4/arc42/ADR/质量属性）
- `llm-systems`：偏 LLM 应用与系统工程（RAG/Serving/Evals/Tracing）

## Operation → Next Skill（必须唯一）

- `research_note_create` → `knowledgefabric-research-note-create`
- `research_note_update` → `knowledgefabric-research-note-update`
- `literature_note_create` → `knowledgefabric-literature-note-create`
- `literature_note_update` → `knowledgefabric-literature-note-update`
- `evergreen_note_create` → `knowledgefabric-evergreen-note-create`
- `evergreen_note_update` → `knowledgefabric-evergreen-note-update`
- `lab_note_create` → `knowledgefabric-lab-note-create`
- `lab_note_update` → `knowledgefabric-lab-note-update`
