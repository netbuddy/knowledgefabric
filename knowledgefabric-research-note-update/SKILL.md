---
name: knowledgefabric-research-note-update
description: 更新研究/深潜笔记（research_note）：当你要补充代码走读、更新版本差异、追加实验结论或修订取舍点时，用它对既有 research_note 做最小增量更新并保持证据链完整。
---

# KnowledgeFabric Research Note Update

对既有 `research_note` 做增量更新：补机制细节、补证据、补反例与边界、或更新到新版本。

## Required Sub-skills

- `knowledgefabric-contract-check`
- `knowledgefabric-draft-write`
- `knowledgefabric-promote`
- `knowledgefabric-index-update`
- `knowledgefabric-quality-gate`

## Inputs（最小）

- `kb_root`
- `note_path`（待更新文件路径）
- `changes`（要改什么：新增机制/修订 tradeoffs/补 evidence/补实验…）

## Output（最小）

- `delta_summary`（本次修改点）
- `updated_sections[]`
- `evidence_added[]`（若有）
- `mermaid_added[]`（新增/更新了哪些图：type + section）

## Rules

- 不重写整篇；只做最小必要改动。
- 若新增结论，必须追加对应证据链接（literature/lab/issue/PR/代码位置等）。

## Visualization Rules（Mermaid-first）

- 当变更涉及“架构/状态机/时序/数据模型/故障定位/能力迭代”任一主题时，必须补充 Mermaid 图，而不是只写文字。
- 默认每次更新至少新增或修订 `2` 个 Mermaid 图；复杂机制（多层状态或多参与方时序）建议 `3+`。
- 图类型优先级：
  - 状态相关：`stateDiagram-v2`
  - 交互相关：`sequenceDiagram`
  - 分层/流程相关：`flowchart`
  - 数据结构相关：`classDiagram` / `erDiagram`
- 图与文字必须一一对应：每个 Mermaid 图前后要有“该图解释什么、边界是什么、读图结论是什么”。
- 不允许“孤立图”：新增 Mermaid 后，必须在 `Related` 或正文中建立至少一个相关笔记链接。
