---
name: devin-setup
description: "Machine-level environment setup for the Devin toolchain — the twin of devin-init (init sets up the project; setup sets up the machine). Idempotent. Installs/verifies the Devin skills, the 16 dev-team agent profiles, the helper skills, graphify, and supported Devin CLI runtime assets. Snapshots before mutating, preserves user-owned settings, validates the model roster against `devin models list`, and ends with a mandatory verification pass. Trigger: /devin-setup."
---

# /devin-setup — Machine-level environment setup

Trigger: `/devin-setup`. This is the machine-level twin of `/devin-init`: init sets up a PROJECT; setup sets up the ENVIRONMENT the toolchain runs in — skills, agent profiles, helper skills, and graphify. Every phase is idempotent: run it on an already-correct machine and each phase is a no-op that still verifies. Three binding rules hold across the whole run: **snapshot before mutating** (Phase 2), **preserve user-owned settings** (Phase 5), and **the run ends with the verification pass** (Phase 6) — installing things and walking away without verifying them is forbidden.

Devin is a single runtime — no provider branching, no plugin config merges, no marketplace registration. The skills home is `.devin/skills/` (project-local) or `%APPDATA%\devin\skills\` (global); agent profiles live at `.devin/agents/`; helper skills live at `~/.agents/skills/` (user-level — Windows: `C:\Users\<you>\.agents\skills\`). The skills repo is `xaphandecoco/devin-skills` on GitHub — repo layout is `.devin/skills/<name>/SKILL.md` and `.devin/agents/<name>.md`.

## Phase 0 — Self-update check (always run first)

1. Shallow-clone the source repo into a temp folder (scratchpad or `%TEMP%`):
   `git clone --depth 1 https://github.com/xaphandecoco/devin-skills.git <temp>/devin-skills-update`
2. For EACH Devin skill in the clone (`.devin/skills/<name>/` where name starts with `devin-` or is `_shared`), compare against the installed copy at `.devin/skills/<name>/`. For EACH agent profile in the clone's `.devin/agents/`, compare against `.devin/agents/<name>.md`.
3. If any file differs or is missing locally, copy the repo version over the installed copy — **overwrite matching files only, never delete files that exist only locally** (per-machine state such as `devin-sprint/lessons/` and `devin-sprint/proposals/` must survive updates; orphaned profiles no longer in the repo are reported, not deleted in this phase — stale-profile cleanup happens in Phase 4's comparison). Windows: `robocopy <clone>\.devin\skills\<name> <installed>\skills\<name> /E` (no `/MIR`, no `/PURGE`); macOS/Linux: `cp -R` over the destination. Profiles copy as plain files: `.devin/agents/<name>.md` → `.devin/agents/<name>.md`.
4. If THIS skill's own SKILL.md was updated, RE-READ the updated file and follow the updated instructions from this point on.
5. If the clone fails (offline, auth, rate limit), skip the update and continue with the installed copy — a failed check never blocks the run. Delete the temp clone when done either way.

## Phase 1 — Prerequisites (report-only; log gaps as manual steps; NEVER block)

Check each and report one line per gap, then continue — nothing in this phase halts the run:

- `git --version`
- `gh auth status` — must succeed AND have access to `xaphandecoco/devin-skills` (the clone relies on it)
- `node --version` and `npx --version`
- `uv --version`
- `devin --version` — the Devin CLI itself; nearly every later phase verifies through it

Any missing tool is logged as a manual step in the Phase 7 report (with its install pointer), and any phase that needs it follows its documented skip path instead.

## Phase 2 — Snapshot (before ANY mutation)

Before any phase writes to disk, copy the current state so rollback is possible. Create `~/Documents/devin-backups/devin-setup-<YYYYMMDD-HHMMSS>/` and copy into it, excluding `node_modules` everywhere:

- `.devin/skills/` (the installed skills store)
- `.devin/agents/` (the installed agent profiles)
- `%APPDATA%\devin\skills\` (the global skills store, if it exists)
- `~/.agents/skills/` (the user-level helper skills store, if it exists)

Windows: `robocopy <src> <dest> /E /XD node_modules`; macOS/Linux: `rsync -a --exclude node_modules <src>/ <dest>/`. Report the snapshot path in the run report. **Rollback = restore from this folder manually — there is no auto-revert.**

## Phase 3 — Install/verify Devin skills and agent profiles (direct file copy)

Devin has no installer script — skills and profiles are plain files copied into place. From the Phase 0 clone (or a local checkout of `xaphandecoco/devin-skills`), copy:

- The 7 core skills: `devin-init`, `devin-setup`, `devin-sprint`, `devin-qa`, `devin-e2e`, `devin-dfss`, `devin-audit` (where the repo ships it)
- `_shared/` (shared helpers and the model-routing tier table)
- The 16 agent profiles: every `dev-team-*.md` in the clone's `.devin/agents/` → `.devin/agents/`

Copy each skill into `.devin/skills/<name>/` and each profile into `.devin/agents/<name>.md` using the same robocopy/cp rules as Phase 0 (overwrite matching files, never delete local-only state). If the source repo is unavailable and Phase 0 cloned nothing, verify the installed copies exist and are non-empty instead — a missing core skill or a missing/partial profile set is a FAIL line in the final report, not a halt. The one failure that halts this skill is the inability to read any source at all (no clone, no local checkout, empty installed copy): report the exact error, point at the Phase 2 snapshot for rollback, and stop.

## Phase 4 — Verify helper skills

The helper skills live at `~/.agents/skills/` (user-level; Devin reads this directory natively) and are discovered through `devin skills list`. The VALID set — anything outside it is stale and should be flagged for removal — is:

`_shared`, `accessibility-testing`, `ai-bug-triage`, `ai-research-explore`, `api-testing`, `ask-questions-if-underspecified`, `bug-reproduction`, `customer-research`, `database-testing`, `deploy-to-vercel`, `design-taste-frontend` (the ONLY design skill), `devcontainer-setup`, `diagnosing-bugs`, `fp-check`, `gh-cli`, `graphify`, `improve-codebase-architecture`, `lean-six-sigma`, `modern-python`, `ponytail`, `receiving-code-review`, `requesting-code-review`, `risk-based-testing`, `selector-drift-recovery`, `semgrep`, `sharp-edges`, `supabase-postgres-best-practices`, `supply-chain-risk-auditor`, `systematic-debugging`, `tdd`, `task-observer`, `test-environments`, `test-reliability`, `test-suite-curation`, `to-spec`, `vercel-cli-with-tokens`, `vercel-react-best-practices`, `webapp-testing`, `writing-plans`.

Run `devin skills list` and confirm each is present. Helper skills install as `~/.agents/skills/<name>/SKILL.md` plus the skill's own files. For a missing helper, copy its folder from the skills source into `~/.agents/skills/<name>/` if a source checkout provides it; otherwise log it as a manual step. **Purge dead names** — these must NOT appear in the installed set: `to-prd`, `frontend-design`, `ui-ux-pro-max`, `web-design-guidelines`, `caveman`, `motion-framer`, `redesign-existing-projects`, `github-actions-docs`, `impeccable`, `six-sigma-agent`, anything matching `trnkey-*`, `source-command-*`, `pinokio`, or `gepeto`. Found ones are removed from `~/.agents/skills/` (they're covered by the Phase 2 snapshot) and reported. Missing helpers and purges never halt the run.

## Phase 5 — graphify (idempotent)

```
uv tool install graphifyy
```
(or `uv tool upgrade graphifyy` when already installed). If `uv` is missing, log it as a manual step (install per https://docs.astral.sh/uv/) and continue. graphify needs no API key; `GEMINI_API_KEY` / `GOOGLE_API_KEY` only unlock optional semantic extraction — their absence is not a failure.

## Phase 5b — Validate the model roster (warn-only, never fails the run)

Model selection is pinned inside each `.devin/agents/dev-team-*.md` profile's `model:` frontmatter — the tier table lives in `.devin/skills/_shared/model-routing.md`. Validate the roster against the live model list:

1. Run `devin models list --format json` and collect every model ID it reports, with its cost tier.
2. For each of the 16 profiles, read its `model:` pin and check the pinned model exists in the list AND is free-tier.
3. **Warn (do not fail) on:**
   - a pinned model that is missing from `devin models list` — report the profile and the missing model; the profile will fall back per the tier table's substitution rule (`swe-2-flash-*` → `swe-2-flash-max`, `swe-2-1-*` → `swe-2-1-max`)
   - any Lightning-variant model (`*-lightning*`) anywhere in the roster — Lightning variants are PAID and forbidden on the free-tier policy
   - a pinned model that exists but is not free-tier
4. Report every warning as a WARN line in the Phase 7 report with the profile name, pinned model, and what `devin models list` actually offers. Warnings never halt the run and never block Phase 6 — a wrong pin degrades one lane, it doesn't break the toolchain.

## Phase 6 — MANDATORY verification pass (fire-and-forget is forbidden)

Setup is not done until every check below has been run and reported — a PASS/FAIL line per item goes into the final report.

1. **Core skill availability.** Run `devin skills list` and confirm all core Devin skills (`devin-init`, `devin-setup`, `devin-sprint`, `devin-qa`, `devin-e2e`, `devin-dfss`, plus `devin-audit` where shipped) are discoverable. A skill present on disk but not listed is a FAIL — report the path and the list gap.
2. **Agent profile availability.** Confirm `.devin/agents/` contains all 16 `dev-team-*.md` profiles named in Phase 3, each with a `model:` pin in frontmatter. A missing profile or a profile with no model pin is a FAIL.
3. **Helper skill availability.** From the same `devin skills list` output, confirm every valid-set helper from Phase 4 is discoverable, and that no dead-name helper remains installed. Report misses and purged leftovers by name.
4. **Shared assets.** Confirm `_shared/` exists under `.devin/skills/` and contains `model-routing.md` (the tier table) plus the helper files the other skills import. A missing shared file is a FAIL.
5. **Skill set comparison, BOTH directions.** Expected set = the core skills plus `_shared/`. Compare against `.devin/skills/` and report BOTH directions: missing expected skills, AND orphaned devin-relevant entries installed but no longer in the expected set. Do the same for `.devin/agents/` against the 16-profile roster.

## Phase 7 — Final report

Print one summary with:

- **Changed** — every phase that wrote, replaced, or deleted something, with what.
- **Failed** — anything that errored, per-step. Failures are continue-and-report; they never halt the run (the single exception: Phase 3 cannot read any source at all).
- **Warnings** — the Phase 5b model-roster warnings (missing pins, non-free pins, Lightning variants), each with profile and model.
- **Manual steps** — the Phase 1 and Phase 5 gaps, plus any Phase 6 FAIL lines left for the user.
- **Snapshot path** — the Phase 2 folder, the rollback source.
- Then this line, verbatim: "Restart your Devin CLI session — skills, agent profiles, and model pins load at startup."
