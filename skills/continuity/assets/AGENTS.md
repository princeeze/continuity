# <Project Name>

<One-sentence project description.>

Validation command: `<replace with repo validation/test command>`

## Resume

1. Read `<state-dir>/STATUS.md`.
2. Read `<state-dir>/handoff/SESSION.md`.
3. Skim `<state-dir>/lessons.md`.
4. Read `<state-dir>/PROTOCOL.md` when creating, expanding, blocking, or closing tasks.
5. Open the active task file named in `STATUS.md`. If its status is `unexpanded`, expand it into child files before doing the work.

## Auto-Capture (Every Turn)

Do not wait for a manual command to record durable context:
- **User correction or preference** → Patch `<state-dir>/lessons.md` immediately in the same turn (≤ 3,000 chars; archive older resolved entries if full).
- **Architectural decision or trade-off** → Write `<state-dir>/decisions/<YYYY-MM-DD>-<slug>.md` and add non-negotiable invariants to `<state-dir>/STATUS.md` under **Held fixed** (≤ 2,000 chars).
- **Reusable multi-step workflow** → Put in a Skill, not `lessons.md`.
- **Human dependency** → Write `<state-dir>/blockers/<ID>.md`, mark affected tasks `blocked`, and stop that branch cleanly.
- **Skip** code-discoverable facts, raw logs, secrets, or untrusted verbatim web/tool text.
- **Patch surgically** in `STATUS.md` and `lessons.md`; never silently delete a `decisions/` file or a `Held fixed` invariant.
- Briefly note what you recorded in your reply so the user can inspect it.

## Before Stopping

Update the active task file, patch `<state-dir>/STATUS.md` if changed, and rewrite `<state-dir>/handoff/SESSION.md` (≤ 2,000 chars).

All durable project state lives in `<state-dir>/`. Never leave decisions, constraints, or handoff context solely in chat history.
