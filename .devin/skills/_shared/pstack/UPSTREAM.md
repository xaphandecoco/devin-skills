# Vendored pstack pieces

Source: [cursor/plugins](https://github.com/cursor/plugins), `pstack/` directory.
Pinned commit: `a0ddd1a6e4d568ff68fd6a7c3612192808f19c8e` (merge of PR #1433, 2026-12-04).
Version: 0.15.51 (`pstack/plugin.json`). License: MIT, © 2026 Lauren Tan.
Local clone used for vendoring: `C:\Users\PC\AppData\Local\Temp\pstack-recon\pstack\`.

These files are reference procedures other Devin skills read. They are not slash commands. The upstream originals live at `skills/<name>/SKILL.md` in the pinned commit.

## Pieces vendored

| File here | Upstream source | Adaptation |
| --- | --- | --- |
| `unslop.md` | `skills/unslop/SKILL.md` | Copied rule list verbatim (rule numbers are stable ids other skills cite); trimmed frontmatter. |
| `blast-radius.md` | `skills/blast-radius/SKILL.md` | Rewrote subagent/`arena` mechanics for Devin `run_subagent`; dropped the `how`/`why` companion references (not vendored). |
| `show-me-your-work.md` | `skills/show-me-your-work/SKILL.md` + `references/decision-log-template.tsv` + `scripts/log.sh` | Decision log now writes under the target project's `.devin/`; dropped Cursor `agent-transcripts/` audit path and `poteto-mode` dependency (cross-model review rephrased for Devin subagent profiles); inlined the TSV header since the template file is one line. |
| `verification-skills.md` | `skills/create-verification-skill/SKILL.md` + `skills/maintain-verification-skill/SKILL.md` | Combined both skills into one procedure. Target path changed from `.cursor/skills/verify-<app>/` to `.devin/skills/verify-<app>/`. Feature-map contract inlined from `references/feature-map-example/README.md`; the two example feature files were not copied (illustrative only). |
| `correct.md` | `skills/correct/SKILL.md` | Trimmed frontmatter; added `.devin/sprint-lessons.md` to the mistake-class evidence sources. Otherwise verbatim — the ladder (architecture → types/lint/CI → tests → docs last) and the prove-each-check-fails requirement are unchanged. |
| `reflect.md` | `skills/reflect/SKILL.md` | Replaced the `agent-transcripts/` transcript dependency with "the orchestrator supplies the session narrative"; replaced `plugins/cache/` + `~/.cursor/skills/` destinations with `.devin/skills/<skill>/` and `_shared/pstack/`; trimmed frontmatter. Accepted/Rejected/Backlog flow and the six-month durability bar are unchanged. |
| `no-prose.md` | `skills/no-prose/SKILL.md` | `.cursor/rules/**` and `.cursor/skills/**` mapped to `.devin/skills/**` and `_shared/`; the upstream eval playbook reference (`poteto-mode/playbooks/eval.md`) is not vendored, so the blinded-ablation contract is inlined compressed in Step 3. Claim classification and the enforce-first-then-ablated order are unchanged. |
| `principles/README.md` | `skills/principle-*/SKILL.md` (17 leaves at the pinned commit) + the poteto-mode Principles section | Compressed index, one entry per leaf: name, one-line principle, when it applies. Not a copy of the leaves — agents needing the full text fetch the leaf upstream or keep a local copy. Upstream tree has 17 `principle-*` dirs, not 24; several principles named in poteto-mode prose (`outcome-oriented-execution`, `redesign-from-first-principles`, `separate-before-serializing-shared-state`, `migrate-callers-then-delete-legacy-apis`, `make-operations-idempotent`) have no leaf directory and are flagged as such. |
| `playbooks/README.md` | `skills/poteto-mode/playbooks/{investigation,bug-fix,hillclimb,runtime-forensics,prototype,visual-parity,pause-safely,session-pickup,multi-phase-plan,shipping}.md` + `skills/poteto-mode/SKILL.md` | Compressed to purpose / ordered steps / done-predicate per playbook. "Control skill" references mapped to Devin equivalents (`browser_preview`/`webapp-testing`, `run_subagent`, `model-routing.md`); Cursor cloud-agent verification in Shipping rephrased as independent `run_subagent` verifier lanes; `agent-transcripts/` pickup path replaced with caller-supplied session narrative / `.devin/` state. Skipped cloud-specific playbooks noted inline (autopilot-*, autonomous-run, worktree-cleanup). |

Fetch date for all rows above: 2026-12-05, pinned commit `a0ddd1a6e4d568ff68fd6a7c3612192808f19c8e` (still HEAD of `pstack/` at fetch time; `pstack/plugin.json` remains 0.15.51).

## Dropped deliberately

- Cursor-specific mechanics: `agent-transcripts/` paths, Artifact links, CronCreate, Cursor UI steps.
- Upstream skills not vendored (deferred per scope): statechart, poteto-mode SKILL.md itself (its playbooks and principles are indexed separately), swarm, interrogate, formal-verification tooling, Benny automations, ketchup, make-bot-ui, recall, reframe, sharpen, teach, technical-writing, tdd, typescript-best-practices, why, figure-it-out, how, in-your-own-words, bro, automate-me, architect, arena, benchmark-checklist, no-comments, poteto-help, setup-pstack, and the playbook library bulk (feature, refactoring, perf-issue, eval, trace-forensics, babysit, opening-a-pr, authoring-a-skill, autonomous-run, autopilot-*, worktree-cleanup).
- Individual `principle-*` leaf SKILL.md files — indexed in `principles/README.md` instead of copied; fetch leaves on demand.
- `poteto-mode/worker.md` and per-playbook `scripts/` — Cursor-runtime mechanics with no Devin equivalent.
- `show-me-your-work/scripts/log.sh` — the TSV format is simple enough to append by hand or with a project script; the bash helper's quoting rules are preserved as a note in the procedure.
- Upstream `disable-model-invocation` frontmatter — meaningless outside Cursor.
