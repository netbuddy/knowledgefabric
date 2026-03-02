---
name: knowledgefabric-contract-check
description: 知识库契约自检：检查 `99_System/AGENT_MANIFEST.yaml` / `99_System/SCHEMA.md` / 索引入口 / 排除路径 / 冲突文件，输出可执行的风险与修复建议；默认只读，不写入业务内容。
---

# KnowledgeFabric Contract Check

在任何写入/移动/批量操作前，先确认知识库“可机器理解且可安全写入”。

## Hard Rules

- 默认只读检查；除非用户明确要求“自动修复缺失文件/创建骨架”，否则不落盘。
- 发现冲突/风险时，先停下来输出清单，等待确认再继续写入类动作。

## Checks（最小集）

1. 顶层目录存在性（`00_Inbox/10_Projects/20_Areas/30_Resources/40_Outputs/99_System`）
2. 契约文件存在性：
   - `99_System/AGENT_MANIFEST.yaml`
   - `99_System/SCHEMA.md`
3. 索引入口存在性（按 manifest 的 entrypoints）
4. 排除路径规则（至少包含 `.git/**`、`.obsidian/cache/**`、`**/*.sync-conflict-*`）
5. 冲突文件扫描（`.sync-conflict-*`、明显的临时文件、大小写冲突风险提示）

## Output

- `contract_status`: `ok` | `warn` | `block`
- `issues[]`: 每项包含 `severity`、`path`、`reason`、`suggested_fix`
- `assumptions`: 若 manifest/schema 缺失时使用的最小默认假设

## Bootstrap（首次运行建议）

当检测到以下任一文件缺失时：

- `99_System/AGENT_MANIFEST.yaml`
- `99_System/SCHEMA.md`

必须返回 `contract_status: block`，并在 `issues[].suggested_fix` 中同时给出两种可执行选项（默认不落盘，等待用户确认）：

1) **参考实现（可选，不绑定平台）**  
   - 若知识库仓库内存在初始化脚本（例如 `internal-docs/scripts/init-obsidian-vault.sh`），建议先运行它来生成 `99_System/*` 骨架与索引入口。

2) **平台无关最小骨架（待用户确认后创建）**  
   - `99_System/AGENT_MANIFEST.yaml`（最小骨架）：
     ```yaml
     vault:
       name: my-knowledge-base
       version: 1
     directories:
       inbox: "00_Inbox"
       projects: "10_Projects"
       areas: "20_Areas"
       resources: "30_Resources"
       outputs: "40_Outputs"
       archive: "50_Archive"
       system: "99_System"
     entrypoints:
       start_here: "99_System/00_StartHere.md"
       indexes:
         projects: "99_System/Indexes/Projects_INDEX.md"
         areas: "99_System/Indexes/Areas_INDEX.md"
         resources: "99_System/Indexes/Resources_INDEX.md"
         outputs: "99_System/Indexes/Outputs_INDEX.md"
       schema: "99_System/SCHEMA.md"
     exclusions:
       path_globs:
         - ".git/**"
         - ".obsidian/cache/**"
         - ".obsidian/workspace*"
         - "**/*.sync-conflict-*"
         - "**/.stversions/**"
     ```
   - `99_System/SCHEMA.md`（最小骨架）：
     ```markdown
     # Frontmatter schema (minimal)

     必填字段：`type`, `status`, `created`, `updated`
     路由字段（按 type 至少一个）：`project` 或 `area` 或 `domain`
     ```

## References

- `../obsidian-vault-operator/references/vault-contract.md`
