# Devin-Sprint Lessons (global, pending, unvetted)

This directory is the **global, cross-project** store of PENDING lessons captured by Phase 8.5 — one file per agent: `<agent>.md` (e.g. `dev-team-frontend.md`). Files are created on demand the first time an eval fails for that agent. Nothing here is applied automatically; entries only become durable agent behavior via `/devin-sprint evolve` (human-approved), which promotes them into that agent's `## Standing lessons (auto-curated)` section in `agents/dev-team-*.md`.

This is distinct from a target repo's `.devin/sprint-lessons.md`, which stays **project-specific** (quirks of that codebase) and is never promoted here.

Phase-attributed lesson files (`phase-5.md`, `phase-6.md`, `phase-7.md`, etc.) are **advisory-only and never promoted** — no agent definition exists to promote them into; they surface during `/devin-sprint evolve` as skill-level observations for the human to act on manually.

## Entry schema (verbatim)

```
### <YYYY-MM-DD-HHMM> · <eval-id or "manual"> · seen:<n>
- what: <one-sentence lesson>
- why: <root cause / evidence>
- fix: <the candidate standing instruction — what this agent should do differently>
- runs: <comma-separated run ids where observed>
```

## Rules

- **Recurrence merges, never duplicates.** If the same lesson recurs, increment `seen:` and append the new run id to `runs:` on the existing entry — do not add a near-duplicate entry.
- **`seen >= 2` is the eligibility threshold.** Once an entry reaches `seen >= 2` it becomes eligible to (a) be injected as an advisory at read time before the agent is spawned, and (b) have a promotion proposal drafted in `proposals/`.
- **Delete entries proven wrong.** If a later run shows the lesson doesn't hold, remove it rather than letting it accumulate seen count.