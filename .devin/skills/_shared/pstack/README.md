# Vendored pstack pieces

Reference procedures adapted from [cursor/plugins](https://github.com/cursor/plugins) `pstack/` (MIT, © 2026 Lauren Tan), pinned at commit `a0ddd1a6e4d568ff68fd6a7c3612192808f19c8e` / v0.15.51. These are not slash commands — other Devin skills read them. `UPSTREAM.md` records every piece's source path, fetch date, and adaptation notes; consult it before extending the set.

- `unslop.md` — agent-prose de-slop rule list (verbatim).
- `blast-radius.md` — find what a change breaks elsewhere; prove the one safety fact by running code.
- `show-me-your-work.md` — decision log (`decision.tsv`) for auditable agent work.
- `verification-skills.md` — build and maintain `.devin/skills/verify-<app>/` verification skills.
- `correct.md` — turn repeated agent mistakes into impossible ones: fix at the highest level (architecture → types/lint/CI → tests → docs), prove each check fails on a past mistake.
- `reflect.md` — mine a session narrative for durable learnings and route them to skill edits (Accepted/Rejected/Backlog).
- `no-prose.md` — audit agent-facing markdown; convert enforceable prose to code/lints/tests, keep only prose that survives blinded ablation.
- `principles/README.md` — index of the 17 upstream reasoning principles (name, one-liner, when it applies); cite by name with the decision each changed.
- `playbooks/README.md` — compressed Cursor-agnostic playbooks: investigation, bug fix, perf hillclimb, runtime forensics, prototype, visual parity, pause safely, session pickup, multi-phase plan, shipping.
