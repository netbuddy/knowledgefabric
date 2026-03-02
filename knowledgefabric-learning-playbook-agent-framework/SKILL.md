---
name: knowledgefabric-learning-playbook-agent-framework
description: Playbook（编排建议，不直接落盘正文）：用于系统化深潜一个开源 AI Agent 框架，输出“混合方案”目录骨架、笔记链路（literature→lab→research→evergreen）、以及推荐生成的 .base/.canvas 视图清单。
---

# Learning Playbook: Deep Dive an Agent Framework

本 skill 只输出“可执行编排建议”和“目录/视图清单”，不直接写入正文内容（落盘由对应 micro-skill 完成）。

## Inputs（最小）

- `kb_root`
- `domain`（可选；默认建议：`agent-frameworks`）
- `framework_name`

可选：

- `repo_url`
- `docs_urls[]`
- `version_hint`（tag/commit）

## Outputs

- `recommended_structure`（混合方案：Overview + 模块化研究）
- `note_pipeline`（literature→lab→research→evergreen）
- `view_set`（`.base` / `.canvas`）
- `next_skills`
- `domain_resolution`（当 domain 缺失/不匹配时：候选与创建建议）

## Recommended Structure（Hybrid）

每个框架一个目录（在 `15_Research/{framework_slug}/`）：

- `00_overview.md`（全局地图：模块、数据流、关键取舍、学习路线）
- `10_architecture/`（静态结构：模块职责、接口契约）
- `20_runtime/`（关键运行时场景：调度/编排/规划、状态机、持久化/回放、人类介入点、多 Agent 协作）
- `30_tools/`（工具接口/协议、执行器、沙箱与权限、注入/越权的安全边界）
- `40_memory/`（记忆与检索：RAG/索引、压缩/摘要、上下文污染控制、状态与长期记忆的取舍）
- `50_observability/`（日志/追踪、成本与性能、评测/回归、可重复的“成功信号/失败信号”）
- `60_extensions/`（插件机制、扩展点、二次开发 API）
- `90_appendix/`（术语表、参考、代码索引）

> `00_overview.md` 是单文件优势；其余模块目录保证深度细节可维护。

可选（当框架复杂度足够高、且你需要把材料“独立做成体系”时再加）：

- `70_evaluation/`（评测体系：基准/数据集、评分函数、回归用例、对比实验）
- `80_security/`（安全体系：威胁模型、提示注入/数据外泄、权限模型、沙箱策略、供应链风险）
- `85_deployment/`（交付与运行：部署形态、扩缩容、多租户、SLO/告警、成本控制）

## Structure Evolution Policy（必须允许结构演进）

上述结构是**默认地图**，不是“宇宙真理”。在深度研究中经常会出现：

- 某个框架有一个“大模块”放不进现有目录；
- 或者多个框架反复出现同一类新模块（例如：`evals`、`security`、`human-in-the-loop`、`distributed runtime`）。

此时的推荐行为（KnowledgeFabric-first）：

1) **先提示用户并给出 dry-run**：新增目录候选名（建议 `NN_<topic>/`）+ 将更新哪些笔记/索引/视图。  
2) 用户确认后：  
   - 新增目录（只加最少骨架，不一次性铺满）；  
   - 更新该框架的 `00_overview.md`（模块地图与导航链接）；  
   - 更新 `15_Research/INDEX.md`（把框架挂到 Research Index）；  
   - 如该模式可复用：对本 skill 的 `## Recommended Structure（Hybrid）` 做最小增量更新（避免目录爆炸）。

## Domain Resolution（关键：避免 domain 爆炸）

当用户说“深度研究/深入剖析/源码走读 xxx 框架”，但未显式给出 domain 时：

1) **默认建议 stable domain：`agent-frameworks`**  
   - 原因：这类内容几乎总是“框架深潜”，更适合在同一知识域累积对比、共用 `.base/.canvas` 视图与索引入口。
2) 只有当用户明确表达研究对象并非“Agent 框架”（例如数据库内核、编译器、协议标准等），再建议创建新 domain。

当 domain 不存在或不匹配时，输出 `domain_resolution`：

- `domain_candidates[]`：2-3 个候选（含 `agent-frameworks`）
- `create_domain_suggestion`：若确需新 domain，给出候选 slug + 将创建的最小骨架（目录 + INDEX + _views）清单
- `requires_confirmation: true`

## Note Pipeline（建议链路）

1) 文档/论文/标准 → `literature_note`（可追溯引用）
2) 最小跑通/复现机制 → `lab_note`（可复制步骤）
3) 机制深潜/代码走读 → `research_note`（模块化）
4) 稳定可复用结论 → `evergreen_note`（强证据回链）

## View Set

- 1 个 `.base`：框架清单 + 进度（overview/research/lab/evergreen 完成度）+ 关键维度对比
- 1 个 `.canvas`：框架-机制-证据的关系图谱入口（链接到 overview/research/lab/literature）

## Next Skills

- 若 domain 缺失/不确定：先调用 `knowledgefabric-learning-triage` 输出 `domain_candidates[]` 等待用户确认。
- `knowledgefabric-learning-triage`（分诊）
- `knowledgefabric-literature-note-create`
- `knowledgefabric-lab-note-create`
- `knowledgefabric-research-note-create`
- `knowledgefabric-evergreen-note-create`
- 视图：`obsidian-bases` / `json-canvas`
