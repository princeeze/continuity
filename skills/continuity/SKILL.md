---
name: continuity
description: >-
  Bootstraps and operates a harness-agnostic, file-based project operating system
  (AGENTS.md, STATUS.md, SESSION.md, nested tasks, decisions, lessons, blockers,
  and evidence) so any AI coding agent preserves decisions, preferences, and task
  state across sessions without relying on chat memory. Use when initializing a
  repository's agent workflow, resuming multi-session work, migrating or syncing
  the project OS protocol, or when the user asks to set up persistent inspectable
  project memory across harnesses.
license: LicenseRef-MITNC-1.0
metadata:
  version: "0.3.0"
---

# continuity (`v0.3.0`)

Persistent, git-tracked project state and session handoff across AI coding agents.

All state lives in plain, bounded Markdown files inside the target repository so any agent (Claude Code, Codex, Cursor, OpenCode, Antigravity, T3 Code, Hermes) resumes from the exact same decisions, constraints, and active work without vendor lock-in.

## Modes

Choose the mode that matches the user's request:

1. **Bootstrap** — Initialize `continuity` in a repository that does not have it yet.
2. **Operate** — Resume, execute, capture decisions/corrections, and hand off work in a repository that already uses `continuity`.
3. **Sync / Upgrade** — Refresh a repository's local `PROTOCOL.md` or templates from this skill without overwriting project state.

---

## Mode 1: Bootstrap a Repository

Default project state directory: `project/` (use the user's preferred folder name if specified, e.g., `ops/` or `.project/`).

Copy this checklist and complete each step:

```text
Bootstrap Progress:
- [ ] Inspect repo root, existing AGENTS.md / CLAUDE.md, and validation commands
- [ ] Create state directory and starter files from assets/
- [ ] Copy references/protocol.md into <state-dir>/PROTOCOL.md (so the repo works standalone)
- [ ] Write or merge root AGENTS.md and 1-line CLAUDE.md pointer
- [ ] Seed STATUS.md with repo snapshot, validation command, and known invariants
- [ ] Verify every link, path, and character budget
```

### Target Layout Created in the Repo

```text
<repo-root>/
├── AGENTS.md                   # Universal boot, auto-capture, and stop protocol
├── CLAUDE.md                   # 1-line "@AGENTS.md" pointer for Claude Code
└── <state-dir>/                # Default: project/
    ├── STATUS.md               # Hot dashboard (<= 2,000 chars): active task, invariants, blockers
    ├── PROTOCOL.md             # Standalone copy of references/protocol.md
    ├── handoff/
    │   └── SESSION.md          # Rolling baton pass (<= 2,000 chars), rewritten before stopping
    ├── decisions/              # One file per durable decision or waiver (cold, read on demand)
    ├── lessons.md              # Hot user corrections & preferences (<= 3,000 chars)
    ├── work/
    │   ├── index.md            # Table of all task IDs, parents, statuses, blockers
    │   └── <ID>.md             # Nested parent/child task files
    ├── blockers/               # Human-gate files when external input is required
    └── evidence/               # Proof artifacts (validation logs, outputs, benchmarks)
```

### Bootstrap Rules

- **Never overwrite existing project docs.** If `AGENTS.md` already exists, merge the Resume and Auto-Capture sections cleanly.
- **Keep the repo standalone.** Always copy [references/protocol.md](references/protocol.md) into `<state-dir>/PROTOCOL.md` so the repository works even on machines or harnesses where this skill is not installed.
- **Migrate existing memory if present.** If the repo has legacy notes (e.g., `.cursor/memory/`), migrate active invariants into `STATUS.md`, durable choices into `decisions/`, and user preferences into `lessons.md`.
- **Customize invariants.** Fill in the repository's real build/test/validation command in `STATUS.md` and `AGENTS.md`.

---

## Mode 2: Operate (Every Session)

Follow the full rules in [references/protocol.md](references/protocol.md). Core loop:

1. **Boot:** Read `<state-dir>/STATUS.md` → `<state-dir>/handoff/SESSION.md` → `<state-dir>/lessons.md` → active task file in `<state-dir>/work/`.
2. **Expand before working:** If the active task is `unexpanded` or too large for one verifiable output, create child task files first.
3. **Auto-capture immediately (zero manual commands):**
   - Route every insight using the Always-On vs. On-Demand vs. Skill vs. Skip filter in [references/protocol.md](references/protocol.md).
   - **Patch surgically:** In `STATUS.md` and `lessons.md`, patch only the changed clause or entry—never rewrite the whole file from memory.
   - **Respect hard budgets:** If adding an entry pushes a hot file over its character cap, condense or archive stale entries in the same edit.
   - **Never silently delete committed memory:** Mark superseded `decisions/` files `Superseded` with a pointer; remove a `Held fixed` invariant only on explicit user confirmation or a met `Revisit condition`.
   - Briefly note what was recorded in your reply so the user can inspect or correct it.
4. **Verify before closing:** Only mark a task `done` when every Definition-of-Done checkbox cites an existing file or passing command output.
5. **Hand off before stopping:** Update the active task file, patch `<state-dir>/STATUS.md` if changed, and rewrite `<state-dir>/handoff/SESSION.md`.

---

## Mode 3: Sync / Upgrade

When asked to check or upgrade an existing repo's `continuity` version:
1. Read the `Protocol version` header at the top of `<state-dir>/PROTOCOL.md` (if missing, treat the repo as `0.2.0`) and compare it against this skill's `metadata.version` (`0.3.0`).
2. Report both versions to the user (e.g., `Upgrading continuity protocol in project/PROTOCOL.md from 0.2.0 to 0.3.0`). If already at `0.3.0`, confirm it is up to date unless a forced refresh was requested.
3. Diff `<state-dir>/PROTOCOL.md` against [references/protocol.md](references/protocol.md), update `<state-dir>/PROTOCOL.md`, and add any missing directories or starter templates.
4. Never overwrite live project state: `STATUS.md`, `handoff/SESSION.md`, `lessons.md`, `decisions/`, `work/`, `blockers/`, or `evidence/`.

---

## References & Templates

- Full operating protocol: [references/protocol.md](references/protocol.md)
- Root entrypoint template: [assets/AGENTS.md](assets/AGENTS.md)
- Claude pointer template: [assets/CLAUDE.md](assets/CLAUDE.md)
- Live dashboard template: [assets/STATUS.md](assets/STATUS.md)
- Session handoff template: [assets/SESSION.md](assets/SESSION.md)
- Task index template: [assets/work-index.md](assets/work-index.md)
- Task file template: [assets/task.md](assets/task.md)
- Decision record template: [assets/decision.md](assets/decision.md)
- Lessons & preferences template: [assets/lessons.md](assets/lessons.md)
- Human blocker template: [assets/blocker.md](assets/blocker.md)
