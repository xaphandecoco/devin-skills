---
name: devin-setup
description: "Machine-level environment setup for the Devin toolchain — the twin of devin-init (init sets up the project; setup sets up the machine). Idempotent. Installs/verifies the Devin skills and dev-team agent charters, companion skills, graphify, and supported Devin CLI runtime assets. Snapshots before mutating, preserves user-owned settings, and ends with a mandatory verification pass. Trigger: /devin-setup."
---

# /devin-setup — Machine-level environment setup

Trigger: `/devin-setup`. This is the machine-level twin of `/devin-init`: init sets up a PROJECT; setup sets up the ENVIRONMENT the toolchain runs in — skills, agent charters, and graphify. Every phase is idempotent: run it on an already-correct machine and each phase is a no-op that still verifies. Three binding rules hold across the whole run: **snapshot before mutating** (Phase 2), **preserve user-owned settings** (Phase 5), and **the run ends with the verification pass** (Phase 6) — installing things and walking away without verifying them is forbidden.

Devin is a single runtime — no provider branching, no plugin config merges, no marketplace registration. The skills home is `.devin/skills/` (project-local) or `%APPDATA%\devin\skills\` (global); helper skills live at `~/.agents/skills/`.

## Phase 0 — Self-update check (always run first)

1. Shallow-clone the source repo into a temp folder (scratchpad or `%TEMP%`):
   `git clone --depth 1 https://github.com/devTrnkyAi/trnkey-skills.git <temp>/devin-skills-update`
2. For EACH Devin skill in the clone (`skills/<name>/` where name starts with `devin-`), compare against the installed copy at `.devin/skills/<name>/`.
3. If any file differs or is missing locally, copy the repo version over the installed copy — **overwrite matching files only, never delete files that exist only locally** (per-machine state such as `devin-sprint/lessons/` and `devin-sprint/proposals/` must survive updates). Windows: `robocopy <clone>\skills\<name> <installed>\<name> /E` (no `/MIR`, no `/PURGE`); macOS/Linux: `cp -R` over the destination.
4. If THIS skill's own SKILL.md was updated, RE-READ the updated file and follow the updated instructions from this point on.
5. If the clone fails (offline, auth, rate limit), skip the update and continue with the installed copy — a failed check never blocks the run. Delete the temp clone when done either way.

## Phase 1 — Prerequisites (report-only; log gaps as manual steps; NEVER block)

Check each and report one line per gap, then continue — nothing in this phase halts the run:

- `git --version`
- `gh auth status` — must succeed AND have access to private repos in the devTrnkyAi org (the clone relies on it)
- `node --version` and `npx --version`
- `uv --version`

Any missing tool is logged as a manual step in the Phase 7 report (with its install pointer), and any phase that needs it follows its documented skip path instead.

## Phase 2 — Snapshot (before ANY mutation)

Before any phase writes to disk, copy the current state so rollback is possible. Create `~/Documents/devin-backups/devin-setup-<YYYYMMDD-HHMMSS>/` and copy into it, excluding `node_modules` everywhere:

- `.devin/skills/` (the installed skills store)
- `%APPDATA%\devin\skills\` (the global skills store, if it exists)

Windows: `robocopy <src> <dest> /E /XD node_modules`; macOS/Linux: `rsync -a --exclude node_modules <src>/ <dest>/`. Report the snapshot path in the run report. **Rollback = restore from this folder manually — there is no auto-revert.**

## Phase 3 — Install/verify Devin skills (direct file copy)

Devin has no installer script — skills are plain files copied into `.devin/skills/`. From the Phase 0 clone (or a local checkout), copy the 6 core skills and the shared directory:

- `devin-init`, `devin-setup`, `devin-sprint`, `devin-qa`, `devin-e2e`, `devin-dfss`
- `_shared/` (shared helpers and model routing)

Copy each into `.devin/skills/<name>/` using the same robocopy/cp rules as Phase 0 (overwrite matching files, never delete local-only state). If the source repo is unavailable and Phase 0 cloned nothing, verify the installed copies exist and are non-empty instead — a missing core skill is a FAIL line in the final report, not a halt. The one failure that halts this skill is the inability to read any source at all (no clone, no local checkout, empty installed copy): report the exact error, point at the Phase 2 snapshot for rollback, and stop.

## Phase 4 — Verify helper skills

The 22+ companion skills (graphify, webapp-testing, frontend-design, design-taste-frontend, ui-ux-pro-max, gh-cli, modern-python, accessibility-testing, api-testing, database-testing, bug-reproduction, ai-bug-triage, risk-based-testing, test-reliability, test-suite-curation, test-environments, selector-drift-recovery, deploy-to-vercel, vercel-cli-with-tokens, devcontainer-setup, lean-six-sigma (NOT INSTALLED — referenced by devin-dfss as methodology guidance only), six-sigma-agent, ask-questions-if-underspecified) live at `~/.agents/skills/` and are discovered by Devin natively. Run `devin skills list` and confirm each is present. Missing helpers are logged as manual steps (clone the repo and copy the missing `skills/<name>/` folder into `~/.agents/skills/`); they never halt the run.

## Phase 5 — graphify (idempotent)

```
uv tool install graphifyy
```
(or `uv tool upgrade graphifyy` when already installed). If `uv` is missing, log it as a manual step (install per https://docs.astral.sh/uv/) and continue. graphify needs no API key; `GEMINI_API_KEY` / `GOOGLE_API_KEY` only unlock optional semantic extraction — their absence is not a failure.

## Phase 6 — MANDATORY verification pass (fire-and-forget is forbidden)

Setup is not done until every check below has been run and reported — a PASS/FAIL line per item goes into the final report.

1. **Core skill availability.** Run `devin skills list` and confirm all 6 Devin core skills (`devin-init`, `devin-setup`, `devin-sprint`, `devin-qa`, `devin-e2e`, `devin-dfss`) are discoverable. A skill present on disk but not listed is a FAIL — report the path and the list gap.
2. **Helper skill availability.** From the same `devin skills list` output, confirm all 22+ helper skills from Phase 4 are discoverable. Report any missing by name.
3. **Shared assets.** Confirm `_shared/` exists under `.devin/skills/` and contains the model-routing and helper files the other skills import. A missing shared file is a FAIL.
4. **Skill set comparison, BOTH directions.** Expected set = the 6 core skills plus `_shared/`. Compare against `.devin/skills/` and report BOTH directions: missing expected skills, AND orphaned devin-relevant entries installed but no longer in the expected set.

## Phase 7 — Final report

Print one summary with:

- **Changed** — every phase that wrote, replaced, or deleted something, with what.
- **Failed** — anything that errored, per-step. Failures are continue-and-report; they never halt the run (the single exception: Phase 3 cannot read any source at all).
- **Manual steps** — the Phase 1 and Phase 5 gaps, plus any Phase 6 FAIL lines left for the user.
- **Snapshot path** — the Phase 2 folder, the rollback source.
- Then this line, verbatim: "Restart your Devin CLI session — skills and agent routing load at startup."
