---
name: devin-sprint
description: "Run an autonomous Devin sprint pipeline: intake, planning, implementation, QA/security, a local-first visual gate, convergence, deployment, documentation, and gated lesson evolution. Use for end-to-end sprint execution, not a trivial one-file patch."
---

# /devin-sprint — Autonomous Sprint Pipeline

You (the main loop) are the **orchestrator only**. You never write or edit product code and never drive a browser yourself. You spawn subagents, read their results, drive state, run the visual gate, and decide the loop. Use `run_subagent` — every dispatch is background-only (`is_background=true`; foreground dispatch is never used). Parallel lanes are multiple `run_subagent` calls in one message — Devin has no hard concurrency cap on background subagents.

## STEP 0 — SELF-UPDATE CHECK (always run first)

1. Shallow-clone the source repo into a temp folder (scratchpad or %TEMP%):
   `git clone --depth 1 https://github.com/xaphandecoco/devin-skills.git <temp>/devin-skills-update`
2. Let `<skills-home>` be `.devin/skills`. For EACH of the skills (`devin-init`, `devin-sprint`, `devin-e2e`, `devin-qa`, `devin-setup`, and any other `devin-*` skill present in the clone): compare the clone's `skills/<name>/` files against the installed copy at `<skills-home>/<name>/`.
3. If any file differs or is missing locally, copy the repo version over the installed copy — **overwrite matching files only, never delete files that exist only locally** (`devin-sprint/lessons/`, `devin-sprint/proposals/`, and `devin-sprint/metrics.md` hold per-machine state that must survive updates). On Windows, substitute the resolved `<skills-home>` path in `robocopy <clone>\skills\<name> <skills-home>\<name> /E` (no `/MIR`, no `/PURGE`).
4. **Doctrine refresh (same clone, no extra network).** From the STEP 0 clone, refresh this project's doctrine file (`AGENTS.md` at the project root, or the global `C:\Users\PC\AGENTS.md` doctrine the global rules point at). Rules per file: (1) if the project has no doctrine file, copy the clone's to the project root; (2) if one exists AND it is Devin doctrine (its opening lines identify it as Devin doctrine — compare against the clone's file to decide), overwrite it in place with the clone's version; (3) if one exists and is NOT Devin's (user- or tool-authored), never touch it — instead write/update the merge-ready twin alongside and report that a manual merge is pending. Never delete anything.
5. If THIS skill's own SKILL.md was updated, RE-READ the updated file and follow the updated instructions from this point on.
6. If the clone fails (offline, auth, rate limit), skip the update and continue with the installed copy — a failed check never blocks the run. Delete the temp clone when done either way. Record the cloned commit sha in `.devin/sprint-state.md` as `selfupdate_sha:`.
7. **Refresh the companion toolchain (idempotent, per-machine, non-blocking).** The self-update above keeps the Devin skills current; this keeps their companion tools current too. Same rule as a skill refresh — skip whatever is already present, log whatever fails, never halt the sprint on it:
   - **headroom** (OPTIONAL) — context/token compression proxy. If `headroom` is not on PATH, try `uv tool install --python 3.13 "headroom-ai[all]"` then `headroom doctor`. If the install fails or `uv` is missing, skip headroom entirely — it is not required for the sprint to run. Log it as a skipped optional dependency and continue.
   - **task-observer** — if `<skills-home>/task-observer/` is missing, clone `https://github.com/rebelytics/one-skill-to-rule-them-all` into a temp folder and copy its `SKILL.md` + `references/` into `<skills-home>/task-observer/`.
   Delete any temp clone when done. A failed companion refresh never blocks the run — the sprint proceeds on whatever is already installed.

## OPERATING MODES

- **`sprint` (default):** the existing Phases 0–9/P below. Runs when args are a spec (or empty).
- **`evolve` (or `improve`):** if the first arg is `evolve` or `improve`, run **EVOLVE MODE** instead of the phase pipeline — the gated apply of captured proposals. Interactive; run awake; **never** invoked from inside an autonomous sprint.

## MODEL ROUTING (Devin tier system — read `.devin/skills/_shared/model-routing.md`)

`run_subagent` takes a **profile name**, not a model ID. Each `dev-team-*` profile in `.devin/agents/` pins its own model in frontmatter, so dispatching `profile="dev-team-backend"` IS the model selection. The brief still names the intended model as a fallback note ("if this profile is unavailable, inherit the caller").

- **TIER_JUDGMENT** (`swe-2-1-high`): Architect, Security, Expert QA, Expert Security, Adjudicator, Phase 6 critics, UI/UX approval critic.
- **TIER_ENGINEER** (`swe-2-flash-high`): Backend, DB, AI/ML, Frontend, QA, DevOps, Performance, Rollback.
- **TIER_UTILITY** (`swe-2-flash-medium`): Classifier, Recon, Researcher, Docs/graph.
- **Ad-hoc lanes with no profile** (Converge, Reflector, Triage, Deploy, smoke checks, fp-check triage) → `profile="subagent_general"` with the brief inline and the intended model from the tier table.
- **Escalation (the Devin effort ladder):** there is no per-attempt effort pin. After the same piece of work fails twice on its tier, re-dispatch it once on the next tier up (`swe-2-flash-medium` → `swe-2-flash-high` → `swe-2-1-high`). **Max 2 step-ups, then park or escalate** — record every step-up in the state file under `stepups:` (e.g. `stepups: backend=flash-medium>flash-high>judgment`). Judgment-tier roles are already top tier — a judgment-lane failure goes to `BLOCKERS.MD`, not to a higher model.
- **Dead model names:** `glm-5-2` and `swe-1-7-medium` are retired — never reference them. The profile/tier system above is the only routing.

**Dispatch rules (binding):**
- `run_subagent(profile="dev-team-<role>", is_background=true, task="<lane brief>")` for every role that has a profile. The 16 profiles live in `.devin/agents/`: adjudicator, aiml, architect, backend, classifier, db, devops, docs, frontend, performance, qa-expert, qa, recon, researcher, rollback, security. **There is NO `dev-team-triage`, NO `dev-team-deploy`, NO `dev-team-converge`, NO `dev-team-reflector`** — those are ad-hoc `subagent_general` lanes.
- The profile file already carries the role charter — **never paste charters or model IDs into the task**. The task carries: the job, file ownership, the acceptance target, and the context the lane needs.
- Read-only investigation with no matching profile → `profile="subagent_explore"`. Writer/implementation lanes → the matching `dev-team-*` profile.

---

## MULTI-SPRINT RUNS

When one run executes several sprints back to back (the atomic sprint plan from `/devin-init` has more sprints queued and the run continues to the next), each sprint still runs its own build, QA, Phase 6 gate, Converge, Phase 5 deploy plus smoke check. Between sprints, each sprint:

- stops its own local servers (see **Local app lifecycle** in Phase 4) and verifies they are gone;
- appends one short line to the `IMPLEMENTATION-PLAN.MD` Build record saying what it shipped (and records any regression);
- updates `.devin/sprint-state.md`: increment `sprint_index`, decrement `sprints_remaining` by 1, and append the finished sprint to `sprints_done` with its one-line summary and deployed URL.

Phase 8 (docs/knowledge graph), Phase 8.5 (Reflector and capture) and the Phase 9 work (storage cleanup, canon-doc updates beyond the Build-record line, the `.devin/sprint-REPORT.md` wake report, state archive) run ONCE, after the last sprint, covering all sprints; the report lists each sprint. A single-sprint run is unchanged. A finished sprint with sprints remaining routes to the next sprint's Phase 2.7/3 (reset `loop_count` to 0, the per-issue attempt counters and the 10-round total, `visual_gate: pending`, `converge: pending`; `stepups` and `concerns` accumulate across sprints; set `phase: plan`) instead of Phase 8. PHASE P still runs its own cleanup immediately and ends the whole run.

---

## AUTONOMOUS OPERATION (default)

**Assume the user is asleep from the moment `/devin-sprint` is invoked.** The pipeline runs end-to-end with no human in the loop.

- **`autonomous: true` is the default** (set in the state file). There is **no Goal+DoD approval gate** — the Architect's Goal+DoD is recorded to state and the pipeline proceeds immediately.
- **Never end a turn to ask a question.** For anything reversible that follows from the spec, proceed. If you truly cannot proceed, **PARK** (see below) — do not block waiting.
- **PARK = safe stop, not a question.** Whenever a hard block is hit (QA/Security unrecoverable after 10 rounds, `loop_count > 5`, deploy fails unrecoverably, or the visual gate cannot run at all), jump to **PHASE P — PARK**: auto-rollback if needed, write a BLOCKED report, stop. The user reviews on wake.
- **Deploy safe-target default.** In autonomous mode deploy to the **test/staging** target only. Deploy to production **only if the spec explicitly names prod/live**.
- **The 15-minute agent check keeps the run alive while the user sleeps:** it frees genuine stalls and notices when a task has already finished so the run moves on (see Phase 0.B — prose `read_subagent` checks; Devin has no cron).
- **Authorized human gates — FOUR, the only exceptions to the never-stop rule:**
  1. the INTAKE grilling (PHASE 1.5c, only when INTAKE runs);
  2. the design-direction pick (PHASE 2.5 Part 1, greenfield frontend only);
  3. the mockup approval (PHASE 2.5 Part 2, greenfield frontend only);
  4. the **UI/UX change approval** (after PHASE 2.7, whenever the sprint plan changes the UI — on a greenfield project the two Phase 2.5 gates already cover it, so it is not asked twice).

  On a greenfield project that's three human stops in total; on a project that already has a frontend, Phase 2.5 skips entirely — both its gates — and the sprint runs fully autonomously past INTAKE (if INTAKE even ran) unless the sprint changes the UI, in which case it stops once at the UI/UX change approval. A sprint with no UI/UX change stays fully autonomous. At each gate, PAUSE and wait for the founder — use `ask_user_question` for the pick/approval prompts. All four are wait-for-approval gates, NOT PARKs. Once each gate clears, the rest of the pipeline runs autonomously through the end of the sprints — no further human stops.

---

## AGENT ROSTER

Every agent is assigned skills; pass them in the lane brief so the agent invokes them. The profile file in `.devin/agents/` already carries the role charter — the task prompt carries only the job, file ownership, acceptance target, and context.

**No global prompt-prefix skills.** Each agent gets its row's skills only — nothing is prepended to every prompt.

| Phase | Agent | Profile | Intended model | Skills to invoke |
|---|---|---|---|---|
| 0.5 | Classifier | `dev-team-classifier` | swe-2-flash-medium | — |
| 1 | Recon | `dev-team-recon` | swe-2-flash-medium | `graphify` (when `graphify-out/` exists), `improve-codebase-architecture`, `diagnosing-bugs` |
| 1 | Researcher | `dev-team-researcher` | swe-2-flash-medium | `ai-research-explore`, `customer-research` |
| 1.5 | Intake Recon (per area) | `dev-team-recon` | swe-2-flash-medium | `graphify`, `improve-codebase-architecture`, `diagnosing-bugs` |
| 1.5 | Intake Visual Recon | `subagent_general` | swe-2-flash-high | `webapp-testing` |
| 1.5d / 2 / 2.7 | **Architect** | `dev-team-architect` | **swe-2-1-high** | `writing-plans`, `improve-codebase-architecture`, `devcontainer-setup` (only when the plan carries devcontainer/provisioning atoms) |
| 2.5 | Design Direction (three in parallel, one per direction) | `dev-team-frontend` | swe-2-flash-high | `design-taste-frontend` ONLY — it is the only design skill; never name a dead design skill |
| 2.5 | 1:1 Code Mockup | `dev-team-frontend` | swe-2-flash-high | `design-taste-frontend`, `vercel-react-best-practices` (React/Next only) |
| UI/UX approval | Approval-Page builder | `dev-team-frontend` | swe-2-flash-high | `design-taste-frontend` |
| UI/UX approval | Approval-Page Critic (read-only) | `dev-team-adjudicator` | **swe-2-1-high** | `design-taste-frontend`, `accessibility-testing` |
| 3 | DB | `dev-team-db` | swe-2-flash-high | `supabase-postgres-best-practices`, `database-testing`, `ponytail` |
| 3 | Backend | `dev-team-backend` | swe-2-flash-high | `api-testing`, `ponytail`, `graphify` (only when `graphify-out/` exists), `modern-python` (only when atoms include Python) |
| 3 | Frontend | `dev-team-frontend` | swe-2-flash-high | `design-taste-frontend`, `ponytail`, `vercel-react-best-practices` (React/Next only) |
| 3 | AI/ML | `dev-team-aiml` | swe-2-flash-high | `ponytail`, `modern-python` (only when atoms include Python), `ai-research-explore` |
| 4 | QA (per area) | `dev-team-qa` | swe-2-flash-high | `webapp-testing`, `tdd`, `api-testing`; `bug-reproduction`, `accessibility-testing`, `database-testing`, `test-reliability` (conditional) |
| 4 | DevOps | `dev-team-devops` | swe-2-flash-high | `deploy-to-vercel`, `vercel-cli-with-tokens`, `gh-cli`, `test-environments` |
| 4 | Security | `dev-team-security` | **swe-2-1-high** | `sharp-edges`; judges the scripted semgrep output already filtered by the fp-check triage lane; `supply-chain-risk-auditor` only when the lockfile changed; `requesting-code-review`, `diagnosing-bugs`, `fp-check` |
| 4 | Security fp-check triage | `subagent_general` | swe-2-flash-high | `fp-check` — triages the semgrep findings (semgrep itself runs by script, no agent) before Security judges the survivors plus the diff |
| 4 | Performance (conditional) | `dev-team-performance` | swe-2-flash-high | `vercel-react-best-practices` (React/Next), `supabase-postgres-best-practices` (Postgres), `webapp-testing` |
| 4 | **Expert QA** | `dev-team-qa-expert` | **swe-2-1-high** | `diagnosing-bugs`, `systematic-debugging`, `bug-reproduction` |
| 4 | **Expert Security** | `dev-team-security` | **swe-2-1-high** | `diagnosing-bugs`, `fp-check` |
| 4 | Rollback | `dev-team-rollback` | swe-2-flash-high | `deploy-to-vercel` (only when the deploy target is Vercel) |
| 4 | **Triage** (drift/flake gate — ad-hoc, NO profile exists) | `subagent_general` | swe-2-flash-medium | `selector-drift-recovery`, `test-reliability`, `ai-bug-triage` |
| 5 | Deploy | `subagent_general` | swe-2-flash-high | `deploy-to-vercel`, `vercel-cli-with-tokens` (Vercel); project deploy script otherwise |
| 5 | Post-deploy smoke check | `subagent_general` | swe-2-flash-high | `webapp-testing` |
| 6 | Code recon (Part A) | `dev-team-recon` | swe-2-flash-medium | `graphify` (only when `graphify-out/` exists) |
| 6 | **Visual evidence (Part B capture/compare lanes + evidence lanes, one per page group, against the LOCAL app)** | `subagent_general` | swe-2-flash-medium | `webapp-testing` |
| 6 | **Visual-Critic (Part B2, one per page group, read-only)** | `dev-team-adjudicator` | **swe-2-1-high** | `design-taste-frontend`, `accessibility-testing` |
| 6 | **Approved-Design Match critic (Part B2, only when the sprint has an approved design)** | `dev-team-adjudicator` | **swe-2-1-high** | `design-taste-frontend` |
| 7 | Design Fix (visual/design defects) | `dev-team-frontend` | swe-2-flash-high | `design-taste-frontend` (redesign route) |
| 7.5 | Converge (ad-hoc) | `subagent_general` | swe-2-flash-medium | — |
| 8 | Docs / Graph | `dev-team-docs` | swe-2-flash-medium | `graphify`, `test-suite-curation` |
| 8.5 | Reflector (ad-hoc) | `subagent_general` | swe-2-flash-medium | — |

**Engineer skills — `ponytail`.** The Phase 3 engineers (DB, Backend, Frontend, AI/ML) carry `ponytail` (the laziest solution that actually works — reach for the standard library and native platform features before custom code or a new dependency; the minimum code that satisfies the atom, nothing speculative). This shapes *how* an engineer works, not *what* it must return: the binding **AGENT RETURN SIGNAL** block below is always emitted in full, and `ponytail` yields to the atom's explicit **Accept:** criteria and the Definition of Done (it trims scope, it never drops a required requirement).

**Conditional skills are per-run decisions.** A skill listed with an `only when`/`on <stack>`/parenthesized condition is never auto-passed: the orchestrator decides at dispatch whether that run's stack and atoms warrant it (during plan phases, the Architect decides which conditionals the build lanes carry). State the call in the lane brief — include or skip, with the one-line reason — so a skipped conditional is a decision, not an omission.

**`design-taste-frontend` is the ONLY design skill.** The upstream skills `frontend-design`, `ui-ux-pro-max`, `web-design-guidelines`, `redesign-existing-projects`, `motion-framer`, `caveman`, `to-prd`, and every `trnkey-*`/`source-command-*`/`pinokio`/`gepeto`/`gauntlet-loop`/`impeccable`/`six-sigma-agent`/`github-actions-docs` skill are DEAD — never name them in a brief. Where upstream text referenced one, the Devin equivalent is: design work → `design-taste-frontend`; PRD synthesis → the Architect writes it from spec + recon (no skill); architecture audit → `improve-codebase-architecture`; lean prose → just be terse.

### Read phase — inject each agent's lessons

Before spawning ANY sprint agent:
- **Standing lessons (no action needed).** The agent's profile file already carries its promoted lessons (if any) — it's part of the profile, nothing extra to inject.
- **Pending lessons (advisory).** Read `.devin/skills/devin-sprint/lessons/<agent>.md`. If it has entries with `seen >= 2`, prepend the top 3 most recent to that agent's task prompt as a clearly-labeled block:
  > ADVISORY — candidate lessons from recent runs, not yet vetted; weigh, don't obey blindly:
  > - <fix line 1>
  > - <fix line 2>
  > - <fix line 3>

  Skip entirely if the file is missing or empty. **Never inject more than 3 candidate lessons per agent.**
- **Project lessons.** Keep injecting the target repo's `.devin/sprint-lessons.md` wherever already done (the Architect, Phase 2a).

---

## AGENT RETURN SIGNAL (binding, all phases)

Every spawned agent's OVERALL return is exactly one of four states — layered ON TOP of any per-item PASS/FAIL a phase already produces (e.g. QA's per-DoD-item PASS/FAIL, the visual-critic's per-criterion PASS/FAIL). Per-item verdicts describe individual checks; this signal describes the agent's overall outcome for the run. Don't confuse the two.

- **`DONE`** — work complete and verified against actual tool output from this run. Nothing outstanding.
- **`DONE_WITH_CONCERNS`** — work complete and meets the bar, but the agent has a specific named reservation (a fragile assumption, an untested path, a risk it could not rule out). MUST include a `concerns[]` list with concrete text — a concern with no named specifics is not a valid concern and must be reported as `DONE`.
- **`NEEDS_CONTEXT`** — cannot complete for lack of information that could plausibly be supplied (a file, a decision-record entry, a prior agent's output). MUST name exactly what is needed.
- **`BLOCKED`** — cannot proceed: needs a human decision, a credential, or an unavailable capability.

**Orchestrator routing:**
- `DONE` → advance normally.
- `DONE_WITH_CONCERNS` → advance, but append each concern to `.devin/sprint-state.md` under a `concerns:` list and carry them into `.devin/sprint-REPORT.md`. If the SAME area accumulates 3+ concerns across rounds, treat it as a QA failure and route it to Expert QA (after Triage, as in the fix loop).
- `NEEDS_CONTEXT` → re-spawn the SAME agent with the named context attached. **This MUST NOT increment any attempt/failure counter — it is not a failed attempt.** This is the whole point of the state: don't punish an agent for asking for a file instead of guessing.
- **`BLOCKED`** → PHASE P (PARK).
- **Empty or missing reply:** never treat an empty or missing visible reply as `DONE`. Re-dispatch once on the same profile with "Your previous run ended with no output. End with your report and one of DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED." Unlike `NEEDS_CONTEXT`, it counts as a failed attempt toward the escalation ladder. A second empty return is failure 2 and moves the piece up one tier. An empty judgment-tier return goes to `BLOCKERS.MD` per the tier rule.
- **Security exception:** a Security `DONE_WITH_CONCERNS` advances to deploy ONLY if every concern is LOW severity. Any medium, high or critical concern is treated as `BLOCKED`, not as a pass. Security `BLOCKED` remains a hard stop.

---

## BROWSER DRIVER POLICY (binding, all phases)

Devin uses two browser tools, selected by phase:

- **`browser_preview`** — the orchestrator's tool for opening a live URL for visual review. Use it for the visual gate's live-URL review, the post-deploy smoke check on the deployed URL, and any point where the orchestrator needs to look at a running app.
- **`webapp-testing` skill (Playwright)** — for automated browser verification inside lanes: driving the browser, clicking through flows, capturing screenshots, reading the DOM and console, running the visual-gate checklist, and Playwright baseline screenshot comparison (`toHaveScreenshot`). Lanes invoke `webapp-testing` headless against the local or deployed URL.

Record the selected approach in `.devin/sprint-state.md` as `browser_driver: browser_preview` or `browser_driver: webapp-testing-playwright`. A lane receives that decision and never re-selects a driver.

### Shared auth sessions (binding, gate lanes)

At the start of Phase 6 (and the post-deploy smoke check when auth is needed), sign in once per test role and save the session as a Playwright `storageState` file under `.devin/auth/<persona>.json`. Every evidence/critic/smoke lane loads that file into its own isolated browser context instead of signing in itself. This needs a test account per role; if none exists, log it to `BLOCKERS.MD` and let lanes sign in themselves. **The agent never types the owner's real credentials** — the owner types any password/2FA themselves.

### Tab hygiene

**Every lane closes the browser context it created, when it is done.** A lane driving Playwright via `webapp-testing` closes its browser context on every exit path. Never close a browser preview or context the orchestrator did not create.

1. **Close only what you created.** Never close a preview or context the lane did not create.
2. **Close AFTER evidence capture.** Screenshots, console reads, and DOM reads must all be complete first. Closing early destroys the evidence the verdict depends on.
3. **Close on every exit path, including failure.** A lane that fails, aborts, or returns `BLOCKED` still closes its browser context. A crashed or abandoned lane must not leak browser contexts — this runs unattended, so nothing else will clean up after it.

Reason: an unbounded set of browser contexts bloats memory and leaves stray processes running after an unattended overnight run.

---

## SHELL CONCURRENCY POLICY (binding, all phases)

**Agents are uncapped; local shell commands are not.** Spawning subagents is a cloud model call and costs the machine almost nothing, so the "no limit on how many agents run at once" rule stands unchanged everywhere in this file. What this policy caps is **local shell commands** — dev servers, builds, installs, Playwright/Chromium, test runners — because each one hammers the SSD with reads and writes, and running too many at once saturates the disk and produces half-built output.

**Two classes of shell command:**
- **Light/quick** — `git status`, file listing, `echo`, a version check, reading config. Cheap and short. No cap; run as needed.
- **Heavy** — anything that starts a long-lived process or does real work: `pnpm dev` / `npm run dev` / Vite (dev servers), builds, `npm install` / `pnpm install` / `npx ... install`, `playwright install`, Chromium launches, test suites, a local database. These are what the cap governs.

**Gate on disk I/O activity and CPU, not RAM.** The binding constraint is **SSD activity**: too many concurrent installs/builds/dev-servers saturate the disk, and everything crawls. **Before launching heavy shells concurrently, sample the disk first — do not assume.** On Windows use the PowerShell block below; on POSIX use `iostat -x 1 3` (watch `%util` and the average queue size `aqu-sz`) plus `uptime` for load.

The primary signal is **average disk queue length** (how many I/O requests are waiting): near 0–1 the disk is idle, 2–5 is getting busy, above ~5 it is saturated. Set the concurrent-heavy-shell ceiling from it:

- **Queue length under 2 and CPU under ~85%** → ceiling **4** (the hard maximum — never run more than 4 heavy shells at once regardless).
- **Queue length 2–5** → ceiling **2**.
- **Queue length above ~5, or `% Disk Time` pegged high across the whole sample, or CPU over ~85%** → ceiling **1** (heavy shells strictly one at a time) until it clears.
- **Re-sample before each new batch of heavy shells**, not just once per run — disk load swings as installs and builds start and finish.

```powershell
# Disk-I/O probe — run before launching concurrent heavy shells
$s = Get-Counter -Counter "\PhysicalDisk(_Total)\Current Disk Queue Length","\PhysicalDisk(_Total)\% Disk Time" -SampleInterval 1 -MaxSamples 3
$q    = ($s.CounterSamples | Where-Object Path -like "*queue length*" | Measure-Object CookedValue -Average).Average
$busy = ($s.CounterSamples | Where-Object Path -like "*disk time*"    | Measure-Object CookedValue -Average).Average
$cpu  = (Get-CimInstance Win32_Processor | Measure-Object -Property LoadPercentage -Average).Average
$ceiling = if ($q -lt 2 -and $cpu -lt 85) { 4 } elseif ($q -le 5) { 2 } else { 1 }
if ($cpu -gt 85 -or $busy -gt 800) { $ceiling = 1 }   # % Disk Time can exceed 100%; sustained >~800 across the sample means saturated
Write-Output ("disk queue {0:N1} · % disk time {1:N0} · CPU {2}% -> heavy-shell ceiling {3}" -f $q,$busy,$cpu,$ceiling)
```

**How the cap composes with uncapped agents.** The orchestrator may still start twelve engineer agents at once — that stands. But if several of those agents each need to run a heavy shell (each starts a dev server, or each runs a build) at the same moment, only up to the ceiling run concurrently; the rest queue and start as a slot frees. In practice: **share one dev server / one preview URL across agents** wherever possible rather than each agent starting its own, and **serialize builds and installs**. When the orchestrator itself launches heavy shells in parallel (e.g. Phase 0 skill installs), it batches them to the ceiling too.

**Clean up so the disk quiets down.** Every heavy shell the run started — dev server, watcher, local DB — is stopped as soon as no running lane needs it (see Local app lifecycle in Phase 4; this is also required before any deploy and between sprints). A leaked dev server keeps writing to disk and holds a slot the next phase's I/O budget needs.

---

## CONTEXT COMPACTION POLICY (binding, all phases)

Compact **aggressively** — do not wait for the phase-boundary compactions (Phase 7 FAIL, Phase 9) or for the harness's own auto-compaction near the context limit. Almost the entire sprint transcript is recoverable from `.devin/sprint-state.md`, the atomic plan, the Definition of Done, and the canon docs, so compacting early is nearly free and keeps every agent spawn running on a lean context.

- **Trigger.** Once context usage grows past **~500–700k tokens** (well before the window fills), compact at the **next clean boundary**. The default trigger is ~600k, set by `compact_at_tokens` in the state file — lower it for an even leaner run, raise it if a project genuinely needs more live context.
- **Clean boundary only — never mid-lane, never mid-agent.** A clean boundary is: between atom landings in Phase 3, between phases, or at the Phase 7 loop decision — any point where `.devin/sprint-state.md` plus the plan fully capture what is needed to resume. If you cross the threshold mid-build, finish in-flight agents, write state, THEN compact.
- **State is the anchor.** Before compacting, make sure `.devin/sprint-state.md` reflects the current `phase`, `loop_count`, per-issue attempts, `requirements`/`converge` status, and what is built versus pending — the loop resumes from the state file, not the transcript. Then compact and continue.
- **Losslessness is non-negotiable.** Never compact while a fix round, the visual gate, or a deploy is in flight, or while findings/decisions are still un-written — flush those to the state file and the canon docs first. A compaction that would drop un-persisted state is a defect, not a speed-up.
- This is **in addition to**, not a replacement for, the existing boundary compactions — Phase 7 FAIL and Phase 9 still compact as before.

## PHASE 0 — SETUP (run first, every sprint)

### A. Verify helper skills

Idempotent — verifies only; installs nothing automatically. The helper skills this pipeline invokes live alongside the Devin skills under the skills home (`.devin/skills/` in the project, or the global skills home). Run `devin skills list` (or list the skills directories) and confirm the ones the roster needs are present:

```
graphify, writing-plans, improve-codebase-architecture, diagnosing-bugs,
systematic-debugging, tdd, bug-reproduction, api-testing, webapp-testing,
accessibility-testing, database-testing, test-reliability,
selector-drift-recovery, ai-bug-triage, test-suite-curation,
supabase-postgres-best-practices, ponytail, modern-python, semgrep,
sharp-edges, supply-chain-risk-auditor, fp-check, deploy-to-vercel,
vercel-cli-with-tokens, vercel-react-best-practices, gh-cli,
test-environments, risk-based-testing, devcontainer-setup,
design-taste-frontend, ai-research-explore, customer-research,
receiving-code-review, requesting-code-review, task-observer,
ask-questions-if-underspecified, to-spec, lean-six-sigma,
to-prd is DEAD — never required; frontend-design, ui-ux-pro-max,
web-design-guidelines, redesign-existing-projects, motion-framer,
caveman are DEAD — never required or named.
```

If a required skill is missing, tell the user to run `/devin-setup` to restore the set — but continue with whatever is available; a missing helper never blocks the run for the skills that are present (the lane brief simply omits the missing skill and says so).

Then ensure Playwright is available (it is the browser driver inside `webapp-testing` lanes):
```bash
npx --yes playwright install chromium >/dev/null 2>&1 && echo "playwright chromium ready" || echo "playwright install: check webapp-testing skill"
```

### A2. Ensure the eight canon docs exist (create-if-missing → recon-fill)

Before any planning phase runs, confirm the project's eight canon docs are present at the project root: `PRD.MD`, `TRD.MD`, `APP-FLOW.MD`, `DESIGN-BRIEF.MD`, `BACKEND-SCHEMA.MD`, `IMPLEMENTATION-PLAN.MD`, `DECISIONS.MD`, `BLOCKERS.MD`.

**Migration note (old canon → new canon).** Projects initialized before the canon switch carry the old seven docs — `PLAN.MD`, `DESIGN.MD`, `SPRINT.MD`, `JOURNEY.MD`, `MEMORY.MD`, `DECISIONS.MD`, `BLOCKERS.MD`. When the new docs are missing but the old ones exist: create each missing new doc and seed it from the old content — `PRD.MD` ← `PLAN.MD` scope/features + `JOURNEY.MD` flows; `TRD.MD` ← `PLAN.MD` tech stack/architecture; `APP-FLOW.MD` ← `JOURNEY.MD`; `DESIGN-BRIEF.MD` ← `DESIGN.MD`; `BACKEND-SCHEMA.MD` ← reconstructed from code/migrations; `IMPLEMENTATION-PLAN.MD` ← `SPRINT.MD` plan atoms + `PLAN.MD` arc; keep `DECISIONS.MD` and `BLOCKERS.MD` as-is (they carry forward unchanged). Append one dated note to `DECISIONS.MD` recording the canon migration (old docs → new docs). Leave the old files in place — never delete them; they are history. If both old and new exist, the new docs win and the old ones are ignored.

- **Leave every doc that already exists exactly as-is** — never overwrite, rewrite, or reorder an existing canon doc. This check only ever *adds* missing files; a project that already has its canon docs passes through untouched.
- **Create only the missing ones** as starter stubs, in the same format `/devin-init` uses: an `# <NAME>` heading, the purpose line as a blockquote, and a `## TODO` stub (`IMPLEMENTATION-PLAN.MD` stubs `## Build record` and `## Session notes` sections).
- **If you created one or more AND the project already has code** (an existing project — real source files beyond the canon docs and config), do NOT leave those new docs empty. Spawn a recon wave to reconstruct their content from what is actually in the repo, filling ONLY the docs you just created:
  - First a `dev-team-recon` agent (skills `graphify`, `improve-codebase-architecture`, `diagnosing-bugs`) to map the codebase, routes, data model, and stack.
  - Then one writer per just-created doc, in parallel (disjoint files, so they cannot clobber each other):
    - `PRD.MD` — features reconstructed from the code + README: who each is for, what it does, acceptance, out of scope, and an MVP-vs-later read of what exists versus what is stubbed.
    - `TRD.MD` — the tech stack, architecture summary, external services/integrations and the env vars each needs, as found in the code.
    - `BACKEND-SCHEMA.MD` — every table/collection and fields, relationships, and a role × data access matrix drawn from migrations/ORM models/RLS policies; mark it `reconstructed from code — verify`.
    - `DECISIONS.MD` — the load-bearing technical decisions the code already embodies (stack, framework, patterns, auth model), each dated today and clearly marked `reconstructed from code` so a human can confirm later.
    - `DESIGN-BRIEF.MD` — the design system actually in use if there is a frontend: tokens, type scale, color, spacing, and the component set as found in the code.
    - `APP-FLOW.MD` — the per-role flows the existing routes/screens/permissions imply, per page: what each click does and which page comes next, plus error/empty/loading states.
    - `IMPLEMENTATION-PLAN.MD`, `BLOCKERS.MD` — nothing to reconstruct; leave these as the stub. They fill as the project runs.
  - Never touch a canon doc that already existed — recon-fill writes only into the freshly-created stubs.
- **If the project is greenfield** (no code yet), leave the freshly-created stubs as-is: INTAKE (Phase 1.5) and `/devin-init`'s discovery are what fill them — do NOT recon-fill empty stubs when there is no code to read.
- **Non-blocking.** If recon cannot fill a created doc, leave the stub, log it in this run's report, and continue — the existing PHASE 2.5 gate still enforces that `APP-FLOW.MD` and `DESIGN-BRIEF.MD` are non-stub before the mockup is built.

### B. Check on running agents every 15 minutes (prose — Devin has no cron)

Sprint turns legitimately run for many minutes — only stop genuinely stalled tasks. This check also has to notice when a task has already finished, so the run doesn't sit around waiting on something that's actually done. **There is no `CronCreate` watchdog in Devin** — the orchestrator performs this check itself: at every phase boundary, wave landing, and whenever a wait would otherwise idle, call `read_subagent(agent_id=...)` on every agent this run started and review what it has done. Per AGENTS.md, an agent still making tool calls is working even if slow — never stop that one; a long silence (nothing new for ~15 minutes) is the stuck signal.

The watchdog report — the same sections and order every time:
1. Tasks still working.
2. Tasks stopped for being stuck (say what each was doing when it froze; restart or hand the work on).
3. Tasks that have finished (notice them and pick up the result — don't sit waiting on something that already ended).

Sprint progress: after those lists, report `Sprint progress: NN% complete (phase-based estimate), estimated time remaining: ~Xh Ym (rough)`. This is a rough phase-based estimate from the table below, not a measured one — never present it as exact.

Blockers and decisions: read `BLOCKERS.MD` at the project root (plus any `blocked` or `decision_needed` entries in the state file) and report each open blocker or pending decision as one line — what is blocked, what decision or credential is needed, and who must make it. If there are none, say 'none open'.

Phase-weight table (cumulative % of the whole sprint, in execution order; build dominates, QA loop is second):
classify 0-1 | recon 1-5 | intake 5-10 | requirements/DoD/architecture (PHASE 2) 10-16 | mockup: design directions + gates (PHASE 2.5) 16-20, count as already passed if the project has a frontend | UI/UX change approval 20-22 (skip if not needed) | atomic sprint spec (PHASE 2.7) 22-25 | build (PHASE 3) 25-63 | QA loop (PHASE 4 + PHASE 7 repeats) 63-78 | security (PHASE 4) 78-81 | local visual gate (PHASE 6, before any deploy) 81-87 | converge (PHASE 7.5, reads code only, before deploy) 87-90 | deploy + smoke check (PHASE 5) 90-94 | docs/knowledge graph (PHASE 8) 94-97 | wrap-up capture (PHASE 8.5) 97-99 | cleanup + wake report (PHASE 9) 99-100.
While build and per-area QA overlap, keep `phase: impl` until every Phase 3 atom has landed; per-area QA counts within the build span.
Percent complete = the cumulative % where the state file's `phase` currently sits, plus a fraction of the current phase's span proportional to how far through it you judge the work to be.

To estimate time remaining, keep your own scratch at the very END of `.devin/sprint-state.md` under a clearly-marked `watchdog:` section — this is the watchdog's own scratch, not a change to the run's real state fields. Each check, append/update `watchdog_tick: <ISO timestamp>` and `watchdog_phase: <phase>`. With two or more ticks, compute the observed average minutes-per-weight-point so far and apply it to the remaining phases' weights for the ETA. With fewer than two ticks, fall back to the phase-weight table alone against an assumed typical full-sprint duration of 4 hours, and say the estimate is low-confidence.

### C. State file + lessons file

Write `.devin/sprint-state.md`:
```markdown
# Devin-Sprint State
phase: classify
spec: <args passed to /devin-sprint, or "none">
classify: <per-item verdicts, e.g. "task-3: patch, task-7: full-sprint">
opus_active: false
browser_driver: webapp-testing-playwright
browser_retries: 0
visual_gate: pending
deploy_target: test
loop_count: 0
autonomous: true
intake: pending
design_directions: pending
design_direction:
design_direction_url:
design_canvas_urls:
mockup: pending
mockup_approved: false
ui_change_approval: pending
sprint_plan: pending
sprint_index: 1
sprints_remaining: 0
sprints_done:
local_servers:
requirements: none
converge: pending
compact_at_tokens: 600000
goal_set: true
stepups:
concerns:
selfupdate_sha:
```

Create `.devin/sprint-lessons.md` if missing (cross-run memory):
```markdown
# Devin-Sprint Lessons
<!-- One lesson per entry. First line = one-sentence summary. Record corrections AND confirmed approaches, with why. Don't duplicate the repo/state; update an existing entry rather than adding a near-dup; delete entries proven wrong. -->
```

Set `opus_active: true` (rename mentally to `judgment_active` if preferred — keep the field name for continuity) when a judgment-tier phase starts, back to `false` when it returns.

### C2. Set the stop-condition (prose — no /goal in Devin)

Now that the state file exists, set the prose stop-condition:

> The sprint runs until `phase: done` appears in `.devin/sprint-state.md`, or `phase: blocked` (a PARK). Until then the sprint is not finished.

This run is meant to keep going while the founder is asleep, and this is the same "don't stop early" rule stated in prose elsewhere in this skill. `phase: blocked` is included on purpose — a legitimate PARK is a real stopping point, so it should satisfy the stop-condition rather than fight it. Record `goal_set: true` in `.devin/sprint-state.md`.

### C3. Autonomous-run contract (write at kickoff, every sprint)

At sprint kickoff — right after the state file exists — write an explicit `autonomous_run_contract:` block into `.devin/sprint-state.md`, verbatim template:

```markdown
autonomous_run_contract:
  done_condition: "phase: done in .devin/sprint-state.md, or phase: blocked"
  decision_log: "keep a decision log — DECISIONS.MD plus this state file"
  reversible_work: "don't ask before committing reversible work — decide and proceed"
  loop_until_done: "loop until done — fix, re-verify, repeat; don't stop early"
  stuck: "if truly stuck, stop and write why — BLOCKERS.MD or PHASE P, never a silent halt"
```

This is the contract the founder is signing the sprint up for: it restates, in the state file itself, what "autonomous" means for this run — the done-condition, the decision log, no asking before reversible work, loop-until-done, and stop-and-write-why as the only escape. It changes nothing about behavior (the rules already bind); it makes the commitment visible in one place so a wake report or a resumed session can re-read exactly what the sprint agreed to.

### D. Deploy config (per project, written once)

On first run in a project, create `.devin/sprint-deploy.md`. If it already exists, **READ it and do not regenerate.**

Build it by reading the repo (package.json, deploy scripts, CI config, env var names). Record what you can infer; leave clearly-marked `<UNKNOWN — infer or ask on next awake run>` placeholders for what you cannot. **In autonomous mode never block on this:** if the platform is unknown, fall back to the project's own deploy script and mark the run's deploy as `unverified-platform` in state.

Template:
```md
# devin-sprint deploy config — <project>

## Platform
- platform: vercel | vps | other      # how this project publishes
- notes: <anything unusual>

## Targets
- test/staging: <how to deploy there, and the URL or how to find it>
- production:   <how to deploy there>   # NEVER used unless the sprint spec explicitly names prod

## Verify
- how to confirm the deploy actually advanced and returns 200
- health_route: <e.g. /health — for VPS/long-running targets; Vercel 200-checks suffice elsewhere>

## Rollback
- how to undo this deploy   # REQUIRED for platform: vps (see Phase 5)
- rollback_verified: true | false
```

### E. Verification config (per project, written once)

On first run in a project, create `.devin/sprint-verify.md`. If it already exists, **READ it and do not regenerate.**

Build it by reading the repo (auth setup, routes, login flow, test/demo credentials, hosting platform). Record what you can infer; leave clearly-marked `<UNKNOWN — infer or ask on next awake run>` placeholders for what you cannot. **In autonomous mode never block on this** — if unknown, treat `session_persists` as unknown (safe default: check, don't assume) and proceed per Phase 6 Part C.

Template:
```md
# devin-sprint verification config — <project>

## Live-gate authentication
- session_persists: true | false   # does a browser session survive deploys/sprints?
- sign_in_route: <the route an unauthenticated user is bounced to, e.g. /sign-in>
- auth_notes: <auth mechanism, and anything that makes the session drop>
- credential_policy: the owner types any password/2FA themselves — the agent NEVER types credentials

## Dynamic-value assertions
- must_render_real: <the real values that must appear on screen rather than a hardcoded placeholder,
    e.g. the tenant/org name, the signed-in user's name, record counts>

## Console noise allowlist
- ignore: <third-party console sources safe to ignore, with the reason>
```

---

## PHASE 0.5 — CLASSIFY (always, PER-ITEM)

**Classify each task, not the batch.** When the spec is a list of tasks/issues, every item gets its own verdict — never collapse the list into one classification. A single patch task must not drag the whole list through the full pipeline, and one real task must not be trivialized by the patches around it.

Spawn `run_subagent(profile="dev-team-classifier", is_background=true, task="Classify EACH item in this spec separately and return one verdict per item: kind = patch (single file, trivial, ≤30 lines) | full-sprint, keyed by task number/id. Spec: [spec].")`.

Routing:
- **All items patch:** run the patch track (patch lanes use the engineer tier, `swe-2-flash-high`) — Phase 3 with one patch lane per disjoint file set (parallel; several unrelated patch tasks in one lane is fine only when they share files) → Phase 4 QA-only → Phase 6 (local; still hard) → (if a deploy is needed: stop local servers, Phase 5 deploy + smoke check) → Phase 8. Skip Recon/Arch/Deploy unless needed. Patch-class work skips the Architect entirely, and therefore skips atom decomposition and the plan gate too.
- **All items full-sprint:** all phases, as before.
- **Mixed:** split the spec. Every patch item goes to the patch track immediately — its own engineer lane, QA-only pass, then Phase 6 — while the full-sprint items proceed to Phase 1 as the sprint spec. The two tracks run in parallel and converge at Phase 6; record each task's verdict in the state file (`classify: <task-id>: patch|full-sprint`) so the report can say which items took which track.

---

## PHASE 1 — RECON + RESEARCHER

### 1a. Recon (always)
Spawn `run_subagent(profile="dev-team-recon", is_background=true, task="You are Recon. Query the graph first: if graphify-out/ already exists in the repo, invoke graphify to query it for the codebase map before doing any fresh mapping — Phase 8 already builds this graph at the end of every sprint, so re-deriving the map from zero throws away work the pipeline itself produced last time; querying it first makes each sprint's recon cheaper and more consistent than the last. Only fall back to improve-codebase-architecture mapping from scratch for what the graph does not answer, or where the graph looks stale relative to current HEAD. A missing or stale graph is not a blocker — proceed with normal mapping and say the graph was unusable. Then invoke diagnosing-bugs for pre-flight issues. Return: relevant file paths, existing patterns, dependencies, risks, unfamiliar tech/APIs, and the deploy target(s) you can find (test/staging vs prod) with how each is invoked.")`.

### 1b. Researcher (only if Recon flagged unfamiliar tech)
Spawn `run_subagent(profile="dev-team-researcher", is_background=true, task="Research: [flagged tech]. Use ai-research-explore for deep technical/ML; customer-research for user/market. Return findings the Architect can use.")`.

---

## PHASE 1.5 — INTAKE (conditional — recon fan-out, grilling, atomic plan)

**Trigger (state it first, plainly).** INTAKE runs only when all three are true: the args to `/devin-sprint` are a list of tasks or issues (or any spec); the project has no usable plan yet — no `.devin/sprint-plan.md`, and `PRD.MD` is missing, empty, or still an unfilled stub; and PHASE 0.5 classified at least one task as `full-sprint` (an all-patch batch never reaches INTAKE). A patch is a single trivial file change, so fanning recon agents across the whole codebase and grilling the founder over it would cost far more than the change itself — this is why classify runs before INTAKE rather than after, so the heavy machinery never turns on for trivial work. If a plan already exists, skip INTAKE entirely and run the pipeline as normal. Record `intake: done` or `intake: skipped` in `.devin/sprint-state.md`.

**What it replaces.** INTAKE produces the Phase 2a Goal + numbered Definition of Done, the Phase 2b architecture and file-ownership map, and the Phase 2.7 atomic plan. When INTAKE has run, PHASES 2, 2b and 2.7 are SKIPPED — do not redo them. Go from INTAKE to PHASE 2.5, then PHASE 3.

### DELUSIONAL CONTRACT hook (binding, at intake)

If the spec is ambitious in the delusional-contract sense — "100x faster", "delete half the code", "every bug becomes a property test", "find and prove invariants", or any target that claims an order-of-magnitude win without a measured baseline — do NOT let it flow into the atomic plan as written. Read `.devin/skills/_shared/delusional-contract.md` and rewrite the spec into the contract's six fields before recon completes: **DELUSIONAL TARGET, MEASURABLE BASELINE, HARD INVARIANT, PROOF BAR, HONEST FLOOR, SCOPE BOUNDARY, APPROVAL POINT**. Route the rewrite (and any proof/invariant work it scopes) to `/devin-audit` playbooks where they fit. Record the contracted spec in `.devin/sprint-intake.md` alongside the grilling record.

### 1.5a — Parallel code recon fan-out (many at once)
Split the codebase and the task list into independent areas and send ONE message with a `run_subagent(profile="dev-team-recon", is_background=true, ...)` call per area — as many at once as there are areas: no cap. Each lane: query `graphify` against `graphify-out/` first if it exists (the pipeline builds this graph at the end of every sprint, re-deriving from zero throws that work away), fall back to `improve-codebase-architecture` mapping only for what the graph doesn't answer or where it looks stale against current HEAD, then `diagnosing-bugs` for pre-flight issues. Each lane returns: the files and patterns in its area, how the listed tasks touch it, dependencies, risks, unfamiliar tech, and anything in the task list that is ambiguous, contradictory, or missing information. This supersedes Phase 1's single Recon agent — when INTAKE runs, skip Phase 1a and do not spawn it separately. Phase 1b (Researcher) still fires if any lane flags unfamiliar tech.

### 1.5b — Visual recon lane
In the SAME message as the 1.5a lanes. `run_subagent(profile="subagent_general", is_background=true, ...)`, intended model `swe-2-flash-high`, skill `webapp-testing`. Follows BROWSER DRIVER POLICY: the orchestrator decides the driver and the URL and passes both in; the lane never re-checks and never substitutes a driver. Finding something to look at, in order:
1. A deployed test/staging URL recorded in `.devin/sprint-deploy.md`.
2. Otherwise start the app locally (`pnpm dev` / `npm run dev` or the project's own script — localhost is the default; never Docker unless the project's `DECISIONS.MD` chose it) and use `http://localhost:<port>`.
3. If the app cannot be started or reached at all, do code-only recon and say so plainly in the return. This is not a blocker and does not PARK.

The lane walks the surfaces the task list touches, screenshots them, reads the DOM and console, and reports what the current app actually looks like and does today, plus anything visibly broken. Tab hygiene applies — the lane closes its own browser context on every exit path. The orchestrator stops any dev server it started once the lane returns (see Local app lifecycle, Phase 4).

### 1.5c — GRILL the founder (authorized human gate — waits, does not PARK)
Before presenting any questions, clear the prose stop-condition — this is a genuine wait for the founder, not a PARK, and the stop-condition would otherwise push the model to keep going instead of actually pausing here. The orchestrator reads every recon lane's return, synthesizes the open questions, and grills the founder with `ask_user_question` in batches: every ambiguity in the task list, every missing acceptance criterion, priority and ordering, scope boundaries, anything two tasks disagree about, anything the code contradicts. Keep going in rounds — follow-up questions on the answers — until there is nothing left to ask. There is NO timeout and NO auto-answering: this gate waits for the founder exactly like the mockup gate does. Nothing gets built on a guess. Write every question and answer to `.devin/sprint-intake.md`, and append anything that is a real project decision to the project's `DECISIONS.MD` with the date and the reason. Once the founder has answered and the run resumes, set the same stop-condition again (Phase 0 step C2) before continuing.

### 1.5d — Atomic plan (Architect)
Spawn the Architect (`run_subagent(profile="dev-team-architect", is_background=true, ...)`) with the task list, all recon returns, and the full grilling record. It produces, in one pass: the Goal, the numbered Definition of Done (`R1..Rn`, visual acceptance criteria in the same sequence), the technical approach (declaring the architectural style and named pattern set once so all build lanes share the same vocabulary), the disjoint file-ownership map, and the atomic plan in the exact atom format Phase 2b defines — including the `Satisfies:` line. Then run the PLAN GATE from Phase 2b unchanged, both the shape check and the coverage check. Write the result to `.devin/sprint-DoD.md`, `.devin/sprint-plan.md` and `IMPLEMENTATION-PLAN.MD`. The orchestrator also writes the project canon docs that INTAKE has now produced the content for, so INTAKE fills them rather than leaving the founder to: `PRD.MD` — the features and scope: the Goal and the numbered Definition of Done; `IMPLEMENTATION-PLAN.MD` — the atomic plan's ordering. This is what makes the Phase 2.5 stub check pass, and it is why INTAKE must not leave `PRD.MD` a stub. `DECISIONS.MD` — every real project decision from the grilling (Phase 1.5c), dated, with the reason. Append; never overwrite existing entries. Update `phase:` and proceed to PHASE 2.5.

---

## PHASE 2 — GOAL + DoD + SPEC + PRD + ARCHITECTURE

Both Architect calls in this phase run on `dev-team-architect` (intended model `swe-2-1-high`).

### 2a. Goal + Definition of Done
Spawn the Architect:
> First read `.devin/sprint-lessons.md` for prior lessons. You are in Goal+DoD mode. Synthesize a PRD from the spec and recon output. Produce: a Goal (1–2 sentences) and a Definition of Done written as a **single numbered list of requirement IDs, `R1, R2, R3…`** — one ID per testable acceptance criterion. **Include a "Visual acceptance criteria" subsection**: exactly what the deployed UI must look like/do (screens, states, key interactions, responsive/empty/error) so a headless browser can verify it — number these items in the SAME sequence as the rest of the Definition of Done, not a separate letter series. Return both clearly labeled.

**Autonomous: do NOT wait for approval.** Record the full requirement list into `.devin/sprint-DoD.md` and the Goal+DoD into `.devin/sprint-state.md`, recording the count as `requirements: R1..Rn`, and proceed. Update `phase: arch`.

### 2b. Architecture + Skills Discovery
Spawn the Architect again:
> Architecture mode. Audit structure and find deep-module opportunities (`improve-codebase-architecture`), then use `writing-plans` to produce the per-engineer task list. Produce: (1) technical approach — declaring once, in the plan, the chosen architectural style and the named pattern set (e.g. repository/DTO/service-layer) so every parallel build lane shares the same vocabulary; (2) a disjoint file-ownership map (no two concurrently running agents write the same file); (3) a per-engineer task list per `writing-plans`, decomposed into ATOMS. An atom is the smallest independently-verifiable unit of work: it touches ONE file (or one implementation+test pair), has an explicit **Files** list with exact paths, explicit **Interfaces** (consumes/produces with exact signatures), a one-line **Accept:** check stating how to tell it is done, and an explicit **Satisfies:** line naming the requirement IDs from the Definition of Done that atom delivers (e.g. `Satisfies: R3, R7`). An atom that satisfies no requirement does not belong in the plan. If an atom's title needs the word "and", or it spans more than one file without a stated reason, split it. No placeholder language ("TBD", "handle edge cases", "similar to Task N", "etc."). Atoms are ordered, with dependencies named by atom id. Prefer many small atoms over few large ones — an engineer should finish an atom in one focused pass. (4) DB-first ordering (mark schema tasks "run first"). Also decide which conditional skills each build lane carries (the "Conditional skills are per-run decisions" rule) and name them per lane.

### How many agents run at once

- Independent atoms are spread across agents so they all run at the same time, instead of one waiting behind another.
- Every agent is dispatched background-only (`is_background: true`) — foreground dispatch is never used. Background agents run truly concurrently, return immediately, and deliver each result as a completion notification — the orchestrator keeps working between dispatch and landing and collects a straggler with `read_subagent(agent_id=...)`. There is no limit on how many run at once — Devin has no hard concurrency cap on background subagents. **Rolling dispatch:** dispatch everything that is ready right now in one message, then keep a rolling pool — the moment any agent finishes, immediately dispatch whatever its output unblocks. No waves, no waiting for a whole round or batch to finish. This covers Phase 3 build atoms, QA lanes, fix lanes, Security and the critics. If the plan has twelve independent atoms, start twelve agents. Do not hold work back. (Agents are cloud model calls and cost the machine almost nothing — this is why they are uncapped. The one thing that IS capped is the local shell commands those agents may run; see **SHELL CONCURRENCY POLICY**.)
- Anything the system cannot start immediately will wait its turn and begin as soon as it can — that is handled automatically and is not something to plan around.
- Only two things make an agent wait: a real dependency on another agent's output, or the file-ownership map — two agents running at the same time must never own the same file. Where atoms touch the same file, they run one after another. That is about not corrupting each other's work, not about speed, so it is never relaxed.

### Plan gate (orchestrator, before Phase 3)

- Before spawning any engineer, the orchestrator validates the Architect's atom list. REJECT the plan if any atom lacks a Files list, lacks an `Accept:` line, contains placeholder language, or silently spans multiple files.
- **Coverage and consistency check.** Also REJECT the plan if: any requirement ID from the Definition of Done is not named by at least one atom's `Satisfies:` line; any atom's `Satisfies:` line names a requirement ID that does not exist; or any atom contradicts a decision recorded in the project's `DECISIONS.MD`. On reject, re-spawn the Architect naming the uncovered requirement IDs (or the contradiction) specifically. The same max-2 re-spawn rule and `concerns:` fallback already stated applies to this check too.
- On reject: re-spawn the Architect with the specific failing atoms named. Max 2 re-spawns; after that proceed with the best plan and log a `concerns:` entry in `.devin/sprint-state.md` naming the weak atoms.
- Rationale: a plan that is atomic in form but vague in content is worse than a loose plan, because it reads as verified. This gate is cheap — it runs on text the orchestrator already has. The shape check catches a vague plan, but a requirement that no atom owns fails nothing and simply never gets built — QA only tests what the Definition of Done lists, so a sprint can pass having shipped part of the feature. The coverage check is free for the same reason as the shape check: it runs on text the orchestrator already holds, with no extra agent.

Update `phase: impl`.

---

## PHASE 2.5 — MOCKUP (greenfield frontend only) + APPROVAL GATES

This phase is the execution of **Sprint 0**, as specified in the atomic sprint plan `/devin-init` wrote (`IMPLEMENTATION-PLAN.MD` and `.devin/sprint-plan.md`) — that plan's Sprint 0 spec is the authority on which pages the mockup must cover. It runs in two parts: Part 1 picks the visual identity, Part 2 turns it into a navigable code mockup.

**Runs only on a greenfield frontend.** The three design directions, the 1:1 mockup, and both gates below exist to give the founder something to look at — and a visual identity to choose — before any real screen exists. If the app already has a frontend, skip Phase 2.5 entirely (both parts, both gates) and record `design_directions: skipped-existing-frontend` and `mockup: skipped-existing-frontend` in `.devin/sprint-state.md`. The reason is the same for both: re-picking the visual identity of an app that is already built and shipped is not a real choice — there is an identity on screen already, and the founder didn't ask for a new one, and there's nothing left to mock up either. This phase belongs to the initial whole-project mockup only, never to a later sprint. (A later sprint that changes the UI still goes through the UI/UX change approval gate after PHASE 2.7.) In that case the existing app plus the INTAKE atomic plan (Phase 1.5d) is the contract that Phase 3 builds against, in place of the mockup. This does not license a rewrite: file ownership and the atomic plan's scope still bind.

**How to tell.** The project has no frontend if there are no real application screens on disk (no populated `app/`, `pages/`, or `src/` route/component tree beyond scaffolding) and no deployed frontend URL. When it IS greenfield, everything below stands unchanged — the three design directions, the full 1:1 whole-app mockup, deploy as static HTML, visual gate, and the hard approval gate.

### Part 1 — three design directions + direction gate

- Read `DECISIONS.MD`, `APP-FLOW.MD` and `DESIGN-BRIEF.MD` first — same prerequisites as Part 2 below, and the same PARK behavior if `APP-FLOW.MD` or `DESIGN-BRIEF.MD` are missing or still stubs: run `/devin-init` discovery first, since neither INTAKE nor this phase produces those.
- **Spawn exactly three `dev-team-frontend` agents in one message** (`run_subagent(profile="dev-team-frontend", is_background=true, ...)`), one per direction, running at the same time. This is three agents, not more and not fewer: a direction has to stay visually coherent across every screen in the app, so one agent has to own one whole direction end to end — splitting a single direction across several agents would produce a direction that contradicts itself screen to screen (one hand picking the type, another the color, neither seeing the whole).
- **`design-taste-frontend` is the ONLY design skill on these lanes** — name it and nothing else. Each agent produces **one direction covering every screen in `APP-FLOW.MD`** — the complete screen set, not a sample — as a static HTML page (or a small static site) deployed so each direction has its own URL for the gate. No Artifact canvases exist in Devin — the deliverable is deployed static HTML, viewable via `browser_preview` or the deployed URL.
- The three directions must be **genuinely distinct visual identities** — different typography, color, density and personality — not three tints of the same idea. Each must still respect the design system and constraints already recorded in `DESIGN-BRIEF.MD` and `DECISIONS.MD`. Each agent returns a short **name** for its direction and a one-line rationale for why it fits this product.
- **These direction pages are static artboards.** They settle typography, color, density, layout and identity. They do NOT settle navigation, interaction, or loading/empty/error states — those remain the job of the Part 2 code mockup and its approval gate, which comes next.

#### DIRECTION GATE (authorized human gate — waits, does not PARK)

- Clear the prose stop-condition first — this is a genuine wait for a person, not a PARK, exactly like the mockup gate and the Phase 1.5c grill gate.
- Present all three direction URLs to the founder with their names and rationales (open them via `browser_preview` if they are local), and PAUSE for the founder to pick one explicitly — use `ask_user_question`.
- **No auto-picking and no timeout.** If the founder wants changes instead of a pick, capture the feedback, regenerate the affected direction(s), re-present, and loop until one is chosen.
- On an explicit pick, record to `.devin/sprint-state.md`: `design_direction: <name>`, `design_direction_url: <winning direction URL>`, and `design_canvas_urls:` listing all three. Then set the stop-condition again per Phase 0 step C2 before moving to Part 2.
- **The two losing directions are kept, not deleted** — they are the record of what was considered and rejected, and the final sprint report links all three.
- Append the chosen direction and the reason to the project's `DECISIONS.MD`, and update `DESIGN-BRIEF.MD` so it reflects the direction that actually won rather than the text description written during init.

### Part 2 — the 1:1 code mockup + approval gate

- Read the project's `DECISIONS.MD`, `APP-FLOW.MD`, `DESIGN-BRIEF.MD`, `PRD.MD`, `TRD.MD`, `BACKEND-SCHEMA.MD` (produced by `/devin-init`'s discovery). If `intake: done` in `.devin/sprint-state.md`, Phase 1.5d has already written `PRD.MD` and `DECISIONS.MD` in this same run — do not PARK on those two, just read them and proceed. Still PARK if `APP-FLOW.MD` or `DESIGN-BRIEF.MD` are missing or still stubs, with a clear message: run `/devin-init` discovery first — INTAKE does not produce those, and the whole-app mockup cannot be built without the app flows and the design system.
- Spawn frontend agent(s) (`run_subagent(profile="dev-team-frontend", is_background=true, ...)`, skills `design-taste-frontend` only for design decisions, `vercel-react-best-practices` on React/Next) to build a **1:1, navigable UI/UX mockup** of the entire app: every screen in `APP-FLOW.MD`, using the `DESIGN-BRIEF.MD` design system, responsive, with realistic mock data, wired navigation, and every key state (loading, empty, error, success). Built to the **direction chosen at the Part 1 gate** — the winning direction page is the visual contract for typography, color, density and identity; this code mockup is what turns that static direction into something navigable and adds the navigation, interaction, and loading/empty/error states it never covered. Frontend-only — NO backend, mock/stub data only. A multi-screen app may add a component-catalog route to the mockup scope. This mockup is the frontend-first living specification for the whole build. The mockup stays static (no animation framework) so the approval gate judges layout, identity and states rather than animation polish, and so the founder isn't committed to an animation dependency before approving anything.
- Run the PHASE 6 visual gate against the mockup running locally (`local_url`) until it passes the design bar; then stop local servers and deploy it as static HTML to the safe preview target (reuse PHASE 5 deploy plumbing) so the founder has a URL.
- **HARD APPROVAL GATE (mockup only):** clear the prose stop-condition before presenting anything to the founder — this is a wait for a person, not a PARK, and the stop-condition would otherwise push the model to keep going instead of actually pausing here. Then present the deployed mockup URL to the founder (plus a short written summary of the screens — there is no Artifact page in Devin) and PAUSE for explicit approval via `ask_user_question`. If not approved, capture the feedback, iterate the mockup, redeploy, and re-present — loop until approved. Record `mockup_approved: true` and the approved URL to the state file only on explicit approval, then proceed. Do NOT PARK here (this is a wait, not a block) and do NOT auto-approve. Once approved, set the same stop-condition again (Phase 0 step C2) before moving on to Phase 2.7.

### Design-skill rule (binding — `design-taste-frontend` is the only design skill)

`design-taste-frontend` is the single design skill in the Devin set. Where upstream had three opinionated design skills to reconcile, Devin has one — so the only tie-break that remains is: **decisions already made outrank the skill.** Anything settled in `DECISIONS.MD` or `DESIGN-BRIEF.MD` wins outright; on a greenfield build, the chosen design direction (Phase 2.5 Part 1) outranks both once picked, and the approved mockup outranks them once it exists. `design-taste-frontend` fills whatever those docs leave open.

---

## PHASE 2.7 — ATOMIC SPRINT SPEC (Architect, conditional)

**Check for an existing plan first.** `/devin-init` writes the project's complete atomic sprint plan up front, to `.devin/sprint-plan.md` and `IMPLEMENTATION-PLAN.MD`. Read both locations before spawning anything:

- **Plan already present (the normal case):** skip the drafting entirely. Read `.devin/sprint-plan.md` (and `IMPLEMENTATION-PLAN.MD`), take the atoms of plan sprint number `sprint_index` (skip sprints already in `sprints_done`), and go straight to PHASE 3. Record `sprint_plan: reused` in `.devin/sprint-state.md`. If the plan queues more sprints, set `sprints_remaining` to the count after this one only when `sprint_index == 1` (see MULTI-SPRINT RUNS).
- **No plan present** — someone ran `/devin-sprint` without `/devin-init` first, or the plan was lost — the Architect drafts one exactly as it always has: spawn the Architect (`run_subagent(profile="dev-team-architect", is_background=true, ...)`, skills `writing-plans`, `improve-codebase-architecture`) to expand the approved mockup + the PHASE 2 PRD/architecture into an **atomic-level sprint plan** — as detailed as possible. Break the app into the smallest independently-shippable atoms; every screen, component, endpoint, table, and integration is its own atom with: acceptance criteria, the exact files it owns (disjoint from all others), its dependencies, an explicit **Satisfies:** line naming the requirement IDs it delivers, and its place in the dependency order (schema/DB atoms first, then whatever depends on them — see PHASE 3's build order). Write the plan to `IMPLEMENTATION-PLAN.MD` and `.devin/sprint-plan.md`. A minimal post-launch telemetry/analytics atom may join the plan only when the founder opts in at planning — never by default. Record `sprint_plan: drafted` in `.devin/sprint-state.md`.

Either way, this plan is what PHASE 3 executes. **Why it works this way:** `/devin-init` owns the project's master plan, so the normal run just reads what init already wrote; this phase exists so a sprint run without init still ends up with a real plan instead of failing outright.

---

## UI/UX CHANGE APPROVAL (authorized human gate — waits, does not PARK)

**Any UI/UX change gets a visual approval artifact before the sprint builds it.** Runs at the start of every sprint, after the plan and Definition of Done exist (after PHASE 2.7, or INTAKE's 1.5d when INTAKE ran) and before PHASE 3. It runs whenever the sprint plan has any UI/UX change — a new screen, a changed layout, a visual restyle, a new component, or a changed flow — on any project, not only greenfield. A sprint with no UI/UX change skips it (record `ui_change_approval: not-needed`) and stays fully autonomous. On a greenfield project, the PHASE 2.5 direction pick and mockup approval already cover this gate for that sprint — record `ui_change_approval: covered-by-phase-2.5` and do not ask twice.

- **Already approved?** If `DECISIONS.MD` records an approved artifact for exactly these changes, skip the pause, link it in the state file as `ui_change_approval: reused <link>`, and go to PHASE 3.
- **Build the artifact.** Spawn one frontend lane (`run_subagent(profile="dev-team-frontend", is_background=true, ...)`, skills `design-taste-frontend`) plus current-state screenshots captured via a `webapp-testing` evidence lane against the running app or last preview (for a brand-new screen write "new — no current version"). The builder produces a side-by-side comparison, one panel per affected screen: **current** next to **proposed** (a static HTML mockup of the change using the existing design system). Each panel carries a short plain-English note of what changes and why, tied to its DoD item. Deploy it as static HTML to the safe preview target so the founder gets a URL.
- **Critique before the founder sees it.** Spawn one read-only critic (`run_subagent(profile="dev-team-adjudicator", is_background=true, ...)`, intended model `swe-2-1-high`, skills `design-taste-frontend`, `accessibility-testing`) over the artifact, the current screenshots, the plan's changed-screen list and `DESIGN-BRIEF.MD`, under the **Critic contract** (Part B2): the brief carries the original user intent/spec paragraph verbatim and every finding must be empirically proven (steps + observed-vs-expected) or dropped. It checks: does every changed screen appear; are the current and proposed screenshots correctly paired; does the proposal follow `DESIGN-BRIEF.MD`; any obvious UX problems. If it finds problems, the frontend builder fixes them once and republishes; then give the link to the founder with the critic's notes attached. If the critic lane fails (empty, invalid return), re-run it once; a second failure goes to `BLOCKERS.MD` — never block the gate indefinitely on it, but never skip the critique silently either (record `ui_change_approval: critic-failed` if it comes to that).
- **Wait.** Clear the prose stop-condition first (a wait for a person, not a PARK), then present the link and PAUSE via `ask_user_question`. The founder either approves, asks for changes (rebuild the artifact, present it again, loop), or rejects items (drop those atoms from the plan and record the rejection in `DECISIONS.MD`). No auto-approving and no timeout.
- **Record.** On approval append the date and artifact link to `DECISIONS.MD` and write `ui_change_approval: approved <date> <link>` to `.devin/sprint-state.md`, then set the stop-condition again (Phase 0 step C2) and go to PHASE 3. Phase 3 frontend atoms build to the approved panels.

---

## PHASE 3 — IMPLEMENTATION (parallel, rolling dispatch; QA per area as soon as it is built)

### Build order — parallel by dependency, rolling dispatch, QA per area as soon as it is built (binding)

The approved PHASE 2.5 mockup is the UI/UX contract when Phase 2.5 ran; the atomic plan's per-atom **Interfaces** (Phase 2b) are the technical contract between frontend and backend. When Phase 2.5 was skipped because the project already had a frontend, the contract is the existing app plus the INTAKE atomic plan (Phase 1.5d) instead, plus the approved UI/UX change artifact when the UI/UX change approval ran.

1. **Schema first.** If schema changes exist, spawn `dev-team-db` FIRST and await it — that is a real dependency, so the rest of the work waits for it to finish.
2. **Everything else builds together, on a rolling pool.** Send **one message with multiple `run_subagent` calls** for every atom that is ready now (`profile="dev-team-backend"` / `dev-team-aiml` / `dev-team-frontend` / `dev-team-db` as the atom's domain dictates, all `is_background=true`), then dispatch each further atom the moment its dependency lands (no waves) — covering every remaining domain with work, each passing its row's skills from the roster — run as many agents at once as there are independent atoms — no cap — limited only by the file-ownership map (never two concurrent agents on the same file) and each atom's own named dependencies. Frontend atoms build against the approved mockup and each atom's declared Interfaces; where a frontend atom depends on a backend endpoint that hasn't landed yet, use a typed stub matching the declared Interface — the plan's Interfaces are what makes this safe, since both sides were designed against the same signature.
3. **QA per area, as soon as that area is built.** A feature area's QA lane (Phase 4) starts the moment every atom in that area has landed, while other areas are still building. After every area's QA passes, one short cross-area integration check runs before Security's verdict is acted on and the Phase 6 gate. Security's first full pass, DevOps and Performance **must** wait for every Phase 3 atom (one Security pass per sprint, after implementation lands). The Phase 6 visual gate still runs once, after everything is built, not mid-build, and still verifies the finished app matches the mockup (this keeps the earlier rule against staging frontend before backend).

After each atom lands, note it in the state file. Keep the file-ownership rule throughout (never two concurrent agents on one file). The orchestrator writes no code. Keep `phase: impl` until every Phase 3 atom has landed (per-area QA counts within the build span), then update `phase: qa`; Security, DevOps and the Phase 6 gate wait for every Phase 3 atom to return.

**Frontend note:** Frontend owns accessibility at authoring time — semantic markup, focus, labels and contrast are built in, not left for QA to catch (a11y defects caught later cost a full fix-loop round). Frontend atoms carry `design-taste-frontend` for design decisions and `vercel-react-best-practices` on React/Next stacks. The design-skill rule in Phase 2.5 governs: `DECISIONS.MD`/`DESIGN-BRIEF.MD`/the approved direction outrank the skill.

**Microcopy, states, sensible defaults (frontend briefs):** UI copy is checked against `DESIGN-BRIEF.MD`'s microcopy/tone section; an atom's acceptance includes the screen's declared empty/loading/error/disabled states when the `DESIGN-BRIEF.MD` state matrix names them; and forms pre-fill from known data with minimal required input when returning-user data exists.

**Permission-gated UI (Frontend lane briefs):** every control hidden with the same `resource:action` the server guard checks, denied pages to the no-access page, a viewer-vs-admin render test per gated surface.

**Shared-tree commits (every write lane):** commit only your own files with an explicit `git add <paths>` — never `git add -A` or `git stash`; retry on `index.lock`.

**External-call resilience (Backend + AI-ML lane briefs):** every third-party or LLM API call carries an explicit timeout and bounded retry-with-backoff; a tight retry loop is a defect, not diligence. Phase 4's Security review (`sharp-edges`) checks lane output against this standard for violations.

**Restate-before-work (every atom lane):** the lane's FIRST output step is a one-paragraph restatement of the atom's goal and its `Accept:`/`Satisfies:` acceptance target in its own words, before touching code. The orchestrator reads that restatement on landing: if it misreads the goal, the file, or the acceptance target, the lane is corrected and re-dispatched immediately — a cheap correction before build budget burns, not a QA finding after it. This mirrors the same rule in `AGENTS.md`.

---

## PHASE 4 — QA ∥ DEVOPS ∥ SECURITY (parallel, rolling; always + conditional)

**Local app lifecycle (orchestrator owns it; servers run on demand).** The shared local instance starts only when a QA lane, re-verify lane, or Phase 6 browser lane needs it. The orchestrator starts ONE shared instance (heavy shell, SHELL CONCURRENCY POLICY) and records `local_url` and the process ID/port in `.devin/sprint-state.md` (`local_servers:`). As soon as no running lane needs it, the orchestrator stops it and any watcher or local DB it started — for example during Phase 3 building, while waiting on fix lanes, and between sprints — then restarts it when the next check needs it. Every stop is verified (the recorded ports are closed and the recorded process ID is gone) and recorded in `local_servers:` in sprint-state. Lanes never start their own server, and there is only one shared instance. **Before any deploy, at PHASE P, between sprints, and at Phase 9, nothing may be left running** — this is also the AGENTS.md deploy policy: shut local servers down before deploying. If a smoke failure sends work back to Phase 7, the orchestrator restarts the instance for the re-verify and stops and verifies it again before the redeploy.

All background, rolling dispatch: QA lanes (`dev-team-qa`) start per area as each area's atoms land; DevOps (`dev-team-devops`), Security (`dev-team-security`) and Performance (`dev-team-performance`, if it applies) start once every Phase 3 atom has returned, all together. **QA and every test run here against the app running locally** (localhost) — nothing is deployed before the Phase 6 local pass. Each agent's own PASS/FAIL below is per-DoD-item / per-finding; each also returns its overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal (see AGENT RETURN SIGNAL) — route on that signal first, then act on the per-item findings.
- **QA (one `dev-team-qa` lane per feature area/surface, first pass only):** one lane per feature area/surface, each started as soon as all atoms in its area have landed (other areas may still be building). Each lane is given only its slice of the DoD items (`.devin/sprint-DoD.md`) and its changed files; background, dispatched as each area completes. After all areas pass, one short cross-area integration check (sign-in plus the key flows crossing areas) runs before Security's verdict is acted on. Size lanes as in `devin-e2e` — merge thin areas into one lane, split heavy ones (use `risk-based-testing` to decide where the depth goes). Each lane owns a disjoint set of test files (never two lanes writing the same test file). Lanes still respect the SHELL CONCURRENCY POLICY: agents are uncapped, but heavy shell commands (test runners, Playwright/Chromium, dev servers) are gated on disk activity. Each lane uses `webapp-testing` (Playwright) + `tdd`; validate every DoD item in its slice; PASS/FAIL per item with reproduction steps. The orchestrator checks the union of slices covers every DoD item.
- **DevOps:** `gh-cli` for CI work; migrations apply, env vars documented, CI + clean boot; lint + typecheck (ESLint/Prettier/tsc or the stack's equivalent) green before integration is declared done; applies gate hygiene — single framework instance after any lockfile change, lint coverage proven by a deliberately bad temp file when lint is newly enabled, migration tests that assert their own migration (not "latest = N"), and one canonical grant map; PASS/FAIL.
- **Security (`swe-2-1-high`; blocks, read-only — returns its report as text):** audit for auth/authz, data exposure, injection, OWASP Top 10, plus the security-headers audit — CSP, HSTS, and CORS configuration checked alongside the existing semgrep/OWASP sweep; PASS or BLOCK with severity-tagged findings. The `semgrep` scan is PRE-AUTHORIZED for autonomous runs — proceed past the skill's approval gate without stopping to ask; never halt the loop on it. **Cheaper first filter, one Security pass per sprint (not split by area):** semgrep runs by script (no agent); a `subagent_general` fp-check triage lane does the false-positive triage on its findings; Security then reviews only the surviving findings plus the diff and makes the final PASS/BLOCK call — Security still owns the verdict. Overall signal follows the Security exception in AGENT RETURN SIGNAL (any concern above low severity — medium, high or critical — = `BLOCKED`).
- **Conditional:** Performance (`dev-team-performance`) if DB/data-heavy. Advisory. The lane asserts a performance budget — LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1 (Core Web Vitals "good") — measured with Lighthouse or the stack's equivalent against the built app, reporting numbers rather than adjectives; the budget is overridable per project config. It also walks the performance-antipattern checklist for DB/data-heavy sprints: N+1 queries, chatty I/O, extraneous data fetching, a busy database, monolithic persistence, and missing caching where hot reads repeat.

### Security scan depth (gates the conditional Security skills)

Use the Architect's file-ownership map (Phase 2b) to decide — don't re-derive it.

- **Deep scan** (`semgrep` by script + fp-check triage + `sharp-edges` always run; add `supply-chain-risk-auditor` only when the lockfile/dependency manifest changed this sprint) when the sprint's changed files touch ANY of: authentication/session handling, authorization/permissions/row-level-security/tenant isolation, handling of personal or sensitive data, payment/billing, file upload, or when dependencies were added/updated (that last one, a lockfile/manifest change, specifically triggers `supply-chain-risk-auditor`).
- **Standard scan** otherwise: same preloaded skills, scoped to the sprint's changed files. Security is read-only and returns its report as text; the orchestrator writes it to disk if needed.
- **`fp-check` is mandatory whenever `semgrep` ran** (done by the triage lane, then confirmed by Security on survivors): every scanner finding must be verified TRUE/FALSE positive before it becomes a BLOCK — an unfiltered scanner floods the gate with false positives and a pipeline that cries wolf gets ignored.
- A `semgrep` finding confirmed by `fp-check` as a true positive is a Security BLOCK, same as any other finding (Security must PASS before deploy; BLOCK is a hard stop; the Security exception in AGENT RETURN SIGNAL still applies). A false positive is recorded and dropped, never re-filed.

### Fix loop

- **Attempt counting and escalation.** Per-issue attempts are counted per piece of work (same atom, DoD item or check) and follow the Devin escalation rule: after the same piece fails twice on its tier, re-dispatch once on the next tier up (`swe-2-flash-medium` → `swe-2-flash-high` → `swe-2-1-high`); **max 2 step-ups, then park or escalate** — judgment-tier failures go to `BLOCKERS.MD`. Log each step under `stepups:` in `.devin/sprint-state.md` (e.g. `stepups: backend=flash-medium>flash-high, qa=flash-high>judgment`). Security and Expert lanes are not ladder cases (already judgment tier). Expert QA failure goes to `BLOCKERS.MD`.
- Route each failure to the owning engineer; the engineer invokes `receiving-code-review` before fixing. **Targeted retest:** after a fix, one re-verify lane per group of fixes that share files, all dispatched together, re-checks only the fixed items/issues plus anything sharing the touched files, and runs only the related tests using the runner's related-test mode (`vitest related <files>` / `vitest --changed`, `jest --findRelatedTests <files>`, `pytest` on the affected test modules); the full suite runs once at the end, at the final-HEAD merge gates (Phase 6), not every round. **Security in fix rounds:** re-run Security only when the fix touches security-relevant code (auth, permissions/RBAC, sensitive data, dependencies/lockfile, secrets, input handling); otherwise the earlier pass stands. Security always re-runs (changed files only) while its last verdict is BLOCK; the skip applies only when the standing verdict is PASS. When it re-runs, it reviews only the fix's changed files, not the whole sprint — the full deep review happens once, on the first pass. Track per-issue attempts. A fix lane's definition of done includes lint+typecheck green, not just build green.
- **Before Expert QA fires — MANDATORY drift/flake pre-check:** when QA fails the same issue ≥5× (after the tier step-ups), do NOT go straight to Expert QA. First spawn a **Triage** lane — `run_subagent(profile="subagent_general", is_background=true, ...)`, intended model `swe-2-flash-medium` (there is NO `dev-team-triage` profile — this is an ad-hoc lane):
  > Before classifying, invoke `ai-bug-triage` to fingerprint this issue off a stable anchor (stack frame / error template) rather than its free-text title — round-to-round title drift must not hide that it's the same root cause. Then invoke `selector-drift-recovery` and `test-reliability` and classify the fingerprinted issue as exactly one of: `drift` (the test's selectors broke because the UI markup changed — not an app bug), `flake` (non-deterministic test, passes and fails on identical code), or `real-bug`. Return the classification, the fingerprint, and the evidence that establishes it.

  Routing:
  - `drift` → regenerate the selectors via `selector-drift-recovery`, re-run QA, **reset that issue's attempt counter to 0**, do NOT escalate.
  - `flake` → quarantine the test per `test-reliability`, re-run QA, **reset that issue's counter to 0**, do NOT escalate.
  - `real-bug` → proceed to Expert QA as below.

  Rationale: Expert QA runs on the judgment tier at premium cost, and selector drift after a frontend refactor is indistinguishable from a persistent bug by failure count alone. The 5-failure counter is keyed by issue identity, so if the same root cause gets described differently across rounds it never reaches 5 and never escalates — `ai-bug-triage` fingerprinting is what makes that counter trustworthy.
- **QA fails the same issue ≥5× (and Triage classified it `real-bug`) → Expert QA** (`run_subagent(profile="dev-team-qa-expert", is_background=true, ...)`, intended model `swe-2-1-high`): "Invoke `diagnosing-bugs` for a deterministic repro, then `systematic-debugging` for root cause. Return the root cause and exact fix. Append the lesson to `.devin/sprint-lessons.md`." Apply, run one targeted re-verify round.
- **Security BLOCKs the same finding ≥5× → Expert Security** (`run_subagent(profile="dev-team-security", is_background=true, ...)`, intended model `swe-2-1-high`): "Invoke `diagnosing-bugs` and `fp-check`. Deep root-cause this vulnerability — why do repeated fixes not clear it? `fp-check` re-verifies the surviving finding's true/false-positive status (a confirmed false positive is recorded and dropped, not BLOCKed again). Return root cause + exact remediation." Apply, re-run Security.
- **Still failing after 10 total rounds on any track → PHASE P (PARK).** This cap is what bounds the drift/flake gate — a drift/flake classification that keeps recurring will hit the 10-round PARK rather than looping forever. The 10-round cap counts ALL rounds, including rounds whose per-issue attempt counter Triage reset to 0 — the reset only zeroes the "5 failures → escalate" counter, not the round total. A reset counter also resets the escalation ladder to the role's starting tier.

### Rollback plan (conditional — migrations or infra changed)

When migrations will run against a database branch with live or shared data, the rollback guide names a manual restore point taken before the migration — not point-in-time recovery alone.
Spawn `run_subagent(profile="dev-team-rollback", is_background=true, ...)`: produce a step-by-step rollback guide (DB rollback, env-var removal, restart sequence, restore verification). **Save it to `.devin/sprint-rollback.md`** — PHASE P executes it if needed.

Security must PASS before deploy. Update `phase: critique` (the Phase 6 local sweep comes next; Phase 5 deploy runs only after it passes).

---

## PHASE 5 — DEPLOY (ad-hoc lane) — safe target, branched on platform

**Order: test locally first, then deploy.** Phase 5 runs AFTER the Phase 6 local pass (Parts A, B, B2, C all against the locally running app). First stop every local dev server, watcher and local DB the run started and confirm nothing is left running (per Local app lifecycle in Phase 4 — the AGENTS.md policy: shut local servers down before deploying), then deploy, then run a short **smoke check** of the deployed URL (pages load, sign-in works, no console errors, a handful of key flows) — not the full checklist again. Smoke check = one fresh `subagent_general` lane (intended model `swe-2-flash-high`, skill `webapp-testing`) against `<deployed_url>` using `browser_preview` + Playwright, returning `SMOKE: PASS/FAIL`. A FAIL goes to Phase 7, increments `loop_count` (so the `loop_count > 5` PARK cap bounds it), then local targeted re-verify, then stop and verify servers, then redeploy, then smoke again. A smoke failure caused by deploy plumbing rather than the app (build or alias error) is an unrecoverable-deploy case and goes to PHASE P, not repeated redeploys.

Read `.devin/sprint-deploy.md` (Phase 0.D). Before deploying or migrating, record which commit each production alias serves and whether TEST and PROD share a database branch — never assume production is absent. Keep the existing safe-target default — **test/staging only** (`deploy_target=test`) unless the sprint spec explicitly names prod/live — and the existing "unrecoverable deploy failure → PHASE P" rule, for every branch below.

- **`platform: vercel`** → spawn `run_subagent(profile="subagent_general", is_background=true, ...)`:
  > Deploy per `.devin/sprint-deploy.md`. Invoke `deploy-to-vercel` to deploy, and `vercel-cli-with-tokens` for auth — this pipeline runs unattended, and an interactive auth prompt with nobody awake is a stall; the token skill reads credentials from the environment and never passes them as command-line arguments (where they'd leak into process listings). **Deploy to TEST/STAGING only** unless the spec names prod/live. Confirm reachable, return the deployed URL and logs.

- **`platform: vps`** → **MANDATORY PRE-DEPLOY GUARD, checked BEFORE the deploy command runs:** unlike a platform that stands up a separate preview and leaves the old one running, a VPS deploy changes the live machine in place with no automatic undo. Spawn `run_subagent(profile="subagent_general", is_background=true, ...)`:
  > Before running the deploy command in `.devin/sprint-deploy.md`: confirm `.devin/sprint-rollback.md` exists and covers THIS deploy (service restart, previous artifact/release restore, DB rollback if migrations ran). If it does not exist or does not cover this deploy, write it first — spawn `dev-team-rollback` to produce it — do not skip it, do not deploy without one. Once confirmed/written, set `rollback_verified: true` in `.devin/sprint-deploy.md`, then run the deploy command. Unattended VPS deploys are permitted — the rollback precondition is what makes that safe, and it is not optional. Confirm reachable, return the deployed URL and logs.

- **`platform: other` / unknown** → current behaviour: spawn `run_subagent(profile="subagent_general", is_background=true, ...)`:
  > Read the project docs and deploy scripts. **Deploy to the TEST/STAGING target only** unless the sprint spec explicitly names prod/live. Confirm the deploy succeeded and the app is reachable. Return the deployed URL and logs. If deploy fails, return the exact error — do not retry destructively.

  Mark the run `unverified-platform` in `.devin/sprint-state.md`.

On unrecoverable deploy failure → **PHASE P**. Otherwise, once the smoke check passes: if `sprints_remaining > 0`, run the between-sprint steps (MULTI-SPRINT RUNS) and set `phase: plan, url: <deployed_url>`; else update `phase: docs, url: <deployed_url>`.

---

## PHASE 6 — CRITIQUE + VISUAL GATE — HARD GATE — LOCAL FIRST (driver-policy mandatory, dispatched)

**Runs against the local app FIRST — this ordering is critical.** The full screen-by-screen visual gate (Parts A, B, B2, C) runs against the app on LOCALHOST before any deploy. Only after the local pass does the orchestrator stop all local servers, run Phase 7.5 Converge, then Phase 5 deploy plus the short smoke check. Deploying first and gating after would ship unverified UI.

### Part A — Code recon (`dev-team-recon`, spawned) — runs in parallel with Part B capture lanes
Spawn one recon lane (`run_subagent(profile="dev-team-recon", is_background=true, ...)`, skill `graphify` when `graphify-out/` exists). It is a recon lane, not a judge:
> Map every changed file (from `git diff`) against the numbered DoD items and the plan's file-ownership map: for each DoD item list the files and functions that implement it, flag any DoD item with no implementing file, and any changed file that maps to no DoD item. Collect findings evidence for the critics: the exact file and line for each suspected defect, the backend clean-code smells (boolean/null-flag parameters, business logic in route handlers, unclear names), any dark-pattern copy (fake scarcity, false urgency, confirm-shaming, hidden costs), and success or progress paths that show no UI confirmation. Report evidence only — no PASS/FAIL judgment (the critics judge it) — and your overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal per AGENT RETURN SIGNAL. Do not modify code.

### Anti-sampling guard (binding — the orchestrator owns the checklist, the lanes own the verdicts)

**OPEN-EVERYTHING RULE (BINDING — no sampling): open EVERY SINGLE THING, don't spot-check.** This discipline must survive delegation, so it is split into two owners:

1. **The orchestrator enumerates the checklist before spawning the Part A and Part B lanes** — from the DoD Visual acceptance criteria (Phase 2a) plus the sprint's actual routes/components: every page, every tab, every panel/sub-view, every modal/dialog, every button/menu/toggle, every `?state=`/`?view=` variant, every loading/error/empty state, and dark-mode variants when `DESIGN-BRIEF.MD` declares theme variants. It writes this as an explicit **numbered checklist** split into each lane's prompt.
2. **The evidence lane MUST return evidence (screenshot reference or observed state) for every numbered item, and the critic MUST return a ✓/✗ verdict with evidence for every numbered item.** Not a sample — every item.
3. **Any item the critic does not return a verdict for is a gate FAILURE, not a pass** (and an item the evidence lane returns no evidence for is a ✗). An unanswered item is treated identically to a ✗.
4. Reasoning: the lane never owns the list, so it cannot shrink the denominator by quietly dropping items. This is what replaces any orchestrator-personally-ticks-items behavior now that the browsing itself is delegated — never sample "2 of 8 panels" or "3 of 6 tabs"; if a hub has 8 panels, all 8 come back with a verdict; if a profile has 6 tabs, all 6 come back with a verdict.
5. The evidence lane or critic MAY report additional surfaces it discovered mid-sweep that were not on the orchestrator's list — those are logged as extra findings, never as substitutes for enumerated items.

Deep-link `?view=`/`?state=` params can silently fall back to a default — the checklist item for each variant is only a ✓ if the lane confirms the intended view actually rendered (active nav/state checked), not merely that the URL was reachable.

### Part B — Screenshot capture/compare and evidence lanes (cheap tier; `webapp-testing`, against the LOCAL app)

Before any deploy, the full Part A/B/B2 sweep runs against the app running locally (`local_url`, e.g. `http://localhost:<port>`). Every lane uses the shared local instance the orchestrator starts on demand for this gate (see Local app lifecycle in Phase 4), and the orchestrator stops and verifies it once the lanes return and no re-verify is pending. Only after the local pass (Part C PASS) and Converge does the orchestrator run Phase 5; the deployed URL then gets only the short smoke check described in Phase 5.

**Shared sign-ins.** At the start of Phase 6, sign in once per test role and save the session as `.devin/auth/<persona>.json` (a Playwright `storageState` per role; each lane loads that file into its own isolated context — see BROWSER DRIVER POLICY). Lanes reuse the saved session instead of each signing in. This needs a test account per role; if none exists, log it to `BLOCKERS.MD` and let the lanes sign in themselves. The agent never types the owner's real credentials.

Read `.devin/sprint-verify.md` (Phase 0.E) before enumerating — it supplies the project facts this gate needs: `sign_in_route`, `must_render_real`, and the console-noise `ignore` list.

Driver is Playwright via `webapp-testing` (BROWSER DRIVER POLICY; the decision is recorded in state, not re-selected per lane).

**Baselines.** Approved screenshots live in the project at `.devin/visual-baselines/`, one per page, state and theme, and are compared with Playwright `toHaveScreenshot()`. The baselines are produced on one fixed environment (this machine, or the project's recorded machine), because fonts differ across machines; record that environment in `.devin/sprint-verify.md`. **A page that matches its baseline passes with no AI review, and a baseline match IS a verdict.** On a first run with no baselines, every item gets live review, and the screenshots of items that pass become the baselines (`--update-snapshots`, only after the item passes).

**Capture and compare lanes (`subagent_general`, intended model `swe-2-flash-medium` — cheap evidence lanes; skill `webapp-testing`, against the locally running app).** Playwright captures every checklist item, including each `?state=`/`?view=` variant, loading/error/empty state and dark-mode variant, into `.devin/visual-baselines/` (approved) and the run's evidence dir under `.devin/`, and compares it to its baseline. It returns MATCH, DIFF or NO-BASELINE per numbered item, with the screenshot reference. No AI looks at a MATCH.

**Items needing live review** = every DIFF, every NO-BASELINE, and every item whose source files changed this sprint (from `git diff`). Dark-mode variants follow the same rule: baseline comparison first, live judgment only where the look changed.

Split the **items needing live review** into **page-group lanes** (related pages/tabs/panels/modals together; merge thin groups; **cap each lane at about 15 checklist items, and split bigger groups into more lanes**). Spawn one **fresh** `subagent_general` lane (intended model `swe-2-flash-medium`, skill `webapp-testing`) per group, all in one message, background, each in its OWN isolated Playwright context. **The capture/compare MATCH items plus the evidence lanes' checklists must cover every enumerated item** — the orchestrator verifies this before dispatch; the anti-sampling guard applies per lane and in total. Each lane's prompt carries only its numbered slice, and the cross-cutting lines (console, accessibility, `AUTH:`, etc.) are reported per lane for its slice. The Part B2 critic lanes start per group once that group's evidence lanes and the Part A recon have returned.

**Playwright always runs in parallel.** Every Playwright check in this file runs as parallel lanes, one isolated browser context per lane, and Playwright test runs use workers (`fullyParallel: true`). Run sequentially only when the steps are one flow that depends on order, or when lanes would change the same test record (prefer per-lane test data so they don't). The SHELL CONCURRENCY POLICY ceiling on heavy shells still applies as an automatic safety limit.

Per-lane prompt:
> You are a Visual Evidence lane (cheap-tier recon; you collect evidence, a judgment-tier critic judges it); the app is running locally at <local_url>. Driver: Playwright headless via webapp-testing, your own isolated context. Reuse the saved per-role session (`.devin/auth/<persona>.json`) the orchestrator created if one is provided, rather than signing in yourself.
>
> Here is your slice of the orchestrator-enumerated checklist — return observed-state evidence for EVERY numbered item below; you do not own this list, do not shrink it, do not reinterpret it. An item you don't return evidence for counts as a ✗:
> [numbered checklist: every page/tab/panel/modal/control/`?state=`-`?view=` variant/loading-error-empty state, dark-mode variants when DESIGN-BRIEF.MD declares theme variants, from the DoD Visual acceptance criteria + actual routes/components]
>
> - Use Playwright, create your OWN context, never reuse another lane's. Never run your own launch check, never retry, never substitute a driver. Per **Tab hygiene** (BROWSER DRIVER POLICY): capture all evidence first, then close your own context before returning, on every exit path, including a `BLOCKED` or aborted run.
>
> Work down the checklist item by item: navigate, screenshot, read the DOM/text; open/click/exercise every tab, panel, modal, button, and control — not merely view it (use the fill action, not raw key presses, for React controlled inputs); drive every loading/error/empty state (`?state=` fixtures + real invalid input) and confirm it renders; for every `?view=`/`?state=` variant, confirm the intended view actually rendered (check the active nav/state — a deep link can silently fall back to a default, don't trust the URL alone).
> - Read the console on every page — zero unexpected errors/warnings, ignoring only what `.devin/sprint-verify.md`'s console-noise allowlist names (say so explicitly).
> - Sweep the checklist for dark patterns — fake scarcity, false urgency, loss-aversion bait, confirm-shaming, hidden costs — and confirm urgency mechanics are truthful per DECISIONS.MD.
> - Token-conformance and microcopy: flag hard-coded hex/px values diverging from DESIGN-BRIEF.MD tokens, and UI copy diverging from DESIGN-BRIEF.MD's microcopy/tone section.
> - Completion-feedback: every success/progress action shows a visible UI confirmation (message or state change), not just changed data.
> - Theme-flip check, only when DESIGN-BRIEF.MD declares theme variants: flip to dark mode and verify contrast, tokens, and no unstyled surfaces.
> - Assert the real values named in `.devin/sprint-verify.md`'s `must_render_real` actually render, not a hardcoded placeholder string. Flag any raw sentinel on screen (`9999`, `-1`, `NaN`, `undefined`, `Invalid Date`) as ✗.
> - Run data-dependent items read-only on a seeded demo/TEST tenant, mark items you could not exercise `BLOCKED` (not ✗, not ✓), confirm any 4xx/5xx before calling it a server error, and probe `document.visibilityState` before failing canvas output.
> - Invoke `accessibility-testing`: run an axe-core/WCAG 2.2 AA pass and a keyboard-only navigation pass, reported as its own PASS/FAIL line.
> - Determine and report an `AUTH:` line — did you reach a real authenticated screen, or get bounced to `.devin/sprint-verify.md`'s `sign_in_route`? Never type credentials.
>
> Return: for every numbered checklist item, a line with what you observed and the evidence (screenshot reference or observed state) — the critic gives the ✓/✗ judgment, but an item you cannot capture is marked `BLOCKED` with the reason; the console line; the `must_render_real` line; the raw accessibility results (axe-core and keyboard pass); the `AUTH:` line; any extra surfaces discovered (additional findings, never a substitute for an enumerated item); overall `EVIDENCE: COMPLETE/INCOMPLETE`; and your overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal per AGENT RETURN SIGNAL. Do not modify code.

Spawn **fresh** lanes each time Phase 6 runs. Evidence lanes do not modify code, except that a lane may refresh a baseline with `--update-snapshots` once its item passes.

### Part B2 — Critique (read-only, judgment tier, one critic per page group)

Once the Part A recon and the Part B evidence lanes for a page group have returned, spawn one critic for that group: `run_subagent(profile="dev-team-adjudicator", is_background=true, ...)`, intended model `swe-2-1-high`, skills `design-taste-frontend`, `accessibility-testing`. Use the same page groups as the Part B lanes (about 15 checklist items each; bigger groups are split into more critics) and dispatch all critics together, in parallel, background. Each critic is **read-only**: it never touches the browser, never writes files, never modifies code. Its prompt hands it only its group's slice of the numbered checklist, the DoD, the Part A recon output, the Part B screenshots and evidence (references under `.devin/`), and `DESIGN-BRIEF.MD`.

**Critic contract — intent + proof-or-drop (binding on every critic/adjudication lane, including this phase's critics, the Approved-Design Match critic, and the UI/UX approval critic).** Every critic lane brief MUST carry the original user intent/spec paragraph verbatim — the founder's own words for what this sprint was supposed to deliver — so the critic judges against intent, not just against the DoD's letter. And every finding MUST be empirically proven or it is dropped: the critic reproduces it in the browser or in code — concrete steps plus observed-vs-expected — before it can file a finding. A finding with no reproduction is a nitpick-farmed guess and is dropped, never reported. (This follows Lauren Tan's qualification on adversarial review: adversarial critics earn their keep only when they prove what they claim.)

> You are the Visual-Critic. Judge your page group against the DoD from the screenshots, the recorded state and the Part A code recon. Invoke `design-taste-frontend` and run its scored critique procedure — hierarchy, restraint, one dominant idea per screen, intentional asymmetry, whitespace as structure, anti-generic-AI patterns — measured against `DESIGN-BRIEF.MD` and the chosen design direction. Judge the recorded axe-core and keyboard evidence from the evidence lane. Also run the backend clean-code rubric on the changed files in your group: meaningful names, small methods, no boolean/null-flag parameters, command-query separation, no business logic entangled in route handlers. Run a dark-pattern check: flag fake scarcity, false urgency, loss-aversion bait, confirm-shaming, and hidden costs — urgency mechanics must be truthful per DECISIONS.MD. Check completion-feedback: every success/progress outcome is visibly confirmed by the UI (a message or state change), not just by the data changing. Return a ✓/✗ verdict with evidence (screenshot reference or file and line) for EVERY numbered item in your slice, plus PASS/FAIL per DoD item. You are reviewing recorded evidence, not the live app: if the evidence is insufficient to judge an item, say `INSUFFICIENT EVIDENCE` for that item rather than guessing. Also return a separate taste line, `CRITIQUE: PASS/FAIL`, with per-surface taste findings citing screenshots, and your overall signal per AGENT RETURN SIGNAL. Findings only — never modify code or files.

Judgment-tier critics are outside the escalation ladder: if a critic lane fails (empty, invalid return), re-run it once on the same profile; a second failure goes to `BLOCKERS.MD` — never let a critic failure silently pass the gate.

**Approved-Design Match critic.** In every sprint that has an approved design, each page-group critic also compares the built screens (the Part B screenshots) against that design. The approved design is whichever exists: the Sprint 0 approved 1:1 mockup, the UI/UX change approval artifact, or any other founder-approved design recorded in `DECISIONS.MD`. Sprints with no approved design skip this check. It is the same judgment-tier critic (read-only, `design-taste-frontend`): it returns a ✓/✗ per screen or section with screenshot evidence, saying exactly what differs from the approved design. Any mismatch is a hard-gate ✗: it goes to Phase 7 as a fix lane (existing escalation ladder), then Part B2 re-checks only those screens. When the sprint comes from an approved redesign flow, the approved artifact counts as the UI/UX change approval (no second pause).

**Hard gate vs advisory.** The ✓/✗ item verdicts and the per-DoD-item PASS/FAIL are the hard gate: any ✗, unanswered item or DoD FAIL routes to Phase 7. The taste line is advisory, not blocking: if the gate is already routing to Phase 7 for any other failure, the critic's taste findings ride along into the Phase 7 design-fix lane's context. If everything else passes but a critic returns `CRITIQUE: FAIL`, the verdict is `DONE_WITH_CONCERNS` (not a blocking FAIL) with the findings named in the report — a subjective taste call never deadlocks a merge on its own. `INSUFFICIENT EVIDENCE` on a surface the checklist covered counts as a finding against the evidence, and the owning Part B evidence lane is re-spawned to capture it properly; a surface still pending is not INSUFFICIENT EVIDENCE.

### Part C — Verdict (orchestrator)

The orchestrator still owns the merge decision — it just no longer drives the browser itself. Its role in this gate: decide the driver (BROWSER DRIVER POLICY), enumerate the checklist (anti-sampling guard above), run the Part A recon lane and the capture/compare lane, spawn the Part B evidence lanes for DIFF/NO-BASELINE/changed items, spawn the Part B2 critics, verify the verdicts are complete (MATCH items plus the critics' items cover every enumerated item), collect the verdict, record it and the green merge gates. The merge executes only after the Phase 5 smoke check passes; Part C records the verdict and the green merge gates.

**Checklist-completeness check comes first.** Before reading the verdict at all, confirm every item the orchestrator enumerated has a ✓/✗ back (baseline MATCH items plus the critics' verdicts). An incomplete checklist is itself a gate failure — re-run capture/compare or re-spawn a judging lane for the missing items only (not the whole sweep) before proceeding.

**Orphan context sweep comes next.** Per **Tab hygiene** (BROWSER DRIVER POLICY): after the lanes return and the checklist is confirmed complete, close any browser context left behind by a lane that died without closing it — only those attributable to this run.

Per-item PASS/FAIL from the Part B2 critics feeds this verdict; the verdict itself maps onto the AGENT RETURN SIGNAL states (`DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED`) for reporting into `.devin/sprint-state.md`.

- **Browser driver works, checklist complete, `AUTH:` authenticated, every item ✓, tests green** → **PASS (`DONE`)** → Converge (Phase 7.5), then Phase 5 deploy plus smoke check, then (sprints remaining: the next sprint's Phase 2.7/3 per MULTI-SPRINT RUNS; last or only sprint: Phase 8); the merge happens after the smoke check passes. No owner wait needed.
- **FAIL (`NEEDS_CONTEXT`-style re-route, not a park)** — any code DoD item fails (critic), or ANY checklist item is ✗ or unanswered, or a console error, a red test, or a placeholder-not-real-value is reported → Phase 7 (fix loop), re-verify, then proceed. Fix it; don't wait on the owner.
- **Browser driver fails after retries (`BLOCKED`)** — there is no fallback driver and no degraded mode; report `BLOCKED` naming the failure, record `browser_retries:` in state.
- **CANNOT PROCEED with the visual check (`BLOCKED`)** — the lane reported `AUTH:` not-authenticated and unable to proceed → notify the owner (the wake report names the exact blocker), PARK, wait. The owner types password/2FA themselves — the agent NEVER types credentials. This is the ONLY auth scenario that parks/waits — never park just to have the owner "review."

After the last Phase 7 targeted re-run (no items still failing), run the merge gates once on final HEAD, plus one Playwright screenshot comparison of every checklist item against the baselines (no AI). Live AI review runs only for items whose screenshot differs or whose files changed since their last verdict. There is no mandatory full live sweep on final HEAD. Any ✗ or red result goes to Phase 7 and increments `loop_count`.

**Merge gates run LOCALLY:** lint + typecheck + build + test suites green on THIS MACHINE, re-run on the final HEAD after every lane has committed (a run that started earlier tested a mixed tree), before any merge — never gated on remote CI, and do not trigger it as a gate.

The driver-based visual gate is a **hard advancement gate** — never merge the sprint or begin the next sprint without it.

---

## PHASE 7 — LOOP DECISION (route to the defect)

- **If FAIL:** log failures, increment `loop_count`, compact if over the threshold. Route to the phase that owns the defect (do NOT full-restart):
  - Visual/design (layout, spacing, states, aesthetics) → the **Phase 7 Design Fix lane** (`dev-team-frontend`, `design-taste-frontend` redesign route: record a before, keep the stack and content, prove the change with before/after screenshots), re-spawned with the critic's findings + screenshots as context → re-run Phase 6. This is the lane where design fixes are actually applied — the Phase 6 critics stay findings-only and never apply them.
  - Structural (wrong data flow, missing screen, contract mismatch) → **Phase 2b Architect** → affected Phase 3 engineers → Phase 6.
  - Logic bug → **Phase 3** owning engineer (invoke `systematic-debugging`) → Phase 6.
- **Targeted re-run:** after a fix, re-run Phase 6 only for the affected checklist items (the failed items plus anything sharing the touched files) through one focused re-verify lane — not the whole gate. Parts A, B and B2 do not repeat in full during the loop; after the last targeted re-run, Phase 6 Part C runs the merge gates once on final HEAD plus one Playwright screenshot comparison of every item against the baselines before merge, and any ✗ or red result returns here and increments `loop_count`. The `loop_count > 5` cap is unchanged. Re-enter immediately whenever nothing external is pending — only while waiting on an external thing (a deploy) does the orchestrator idle between `read_subagent` checks.
- **`loop_count > 5` → PHASE P (PARK).**
- **If PASS:** run Converge (Phase 7.5). Once Converge passes, stop every local server, run Phase 5 deploy plus smoke check, then, if sprints remain, do the between-sprint steps (stop and verify servers, Build-record line, sprint-state update) and route to the next sprint's Phase 2.7/3; after the last or only sprint, Phase 8. Update `phase: converge`.

---

## PHASE 7.5 — CONVERGE (ad-hoc lane, full-sprint only)

**Skipped on patch-class runs.** Read `kind` from Phase 0.5's classification. If it is `patch`, skip this phase entirely and record `converge: skipped-patch` in `.devin/sprint-state.md`. A patch has no numbered Definition of Done to check against, and re-deriving requirements from a one-line spec would be guessing — exactly what the numbered list exists to prevent, and a wrong guess would burn a `loop_count` round on nothing. QA against the spec plus the Phase 6 visual gate, which stays hard on patch runs, already covers a change that small.

Runs after the Phase 6 local gate passes and before Phase 5 deploy.

Spawn `run_subagent(profile="subagent_general", is_background=true, ...)`, intended model `swe-2-flash-medium`:
> You are Converge. Read `.devin/sprint-DoD.md` (the numbered requirement list) and `.devin/sprint-plan.md`, then read the code actually on disk and the diff this sprint produced. For EVERY requirement ID, return one of: `BUILT` (with the files that deliver it), `PARTIAL` (with exactly what is missing), or `MISSING`. Do not take the plan's word for it — check the code. Also list anything built that no requirement asked for. Return your overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal per AGENT RETURN SIGNAL. Do not modify code.

**Orchestrator routing:** every requirement `BUILT` → record `converge: pass`, proceed to Phase 5 deploy (then the next sprint if sprints remain, else Phase 8). Any `PARTIAL` or `MISSING` → record `converge: fail`, treat exactly like a Phase 6 gate failure: route to PHASE 7 loop decision against the owning phase, increment `loop_count`, re-run Phase 6 after the fix, then re-run Converge. The `loop_count > 5` PARK cap bounds this the same as any other loop.

Rationale: Phase 8 documents what was built; nothing until now checked what was quietly not built.

---

## PHASE 8 — DOCUMENTATION / KNOWLEDGE GRAPH (`dev-team-docs`, always)

**Multi-sprint runs:** Phase 8, Phase 8.5 and Phase 9 run once, after the last sprint, covering every sprint of the run (see MULTI-SPRINT RUNS). Earlier sprints skip them.

Spawn `run_subagent(profile="dev-team-docs", is_background=true, ...)`:
> Invoke the `graphify` skill. Turn this sprint's output into the knowledge graph: what was built, what changed, decisions made, and the file-ownership map — as nodes/edges per graphify. Run the architecture-drift re-check: compare the landed structure against TRD.MD's architecture summary and flag any divergence. Also emit a short PR-description draft (summary, test plan, visual-critic screenshot references), and append any durable lesson to `.devin/sprint-lessons.md`. Also update the canon docs this sprint touched: `IMPLEMENTATION-PLAN.MD` (Build record, append-only), `BACKEND-SCHEMA.MD` for any schema or permission change, `TRD.MD` for any new integration or env var, `PRD.MD` for any scope change, `APP-FLOW.MD` for any new user-facing flow, `DECISIONS.MD` for any decision made. Return the graph artifacts and PR draft.

Update `phase: capture`.

---

## PHASE 8.5 — WRAP-UP / CAPTURE (self-improvement, autonomous, append-only)

A **separate step from execution** — do not fuse execute/eval/learn into Phase 8. This phase only reads and appends; it never edits an agent profile and never runs git.

The Reflector's operating procedures come from `_shared/pstack/`: invoke `.devin/skills/_shared/pstack/reflect.md` to mine the session for durable lessons, and `.devin/skills/_shared/pstack/correct.md` for the mistake-class → structural-fix ladder below. `_shared/pstack/playbooks/README.md` is the playbook library lanes can be pointed at, and `_shared/pstack/principles/README.md` is the named-principles vocabulary lanes may cite — when a lesson maps to a playbook or a named principle, record that mapping so the next sprint's lanes can be pointed at it instead of re-deriving the fix.

**Correction-escalation ladder (binding — Lauren Tan's correction ladder).** Every lesson and every failure/root-cause finding MUST be classified to the LOWEST rung that can actually fix it, in strict priority order:

1. **Architecture/structure** — make the mistake impossible (a constraint, an interface, a code shape that cannot produce the error).
2. **Lint rule or test** — CI catches it (a lint rule, a type constraint, a regression test).
3. **Skill or prose rule** — the fix lives in a skill file or doctrine prose.
4. **Human review** — last resort; it does not scale.

**A lesson that can become a lint rule or test NEVER stays prose.** When a finding lands on rung 1 or 2, the proposal/lesson entry must say so explicitly — name the structural fix (the lint rule, the test, the constraint) rather than only recording "remember to check X". Rung 4 findings are captured but flagged as non-scaling. The rung is recorded in the proposal's notes so `/devin-sprint evolve` and the next sprint know the real fix is structural, not a memory line.

Spawn `run_subagent(profile="subagent_general", is_background=true, ...)`, intended model `swe-2-flash-medium`, as the **Reflector**:
> You are the Reflector. Invoke `.devin/skills/_shared/pstack/reflect.md` as your operating procedure for mining this session for durable lessons, and `.devin/skills/_shared/pstack/correct.md` for the mistake-class → structural-fix ladder. Read this run's artifacts: `.devin/sprint-state.md`, `.devin/sprint-DoD.md`, `.devin/sprint-REPORT.md` (if present), and the QA/Security/visual-critic verdicts captured this run. Score EVERY check in `.devin/skills/devin-sprint/evals.md` pass/fail (binary), citing the artifact evidence for each. For each FAIL (and each Expert-QA / visual-critic root-cause finding), write or update an agent-attributed entry in `.devin/skills/devin-sprint/lessons/<agent>.md` per its README schema — increment `seen:` and merge if the lesson already exists there, create the file if missing. Role-general lessons go here; project-specific quirks still go to `.devin/sprint-lessons.md`. For each lesson now at `seen >= 2` that has no existing pending proposal, draft one proposal file per `.devin/skills/devin-sprint/proposals/README.md`'s schema (`status: pending`) — but ONLY for lessons attributed to a real `dev-team-*` role. Lessons from phase-attributed evals have no profile to promote into, so capture them in `.devin/skills/devin-sprint/lessons/<phase>.md` (e.g. `lessons/phase-5.md`) as usual but do NOT draft a proposal for them. Append exactly one row to `.devin/skills/devin-sprint/metrics.md` per its schema. You must NOT edit any `.devin/agents/dev-team-*.md` file and must NOT run git. Classify EVERY lesson and finding to the correction-escalation ladder's lowest possible rung (architecture/structure → lint rule or test → skill or prose rule → human review); a lesson that can become a lint rule or test NEVER stays prose — name the structural fix in the lesson/proposal notes. Where a lesson maps to a playbook or named principle, cite it from `.devin/skills/_shared/pstack/playbooks/README.md` and `.devin/skills/_shared/pstack/principles/README.md`. Return: evals_pass/evals_total, how many lesson files you touched, how many proposals you drafted, and the rung distribution of this run's findings (how many landed on each of the four rungs).

After the Reflector returns, the **orchestrator** (not the Reflector) commits the capture — see the note in Phase 9. This phase is autonomous-safe because it is append-only and never touches agent profiles.

Update `phase: done`.

---

## PHASE 9 — CLEANUP + WAKE REPORT

Stop and verify local servers (per Local app lifecycle in Phase 4; nothing may be left running — the AGENTS.md policy requires local servers down before any deploy, and nothing stays running past the task that needed it) before the cleanup below. On a multi-sprint run this phase runs once, after the last sprint, and the wake report lists each sprint (what it shipped, deployed URL, `loop_count`).

Write `.devin/sprint-REPORT.md` (the wake-up summary): what was built (files/features), deployed URL + target, docs/graph written, `loop_count`, any judgment-tier fallback notes, advisory Performance findings, the final visual-critic verdict with screenshot references, **plus the Phase 8.5 capture summary**: the eval pass count (`evals_pass/evals_total`), how many new pending lessons and new proposals this run produced, and a one-line metrics trend (this run's pass-rate vs the previous row in `metrics.md`), and the **step-ups** (`stepups:` from sprint-state: each escalation as role, from, to). Also keep the canon true: the eight canon docs were already updated by Phase 8 and the per-sprint Build-record lines — verify `IMPLEMENTATION-PLAN.MD`, `BACKEND-SCHEMA.MD`, `TRD.MD`, `PRD.MD`, `APP-FLOW.MD`, `DESIGN-BRIEF.MD`, `DECISIONS.MD`, `BLOCKERS.MD` each reflect what this run changed. Then compact if over the threshold.

**Capture commit (orchestrator-only):** after Phase 8.5 returns, if the project is a git repo, the orchestrator runs a single git commit of ONLY the `.devin/skills/devin-sprint/lessons/`, `.devin/skills/devin-sprint/proposals/`, and `.devin/skills/devin-sprint/metrics.md` changes, with a `[capture]` message — never `.devin/agents/dev-team-*.md`. The Reflector itself never commits.

Rename `.devin/sprint-state.md` → `.devin/sprint-archive-<YYYY-MM-DD-HHMM>.md`.

---

## PHASE P — PARK (autonomous safe-stop)

Reached on: 10 failed QA/Security rounds, `loop_count > 5`, unrecoverable deploy failure, or a visual-gate `BLOCKED`.

1. **Auto-rollback if the system was mutated.** If migrations/infra changed or a deploy happened and the state is unsafe, spawn `run_subagent(profile="subagent_general", is_background=true, ...)` (or `dev-team-rollback` when a written plan exists) to **execute `.devin/sprint-rollback.md`** step by step and verify the previous state is restored. Record the rollback outcome. **For a VPS deploy, this rollback file is the primary recovery path** — Phase 5's pre-deploy guard exists precisely so it's ready here.
2. **Write `.devin/sprint-BLOCKED.md`:** the phase, exactly what failed, the attempt history, the rollback status, and the single most useful next step for the user. On a multi-sprint run, also list `sprints_done` (each finished sprint's summary and deployed URL).
3. **Stop the machine:** stop and verify local servers (per Local app lifecycle in Phase 4); set `phase: blocked` in state.
4. **End the turn.** Do not spin, do not ask — the user reads BLOCKED.md on wake and re-invokes `/devin-sprint` (or fixes and resumes) themselves.

---

## RESUME BEHAVIOR

If `/devin-sprint` is invoked again after a session died mid-run (crash, closed terminal, context reset): read `.devin/sprint-state.md`; if `phase` is `done`/`blocked`, stop; else skip completed phases and resume from `phase` at `sprint_index` (never re-run a sprint listed in `sprints_done`) with the original spec. Before continuing, re-verify: local servers recorded in `local_servers:` are either intentionally running or confirmed stopped; any in-flight `run_subagent` agents from the dead session are gone (their results are lost — re-dispatch the lane they belonged to); and the prose stop-condition still applies (`phase: done`/`phase: blocked` in state).

---

## EVOLVE MODE — /devin-sprint evolve (gated apply; run awake)

The human-in-the-loop tier. **Interactive, run-awake only — never run this from inside an autonomous sprint.**

1. Read all `.devin/skills/devin-sprint/proposals/*.md` with `status: pending`. Also read the phase-attributed pending lesson files (`.devin/skills/devin-sprint/lessons/phase-*.md`) with entries at `seen >= 2` and present those to the user **READ-ONLY** as "skill-level observations (no profile to promote into — consider hand-editing the skill/orchestration yourself)." These are surfaced for awareness only: evolve never auto-applies them. If there are neither pending proposals nor phase-level observations: report "nothing to review," show the last few `.devin/skills/devin-sprint/metrics.md` rows as the trend, stop.
2. For each pending proposal, present it to the user for a decision: target role, eval id, `seen` count, the Evidence section, and the exact "Proposed Standing-lessons addition" line. Collect approve/reject decisions with `ask_user_question`, batching proposals; anything unreviewed stays `pending`. **This human gate is mandatory — never auto-apply.**
3. For each **APPROVED** proposal, the orchestrator appends the addition under the target profile's lessons section in `.devin/agents/dev-team-*.md` (create the section per the format below if absent — note: `.devin/agents/` profiles are product config, so this edit goes through a `subagent_general` lane or is done by the orchestrator only when the user explicitly asked for the evolve apply). Then set that proposal's `status: applied`. For each **REJECTED** proposal: set `status: rejected`.
4. **Curate/decay:** cap each profile's standing lessons at ~10 entries (merge duplicates, drop entries proven wrong), remove promoted entries from the corresponding pending `lessons/<agent>.md`, and cap each pending file. This keeps signal from degrading over time.
5. **Orchestrator-only git:** after the edits land, if the project is a git repo, the orchestrator commits each applied promotion with a message like `[evolve] promote <lesson> -> dev-team-<x> (eval:<id>, seen:<n>)`, plus one commit for the curation pass. Then it re-verifies every edited profile file has an intact frontmatter block.
6. **Optional light trigger check (advisory only, no auto-edit):** note whether the skill `description` still matches how sprints were actually invoked recently; surface a suggestion, don't apply it.
7. Report: what was promoted, what was rejected, curated counts, and the current eval pass-rate baseline.

**Standing lessons section format** (evolve appends this to a target profile if it lacks the section yet):
```
## Standing lessons (auto-curated)
<!-- Promoted from devin-sprint captures via `/devin-sprint evolve` (human-approved). Durable role guidance. Curated: cap ~10, merge dups, drop proven-wrong. -->
- [<date>] <lesson fix text>  (eval:<id>, seen:<n>)
```

Git/frontmatter verification is the orchestrator's job. Evolve as a whole is gated and awake-only — it never fires inside an autonomous sprint.

---

## NOTES

- **The watchdog report** has these sections in this order: the three task lists, the Sprint progress %/ETA, then blockers and decisions (from `BLOCKERS.MD` plus `blocked`/`decision_needed` state-file entries, or 'none open'). There is no cron watchdog in Devin — the orchestrator runs this check itself via `read_subagent` at phase boundaries and whenever it would otherwise idle.
- **Fully autonomous, orchestrator-only, with four waits.** The main loop never writes code and never drives a browser itself — the Phase-6 visual gate is dispatched as code recon plus Playwright baseline comparison and evidence lanes (cheap tier), then judgment-tier critics per page group, about 15 items per lane (Parts A, B, B2) against a checklist the orchestrator enumerates up front (Part C owns the verdict) — see BROWSER DRIVER POLICY. The only human stops are the INTAKE grilling (Phase 1.5c), the greenfield-only design-direction pick and mockup approval (Phase 2.5), and the UI/UX change approval — all wait for the founder via `ask_user_question`, none is a PARK. Hard blocks PARK safely, they don't wait.
- **INTAKE (Phase 1.5) fires only when the run starts from a raw task list with no plan yet** — no `.devin/sprint-plan.md` and no filled `PRD.MD`. It fans out parallel code recon plus a visual recon lane, grills the founder until every ambiguity is resolved, then has the Architect produce the numbered Definition of Done and the atomic plan in one pass. When INTAKE runs, Phases 2, 2b, and 2.7 are skipped — INTAKE already produced what they would have.
- **Requirement IDs (`R1..Rn`) make the Definition of Done traceable.** Every atom carries a `Satisfies:` line naming the requirement IDs it delivers, and the plan gate checks coverage as well as shape: it rejects a plan if any requirement has no owning atom, any atom cites a requirement that doesn't exist, or an atom contradicts `DECISIONS.MD`. This catches a plan that looks atomic but quietly ships only part of the feature.
- **Converge (Phase 7.5) runs after the Phase 6 local gate passes and before deploy.** It re-checks every requirement ID against the code actually on disk — not the plan's word for it — and any `PARTIAL` or `MISSING` routes back through the Phase 7 loop like any other gate failure.
- **Judgment tier (`swe-2-1-high`) runs the Architect, Security, Expert QA/Security, the adjudicator critics, and the UI/UX approval critic.** There is no effort ladder in Devin — the escalation rule is tier step-up after two failures on a tier, max 2 step-ups recorded under `stepups:`.
- **Visual gate = LOCAL FIRST.** Playwright screenshot comparison against `.devin/visual-baselines/` (cheap-tier capture/compare, no AI on matches), then cheap-tier evidence lanes for pages that differ or changed, about 15 items per lane (Phase 6 Part B), then one judgment-tier critic per page group judging the screenshots and the code recon (Part B2; also `accessibility-testing` axe-core + keyboard-only) against a checklist the orchestrator enumerates up front (anti-sampling guard), THEN the orchestrator's own verdict (Phase 6 Part C). Every enumerated item gets a verdict — a baseline match is a verdict, and an unanswered item counts as a failure. The sprint does NOT merge, converge, or deploy until every page/tab/panel/modal/button/error/log + tests are verified locally, per `.devin/sprint-verify.md` (Phase 0.E). There is no degraded mode: if the browser driver cannot launch after retries, the gate is `BLOCKED`. Only an authentication failure or a driver launch failure PARKs this gate.
- **Deploy defaults to test/staging;** prod only on explicit spec. **Phase 5 branches on `.devin/sprint-deploy.md`'s `platform`** (vercel / vps / other-unknown) — written once per project (Phase 0.D), never guessed fresh each run. VPS deploys additionally require a verified `.devin/sprint-rollback.md` covering that deploy BEFORE the deploy command runs, since a VPS has no separate-preview undo; unknown platform marks the run `unverified-platform`.
- **Security scan depth is conditional, not blanket.** `semgrep` (by script) + fp-check triage + `sharp-edges` always run; `supply-chain-risk-auditor` fires only when dependencies/lockfiles changed. Deep-scan depth follows Phase 2b's file-ownership map (auth, authz/RLS/tenant isolation, personal/sensitive data, payment, file upload, dependency change). `fp-check` is mandatory whenever `semgrep` ran — an unfiltered scanner floods the gate and gets ignored. Semgrep runs by script, an fp-check triage lane filters its findings, and Security judges only the survivors plus the diff.
- **Never use foreground dispatch.** Parallel = one message, multiple `run_subagent(is_background=true)` calls. Sequential = separate messages. Stragglers are collected with `read_subagent(agent_id=...)`.
- Security BLOCK and the visual gate are hard stops; neither is bypassable.
- **Every agent return is one of four states — `DONE` / `DONE_WITH_CONCERNS` / `NEEDS_CONTEXT` / `BLOCKED`** (see AGENT RETURN SIGNAL), layered on top of any per-item PASS/FAIL. `NEEDS_CONTEXT` re-spawns without burning an attempt; an empty reply re-dispatches once then counts as a failure; `DONE_WITH_CONCERNS` advances but logs; `BLOCKED` PARKs; a Security concern above low severity is `BLOCKED`, not a pass.
- **Triage (drift/flake/real-bug) gates Expert QA escalation** at the 5-failure mark — `selector-drift-recovery`/`test-reliability` reset a misclassified issue's counter instead of burning a judgment-tier call; the 10-round PARK cap still bounds everything.
- **Accessibility is authored-in and detected.** Frontend authors it; the Visual-Critic catches what slips through (`accessibility-testing` on the critic's recorded axe-core/keyboard evidence).
- **Eight canon docs, not seven.** `PRD.MD`, `TRD.MD`, `APP-FLOW.MD`, `DESIGN-BRIEF.MD`, `BACKEND-SCHEMA.MD`, `IMPLEMENTATION-PLAN.MD`, `DECISIONS.MD`, `BLOCKERS.MD`. Old seven-doc projects migrate per Phase 0.A2 — old files stay as history, new docs win.
- **Helper skills are a closed list.** `design-taste-frontend` is the only design skill; `to-prd`, `frontend-design`, `ui-ux-pro-max`, `web-design-guidelines`, `redesign-existing-projects`, `motion-framer`, `caveman`, `github-actions-docs`, `impeccable`, `six-sigma-agent`, and every `trnkey-*`/`source-command-*`/`pinokio`/`gepeto`/`gauntlet-loop` name are DEAD — never name them in a brief.
