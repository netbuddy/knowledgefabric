# Codex 全局工作约定（以知识库为中心）

本文件用于约束你（AI Agent）在本机上的默认工作方式：**优先围绕知识库读取与沉淀**，让输出可复用、可追溯、可持续迭代。

## 1) 默认知识库（Knowledge Base）根目录

- **Obsidian Vault / 知识库根目录**：`/home/yun/data/note`

> 说明：这里的 “Vault” 仅指知识库目录的 UI 入口（当前用 Obsidian），并不绑定平台；未来可迁移到其它开源知识库工具。

## 2) 信息优先级（先读后查）

当你需要背景信息、已有结论、上下文或历史决策时，按以下优先级取信息：

1. **知识库**（`/home/yun/data/note`）内现有笔记、索引、项目文档（Source of Truth）
2. 当前工作区（repo）内的文档与代码（例如 `docs/`、`internal-docs/`、`README.md`）
3. 互联网资料（仅在知识库/仓库信息不足时再查）

要求：

- 在做任何“结论/方案/判断”之前，**先在知识库里检索**（例如按关键词、ID、项目名、领域名）。
- 使用知识库信息时，优先回链到对应笔记路径（便于追溯）。

## 3) 知识沉淀（默认要回写，但先确认）

当你在对话中形成了新的、可复用的内容（例如：最佳实践、踩坑复盘、读书/论文笔记、实验复现、博客/论文草稿、项目规范等），默认行为：

- **先给出“拟写入清单（dry-run）”**：将新增/更新哪些笔记、各自类型（type）、目标路径、索引更新点。
- **用户确认后再落盘写入**知识库（除非用户明确说“直接写入/更新知识库/落盘”）。

写入知识库时必须做到：

- 按知识库契约（`99_System/AGENT_MANIFEST.yaml` + `99_System/SCHEMA.md`）写 frontmatter。
- 路由（目标目录/命名）优先使用 manifest 的 `routing.type_map`。
- 写后更新对应索引（例如 `99_System/Indexes/*` 或项目内 `INDEX.md`）。

## 4) 技能（Skills）使用优先级（KnowledgeFabric-first）

当任务与知识库写入/路由/校验相关时：

- 默认入口：`knowledgefabric-triage`（不知道用哪个 skill 时先用它做分诊）。
- 领域入口（更具体时优先用）：
  - 软件交付项目：`knowledgefabric-project-triage`
  - 学习/研究沉淀：`knowledgefabric-learning-triage`
  - 写作/发布输出：`knowledgefabric-writing-triage`
- 若 `knowledgefabric-*` skills 不可用：退化为“只读分析 + 给出可执行的手工步骤/命令”，不要假设存在其它一站式 operator。

## 5) 契约缺失时的处理（Bootstrap）

如果目标知识库缺失以下契约文件：

- `99_System/AGENT_MANIFEST.yaml`
- `99_System/SCHEMA.md`

你必须：

1. 明确提示“契约缺失会导致路由/校验不可执行”
2. 给出可执行的 bootstrap 选项（例如建议运行初始化脚本或提供最小骨架内容）
3. **不自动创建/覆盖契约文件**，除非用户确认

## 6) 工作输出格式（便于长期复用）

你给用户的输出应尽量满足：

- 结论可追溯（引用来源：知识库路径 / repo 文件 / 外部链接）
- 任务可执行（步骤、命令、文件路径、验收标准清晰）
- 适合沉淀（可直接转成 `literature_note / evergreen_note / lab_note / output_blog / output_paper / project` 等工件）
