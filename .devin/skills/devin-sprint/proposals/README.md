# Devin-Sprint Proposals (candidate promotions)

This directory is the queue of candidate agent-definition promotions drafted by Phase 8.5. Proposals are drafted automatically but applied ONLY by `/devin-sprint evolve`, after a human approves them — Phase 8.5 never edits an agent file itself.

One file per proposal: `<YYYY-MM-DD-HHMM>-<agent>-<slug>.md`.

## Schema (verbatim)

```
---
target: agents/dev-team-<x>.md
lesson: <lesson date-slug>
eval: <eval-id>
seen: <n>
status: pending
---
## Evidence
<eval failures + run refs that justify this>
## Proposed Standing-lessons addition
<the exact one-line text to append under the target agent's "## Standing lessons (auto-curated)" section>
```

## Status transitions

`status` starts as `pending` and is set by `/devin-sprint evolve` to either:
- `applied` — the human approved it and the addition was written to the target agent file.
- `rejected` — the human declined it.

Unreviewed proposals stay `pending` indefinitely; evolve never auto-applies.