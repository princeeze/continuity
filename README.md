<div align="center">
  <img src="./docs/logo.svg" width="96" height="96" alt="continuity logo" />
  <h1>continuity</h1>
  <p><strong>Stop repeating yourself to your agents.</strong></p>
  <p>
    Continuity saves your current task and past decisions as plain Markdown files inside your repo, so every coding agent you use shares the exact same memory.
  </p>

  <p>
    <a href="./CHANGELOG.md"><img src="https://img.shields.io/github/package-json/v/princeeze/continuity?label=skill%20version" alt="Skill Version" /></a>
    <a href="https://github.com/princeeze/continuity/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/princeeze/continuity/validate.yml?branch=main&label=validate" alt="Validate" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MITNC--1.0-red" alt="License: MITNC-1.0" /></a>
    <a href="https://github.com/princeeze/continuity/commits/main"><img src="https://img.shields.io/github/last-commit/princeeze/continuity" alt="Last Commit" /></a>
  </p>

  <p>
    <a href="https://continuity.peze.me">Website</a> ·
    <a href="#how-to-start">How to Start</a> ·
    <a href="#files-in-your-repo">Files</a> ·
    <a href="#versioning--upgrades">Versioning</a> ·
    <a href="./skills/continuity/references/protocol.md">Protocol Spec</a>
  </p>
</div>

---

## One shared memory across every agent you use

Start a feature in Claude Code, debug it in Cursor or Antigravity, finish it in Codex or OpenCode. They all read and update the same memory in your repo.

- **Memory lives in your repo, not in chat history.** When you correct your agent, reject an approach, or finish a task, it updates a short set of Markdown files right inside your repository. Because they live in Git alongside your code, you can read, edit, or review every change yourself.
- **Every new chat reads those files first.** Open a fresh chat window or switch to another coding agent. It reads your active task, standing rules, and past corrections before writing a single line of code, so you pick up right where you left off.

---

## How to start

### 1. Install the skill

```bash
# pnpm
pnpm dlx skills add princeeze/continuity -g

# npm
npx skills add princeeze/continuity -g

# yarn
yarn dlx skills add princeeze/continuity -g

# bun
bunx skills add princeeze/continuity -g
```

*(Use `-p` instead of `-g` to install into a single repository.)*

### 2. Initialize your repo

Open any project and tell your agent:

```text
Bootstrap continuity in this repo
```

This creates (or merges into) `AGENTS.md`, adds a 1-line `CLAUDE.md` pointer (`@AGENTS.md`), and initializes `project/` with a standalone copy of `project/PROTOCOL.md`.

### 3. Code as usual

Your agent keeps the files up to date automatically as you work and before each chat ends.

---

## Files in your repo

| File | What it stores | When read |
| :--- | :--- | :--- |
| `AGENTS.md` | Boot order, auto-capture rules, and stop handoff | Every session |
| `CLAUDE.md` | `@AGENTS.md` pointer for Claude Code | Every session |
| `project/STATUS.md` | Active task and standing rules (`<= 2,000 chars`) | Every session |
| `project/handoff/SESSION.md` | Exact next step for the next chat (`<= 2,000 chars`) | Every session |
| `project/lessons.md` | Your corrections and failed approaches (`<= 3,000 chars`) | Every session |
| `project/PROTOCOL.md` | Version-stamped standalone operating protocol | When managing tasks |
| `project/decisions/` | Why one option was chosen over another | On demand |
| `project/work/` | Task index (`index.md`) and task files (`<ID>.md`) | Active task |
| `project/blockers/` | Human-input gates when external action is needed | When blocked |
| `project/evidence/` | Validation outputs, logs, and benchmarks | On demand |

Always-read files (`STATUS.md`, `SESSION.md`, `lessons.md`) stay capped under 7,000 characters combined so every session starts fast and stays focused.

---

## Works with

<table>
  <tr>
    <td align="center" width="140">
      <img src="./site/icons/claude-code.svg" width="28" height="28" alt="Claude Code" /><br />
      <sub><b>Claude Code</b></sub>
    </td>
    <td align="center" width="140">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./site/icons/codex-dark.svg" />
        <img src="./site/icons/codex-light.svg" width="28" height="28" alt="Codex" />
      </picture><br />
      <sub><b>Codex</b></sub>
    </td>
    <td align="center" width="140">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./site/icons/cursor-dark.svg" />
        <img src="./site/icons/cursor-light.svg" width="28" height="28" alt="Cursor" />
      </picture><br />
      <sub><b>Cursor</b></sub>
    </td>
    <td align="center" width="140">
      <img src="./site/icons/antigravity.svg" width="28" height="28" alt="Antigravity" /><br />
      <sub><b>Antigravity</b></sub>
    </td>
    <td align="center" width="140">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./site/icons/opencode-dark.svg" />
        <img src="./site/icons/opencode-light.svg" width="28" height="28" alt="OpenCode" />
      </picture><br />
      <sub><b>OpenCode</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="140">
      <img src="./site/icons/gemini.svg" width="28" height="28" alt="Gemini CLI" /><br />
      <sub><b>Gemini CLI</b></sub>
    </td>
    <td align="center" width="140">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./site/icons/copilot-dark.svg" />
        <img src="./site/icons/copilot-light.svg" width="28" height="28" alt="GitHub Copilot" />
      </picture><br />
      <sub><b>GitHub Copilot</b></sub>
    </td>
    <td align="center" width="140">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./site/icons/windsurf-dark.svg" />
        <img src="./site/icons/windsurf-light.svg" width="28" height="28" alt="Windsurf" />
      </picture><br />
      <sub><b>Windsurf</b></sub>
    </td>
    <td align="center" width="140">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./site/icons/zed-dark.svg" />
        <img src="./site/icons/zed-light.svg" width="28" height="28" alt="Zed" />
      </picture><br />
      <sub><b>Zed</b></sub>
    </td>
    <td align="center" width="140">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./site/icons/kilocode-dark.svg" />
        <img src="./site/icons/kilocode-light.svg" width="28" height="28" alt="Kilo Code" />
      </picture><br />
      <sub><b>Kilo Code</b></sub>
    </td>
  </tr>
</table>

Also works with T3 Code, Hermes, and any agent that reads `AGENTS.md` or [Agent Skills](https://agentskills.io).

---

## Versioning & upgrades

`continuity` uses semantic versioning managed natively with `pnpm` ([`package.json`](./package.json), [`CHANGELOG.md`](./CHANGELOG.md), and [`.changeset/ledger.yaml`](./.changeset/ledger.yaml)).

- **Installed skill version:** Check `metadata.version` in [`skills/continuity/SKILL.md`](./skills/continuity/SKILL.md), or pin a release tag on install (`pnpm dlx skills add princeeze/continuity@v0.3.0 -g`).
- **Repo protocol version:** Every initialized repository records its version at the top of `project/PROTOCOL.md` (`Protocol version: 0.3.0`). Run `head -n 5 project/PROTOCOL.md` to check.
- **Upgrade an existing repo:** Update the skill (`pnpm dlx skills update`) and tell your agent:
  ```text
  Upgrade continuity in this repo
  ```
  It updates `project/PROTOCOL.md` and adds any missing templates while leaving all your project files intact.

---

## Development

```bash
pnpm validate
```

---

## License

[MIT + No Claude (`MITNC-1.0`)](./LICENSE) © [Prince Eze](https://peze.me)
