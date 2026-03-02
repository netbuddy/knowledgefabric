---
name: knowledgefabric-project-triage
description: FIRST STEP（软件交付项目）：当用户提到 backlog/BI、task/T、spec(PRD/NFR)、ADR、release/runbook、SLO/observability、incident/postmortem，但没给足 project/id/path 或不确定下一步 skill 时，用它确认项目上下文并选择唯一的 knowledgefabric-project-* micro-skill 与最小必填字段；不写正文、不落盘。
---

# KnowledgeFabric Project Triage

专门处理“软件工程交付”场景的入口路由，避免把项目 playbook 塞进通用 vault skill。

## Hard Rules

- 不创建/修改/移动任何文件。
- 不在缺少项目上下文时继续：必须先确认 `project`（项目目录名或路径）。

## Trigger Phrases（触发示例）

- “创建/更新一个 BI（需求/缺陷/行动项）”
- “把 BI 拆成 Task / 新建一个 Task”
- “补充 PR/commit/CI/测试/日志/指标证据”
- “关闭这个 Task”
- “写 PRD/NFR/约束（Spec）/写 ADR”
- “补充发布/回滚/验证步骤（runbook）”
- “定义成功/失败信号、告警阈值（SLO/observability）”
- “为事故写复盘（postmortem）并回流行动项”

## Non-goals（不要用它做什么）

- 非软件交付项目（例如纯学习/论文写作/生活事务）=> 回到 `knowledgefabric-triage`。

## Inputs（最小）

- `kb_root`
- `request`

## Output

- `project`（项目目录名，例如 `2026-002_agent-code-review-pilot`）
- `operation`：
  - `backlog_create|backlog_update`
  - `task_create|task_evidence_update|task_close`
  - `spec_create|adr_create`
  - `runbook_update|slo_update|postmortem_create`（可选）
- `required_metadata`（例如 `bi_id` / `task_id` / `slug` / `spec_kind`）
- `next_skills`（必须具体到 skill 名）

## Routing Hints

- “新需求/缺陷/行动项/我要做 X” => backlog
- “把 BI 变成可交付闭环/开始做/拆任务” => task_create
- “补 PR/CI/测试/日志/指标证据” => task_evidence_update
- “这个任务完成了/关闭” => task_close
- “需要约束真源/写 PRD/写 NFR/写 ADR” => spec/adr
- “发布/回滚/验证怎么做” => runbook_update
- “成功/失败信号是什么、阈值、告警、仪表盘” => slo_update
- “事故复盘、根因、行动项回流” => postmortem_create

## Operation → Next Skill（必须唯一）

- `backlog_create` → `knowledgefabric-project-backlog-create`
- `backlog_update` → `knowledgefabric-project-backlog-update`
- `task_create` → `knowledgefabric-project-task-create`
- `task_evidence_update` → `knowledgefabric-project-task-evidence-update`
- `task_close` → `knowledgefabric-project-task-close`
- `spec_create` → `knowledgefabric-project-spec-create`
- `adr_create` → `knowledgefabric-project-adr-create`
- `runbook_update` → `knowledgefabric-project-runbook-update`
- `slo_update` → `knowledgefabric-project-slo-update`
- `postmortem_create` → `knowledgefabric-project-postmortem-create`

## References

- `../obsidian-vault-operator/references/project-task-playbook.md`
