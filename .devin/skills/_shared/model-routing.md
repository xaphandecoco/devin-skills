# Model routing policy (Devin CLI)

## Tier table (free models only — validated against `devin models list --format json`)

`run_subagent` takes a **profile name**, not a model ID. Each `dev-team-*` profile in `.devin/agents/` pins its own `model:` in frontmatter, so dispatching `profile="dev-team-backend"` IS the model selection — do not paste a model ID into the brief as if it were a parameter. State the intended model in the brief anyway as a fallback note ("if this profile is unavailable, inherit the caller").

| Tier | Roles | Devin model | Profile(s) |
|------|-------|-------------|------------|
| TIER_JUDGMENT | Architect, Security, Expert QA, Expert Security, Adjudicator, Phase 6 critics, UI/UX approval critic | `swe-2-1-high` | `dev-team-architect`, `dev-team-security`, `dev-team-qa-expert`, `dev-team-adjudicator` |
| TIER_ENGINEER | Backend, DB, AI/ML, Frontend, QA, DevOps, Performance, Rollback, Deploy, Design Fix, fix lanes | `swe-2-flash-high` | `dev-team-backend`, `dev-team-db`, `dev-team-aiml`, `dev-team-frontend`, `dev-team-qa`, `dev-team-devops`, `dev-team-performance`, `dev-team-rollback` |
| TIER_UTILITY | Classifier, Recon, Researcher, Docs/graph, Converge, Reflector, Triage, evidence/capture lanes | `swe-2-flash-medium` | `dev-team-classifier`, `dev-team-recon`, `dev-team-researcher`, `dev-team-docs` |

**Escalation:** there is no per-attempt effort ladder (Devin profiles pin one model). The Devin equivalent of "step up on repeated failure" is: after the same piece of work fails twice on its tier, re-dispatch it once on the next tier up (`swe-2-flash-medium` → `swe-2-flash-high` → `swe-2-1-high`). Record each escalation in the state file under `stepups:`. Judgment-tier roles are already top tier — a judgment-lane failure goes to `BLOCKERS.MD`, not to a higher model.

**Validation:** `devin-setup` runs `devin models list --format json` and records each roster model's cost tier before trusting this table. If a listed model is unavailable or no longer `Free`, substitute the closest free model in the same family (`swe-2-flash-*` → `swe-2-flash-max`; `swe-2-1-*` → `swe-2-1-max`) and record the substitution. Never pin a Lightning variant — those are paid.

## Concurrency

Devin CLI has no hard concurrency cap on background subagents. Dispatch every independent lane in one message. Background subagents (`run_subagent` with `is_background=true`) run concurrently and return agent_ids immediately; collect stragglers with `read_subagent(agent_id=...)`. Local heavy shell commands (dev servers, builds, installs, Playwright) ARE capped — see the SHELL CONCURRENCY POLICY inside each skill.

## Dispatch rules

- Writer/implementation lanes → `profile="dev-team-<role>"` when a matching profile exists.
- Read-only investigation lanes → `profile="subagent_explore"` for generic recon that has no dev-team profile, or the matching `dev-team-*` profile when the role charter matters (Recon, Researcher, Classifier, critics).
- Ad-hoc lanes with no dev-team profile (Converge, Reflector, Triage, Deploy, smoke checks) → `profile="subagent_general"` with the charter/brief pasted inline, intended model from the tier table.
- Lane briefs carry: the role charter (from `_shared/agent-charters.md` or the profile file itself), file ownership, the acceptance target, and needed context. Profiles already contain their charter — paste the profile's task instructions, not a duplicate charter.

### Profile availability — session-start snapshot

Custom profiles (`dev-team-*`, `tier-*`) are enumerated from `.devin/agents/` (project) and `%APPDATA%\devin\agents\` (global Windows) **when the session starts**. `devin doctor` reads them fresh every run, so "doctor: pass" does NOT prove the running session can dispatch them. If `run_subagent` returns `Unknown subagent profile '<name>'`, the session predates the profile install — do not retry:

1. Fall back for the rest of the session: write lanes → `subagent_general`, read-only lanes → `subagent_explore`, and state the intended tier in the brief as guidance (the runtime picks the actual model — `subagent_general` inherits the parent's model, `subagent_explore` uses `agent.subagent_model`).
2. Record the deviation in the state file (`profile_fallback: <profile> → <builtin>`).
3. Tell the user once: "Agent profiles were installed after this session started — restart your Devin session to enable tiered dispatch." A new session picks them up with no other changes.

## Tool replacements (Trnkey → Devin)

| Trnkey tool | Devin equivalent |
|---|---|
| `Agent(subagent_type=, model=)` | `run_subagent(profile="dev-team-<role>", is_background=true)` |
| `CronCreate` / `CronDelete` | prose 15-minute agent check via `read_subagent` |
| `/goal` | prose stop-condition on `phase: done` / `phase: blocked` in state file |
| `PushNotification` | prose report / wake report file |
| `TaskList` / `TaskOutput` | `read_subagent(agent_id=...)` |
| `AskUserQuestion` | `ask_user_question` tool (authorized human gates only) |
| `Artifact` / `/design` canvas | deployed static HTML page or `browser_preview` URL |
| Playwright MCP | `webapp-testing` skill (Playwright) + `browser_preview` |
| claude-mem / trnkey-progress | not applicable — dropped |

## State paths

All project state goes under `.devin/` (not `.claude/` or `.trnkey/`):
- Sprint state: `.devin/sprint-state.md`
- Sprint plan: `.devin/sprint-plan.md`
- Sprint DoD: `.devin/sprint-DoD.md`
- Sprint lessons: `.devin/sprint-lessons.md`
- Sprint rollback: `.devin/sprint-rollback.md`
- Sprint report: `.devin/sprint-REPORT.md`
- Sprint blocked: `.devin/sprint-BLOCKED.md`
- Sprint deploy config: `.devin/sprint-deploy.md`
- Sprint verify config: `.devin/sprint-verify.md`
- Sprint intake: `.devin/sprint-intake.md`
- Visual baselines: `.devin/visual-baselines/`
- E2E config/state: `.devin/e2e-config.md`, `.devin/e2e-state.md`
- QA config/state: `.devin/qa-config.md`, `.devin/qa-state.md`
- DFSS venv: `.devin/dfss/.venv`
- Auth sessions: `.devin/auth/`
