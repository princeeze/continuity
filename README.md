<div align="center">
  <img src="./docs/logo.svg" width="128" height="128" alt="continuity logo" />
  <h1>continuity</h1>
  <p><strong>Chat is a status board. The repository tree is the record.</strong></p>
  <p>
    A harness-agnostic, file-based operating system for multi-session AI coding work—packaged as an open <a href="https://agentskills.io">Agent Skill</a>.
  </p>

  <p>
    <a href="https://continuity.peze.me"><img src="https://img.shields.io/badge/site-continuity.peze.me-0ea5e9?style=for-the-badge" alt="Website" /></a>
    <a href="https://agentskills.io"><img src="https://img.shields.io/badge/standard-agentskills.io-6366f1?style=for-the-badge" alt="Agent Skills Standard" /></a>
    <img src="https://img.shields.io/badge/dependencies-zero-10b981?style=for-the-badge" alt="Zero Dependencies" />
    <img src="https://img.shields.io/badge/license-MIT-8b5cf6?style=for-the-badge" alt="MIT License" />
  </p>

  <p>
    <a href="https://continuity.peze.me">Website</a> ·
    <a href="#quick-install">Quick Install</a> ·
    <a href="#how-it-works">How It Works</a> ·
    <a href="./skills/continuity/references/protocol.md">Full Protocol</a>
  </p>
</div>

---

## Why `continuity` Exists

Code is self-descriptive—**decisions are not.**

On a pure CRUD app, switching from Claude Code to OpenCode or Antigravity looks fine because the code explains itself. The moment a project accumulates **negative decisions** (*"we tried X and rejected it because Y"*), **domain constraints**, **human approvals**, or **conversational preferences**, every harness's private memory (`~/.claude/`, `~/.hermes/`, Knowledge Items, thread history) leaves you starting from zero the second you switch tools.

**`continuity` inverts ownership.** Instead of trapping memory in vendor silos, it turns plain, inspectable Markdown files inside your repository into a bounded, self-updating operating system that **every** AI harness reads and writes identically.

---

## Quick Install

Install globally once using [`skills`](https://skills.sh) (via `pnpm`):

```bash
pnpm dlx skills add princeeze/continuity -g
```

Or install into a single repository:

```bash
pnpm dlx skills add princeeze/continuity -p
```

Then in any repository, tell any agent:

```text
Bootstrap continuity in this repo
```

> **Standalone by design:** Bootstrapping copies `PROTOCOL.md` into your repository. Even on a machine or harness where `continuity` isn't installed globally, `AGENTS.md` + `project/PROTOCOL.md` continues to work seamlessly.

---

## Works Across Every Harness

| Harness | Auto-Loads | Shares Repo State |
| :--- | :--- | :---: |
| **Antigravity** | `AGENTS.md` + `SKILL.md` | ✅ |
| **Claude Code** | `CLAUDE.md` (`@AGENTS.md`) + `SKILL.md` | ✅ |
| **Codex** | `AGENTS.md` + `SKILL.md` | ✅ |
| **OpenCode** | `AGENTS.md` + `SKILL.md` | ✅ |
| **Cursor** | `AGENTS.md` + `SKILL.md` | ✅ |
| **T3 Code** | `AGENTS.md` across threads & worktrees | ✅ |
| **Hermes Agent** | `AGENTS.md` + `SKILL.md` | ✅ |

Close Claude Code mid-session. Open Antigravity, OpenCode, or Codex 30 seconds later. The next agent reads `STATUS.md` → `handoff/SESSION.md` → `lessons.md` and picks up with full context.

---

## How It Works

```mermaid
flowchart LR
    A["Session Start<br/>AGENTS.md"] --> B["Hot State (Bounded)<br/>STATUS.md · SESSION.md · lessons.md"]
    B --> C["Active Work<br/>work/ID.md"]
    C --> D{"Learned Something?"}
    D -->|"Preference / Pitfall"| E["Patch lessons.md"]
    D -->|"Architecture Choice"| F["Add decisions/slug.md"]
    D -->|"Human Dependency"| G["Add blockers/ID.md"]
    C --> H["Before Stopping<br/>Rewrite SESSION.md · Patch STATUS.md"]
```

### Five Guardrails Against Memory Rot

1. **Hard Character Budgets** — Always-read "hot" files have strict caps (`STATUS.md` ≤ 2,000 chars, `SESSION.md` ≤ 2,000 chars, `lessons.md` ≤ 3,000 chars). When full, stale entries are condensed or archived in the same edit.
2. **Always-On vs. On-Demand vs. Skill vs. Skip** — Standing invariants go in `STATUS.md`, preferences in `lessons.md`, rationale in `decisions/`, reusable multi-step procedures in **Skills**, and code-discoverable facts are **skipped**.
3. **Surgical Patching** — Agents patch only the changed clause in `STATUS.md` and `lessons.md` rather than rewriting whole files from memory.
4. **Non-Destructive Decisions** — Decisions are never silently deleted (old choices are marked `Superseded` with a link); `Held fixed` invariants require explicit confirmation or a met `Revisit condition` to remove.
5. **Prompt-Injection & Secret Hygiene** — No secrets, tokens, raw logs, or untrusted verbatim web/tool text ever enter memory files.

---

## What Gets Created in Your Repo

```text
<your-repo>/
├── AGENTS.md                   # Universal boot, auto-capture, and stop protocol
├── CLAUDE.md                   # 1-line "@AGENTS.md" pointer for Claude Code
└── project/                    # Inspectable, git-tracked (or gitignored) record
    ├── STATUS.md               # Hot dashboard (<= 2,000 chars): active task, Held fixed invariants
    ├── PROTOCOL.md             # Standalone operating protocol
    ├── handoff/
    │   └── SESSION.md          # Rolling baton pass (<= 2,000 chars), rewritten before stopping
    ├── decisions/              # Durable choices, rejected alternatives, revisit conditions
    ├── lessons.md              # Hot user corrections & preferences (<= 3,000 chars)
    ├── work/
    │   ├── index.md            # Master task table
    │   └── <ID>.md             # Nested parent/child tasks with file-verified DoD
    ├── blockers/               # Explicit human-gate files
    └── evidence/               # Validation outputs, benchmarks, proof artifacts
```

---

## Repository Structure

```text
continuity/
├── docs/logo.svg               # Apple Liquid Glass vector mark
├── site/                       # Static site deployed at continuity.peze.me
└── skills/continuity/          # Standard Agent Skill (agentskills.io)
    ├── SKILL.md                # Bootstrap, Operate, and Sync instructions
    ├── references/protocol.md  # Full operating protocol
    └── assets/                 # Starter Markdown templates
```

---

## License

[MIT](./LICENSE) © Prince Eze
