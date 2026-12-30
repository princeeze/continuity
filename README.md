<div align="center">
  <img src="./docs/logo.svg" width="96" height="96" alt="continuity icon" />
  <h1>continuity</h1>
  <p>Persistent, git-tracked project memory and session handoff across AI coding agents.</p>

  <p>
    <a href="./CHANGELOG.md"><img src="https://img.shields.io/github/package-json/v/princeeze/continuity?label=skill%20version" alt="Skill Version" /></a>
    <a href="https://github.com/princeeze/continuity/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/princeeze/continuity/validate.yml?branch=main&label=validate" alt="Validate" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MITNC--1.0-red" alt="License: MITNC-1.0" /></a>
    <a href="https://github.com/princeeze/continuity/commits/main"><img src="https://img.shields.io/github/last-commit/princeeze/continuity" alt="Last Commit" /></a>
  </p>

  <p>
    <a href="https://continuity.peze.me">Website</a> ·
    <a href="#install">Install</a> ·
    <a href="#what-lives-in-your-repository">Files &amp; Budgets</a> ·
    <a href="#versioning--upgrades">Versioning</a> ·
    <a href="./skills/continuity/references/protocol.md">Protocol Spec</a>
  </p>
</div>

---

## The Problem

Source code explains *what* exists. It does not explain *what you tried and rejected*, *which constraints must hold fixed*, or *how you expect work to be validated*.

Right now, AI coding tools store project context in private silos (`~/.claude`, IDE chat history, tool-specific memory). When you switch from Claude Code to Codex, Cursor, OpenCode, or Antigravity—or open a fresh session the next day—the new agent has no record of prior trade-offs or user corrections and repeats mistakes you already solved. Putting everything into one growing `AGENTS.md` fails too: unbounded instruction files bloat every prompt until models start ignoring rules.

`continuity` solves both problems by storing project state inside your repository as a small set of plain Markdown files split into **bounded hot files** (read at session start, capped under 7,000 characters total) and **on-demand cold files** (read only when relevant).

---

## Install

Install globally using [`skills`](https://skills.sh) via `pnpm`:

```bash
pnpm dlx skills add princeeze/continuity -g
```

Or install into a single repository:

```bash
pnpm dlx skills add princeeze/continuity -p
```

Then open any repository in your preferred coding agent and prompt:

```text
Bootstrap continuity in this repo
```

Bootstrapping inspects your existing docs and validation commands, creates (or cleanly merges) `AGENTS.md` plus a 1-line `CLAUDE.md` pointer (`@AGENTS.md`), initializes `project/`, and copies a standalone `project/PROTOCOL.md` into the repository so teammates and CI agents follow the exact same rules even without the skill installed globally.

---

## What Lives in Your Repository

```text
<your-repo>/
├── AGENTS.md                   # Entrypoint: boot order, auto-capture triggers, stop handoff
├── CLAUDE.md                   # 1-line "@AGENTS.md" pointer for Claude Code
└── project/                    # Git-tracked (or gitignored) project record
    ├── STATUS.md               # Hot (<= 2,000 chars): active task & Held fixed invariants
    ├── PROTOCOL.md             # Version-stamped standalone operating protocol
    ├── handoff/
    │   └── SESSION.md          # Hot (<= 2,000 chars): rolling baton pass rewritten on stop
    ├── lessons.md              # Hot (<= 3,000 chars): user corrections & failed approaches
    ├── decisions/              # Cold: architectural choices, rejected options, revisit rules
    ├── work/
    │   ├── index.md            # Master task table
    │   └── <ID>.md             # Cold: nested tasks with file/command-verified Definition of Done
    ├── blockers/               # Cold: explicit human-dependency gates
    └── evidence/               # Cold: validation logs, benchmarks, proof artifacts
```

### Hot vs. Cold Context Budgets

| File / Directory | Tier | Budget | Update Rule |
| :--- | :--- | :--- | :--- |
| `project/STATUS.md` | **Hot** (always read) | `<= 2,000 chars` | Surgical patch; condense or move detail to `decisions/` when full |
| `project/handoff/SESSION.md` | **Hot** (always read) | `<= 2,000 chars` | Wholesale rewrite before stopping any substantive turn |
| `project/lessons.md` | **Hot** (always read) | `<= 3,000 chars` | Surgical patch; archive older resolved entries when full |
| `project/decisions/*.md` | **Cold** (on demand) | Unbounded files | Never deleted; revised choices mark the old file `Superseded` |
| `project/work/<ID>.md` | **Cold** (active task) | Scoped per task | Closed only when cited files exist and validation commands pass |
| `project/blockers/<ID>.md` | **Cold** (when blocked) | Scoped per gate | Halts affected tasks cleanly when human input is required |

---

## How a Session Runs

```mermaid
flowchart LR
    A["1. Boot<br/>STATUS.md -> SESSION.md -> lessons.md"] --> B["2. Work<br/>work/ID.md"]
    B --> C{"New Durable Context?"}
    C -->|"Correction / Failed Attempt"| D["Patch lessons.md"]
    C -->|"Architecture / Trade-off"| E["Write decisions/YYYY-MM-DD-slug.md"]
    C -->|"Human Gate"| F["Write blockers/ID.md"]
    B --> G["3. Stop<br/>Verify DoD -> Patch STATUS.md -> Rewrite SESSION.md"]
```

Four protocol rules prevent memory rot over long-lived projects:

1. **Strict routing** — Standing constraints go in `STATUS.md` (`Held fixed`), preferences and failed attempts go in `lessons.md`, rationale goes in `decisions/`, reusable multi-step procedures go in Agent Skills, and facts already obvious from code or git are skipped.
2. **Hard character caps** — If an edit pushes a hot file past its character ceiling, the agent condenses or archives stale entries in the same edit.
3. **Surgical edits & non-destructive history** — Agents patch only the changed clause in `STATUS.md` and `lessons.md` rather than regenerating memory files from recall. Committed `decisions/` files and `Held fixed` constraints are never silently deleted.
4. **Secret & prompt-injection hygiene** — Credentials, tokens, raw logs, and untrusted verbatim web/tool outputs are never written into memory files.

---

## Versioning & Upgrades

`continuity` uses semantic versioning managed natively with `pnpm` (`package.json`, `CHANGELOG.md`, and `.changeset/ledger.yaml`):

- **MAJOR** — Breaking changes to the `project/` layout or task frontmatter requiring migration.
- **MINOR** — Backward-compatible protocol improvements, templates, or sync rules.
- **PATCH** — Clarifications and fixes.

### Checking Which Version You Are Using

1. **Installed skill version** — Recorded in [`skills/continuity/SKILL.md`](./skills/continuity/SKILL.md) under `metadata.version` (matching [`package.json`](./package.json) and [`CHANGELOG.md`](./CHANGELOG.md)). You can also pin a specific git tag on install:
   ```bash
   pnpm dlx skills add princeeze/continuity@v0.3.0 -g
   ```
2. **Bootstrapped repository version** — Every repository's `project/PROTOCOL.md` includes an explicit version stamp at the top of the file:
   ```markdown
   <!-- continuity-protocol-version: 0.3.0 -->
   Protocol version: `0.3.0`
   ```
   Run `head -n 5 project/PROTOCOL.md` in any repo to check which protocol version it currently runs.

### Upgrading an Existing Repository

Pull the latest skill and ask any agent to sync the protocol:

```bash
pnpm dlx skills update
```

```text
Upgrade continuity in this repo
```

The agent compares `project/PROTOCOL.md` against the installed skill's `metadata.version`, updates `project/PROTOCOL.md` and any missing templates, and leaves all live project state (`STATUS.md`, `SESSION.md`, `lessons.md`, `decisions/`, `work/`, `blockers/`, `evidence/`) untouched.

---

## Agent Compatibility

| Agent / Harness | Entrypoint Loaded | Shared State Directory |
| :--- | :--- | :--- |
| **Claude Code** | `CLAUDE.md` (`@AGENTS.md`) + `SKILL.md` | `project/` |
| **Codex** | `AGENTS.md` + `SKILL.md` | `project/` |
| **Cursor** | `AGENTS.md` + `SKILL.md` | `project/` |
| **OpenCode** | `AGENTS.md` + `SKILL.md` | `project/` |
| **Antigravity** | `AGENTS.md` + `SKILL.md` | `project/` |
| **T3 Code** | `AGENTS.md` across threads & worktrees | `project/` |
| **Hermes** | `AGENTS.md` + `SKILL.md` | `project/` |

---

## Development & Release Flow

```bash
# Validate version sync across package.json, SKILL.md, protocol.md, site, and template budgets
pnpm validate

# Record a change intent (patch | minor | major)
pnpm change --bump minor --summary "Describe protocol or skill change" continuity

# Apply version bump, update CHANGELOG.md, and sync SKILL.md / protocol.md / site headers
pnpm version -r && pnpm run version
```

---

## License

[MIT + No Claude (`MITNC-1.0`)](./LICENSE) © [Prince Eze](https://peze.me)
