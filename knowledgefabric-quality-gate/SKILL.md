---
name: knowledgefabric-quality-gate
description: 写后质量闸门：校验 frontmatter/schema、必填字段、最终路径与 type_map 一致性、基本链接完整性；发现问题输出可执行的修复清单。
---

# KnowledgeFabric Quality Gate

用机器规则把“看起来写了”变成“可审计、可回滚、可持续维护”。

## Hard Rules

- 不隐式修复；默认输出 `fix_list`，由用户确认后再批量修复（除非用户明确要求自动修复）。
- 若发现写入到了排除路径（如 `.git/`、`.obsidian/cache/`）必须立即停止并提示回滚/移动。

## Checks（最小集）

- Frontmatter 基础字段：`type`、`status`、`created/updated`（若你的 schema 要求）
- 类型字段一致性：`project/area/domain/year/channel` 与 `type` 匹配
- 目录一致性：最终路径符合 `AGENT_MANIFEST.yaml` 的 `routing.type_map`
- 链接一致性：至少包含一个“上游来源”或“下游去向”（按你的 note type 规则）

## Output

- `gate_status`: `pass` | `warn` | `fail`
- `fix_list[]`: 每项包含 `file`、`problem`、`suggested_change`

## References

- `../obsidian-vault-operator/references/vault-contract.md`
