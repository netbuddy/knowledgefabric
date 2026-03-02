---
name: knowledgefabric-research-note-create
description: 创建研究/深潜笔记（research_note）：当你要对一个开源框架/系统做模块级剖析、代码走读、机制验证与优缺点总结时，用它生成 research_note 并按两阶段写入落盘与索引。
---

# KnowledgeFabric Research Note Create

创建一条 `research_note`，目标是“能支撑你复刻实现/做架构取舍”的深度剖析笔记，而不是泛泛摘要。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-route`
- `knowledgefabric-draft-write`
- `knowledgefabric-promote`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `domain`
- `title_or_slug`

可选但强烈推荐：

- `subject`（框架名/组件名）
- `version`（版本/commit/tag）
- `upstream_repo`
- `upstream_docs`
- `evidence_links[]`（指向 literature_note / lab_note / issue / PR 等）

## Output（最小内容结构）

- Overview（这篇研究要解决什么问题）
- Architecture Map（模块/职责/数据流；可链接到 `.canvas`）
- Key Mechanisms（机制：状态/记忆/编排/工具调用/安全/观测等）
- Tradeoffs（优缺点与适用边界：至少 5 条、尽量可验证）
- Extension Points（扩展点/插件机制/接口契约）
- Failure Modes（常见失败模式：并发/一致性/上下文污染/回放不可复现…）
- Evidence（链接列表：必须至少 1 条）
- Next Experiments（建议创建哪些 lab_note 来验证机制）

## Visualization Rules（Mermaid-first）

- research_note 默认是“可复刻实现”的工程文档，必须包含 Mermaid 图谱，不可仅文字描述。
- 最低要求：
  - 至少 `3` 张 Mermaid 图
  - 且覆盖至少 `2` 种图类型（例如 `flowchart + sequenceDiagram`）
- 推荐映射：
  - Architecture Map -> `flowchart`
  - Key Mechanisms（状态/编排）-> `stateDiagram-v2`
  - Tool/API 交互 -> `sequenceDiagram`
  - Data Model -> `classDiagram` 或 `erDiagram`
- 每张图应有简短标题与解释，并在正文中回链相关章节（避免“图文脱节”）。

## Rules

- `type: research_note`，并包含 `domain`、`status: draft`。
- research_note 必须能回链到至少 1 条证据（literature/lab/issue/PR/代码位置等），否则质量闸门应失败。
