# AGENTS.md

## Project

- `SPEC.md` is the source of truth for Coding Relay. Read it before implementing and follow its milestone order (Section 15).
- Record consequential deviations from the spec in `docs/DECISIONS.md`.

## UI design

- Let the layout and the order of actions explain the flow; cut secondary labels and repeated descriptions.

## Record actual changes in task.md

1. Log only work that changes the project: features, fixes, refactors, configuration, dependencies, or spec and documentation updates. Do not log Q&A, discussion, read-only investigation, standalone runs of existing checks, or attempts that left no changes.
2. Append one entry per change task, combining its related implementation, fixes and verification. Append the entry when the task is done, and complete it before committing or handing off. If work is interrupted, mark it incomplete and list what remains, but only when actual changes were made.
3. The heading contains the date, a category and the specific task name; use the date in `America/New_York`. The body usually has 2–4 bullets summarizing the change, the key files and the verification result. If relevant verification was not run, say why.
4. Keep committed history; when correcting an entry, state the reason. When related changes are committed later, include their log entries in the same commit. The logging rules themselves never trigger a commit, push or amend.
5. Distinguish accurately between draft configuration, verified environments and released environments. Record time spent, branch, commit SHA or agent identity only when the user asks.

### New entry template

```markdown
### YYYY-MM-DD [Category] Task name

- Summary of the change, noting related features or files as needed.
- Verification result, or why verification was not run.
```

If actual changes are not finished, add one more bullet starting with `Incomplete:`.
