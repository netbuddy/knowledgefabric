---
name: knowledgefabric-triage
description: FIRST STEP 路由/分诊：当用户不知道该用哪个 skill、要产出什么 artifact、或“这份内容该放哪里/怎么归档/怎么开始”时，用它把请求结构化为 domain + artifact type + 最小必填字段 + 2-3 个候选落点 + next micro-skills；不写正文、不落盘。
---

# KnowledgeFabric Triage

将用户请求路由为“要生成/更新的产物类型（`type`）+ 最小元数据 + 候选路径 + 后续 skill 链路”，让 Orchestrator 能稳定编排，不把一切塞进单个大 skill。

## Hard Rules

- 不创建/修改/移动任何文件（不落盘）。
- 不在缺少最小字段时“强行猜测写入”，必须先补齐字段或输出候选路径等待确认。

## Trigger Phrases（触发示例）

- “我不知道该用哪个 skill/从哪开始”
- “这份文档/笔记应该放哪里？怎么归档？”
- “把这个链接/内容整理进知识库”
- “我要产出一份 PRD/研究笔记/输出文章，但不确定类型和目录”
- “读完一篇文章/论文，想做 literature note / evergreen / lab 记录”
- “要写博客/论文草稿，但不确定下一步流程”

## Non-goals（不要用它做什么）

- 用户已经给出明确的 `artifact type` + 目标路径，并要求直接写入/更新（此时直接走对应 micro-skill + route/write/promote）。

## Domain-Specific Triage（推荐）

- 学习/研究沉淀（literature/evergreen/lab）优先使用：`knowledgefabric-learning-triage`
- 写作/发布（output_blog/output_paper）优先使用：`knowledgefabric-writing-triage`
- 软件交付项目（BI/T/Spec/ADR/Runbook/SLO/Postmortem）优先使用：`knowledgefabric-project-triage`

补充约定（降低自然语言触发难度）：

- 先允许通过 `auto_match` 命中合适的 workflow/playbook skill；但在落盘前必须走 triage 输出候选并让用户确认关键路由字段（尤其是 `domain`）。
- 当用户描述为“深度研究/剖析/走读某个 AI Agent 框架”，即使未给 domain，也应优先建议 stable domain：`agent-frameworks`（由 `knowledgefabric-learning-triage` 输出候选并确认），避免 domain 爆炸。

## Inputs（最小）

- `kb_root`：知识库根目录路径（例如 Obsidian、Logseq、Joplin、或任意 Markdown 知识库的根目录）
- `request`：用户意图（原始自然语言）

可选：

- `project` / `area` / `domain`
- `output_kind`（blog/paper/report/…）
- `evidence_level`（note/standard/reproducible）
- `citation_level`（minimal/zotero/bibtex）

## Output（必须结构化）

输出一个 `TriageResult`：

- `workflow_domain`：`project` | `learning` | `writing` | `ops` | `other`
- `intent`：`create` | `update` | `review` | `promote` | `index`
- `note_type`：例如 `backlog_item` / `task` / `literature_note` / `evergreen_note` / `output_blog` …
- `required_metadata`：例如 `project/id/status` 或 `domain/source_url` …
- `candidate_paths`：2-3 个候选（若存在歧义）
- `next_skills`：建议链路（必须具体到 skill 名）

## Workflow

1. 读取 `99_System/AGENT_MANIFEST.yaml` 与 `99_System/SCHEMA.md` 的存在性（不需要深读，存在即可；深读交给 `knowledgefabric-contract-check`）。
2. 识别 `workflow_domain`：
   - 明确项目交付（BI/Task/Spec/ADR/PR/上线/回滚）=> `project`
   - 明确学习/阅读/实验/沉淀知识 => `learning`
   - 明确论文/报告/对外成稿 => `writing`
   - 运行/事故/复盘/SLO/告警 => `ops`
3. 选择 `note_type`（优先让用户显式确认；否则给 2-3 个候选）。
4. 补齐最小字段：只问“最少、最关键”的 1~3 个问题（例如 `project` 名称/路径、期望输出、是否需要可复现证据）。
5. 输出 `TriageResult`，并给出推荐 `next_skills`：
   - 常见链路（写入类）：`knowledgefabric-contract-check` →（domain micro-skill 生成正文）→ `knowledgefabric-route` → `knowledgefabric-draft-write` → `knowledgefabric-promote` → `knowledgefabric-index-update` → `knowledgefabric-quality-gate`

## References

- `../obsidian-vault-operator/references/routing-policy.md`
- `../obsidian-vault-operator/references/vault-contract.md`
