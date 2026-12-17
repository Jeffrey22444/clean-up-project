---
name: clean-up-project
description: Clean up Project - audit, deduplicate, and reorganize AI-collaborative project folders in two phases (analyze and propose first; execute after user approval). Use when the user invokes Clean up Project or asks to clean up, audit, maintain, or optimize a project folder or workspace architecture (整理项目环境/架构、查重、清理多余文档、渐进式披露、建立项目地图或用户自然语言口语路径路由), reduce AI context bloat, archive obsolete files safely, or map colloquial user commands to project files.
---
# Clean up Project

Audit and reorganize multi-file, AI-assisted project workspaces using a strict **two-phase workflow**: always analyze and present concrete cleanup recommendations first (read-only), then execute archiving, deduplication, and natural-language map routing immediately once the user approves.

## When to Use

- The user invokes "Clean up Project" or `/clean-up-project`, or feels a project folder is messy, scattered, or bloated.
- Multiple AI agents or windows collaborate on a project and waste context reading redundant handovers, overlapping SOPs, or large data files.
- The user asks to check for duplicate rules, outdated handover prompts, or unused files across a project.
- The user wants to establish or update a project map (`MAP.md`), agent entry rules (`AGENTS.md`), or a natural-language intent routing table so they do not have to memorize file paths.

## Do Not Use

- Single-file code formatting or linting without folder/documentation reorganization.
- Deleting production source code or user media when no architecture audit was requested.

## Steps

### Phase 1: Analyze and Propose First (Read-Only)

When invoked, **do not move, overwrite, or delete any files yet**. Perform a read-only diagnosis and present a clear proposal:

1. **Map Current Folder and AI Context Path**:

   - Inspect the directory tree and core entry documents without reading huge media or raw data dumps in full.
   - Trace which files an entering AI reads first, estimate the startup context load, and pinpoint where context bloat or multi-hop confusion happens.

2. **Audit Obsolete Files vs. Duplicates**:

   - **Bucket A (Obsolete / Archive Candidates)**: Superseded handover prompts, retired tool templates, completed one-off task tickets, or abandoned drafts.
   - **Bucket B (Cross-Document Duplication)**: Identical or overlapping rules, checklists, and preferences copied across multiple active Markdown files.
   - **Bucket C (Active Work-in-Progress)**: Current iteration logs, production configs, or media files that must stay untouched in place.

3. **Propose the Target Architecture and Routing Plan**:

   - Present findings in plain language (give a concrete example before stating an abstract rule).
   - Propose a **3-layer progressive disclosure layout**:
     - **Layer 1 - Thin Entry Gate (`AGENTS.md` + `MAP.md`, ~10-15 KB combined)**: Progressive reading rules, default `_archive/` read ban, global hard redlines, task routing table, and user natural-language routing table.
     - **Layer 2 - Single-Source-of-Truth Domain Docs**: One canonical file per rule domain (for example, collaboration gates in `PROJECT-SOP.md`, execution steps in `playbook/`, personal taste in `PREFERENCES.md`, domain specs in `<DOMAIN>-SPEC.md`, lessons/status in `MEMORY.md`).
     - **Layer 3 - Exemplar Iteration Data and Cold Archive**: Keep past iteration configs and deliverables in place for snippet sampling; move retired files into `_archive/`.
   - If evaluating external notebook tools (such as NotebookLM), recommend keeping actionable workflows, code, and SOPs in clean Markdown files while reserving external notebooks strictly for bulky reference research.
   - Ask 3 to 5 brief questions on how the user naturally phrases recurring commands (saving reusable rules, checking past work, checking benchmarks/references, opening archives, handing over windows), or propose default colloquial mappings for confirmation.

4. **Pause for Approval**:

   - Stop after presenting the analysis and proposal. Wait for the user's explicit agreement (and any adjustments) before executing Phase 2.

### Phase 2: Execute After User Approval

Once the user agrees, execute the approved plan cleanly in full:

1. **Archive Safely (Never Hard-Delete History)**:

   - Create a unified `_archive/` folder at the project root with numbered, descriptive subfolders (for example, `01-legacy-frameworks/`, `02-old-handovers-and-templates/`, `03-deprecated-drafts/`, `04-YYYY-MM-DD-pre-dedup-backups/`) plus a short `_archive/README.md` instructing agents to ignore `_archive/` unless explicitly permitted by the user.
   - Move approved Bucket A items into `_archive/`.
   - Copy or move pre-dedup originals of all Bucket B active Markdown files into the backup subfolder inside `_archive/` before overwriting.

2. **Deduplicate and Run Zero-Loss Verification**:

   - Rewrite Bucket B documents so each rule lives in its single canonical file and replace duplicates elsewhere with a one-line pointer. Fold valid errata from old templates directly into active playbooks.
   - Compare every pre-dedup backup against the new active files item by item to verify **zero loss** of active workflow steps, hard constraints, or personal preferences.
   - Preserve native `.md` formats when writing back to cloud drives.

3. **Write `MAP.md` and `AGENTS.md` with User Natural-Language Routing**:

   - Build a **User Natural-Language Routing** section in `MAP.md` (and wire `AGENTS.md` to enforce it) covering:
     - **Write / Reuse Consensus**: Route by rule category to the single canonical file instead of dumping everything into one SOP; forbid pasting the same rule into multiple files.
     - **Inspect Past Iterations**: Map each sub-topic to the exact 2-3 exemplar files to sample, forbidding full-directory scans or full reads of large JSONs.
     - **Check References / Benchmarks**: Route to a 1-page index first, then open only the 1 matching topic file.
     - **Open Archive**: Treat the user's archive phrase as explicit temporary permission to read `_archive/README.md` and 1-2 relevant files as historical reference only.
     - **Window Handover**: Require the outgoing window to name the exact 2-4 files the incoming window needs so the incoming window never reads the whole repository.

4. **Verify and Report**:

   - Check the final directory listings to confirm all active files, exemplars, and `_archive/` backups are in place, then give a concise summary of completed actions.

## Safety

- Always wait for explicit user approval after Phase 1 before moving, archiving, or editing any project files, and back up originals into `_archive/` prior to deduplication.

## Gotchas

- **Do not archive active exemplar data**: Leave past iterations' actual production configs, scripts, and media in their working folders so future windows can sample how past work was built; only archive superseded chat/handover logs.
- **Cloud Drive Markdown uploads**: When replacing `.md` files on Google Drive, ensure they remain native `text/markdown` `.md` files rather than auto-converting into Google Docs (move the old file to the `_archive/` backup folder first, then upload the raw Markdown file).
- **Keep the entry gate lean**: Keep `AGENTS.md` and `MAP.md` concise (~10-15 KB combined) so the entry gate itself never becomes a token bottleneck.
