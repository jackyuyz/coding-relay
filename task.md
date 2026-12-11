# Task log

### 2026-12-11 [Docs] Revise SPEC.md to version 1.1

- Moved the architecture to a Vercel web frontend plus one long-running Render game server, with in-memory authoritative rooms and fenced Redis write-through snapshots (`SPEC.md` Sections 5.2, 8.5, 9).
- Revised rules and UX: a Submit wins based on the version it captured; a total match-length budget; a team Submit budget and cooldown; a narrower Silent scope; writer caret and next-up notice; Pyodide local Run; edit-operation sync; lifecycle gaps; `localStorage` credentials; one sandbox execution per judge job; a playtest gate before hardening (revision history items 1–12).
- Verification: checked the Render, Vercel and Pyodide claims against their documentation and searched the spec for leftover references to the old design. No code exists yet, so nothing was built or tested.

### 2026-12-11 [Docs] Add AGENTS.md, CLAUDE.md and task log

- Added `AGENTS.md` with a pointer to `SPEC.md`, the UI design rule and the `task.md` logging rules, and created this `task.md`.
- Added `CLAUDE.md` containing only `@AGENTS.md`, so Claude Code sessions that read CLAUDE.md instead of AGENTS.md load the same rules once.
- Verification: checked against the Claude Code memory documentation; not yet confirmed with `/memory` in a new session.
