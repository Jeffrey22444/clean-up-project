# Clean up Project（项目整理与架构优化 Skill）

[English README (README.md)](./README.md)

一个专为 AI 协作项目设计的 Agent Skill，采用严格的**两阶段工作流（先只读诊断并给方案，用户确认后再执行）**，帮助你整理杂乱的项目文件夹、给文档查重瘦身、安全归档历史文件，并建立「用户自然语言口语路径路由」。

## 解决什么问题？

当多个 AI Agent 或多个对话窗口持续协作同一个项目时，目录很容易出现：
- 过期的交接提示词、淘汰模板和一次性草稿越堆越多，新窗口启动时白白消耗大量上下文 Token；
- 同一套规则、偏好和检查清单在多份 SOP / Markdown 文档里反复粘贴，越改越不一致；
- 文件层级深、命名杂，用户每次想让 AI 查旧资料、记新规则都要先翻路径。

**Clean up Project** 会把项目重构为清晰的**三层渐进式披露架构**，同时严格遵循「只归档、不硬删」原则，防止丢失历史记录。

## 核心工作流

### 阶段一：只读分析与方案提议（不改动任何文件）
1. **盘点目录与 AI 启动上下文路径**：梳理新窗口进入时会先读哪些文件、估算启动 Token 开销，定位冗余和多跳困惑点。
2. **三桶分类审计**：
   - **Bucket A（淘汰 / 归档候选）**：已失效的交接文档、废弃模板、已完成的一次性任务单或弃稿。
   - **Bucket B（跨文档重复）**：在多份活跃 Markdown 中重复出现的规则、清单与偏好。
   - **Bucket C（活跃在制内容）**：当前迭代日志、生产配置与素材文件，保持原位不动。
3. **提出三层渐进式披露架构**：
   - **Layer 1 — 轻量入口门户（`AGENTS.md` + `MAP.md`，合计约 10–15 KB）**：渐进式阅读规则、默认禁读 `_archive/` 护栏、全局红线、任务路由表与口语指令路由表。
   - **Layer 2 — 单一真相源（SSOT）领域文档**：每类规则只落在一份权威文档中（如 `PROJECT-SOP.md`、`playbook/`、`PREFERENCES.md`、`MEMORY.md` 等）。
   - **Layer 3 — 范本数据与冷归档（`_archive/`）**：保留过往迭代的真实配置/成品供按需抽样，历史退役文件统一移入编号归档目录。
4. **暂停等待确认**：确认你日常习惯的口语指令映射（如“记一条规矩”“翻一下以前的做法”“查参考”“开归档”“做交接”），等你点头后再动手。

### 阶段二：用户批准后完整执行
1. **安全归档（绝不硬删历史）**：建立带编号子目录和 `_archive/README.md` 护栏的 `_archive/`，先备份所有待查重文档的原件再改写。
2. **去重与零丢失核对**：让每条规则只保留在单一权威文档中，其余位置改为单行指针；逐条比对备份原件与新文档，确保有效流程、硬约束和个人偏好零丢失。
3. **写入 `MAP.md` 与 `AGENTS.md` 口语路径路由**：覆盖写规则、看往期范本、查对标/参考、临时开归档、以及轻量窗口交接五大高频场景。
4. **验收汇报**：核对最终目录结构与归档备份，输出简明变更摘要。

## 安装方式

### 方式一：使用 `skills` CLI 一键安装（推荐）

支持 Antigravity、Claude Code、Codex、Cursor 等兼容 Agent Skills 规范的工具：

```bash
npx skills add Jeffrey22444/clean-up-project
```

### 方式二：手动复制安装

将仓库中的 `skills/clean-up-project/` 复制到对应工具的 skills 目录即可：

- **Antigravity（全局）**：`~/.gemini/config/skills/clean-up-project/`
- **Antigravity / Codex / Cursor（项目级）**：`.agents/skills/clean-up-project/`
- **Claude Code（全局）**：`~/.claude/skills/clean-up-project/`
- **Codex（全局）**：`~/.codex/skills/clean-up-project/`

## 使用方法

在任意项目里直接调用或用自然语言触发：

- `/clean-up-project`
- 「帮我整理一下这个项目的文件夹和文档架构」
- 「给项目里的 SOP 和规则文档查重瘦身，顺便建个 `MAP.md`」

执行时 Agent 一定会先做只读体检并给出整理方案，**未经你明确同意不会移动、覆盖或删除任何文件**。

## 仓库结构

```text
.
├── LICENSE
├── README.md
├── README_CN.md
└── skills/
    └── clean-up-project/
        └── SKILL.md
```

## 开源协议

[MIT License](./LICENSE) © 2026 Jeffrey22444
