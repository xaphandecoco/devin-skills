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

## Dropped deliberately

- Cursor-specific mechanics: `agent-transcripts/` paths, Artifact links, CronCreate, Cursor UI steps.
- Upstream skills not vendored (deferred per scope): statechart, poteto-mode, swarm, interrogate, formal-verification tooling, Benny automations, ketchup, make-bot-ui, playbook library bulk.
- `show-me-your-work/scripts/log.sh` — the TSV format is simple enough to append by hand or with a project script; the bash helper's quoting rules are preserved as a note in the procedure.
- Upstream `disable-model-invocation` frontmatter — meaningless outside Cursor.
