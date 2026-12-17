# Clean up Project

[中文说明 (README_CN.md)](./README_CN.md)

An Agent Skill that audits, deduplicates, and reorganizes AI-collaborative project folders using a strict **two-phase workflow** (analyze and propose first; execute only after user approval).

Built to solve context bloat, duplicated rules across Markdown docs, scattered handover notes, and messy directory layouts when multiple AI agents or chat sessions collaborate on the same project.

## Why This Skill?

As AI-assisted projects grow, workspaces tend to accumulate:
- Redundant handover prompts, retired templates, and completed one-off tickets that waste startup tokens
- The same rules, preferences, and checklists copy-pasted across multiple SOPs (and drifting out of sync)
- Deeply nested files that force users to remember exact paths just to ask an AI to look something up

**Clean up Project** turns that into a lean **3-layer progressive disclosure architecture** without ever hard-deleting history.

## How It Works

### Phase 1 — Analyze & Propose (Read-Only)
The agent never moves, overwrites, or deletes files during Phase 1:
1. **Map Folder & AI Context Path**: Traces what an entering AI reads first, estimates startup context load, and pinpoints token bloat.
2. **Audit into 3 Buckets**:
   - **Bucket A (Obsolete / Archive Candidates)**: Superseded handovers, retired templates, abandoned drafts.
   - **Bucket B (Cross-Document Duplication)**: Overlapping rules/checklists duplicated across active Markdown files.
   - **Bucket C (Active Work-in-Progress)**: Production configs, active iteration logs, and exemplar media that stay untouched.
3. **Propose 3-Layer Progressive Disclosure**:
   - **Layer 1 — Thin Entry Gate (`AGENTS.md` + `MAP.md`, ~10–15 KB combined)**: Progressive reading rules, default `_archive/` read ban, global redlines, and routing tables.
   - **Layer 2 — Single-Source-of-Truth Domain Docs**: One canonical file per rule domain (`PROJECT-SOP.md`, `playbook/`, `PREFERENCES.md`, `MEMORY.md`, etc.).
   - **Layer 3 — Exemplar Iteration Data & Cold Archive (`_archive/`)**: Past production deliverables stay in place for snippet sampling; retired files move into a numbered `_archive/`.
4. **Pause for Approval**: Confirms colloquial natural-language routing commands and waits for explicit sign-off.

### Phase 2 — Execute After User Approval
1. **Archive Safely**: Moves Bucket A items into `_archive/` with a `_archive/README.md` guard and backs up all pre-dedup Bucket B originals before rewriting.
2. **Deduplicate with Zero-Loss Verification**: Consolidates every rule into one canonical file, leaves one-line pointers elsewhere, and checks every backup item-by-item against the rewritten docs.
3. **Wire Natural-Language Routing**: Builds a **User Natural-Language Routing** table in `MAP.md` (enforced by `AGENTS.md`) covering rule capture, inspecting past iterations, checking benchmarks, opening archives, and lean window handovers.
4. **Verify & Report**: Checks final directory structure and summarizes what changed.

## Installation

### Option 1: Install via `skills` CLI (Recommended)

Works across Antigravity, Claude Code, Codex, Cursor, and other Agent Skills-compatible tools:

```bash
npx skills add Jeffrey22444/clean-up-project
```

### Option 2: Manual Installation

Copy `skills/clean-up-project/` into your agent's skills directory:

- **Antigravity (Global)**: `~/.gemini/config/skills/clean-up-project/`
- **Antigravity / Codex / Cursor (Workspace)**: `.agents/skills/clean-up-project/`
- **Claude Code (Global)**: `~/.claude/skills/clean-up-project/`
- **Codex (Global)**: `~/.codex/skills/clean-up-project/`

## Usage

Invoke the skill directly or describe what you want in natural language:

- `/clean-up-project`
- "Clean up this project folder and reduce AI context bloat."
- "Audit duplicate rules across my SOP docs and build a `MAP.md`."
- "帮我整理这个项目的文档架构，查重并建立自然语言路径路由。"

The agent will always present a read-only diagnosis and cleanup plan first, and wait for your confirmation before touching any files.

## Repository Structure

```text
.
├── LICENSE
├── README.md
├── README_CN.md
└── skills/
    └── clean-up-project/
        └── SKILL.md
```

## License

[MIT](./LICENSE) © 2026 Jeffrey22444
