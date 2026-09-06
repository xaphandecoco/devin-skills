---
name: devin-sprint
description: "Run an autonomous Devin sprint pipeline: intake, planning, implementation, QA/security, a visual gate, convergence, documentation, and gated lesson evolution. Use for end-to-end sprint execution, not a trivial one-file patch."
---

# /devin-sprint — Autonomous Sprint Pipeline

You (the main loop) are the **orchestrator only**. You never write or edit product code and never drive a browser yourself. You spawn subagents, read their results, drive state, run the visual gate, and decide the loop. Use `run_subagent` — every dispatch is background-only (`is_background: true`; foreground dispatch is never used, see "How many agents run at once"). Parallel lanes are multiple `run_subagent` calls in one message — Devin has no hard concurrency cap on background subagents.

## STEP 0 — SELF-UPDATE CHECK (always run first)

1. Shallow-clone the source repo into a temp folder (scratchpad or %TEMP%):
   `git clone --depth 1 https://github.com/devTrnkyAi/devin-skills.git <temp>/devin-skills-update`
2. Let `<skills-home>` be `.devin/skills`. For EACH of the skills (`devin-init`, `devin-sprint`, `devin-e2e`, `devin-qa`, `devin-setup`): compare the clone's `skills/<name>/` files against the installed copy at `<skills-home>/<name>/`.
3. If any file differs or is missing locally, copy the repo version over the installed copy — **overwrite matching files only, never delete files that exist only locally** (`devin-sprint/lessons/` and `devin-sprint/proposals/` hold per-machine state that must survive updates). On Windows, substitute the resolved `<skills-home>` path in `robocopy <clone>\skills\<name> <skills-home>\<name> /E` (no `/MIR`, no `/PURGE`).
4. **Doctrine refresh (same clone, no extra network).** From the STEP 0 clone, refresh this project's Devin doctrine file. Rules per file: (1) if the project has no doctrine file, copy the clone's to the project root; (2) if one exists AND it is Devin's (its first heading or opening lines identify it as Devin doctrine — compare against the clone's file to decide), overwrite it in place with the clone's version; (3) if one exists and is NOT Devin's (user- or tool-authored), never touch it — instead write/update the merge-ready twin alongside and report that a manual merge is pending. Never delete anything.
5. If THIS skill's own SKILL.md was updated, RE-READ the updated file and follow the updated instructions from this point on.
6. If the clone fails (offline, auth, rate limit), skip the update and continue with the installed copy — a failed check never blocks the run. Delete the temp clone when done either way.
7. **Refresh the companion toolchain (`/devin-init` Step 4 — idempotent, per-machine, non-blocking).** The self-update above keeps the Devin skills current; this keeps their companion tools current too. Same rule as a skill refresh — skip whatever is already present, log whatever fails, never halt the sprint on it:
   - **headroom** (OPTIONAL) — context/token compression proxy. This is a third-party tool that may not be available on all machines. If `headroom` is not on PATH, try `uv tool install --python 3.13 "headroom-ai[all]"` then `headroom doctor`. If the install fails or `uv` is missing, skip headroom entirely — it is not required for the sprint to run. Log it as a skipped optional dependency and continue.
   - **task-observer** — if `<skills-home>/task-observer/` is missing, clone `https://github.com/rebelytics/one-skill-to-rule-them-all` into a temp folder and copy its `SKILL.md` + `references/` into `<skills-home>/task-observer/`.
   Delete any temp clone when done. A failed companion refresh never blocks the run — the sprint proceeds on whatever is already installed.

## OPERATING MODES

- **`sprint` (default):** the existing Phases 0–9/P below. Runs when args are a spec (or empty).
- **`evolve` (or `improve`):** if the first arg is `evolve` or `improve`, run **EVOLVE MODE** instead of the phase pipeline — the gated apply of captured proposals. Interactive; run awake; **never** invoked from inside an autonomous sprint.

**Model map** (guidance, not pins — `run_subagent` takes a profile, not a model ID; state the intended model in each lane brief and fall back to "inherit the caller" when unavailable):
- `glm-5-2` (free) → Architect, Security, Expert Security, Expert QA, Adjudicator.
- `swe-1-7-medium` (free) → every engineer, reviewer, deploy, both critics, docs/graph, classifier, recon, researcher, rollback, triage, converge, reflector.

All `dev-team-*` roles are dispatched via `run_subagent` with the charter from `.devin/skills/_shared/agent-charters.md` pasted into the task prompt. Writer roles use `profile='subagent_general'`; read-only roles use `profile='subagent_explore'`. State the intended model and the role in each lane brief; subagents inherit the session model when a listed model is unavailable.

---

## AUTONOMOUS OPERATION (default)

**Assume the user is asleep from the moment `/devin-sprint` is invoked.** The pipeline runs end-to-end with no human in the loop.

- **`autonomous: true` is the default** (set in the state file). There is **no Goal+DoD approval gate** — the Architect's Goal+DoD is recorded to state and the pipeline proceeds immediately.
- **Never end a turn to ask a question.** For anything reversible that follows from the spec, proceed. If you truly cannot proceed, **PARK** (see below) — do not block waiting.
- **PARK = safe stop, not a question.** Whenever a hard block is hit (QA/Security unrecoverable after 10 rounds, `loop_count > 5`, deploy fails unrecoverably, or the visual gate cannot run at all), jump to **PHASE P — PARK**: auto-rollback if needed, write a BLOCKED report, stop. The user reviews on wake.
- **Deploy safe-target default.** In autonomous mode deploy to the **test/staging** target only. Deploy to production **only if the spec explicitly names prod/live**.
- **The 15-minute agent check keeps the run alive while the user sleeps:** it frees genuine stalls and notices when a task has already finished so the run moves on.
- **Authorized human gates: the INTAKE grilling (PHASE 1.5c, only when INTAKE runs), and two gates inside PHASE 2.5 (only on a greenfield frontend) — the design direction pick, then the mockup approval.** These are the only exceptions to the never-stop rule. On a greenfield project that's three human stops in total; on a project that already has a frontend, Phase 2.5 skips entirely — both gates — and the sprint runs fully autonomously past INTAKE (if INTAKE even ran). At the INTAKE grilling, PAUSE and wait for the founder to answer every open question before an atomic plan is written. At the direction gate, PAUSE and wait for the founder to pick one of the three design directions. At the mockup gate, PAUSE and wait for the founder's explicit approval before building anything. Once each gate clears, the rest of the pipeline runs autonomously through the end of the sprints — no further human stops. All three are wait-for-approval gates, NOT PARKs.

---

## AGENT ROSTER

Every agent is assigned skills; pass them in the prompt so the agent invokes them. The charter text for each `dev-team-<role>` lives in `.devin/skills/_shared/agent-charters.md` — paste the relevant section into the `run_subagent` task along with the specific task instructions.

**No global prompt-prefix skills.** Each agent gets its row's skills only — nothing is prepended to every prompt.

| Phase | Agent | Profile | Intended model | Skills to invoke |
|---|---|---|---|---|
| 0.5 | Classifier | `subagent_general` | swe-1-7-medium | — |
| 1 | Recon | `subagent_explore` | swe-1-7-medium | `graphify`, `improve-codebase-architecture`, `diagnosing-bugs` |
| 1 | Researcher | `subagent_explore` | swe-1-7-medium | `ai-research-explore`, `customer-research` |
| 1.5 | Intake Recon (per area) | `subagent_explore` | swe-1-7-medium | `graphify`, `improve-codebase-architecture`, `diagnosing-bugs` |
| 1.5 | Intake Visual Recon | `subagent_general` | swe-1-7-medium | `webapp-testing` |
| 2 | **Architect** | `subagent_explore` | **glm-5-2** | `to-prd`, `improve-codebase-architecture`, `writing-plans` |
| 2.5 | Design Direction (three in parallel, one per direction) | `subagent_general` | swe-1-7-medium | `frontend-design`, `ui-ux-pro-max`, `design-taste-frontend` |
| 3 | DB | `subagent_general` | swe-1-7-medium | `supabase-postgres-best-practices`, `ponytail`, `caveman` |
| 3 | Backend | `subagent_general` | swe-1-7-medium | `improve-codebase-architecture`, `ponytail`, `caveman` |
| 3 | Frontend | `subagent_general` | swe-1-7-medium | `frontend-design`, `vercel-react-best-practices`, `ponytail`, `caveman`, `ui-ux-pro-max`, `design-taste-frontend`, `motion-framer (OPTIONAL — not installed by default)` |
| 3 | AI/ML | `subagent_general` | swe-1-7-medium | `ai-research-explore`, `ponytail`, `caveman` |
| 4 | QA | `subagent_general` | swe-1-7-medium | `webapp-testing`, `tdd`, `bug-reproduction`, `api-testing` |
| 4 | DevOps | `subagent_general` | swe-1-7-medium | `github-actions-docs` |
| 4 | Security | `subagent_explore` | **glm-5-2** | `requesting-code-review` (always); `semgrep`, `sharp-edges`, `supply-chain-risk-auditor`, `fp-check` (conditional — see Phase 4 scan-depth rule) |
| 4 | Performance | `subagent_general` | swe-1-7-medium | `vercel-react-best-practices`, `supabase-postgres-best-practices` |
| 4 | **Expert QA** | `subagent_explore` | **glm-5-2** | `diagnosing-bugs`, `systematic-debugging`, `bug-reproduction` |
| 4 | **Expert Security** | `subagent_explore` | **glm-5-2** | `diagnosing-bugs`, `requesting-code-review` |
| 4 | Rollback | `subagent_general` | swe-1-7-medium | — |
| 4 | **Triage** | `subagent_general` | swe-1-7-medium | `selector-drift-recovery`, `test-reliability`, `ai-bug-triage` |
| 5 | Deploy | `subagent_general` | swe-1-7-medium | — |
| 6 | Code Critique (Part A) | `subagent_general` | swe-1-7-medium | `web-design-guidelines` |
| 6 | **Visual-Critic (Part B lane)** | `subagent_general` | swe-1-7-medium | `accessibility-testing`, `webapp-testing` |
| 7 | Design Fix (visual/design defects) | `subagent_general` | swe-1-7-medium | `redesign-existing-projects`, `frontend-design`, `ui-ux-pro-max`, `design-taste-frontend`, `motion-framer (OPTIONAL — not installed by default)` |
| 7.5 | Converge | `subagent_general` | swe-1-7-medium | — |
| 8 | Docs / Graph | `subagent_general` | swe-1-7-medium | `graphify`, `test-suite-curation` |
| 8.5 | Reflector | `subagent_general` | swe-1-7-medium | — |

**Engineer skills — `ponytail` + `caveman`.** The Phase 3 engineers (DB, Backend, Frontend, AI/ML) carry `ponytail` (the laziest solution that actually works — reach for the standard library and native platform features before custom code or a new dependency; the minimum code that satisfies the atom, nothing speculative) and `caveman` (terse, token-lean prose). These shape *how* an engineer works and writes, not *what* it must return: the binding **AGENT RETURN SIGNAL** block below is always emitted in full — `caveman` never abbreviates the return signal, the `Files` list, or exact interface signatures, and `ponytail` yields to the atom's explicit **Accept:** criteria and the Definition of Done (it trims scope, it never drops a required requirement).

**Concurrency.** Devin has no hard concurrency cap on background subagents. Dispatch every independent lane in one message. All dispatches use `is_background=true`. Reconnaissance and scanning lanes go to `subagent_explore` first; reserve `subagent_general` for implementation work.

### Read phase — inject each agent's lessons

Before spawning ANY sprint agent:
- **Standing lessons (no action needed).** The agent's own charter already carries its promoted `## Standing lessons (auto-curated)` section (if any) — it's part of the charter text, nothing extra to inject.
- **Pending lessons (advisory).** Read `.devin/skills/devin-sprint/lessons/<agent>.md`. If it has entries with `seen >= 2`, prepend the top 3 most recent to that agent's prompt as a clearly-labeled block:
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
- `DONE_WITH_CONCERNS` → advance, but append each concern to `.devin/sprint-state.md` under a `concerns:` list and carry them into `.devin/sprint-REPORT.md`. If the SAME area accumulates 3+ concerns across rounds, treat it as a QA failure and route it to Expert QA.
- `NEEDS_CONTEXT` → re-spawn the SAME agent with the named context attached. **This MUST NOT increment any attempt/failure counter — it is not a failed attempt.** This is the whole point of the state: don't punish an agent for asking for a file instead of guessing.
- `BLOCKED` → PHASE P (PARK).
- **Security exception:** a Security `DONE_WITH_CONCERNS` advances to deploy ONLY if every concern is LOW severity. Any medium, high or critical concern is treated as `BLOCKED`, not as a pass. Security `BLOCKED` remains a hard stop. (Same bar as the NOTES: a Security concern above low severity is `BLOCKED`.)

---

## BROWSER DRIVER POLICY (binding, all phases)

Devin uses two browser tools, selected by phase:

- **`browser_preview`** — the orchestrator's tool for opening a live URL for visual review. The orchestrator calls `browser_preview` to spin up a preview of a running web server so the user (and the orchestrator) can see the deployed app. Use this for the visual gate's live URL review and for any point where the orchestrator needs to look at a running app.
- **`webapp-testing` skill (Playwright)** — for automated browser verification: driving the browser, clicking through flows, capturing screenshots, reading the DOM and console, and running the visual-gate checklist. Lanes invoke `webapp-testing` to drive Playwright headless against the deployed or local URL.

Record the selected approach in `.devin/sprint-state.md` as `browser_driver: browser_preview` or `browser_driver: webapp-testing-playwright`. A lane receives that decision and never re-selects a driver.

### Tab hygiene

**Every lane closes the browser context it created, when it is done.** A lane driving Playwright via `webapp-testing` closes its browser context on every exit path. Never close a browser preview or tab the orchestrator did not create.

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

**Clean up so the disk quiets down.** Every heavy shell the run started — dev server, watcher, local DB — is stopped when its phase is done (this is already required before any deploy). A leaked dev server keeps writing to disk and holds a slot the next phase's I/O budget needs.

---

## CONTEXT COMPACTION POLICY (binding, all phases)

Compact **aggressively** — do not wait for the phase-boundary compactions (Phase 7 FAIL, Phase 9). Almost the entire sprint transcript is recoverable from `.devin/sprint-state.md`, the atomic plan, the Definition of Done, and the canon docs, so compacting early is nearly free and keeps every agent spawn running on a lean context.

- **Trigger.** Once context usage grows past **~500–700k tokens** (well before the window fills), compact at the **next clean boundary**. The default trigger is ~600k, set by `compact_at_tokens` in the state file — lower it for an even leaner run, raise it if a project genuinely needs more live context.
- **Clean boundary only — never mid-wave, never mid-agent.** A clean boundary is: between atoms or waves in Phase 3, between phases, or at the Phase 7 loop decision — any point where `.devin/sprint-state.md` plus the plan fully capture what is needed to resume. If you cross the threshold mid-wave, finish the current wave (or its in-flight agent round), write state, THEN compact.
- **State is the anchor.** Before compacting, make sure `.devin/sprint-state.md` reflects the current `phase`, `loop_count`, per-issue attempts, `requirements`/`converge` status, and what is built versus pending — the loop resumes from the state file, not the transcript. Then compact and continue.
- **Losslessness is non-negotiable.** Never compact while a fix-wave, the visual gate, or a deploy is in flight, or while findings/decisions are still un-written — flush those to the state file and the canon docs first. A compaction that would drop un-persisted state is a defect, not a speed-up.
- This is **in addition to**, not a replacement for, the existing boundary compactions — Phase 7 FAIL and Phase 9 still compact as before.

## PHASE 0 — SETUP (run first, every sprint)

### A. Install missing skills

Idempotent — installs only what is missing under `.devin/skills`.

# Dependency skills — verify, don't install
# All helper skills below are already installed at ~/.agents/skills/ and discovered by Devin natively.
# Run `devin skills list` to verify each is present. If any are missing, clone the source repo and
# copy the skills/<name>/ folder into ~/.agents/skills/ manually — there is no `add` command in Devin CLI.
#
# Required skills (verify present):
#   to-prd, improve-codebase-architecture, diagnosing-bugs, tdd, systematic-debugging,
#   requesting-code-review, receiving-code-review, webapp-testing, vercel-react-best-practices,
#   supabase-postgres-best-practices, ai-research-explore, customer-research, graphify,
#   writing-plans, bug-reproduction, accessibility-testing, selector-drift-recovery,
#   test-reliability, ai-bug-triage, api-testing, test-suite-curation, deploy-to-vercel,
#   vercel-cli-with-tokens, semgrep, sharp-edges, supply-chain-risk-auditor, fp-check,
#   caveman, ponytail, frontend-design, web-design-guidelines, ui-ux-pro-max,
#   design-taste-frontend, redesign-existing-projects
#
# Playwright browser setup (for webapp-testing skill):
npx --yes playwright install chromium >/dev/null 2>&1 && echo "playwright chromium ready" || echo "playwright install: check webapp-testing skill"

### A2. Ensure the seven canon docs exist (create-if-missing → recon-fill)

Before any planning phase runs, confirm the project's seven canon docs are present at the project root: `PLAN.MD`, `DECISIONS.MD`, `DESIGN.MD`, `SPRINT.MD`, `BLOCKERS.MD`, `JOURNEY.MD`, `MEMORY.MD`.

- **Leave every doc that already exists exactly as-is** — never overwrite, rewrite, or reorder an existing canon doc. This check only ever *adds* missing files; a project that already has its canon docs passes through untouched.
- **Create only the missing ones** as starter stubs, in the same format `/devin-init` Step 6 uses: an `# <NAME>` heading, the purpose line as a blockquote, and a `## TODO` stub (`## LOG` for `MEMORY.MD`).
- **If you created one or more AND the project already has code** (an existing project — real source files beyond the canon docs and config), do NOT leave those new docs empty. Spawn a recon wave to reconstruct their content from what is actually in the repo, filling ONLY the docs you just created:
  - First a `subagent_explore` recon agent (skills `graphify`, `improve-codebase-architecture`, `diagnosing-bugs`) to map the codebase, routes, data model, and stack.
  - Then one writer per just-created doc, in parallel (disjoint files, so they cannot clobber each other):
    - `PLAN.MD` — the arc reconstructed from the code + README: scope, architecture summary, tech stack, and an MVP-vs-later read of what exists versus what is stubbed.
    - `DECISIONS.MD` — the load-bearing technical decisions the code already embodies (stack, framework, patterns, auth model), each dated today and clearly marked `reconstructed from code` so a human can confirm later.
    - `DESIGN.MD` — the design system actually in use if there is a frontend: tokens, type scale, color, spacing, and the component set as found in the code.
    - `JOURNEY.MD` — the per-role user journeys the existing routes/screens/permissions imply, one flow per real task.
    - `SPRINT.MD`, `BLOCKERS.MD`, `MEMORY.MD` — nothing to reconstruct; leave these as the stub. They fill as the project runs.
  - Never touch a canon doc that already existed — recon-fill writes only into the freshly-created stubs.
- **If the project is greenfield** (no code yet), leave the freshly-created stubs as-is: INTAKE (Phase 1.5) and `/devin-init`'s discovery are what fill them — do NOT recon-fill empty stubs when there is no code to read.
- **Non-blocking.** If recon cannot fill a created doc, leave the stub, log it in this run's report, and continue — the existing PHASE 2.5 gate still enforces that `JOURNEY.MD` and `DESIGN.MD` are non-stub before the mockup is built.

### B. Check on running agents every 15 minutes

Sprint turns legitimately run for many minutes — only stop genuinely stalled tasks. This check also has to notice when a task has already finished, so the run doesn't sit around waiting on something that's actually done.

Set a prose stop-condition: the sprint runs until `phase: done` or `phase: blocked` appears in `.devin/sprint-state.md`. Check background agents every 15 minutes by reviewing their output with `read_subagent(agent_id=...)`. If an agent has done nothing new for 15 minutes, it is stuck — stop it, say what it was doing when it froze, and restart or hand the work on. If it is still doing things, leave it alone. Record `agent_check: manual` in the state file at every phase or wave boundary.

The watchdog report — the same sections and order every time:
1. Tasks still working.
2. Tasks stopped for being stuck.
3. Tasks that have finished.

Sprint progress: after those lists, report `Sprint progress: NN% complete (phase-based estimate), estimated time remaining: ~Xh Ym (rough)`. This is a rough phase-based estimate from the table below, not a measured one — never present it as exact.

Blockers and decisions: read `BLOCKERS.MD` at the project root (plus any `blocked` or `decision_needed` entries in the state file) and report each open blocker or pending decision as one line — what is blocked, what decision or credential is needed, and who must make it. If there are none, say 'none open'.

Phase-weight table (cumulative % of the whole sprint, in execution order; build dominates, QA loop is second):
classify 0-1 | recon 1-5 | intake 5-10 | requirements/DoD/architecture (PHASE 2) 10-16 | mockup: design canvases + gate (PHASE 2.5) 16-20, count as already passed if the project has a frontend | atomic sprint spec (PHASE 2.7) 20-23 | build waves (PHASE 3) 23-63 | QA loop (PHASE 4 + PHASE 7 repeats) 63-78 | security (PHASE 4) 78-81 | deploy (PHASE 5) 81-85 | critique + visual gate (PHASE 6) 85-91 | converge (PHASE 7.5) 91-94 | docs/knowledge graph (PHASE 8) 94-97 | wrap-up capture (PHASE 8.5) 97-99 | cleanup + wake report (PHASE 9) 99-100.
Percent complete = the cumulative % where the state file's `phase` currently sits, plus a fraction of the current phase's span proportional to how far through it you judge the work to be.

To estimate time remaining, keep your own scratch at the very END of `.devin/sprint-state.md` under a clearly-marked `watchdog:` section — this is the watchdog's own scratch, not a change to the run's real state fields. Each tick, append/update `watchdog_tick: <ISO timestamp>` and `watchdog_phase: <phase>`. With two or more ticks, compute the observed average minutes-per-weight-point so far and apply it to the remaining phases' weights for the ETA. With fewer than two ticks, fall back to the phase-weight table alone against an assumed typical full-sprint duration of 4 hours, and say the estimate is low-confidence.

### C. State file + lessons file

Write `.devin/sprint-state.md`:
```markdown
# Devin-Sprint State
phase: classify
spec: <args passed to /devin-sprint, or "none">
expert_qa_active: false
browser_driver: unknown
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
sprint_plan: pending
requirements: none
converge: pending
compact_at_tokens: 600000
goal_set: true
```

Create `.devin/sprint-lessons.md` if missing (cross-run memory):
```markdown
# Devin-Sprint Lessons
<!-- One lesson per entry. First line = one-sentence summary. Record corrections AND confirmed approaches, with why. Don't duplicate the repo/state; update an existing entry rather than adding a near-dup; delete entries proven wrong. -->
```

### C2. Set the stop-condition

Now that the state file exists, set the prose stop-condition:

> The sprint runs until `phase: done` appears in `.devin/sprint-state.md`, or `phase: blocked` (a PARK). Until then the sprint is not finished.

This run is meant to keep going while the founder is asleep, and this is the same "don't stop early" rule stated in prose elsewhere in this skill. `phase: blocked` is included on purpose — a legitimate PARK is a real stopping point, so it should satisfy the stop-condition rather than fight it. Record `goal_set: true` in `.devin/sprint-state.md`.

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

## Error tracking (optional — GlitchTip)
- glitchtip_url: <e.g. https://glitchtip.example.com>   # omit this whole section if the project has no GlitchTip
- glitchtip_org: <org slug>
- glitchtip_project: <this app's GlitchTip project>
- glitchtip_dsn_env: <env var the app reads its DSN from, e.g. SENTRY_DSN>
- glitchtip_token_env: <env var holding the API token, e.g. GLITCHTIP_TOKEN>   # never the token value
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

## PHASE 0.5 — CLASSIFY (always)

Spawn `run_subagent(profile='subagent_general', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-classifier] + Classify this spec and return: kind = patch (single file, trivial, ≤30 lines) | full-sprint. Spec: [spec].')`:
> Classify this spec and return: **kind** = patch (single file, trivial, ≤30 lines) | full-sprint. Spec: [spec].

Routing:
- **patch:** Phase 3 with one engineer → Phase 4 QA-only → Phase 6 (visual gate still runs, still hard) → Phase 8. Skip Recon/Arch/Deploy unless needed. Patch-class work skips the Architect entirely, and therefore skips atom decomposition and the plan gate too.
- **full-sprint:** all phases.

---

## PHASE 1 — RECON + RESEARCHER

### 1a. Recon (always)
Spawn `run_subagent(profile='subagent_explore', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-recon] + You are Recon. Query the graph first: if graphify-out/ already exists in the repo, invoke graphify to query it for the codebase map before doing any fresh mapping — Phase 8 already builds this graph at the end of every sprint, so re-deriving the map from zero throws away work the pipeline itself produced last time; querying it first makes each sprint recon cheaper and more consistent than the last. Only fall back to improve-codebase-architecture mapping from scratch for what the graph does not answer, or where the graph looks stale relative to current HEAD. A missing or stale graph is not a blocker — proceed with normal mapping and say the graph was unusable. Then invoke diagnosing-bugs for pre-flight issues. Return: relevant file paths, existing patterns, dependencies, risks, unfamiliar tech/APIs, and the deploy target(s) you can find (test/staging vs prod) with how each is invoked.')`:
> You are Recon. **Query the graph first:** if `graphify-out/` already exists in the repo, invoke `graphify` to query it for the codebase map before doing any fresh mapping — Phase 8 already builds this graph at the end of every sprint, so re-deriving the map from zero throws away work the pipeline itself produced last time; querying it first makes each sprint's recon cheaper and more consistent than the last. Only fall back to `improve-codebase-architecture` mapping from scratch for what the graph doesn't answer, or where the graph looks stale relative to current HEAD. A missing or stale graph is not a blocker — proceed with normal mapping and say the graph was unusable. Then invoke `diagnosing-bugs` for pre-flight issues. Return: relevant file paths, existing patterns, dependencies, risks, unfamiliar tech/APIs, and the **deploy target(s)** you can find (test/staging vs prod) with how each is invoked.

### 1b. Researcher (only if Recon flagged unfamiliar tech)
Spawn `run_subagent(profile='subagent_explore', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-researcher] + Research: [flagged tech]. Use ai-research-explore for deep technical/ML; customer-research for user/market. Return findings the Architect can use.')`:
> Research: [flagged tech]. `ai-research-explore` for deep technical/ML; `customer-research` for user/market. Return findings the Architect can use.

---

## PHASE 1.5 — INTAKE (conditional — recon fan-out, grilling, atomic plan)

**Trigger (state it first, plainly).** INTAKE runs only when all three are true: the args to `/devin-sprint` are a list of tasks or issues (or any spec); the project has no usable plan yet — no `.devin/sprint-plan.md`, and `PLAN.MD` is missing, empty, or still an unfilled stub; and PHASE 0.5 classified the work as `full-sprint`, not `patch`. A patch is a single trivial file change, so fanning recon agents across the whole codebase and grilling the founder over it would cost far more than the change itself — this is why classify runs before INTAKE rather than after, so the heavy machinery never turns on for trivial work. If a plan already exists, skip INTAKE entirely and run the pipeline as normal. Record `intake: done` or `intake: skipped` in `.devin/sprint-state.md`.

**What it replaces.** INTAKE produces the Phase 2a Goal + numbered Definition of Done, the Phase 2b architecture and file-ownership map, and the Phase 2.7 atomic plan. When INTAKE has run, PHASES 2, 2b and 2.7 are SKIPPED — do not redo them. Go from INTAKE to PHASE 2.5, then PHASE 3.

### 1.5a — Parallel code recon fan-out (many at once)
Split the codebase and the task list into independent areas and send ONE message with a `run_subagent(profile='subagent_explore', is_background=true, ...)` call per area — as many at once as there are areas: no cap. Each lane's prompt: query `graphify` against `graphify-out/` first if it exists (the pipeline builds this graph at the end of every sprint, re-deriving from zero throws that work away), fall back to `improve-codebase-architecture` mapping only for what the graph doesn't answer or where it looks stale against current HEAD, then `diagnosing-bugs` for pre-flight issues. Each lane returns: the files and patterns in its area, how the listed tasks touch it, dependencies, risks, unfamiliar tech, and anything in the task list that is ambiguous, contradictory, or missing information. This supersedes Phase 1's single Recon agent — when INTAKE runs, skip Phase 1a and do not spawn it separately. Phase 1b (Researcher) still fires if any lane flags unfamiliar tech.

### 1.5b — Visual recon lane
In the SAME message as the 1.5a lanes. Follows BROWSER DRIVER POLICY: the orchestrator runs `browser_preview` to open the live URL for review and passes the decision in; the lane never re-checks and never substitutes a driver. Finding something to look at, in order:
1. A deployed test/staging URL recorded in `.devin/sprint-deploy.md`.
2. Otherwise start the app locally (`pnpm dev` / `npm run dev` or the project's own script — never Docker) and use `http://localhost:<port>`.
3. If the app cannot be started or reached at all, do code-only recon and say so plainly in the return. This is not a blocker and does not PARK.

The lane walks the surfaces the task list touches, screenshots them, reads the DOM and console, and reports what the current app actually looks like and does today, plus anything visibly broken. Tab hygiene applies — the lane closes its own browser context on every exit path. The orchestrator stops any dev server it started once the lane returns.

### 1.5c — GRILL the founder (authorized human gate — waits, does not PARK)
Before presenting any questions, clear the prose stop-condition — this is a genuine wait for the founder, not a PARK, and the stop-condition would otherwise push the model to keep going instead of actually pausing here. The orchestrator reads every recon lane's return, synthesizes the open questions, and grills the founder in batches: every ambiguity in the task list, every missing acceptance criterion, priority and ordering, scope boundaries, anything two tasks disagree about, anything the code contradicts. Keep going in rounds — follow-up questions on the answers — until there is nothing left to ask. There is NO timeout and NO auto-answering: this gate waits for the founder exactly like the mockup gate does. Nothing gets built on a guess. Write every question and answer to `.devin/sprint-intake.md`, and append anything that is a real project decision to the project's `DECISIONS.MD` with the date and the reason. Once the founder has answered and the run resumes, set the same stop-condition again (Phase 0 step C2) before continuing.

### 1.5d — Atomic plan (Architect)
Spawn the Architect via `run_subagent(profile='subagent_explore', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-architect] + [task list, all recon returns, and the full grilling record. Produce, in one pass: the Goal, the numbered Definition of Done (R1..Rn, visual acceptance criteria in the same sequence), the technical approach (declaring the architectural style and named pattern set once so all build lanes share the same vocabulary), the disjoint file-ownership map, and the atomic plan in the exact atom format Phase 2b defines — including the Satisfies: line.]')` with the task list, all recon returns, and the full grilling record. It produces, in one pass: the Goal, the numbered Definition of Done (`R1..Rn`, visual acceptance criteria in the same sequence), the technical approach (declaring the architectural style and named pattern set once so all build lanes share the same vocabulary), the disjoint file-ownership map, and the atomic plan in the exact atom format Phase 2b defines — including the `Satisfies:` line. Then run the PLAN GATE from Phase 2b unchanged, both the shape check and the coverage check. Write the result to `.devin/sprint-DoD.md`, `.devin/sprint-plan.md` and `SPRINT.MD`. The orchestrator also writes the two project canon docs (per the project-canon rules) that INTAKE has now produced the content for, so INTAKE fills them rather than leaving the founder to: `PLAN.MD` — the arc: the Goal, the numbered Definition of Done, and the atomic plan's ordering. This is what makes the Phase 2.5 stub check pass, and it is why INTAKE must not leave `PLAN.MD` a stub. `DECISIONS.MD` — every real project decision from the grilling (Phase 1.5c), dated, with the reason. Append; never overwrite existing entries. Update `phase:` and proceed to PHASE 2.5.

---

## PHASE 2 — GOAL + DoD + SPEC + PRD + ARCHITECTURE

Both Architect calls in this phase run with intended model `glm-5-2`.

### 2a. Goal + Definition of Done
Spawn the Architect via `run_subagent(profile='subagent_explore', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-architect] + First read .devin/sprint-lessons.md for prior lessons. You are in Goal+DoD mode. Invoke to-prd to synthesize a PRD from the spec and recon output. Produce: a Goal (1–2 sentences) and a Definition of Done written as a single numbered list of requirement IDs, R1, R2, R3… — one ID per testable acceptance criterion. Include a "Visual acceptance criteria" subsection: exactly what the deployed UI must look like/do (screens, states, key interactions, responsive/empty/error) so a headless browser can verify it — number these items in the SAME sequence as the rest of the Definition of Done, not a separate letter series. Return both clearly labeled.')`:
> First read `.devin/sprint-lessons.md` for prior lessons. You are in Goal+DoD mode. Invoke `to-prd` to synthesize a PRD from the spec and recon output. Produce: a Goal (1–2 sentences) and a Definition of Done written as a **single numbered list of requirement IDs, `R1, R2, R3…`** — one ID per testable acceptance criterion. **Include a "Visual acceptance criteria" subsection**: exactly what the deployed UI must look like/do (screens, states, key interactions, responsive/empty/error) so a headless browser can verify it — number these items in the SAME sequence as the rest of the Definition of Done, not a separate letter series. Return both clearly labeled.

**Autonomous: do NOT wait for approval.** Record the full requirement list into `.devin/sprint-DoD.md` and the Goal+DoD into `.devin/sprint-state.md`, recording the count as `requirements: R1..Rn`, and proceed. Update `phase: arch`.

### 2b. Architecture + Skills Discovery
Spawn the Architect again via `run_subagent(profile='subagent_explore', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-architect] + Architecture mode. Invoke improve-codebase-architecture to audit structure and find deep-module opportunities. Then invoke writing-plans to produce the per-engineer task list. Produce: (1) technical approach — declaring once, in the plan, the chosen architectural style and the named pattern set (e.g. repository/DTO/service-layer) so every parallel build lane shares the same vocabulary; (2) a disjoint file-ownership map (no two same-wave agents write the same file); (3) a per-engineer task list per writing-plans, decomposed into ATOMS. An atom is the smallest independently-verifiable unit of work: it touches ONE file (or one implementation+test pair), has an explicit Files list with exact paths, explicit Interfaces (consumes/produces with exact signatures), a one-line Accept: check stating how to tell it is done, and an explicit Satisfies: line naming the requirement IDs from the Definition of Done that atom delivers (e.g. Satisfies: R3, R7). An atom that satisfies no requirement does not belong in the plan. If an atom title needs the word "and", or it spans more than one file without a stated reason, split it. No placeholder language ("TBD", "handle edge cases", "similar to Task N", "etc."). Atoms are ordered, with dependencies named by atom id. Prefer many small atoms over few large ones — an engineer should finish an atom in one focused pass. (4) DB-first ordering (mark schema tasks "run first").')`:
> Architecture mode. Invoke `improve-codebase-architecture` to audit structure and find deep-module opportunities. Then invoke `writing-plans` to produce the per-engineer task list. Produce: (1) technical approach — declaring once, in the plan, the chosen architectural style and the named pattern set (e.g. repository/DTO/service-layer) so every parallel build lane shares the same vocabulary; (2) a disjoint file-ownership map (no two same-wave agents write the same file); (3) a per-engineer task list per `writing-plans`, decomposed into ATOMS. An atom is the smallest independently-verifiable unit of work: it touches ONE file (or one implementation+test pair), has an explicit **Files** list with exact paths, explicit **Interfaces** (consumes/produces with exact signatures), a one-line **Accept:** check stating how to tell it is done, and an explicit **Satisfies:** line naming the requirement IDs from the Definition of Done that atom delivers (e.g. `Satisfies: R3, R7`). An atom that satisfies no requirement does not belong in the plan. If an atom's title needs the word "and", or it spans more than one file without a stated reason, split it. No placeholder language ("TBD", "handle edge cases", "similar to Task N", "etc."). Atoms are ordered, with dependencies named by atom id. Prefer many small atoms over few large ones — an engineer should finish an atom in one focused pass. (4) DB-first ordering (mark schema tasks "run first").

### How many agents run at once

- Independent atoms are spread across agents so they all run at the same time, instead of one waiting behind another.
- Every agent is dispatched background-only (`is_background: true`) — foreground dispatch is never used. Background agents run truly concurrently, return immediately, and deliver each result as a completion notification — the orchestrator keeps working between dispatch and landing and collects a straggler with `read_subagent(agent_id=...)`. There is no limit on how many run at once — Devin has no hard concurrency cap on background subagents. If the plan has twelve independent atoms, start twelve agents. Do not hold work back, do not stagger it into waves, and do not batch it. (Agents are cloud model calls and cost the machine almost nothing — this is why they are uncapped. The one thing that IS capped is the local shell commands those agents may run; see **SHELL CONCURRENCY POLICY**.)
- Anything the system cannot start immediately will wait its turn and begin as soon as it can — that is handled automatically and is not something to plan around.
- The one thing that still limits this is the file-ownership map: two agents running at the same time must never own the same file. Where atoms touch the same file, they run one after another. That is about not corrupting each other's work, not about speed, so it is never relaxed.

### Plan gate (orchestrator, before Phase 3)

- Before spawning any engineer, the orchestrator validates the Architect's atom list. REJECT the plan if any atom lacks a Files list, lacks an `Accept:` line, contains placeholder language, or silently spans multiple files.
- **Coverage and consistency check.** Also REJECT the plan if: any requirement ID from the Definition of Done is not named by at least one atom's `Satisfies:` line; any atom's `Satisfies:` line names a requirement ID that does not exist; or any atom contradicts a decision recorded in the project's `DECISIONS.MD`. On reject, re-spawn the Architect naming the uncovered requirement IDs (or the contradiction) specifically. The same max-2 re-spawn rule and `concerns:` fallback already stated applies to this check too.
- On reject: re-spawn the Architect with the specific failing atoms named. Max 2 re-spawns; after that proceed with the best plan and log a `concerns:` entry in `.devin/sprint-state.md` naming the weak atoms.
- Rationale: a plan that is atomic in form but vague in content is worse than a loose plan, because it reads as verified. This gate is cheap — it runs on text the orchestrator already has. The shape check catches a vague plan, but a requirement that no atom owns fails nothing and simply never gets built — QA only tests what the Definition of Done lists, so a sprint can pass having shipped part of the feature. The coverage check is free for the same reason as the shape check: it runs on text the orchestrator already holds, with no extra agent.

Update `phase: impl`.

---

## PHASE 2.5 — MOCKUP (frontend-first living spec) + APPROVAL GATE

This phase is the execution of **Sprint 0**, as specified in the atomic sprint plan `/devin-init` wrote (`SPRINT.MD` and `.devin/sprint-plan.md`) — that plan's Sprint 0 spec is the authority on which pages the mockup must cover. It runs in two parts: Part 1 picks the visual identity, Part 2 turns it into a navigable code mockup.

**Runs only on a greenfield frontend.** The three design directions, the 1:1 mockup, and both gates below exist to give the founder something to look at — and a visual identity to choose — before any real screen exists. If the app already has a frontend, skip Phase 2.5 entirely (both parts, both gates) and record `design_directions: skipped-existing-frontend` and `mockup: skipped-existing-frontend` in `.devin/sprint-state.md`. The reason is the same for both: re-picking the visual identity of an app that is already built and shipped is not a real choice — there is an identity on screen already, and the founder didn't ask for a new one, and there's nothing left to mock up either. This phase belongs to the initial whole-project mockup only, never to a later sprint. In that case the existing app plus the INTAKE atomic plan (Phase 1.5d) is the contract that Phase 3 builds against, in place of the mockup. In this case the Phase 3 frontend atoms also carry `redesign-existing-projects`, which is written precisely for auditing and upgrading an existing frontend — it scans the codebase, diagnoses generic patterns and weak states, and applies targeted upgrades working with the existing stack rather than rewriting from scratch. This does not license a rewrite: file ownership and the atomic plan's scope still bind.

**How to tell.** The project has no frontend if there are no real application screens on disk (no populated `app/`, `pages/`, or `src/` route/component tree beyond scaffolding) and no deployed frontend URL. When it IS greenfield, everything below stands unchanged — the three design directions, the full 1:1 whole-app mockup, deploy to preview, visual gate, and the hard approval gate.

### Part 1 — three design directions + direction gate

- Read DECISIONS.MD, JOURNEY.MD and DESIGN.MD first — same prerequisites as Part 2 below, and the same PARK behavior if JOURNEY.MD or DESIGN.MD are missing or still stubs: run `/devin-init` discovery first, since neither INTAKE nor this phase produces those.
- **Spawn exactly three agents in one message** (`run_subagent(profile='subagent_general', is_background=true, ...)` with the `dev-team-frontend` charter, skills `frontend-design`, `ui-ux-pro-max`, `design-taste-frontend`), one per direction, running at the same time. This is three agents, not more and not fewer: a direction has to stay visually coherent across every screen in the app, so one agent has to own one whole direction end to end — splitting a single direction across several agents would produce a direction that contradicts itself screen to screen (one hand picking the type, another the color, neither seeing the whole).
- Each agent produces **one canvas covering every screen in JOURNEY.MD** as artboards — the complete screen set, not a sample. Each canvas is published as its own deployed static HTML page so each has its own URL for the gate.
- The three directions must be **genuinely distinct visual identities** — different typography, color, density and personality — not three tints of the same idea. Each must still respect the design system and constraints already recorded in DESIGN.MD and DECISIONS.MD. Each agent returns a short **name** for its direction and a one-line rationale for why it fits this product.
- **These canvases are static artboards.** They settle typography, color, density, layout and identity. They do NOT settle navigation, interaction, or loading/empty/error states — those remain the job of the Part 2 code mockup and its approval gate, which comes next.
- Design-skill conflicts follow the Design-skill tie-break rule below.

#### DIRECTION GATE (authorized human gate — waits, does not PARK)

- Clear the prose stop-condition first — this is a genuine wait for a person, not a PARK, exactly like the mockup gate and the Phase 1.5c grill gate.
- Present all three canvas URLs to the founder with their names and rationales, and PAUSE for the founder to pick one explicitly.
- **No auto-picking and no timeout.** If the founder wants changes instead of a pick, capture the feedback, regenerate the affected direction(s), re-present, and loop until one is chosen.
- On an explicit pick, record to `.devin/sprint-state.md`: `design_direction: <name>`, `design_direction_url: <winning canvas URL>`, and `design_canvas_urls:` listing all three. Then set the stop-condition again per Phase 0 step C2 before moving to Part 2.
- **The two losing canvases are kept, not deleted** — they are the record of what was considered and rejected, and the final sprint report links all three.
- Append the chosen direction and the reason to the project's `DECISIONS.MD`, and update `DESIGN.MD` so it reflects the direction that actually won rather than the text description written during init.

### Part 2 — the 1:1 code mockup + approval gate

- Read the project's DECISIONS.MD, JOURNEY.MD, DESIGN.MD, PLAN.MD (produced by `/devin-init`'s discovery). If `intake: done` in `.devin/sprint-state.md`, Phase 1.5d has already written PLAN.MD and DECISIONS.MD in this same run — do not PARK on those two, just read them and proceed. Still PARK if JOURNEY.MD or DESIGN.MD are missing or still stubs, with a clear message: run `/devin-init` discovery first — INTAKE does not produce those, and the whole-app mockup cannot be built without the user journeys and the design system.
- Spawn frontend agent(s) via `run_subagent(profile='subagent_general', is_background=true, ...)` with the `dev-team-frontend` charter (skills `frontend-design`, `ui-ux-pro-max`, `design-taste-frontend`, `vercel-react-best-practices`) to build a **1:1, navigable UI/UX mockup** of the entire app: every screen in JOURNEY.MD, using the DESIGN.MD design system, responsive, with realistic mock data, wired navigation, and every key state (loading, empty, error, success). Built to the **direction chosen at the Part 1 gate** — the winning canvas is the visual contract for typography, color, density and identity; this code mockup is what turns that static canvas into something navigable and adds the navigation, interaction, and loading/empty/error states the canvas never covered. Frontend-only — NO backend, mock/stub data only. A multi-screen app may add a component-catalog route to the mockup scope. This mockup is the frontend-first living specification for the whole build. `motion-framer (OPTIONAL — not installed by default)` is deliberately NOT on this lane: the mockup stays static so the approval gate judges layout, identity and states rather than animation polish, and so the founder isn't committed to a Framer Motion dependency before approving anything.
- Deploy the mockup to the safe preview target (reuse PHASE 5 deploy plumbing) and run the PHASE 6 visual gate against it until it passes the design bar.
- **HARD APPROVAL GATE (mockup only):** clear the prose stop-condition before presenting anything to the founder — this is a wait for a person, not a PARK, and the stop-condition would otherwise push the model to keep going instead of actually pausing here. Then present the deployed mockup URL to the founder and PAUSE for explicit approval. If not approved, capture the feedback, iterate the mockup, redeploy, and re-present — loop until approved. Record `mockup_approved: true` and the approved URL to the state file only on explicit approval, then proceed. Do NOT PARK here (this is a wait, not a block) and do NOT auto-approve. Once approved, set the same stop-condition again (Phase 0 step C2) before moving on to Phase 2.7.

### Design-skill tie-break rule (binding — referenced, not repeated, from Phase 3 and Phase 7)

Three opinionated design skills on one lane will disagree with each other sometimes. When `frontend-design`, `ui-ux-pro-max`, and `design-taste-frontend` (and, once it's in the mix at Phase 3/7, `redesign-existing-projects`) point different directions, resolve it in this order — never split the difference:

1. **Decisions already made outrank all three.** Anything already settled in the project's `DECISIONS.MD` or `DESIGN.MD` wins outright. On a greenfield build, the chosen design direction (Phase 2.5 Part 1) outranks them too, once it's picked — it's the visual contract from that point on — and the approved mockup outranks them once it exists in turn.
2. **For questions with a concrete correct answer** — palette values, type scale, spacing steps, contrast ratios, product-type conventions, chart choice — follow `ui-ux-pro-max`. It's a reference database, not an opinion, so it settles these outright.
3. **For overall aesthetic direction and visual identity**, follow `frontend-design`.
4. **`design-taste-frontend` applies only to marketing, landing, portfolio, and editorial surfaces** — that's its own stated scope. It must never override the other two on dashboards, data tables, or multi-step product UI.
5. **Never average the three into a compromise.** Pick one per the order above and say which one you followed and why.

---

## PHASE 2.7 — ATOMIC SPRINT SPEC (Architect, conditional)

**Check for an existing plan first.** `/devin-init` now writes the project's complete atomic sprint plan up front, to `.devin/sprint-plan.md` and `SPRINT.MD`. Read both locations before spawning anything:

- **Plan already present (the normal case):** skip the drafting entirely. Read `.devin/sprint-plan.md` (and `SPRINT.MD`), take the current sprint's atoms from it, and go straight to PHASE 3. Record `sprint_plan: reused` in `.devin/sprint-state.md`, matching how other phases record a skip.
- **No plan present** — someone ran `/devin-sprint` without `/devin-init` first, or the plan was lost — the Architect drafts one exactly as it always has: spawn the Architect via `run_subagent(profile='subagent_explore', is_background=true, ...)` with the `dev-team-architect` charter (intended model `glm-5-2`, skills `to-prd`, `writing-plans`, `improve-codebase-architecture`) to expand the approved mockup + the PHASE 2 PRD/architecture into an **atomic-level sprint plan** — as detailed as possible. Break the app into the smallest independently-shippable atoms; every screen, component, endpoint, table, and integration is its own atom with: acceptance criteria, the exact files it owns (disjoint from all others), its dependencies, an explicit **Satisfies:** line naming the requirement IDs it delivers, and its place in the dependency order (schema/DB atoms first, then whatever depends on them — see PHASE 3's build order). Write the plan to SPRINT.MD and `.devin/sprint-plan.md`. A minimal post-launch telemetry/analytics atom may join the plan only when the founder opts in at planning — never by default. Record `sprint_plan: drafted` in `.devin/sprint-state.md`.

Either way, this plan is what PHASE 3 executes. **Why it works this way:** `/devin-init` owns the project's master plan, so the normal run just reads what init already wrote; this phase exists so a sprint run without init still ends up with a real plan instead of failing outright.

---

## PHASE 3 — IMPLEMENTATION (parallel, on-demand)

### Build order — parallel by dependency, single QA pass (binding)
The approved PHASE 2.5 mockup is the UI/UX contract when Phase 2.5 ran; the atomic plan's per-atom **Interfaces** (Phase 2b) are the technical contract between frontend and backend. When Phase 2.5 was skipped because the project already had a frontend, the contract is the existing app plus the INTAKE atomic plan (Phase 1.5d) instead.

1. **Schema first.** If schema changes exist, spawn `dev-team-db` FIRST and await it — that is a real dependency, so the rest of the work waits for it to finish.
2. **Everything else builds together.** Send **one message with multiple `run_subagent(profile='subagent_general', is_background=true, ...)` calls** covering every remaining domain with work (Backend/Frontend/AI-ML) — run as many agents at once as there are independent atoms — no cap — limited only by the file-ownership map (never two concurrent agents on the same file) and each atom's own named dependencies. Frontend atoms build against the approved mockup and each atom's declared Interfaces; where a frontend atom depends on a backend endpoint that hasn't landed yet in this same wave, use a typed stub matching the declared Interface — the plan's Interfaces are what makes this safe, since both sides were designed against the same signature.
3. **No QA until every Phase 3 atom is built.** Phase 4 (QA/DevOps/Security) and the Phase 6 visual gate do not start until DB, Backend, Frontend, and AI/ML have all returned for this sprint's atoms. This replaces the earlier staged approach (frontend built and visually gated before backend even started) — the visual gate still verifies the finished app matches the mockup, it just runs once, after everything is built, not mid-build.

Keep the file-ownership rule throughout (never two concurrent agents on one file). Each prompt starts with its row's skills and the charter from `_shared/agent-charters.md`. The orchestrator writes no code. Update `phase: qa` only once every Phase 3 atom for this sprint has returned.

**Frontend note:** Frontend owns accessibility at authoring time — `frontend-design` covers semantic markup, focus, labels and contrast. a11y defects caught later by QA or the visual gate cost a full fix-loop round, so build it in rather than relying on detection. Phase 3 frontend atoms also carry `ui-ux-pro-max`, `design-taste-frontend`, and `motion-framer (OPTIONAL — not installed by default)` — motion joins here rather than at the mockup, once there's a real build to animate. When these design skills disagree, follow the Design-skill tie-break rule in Phase 2.5, not a fresh judgment call each time. `motion-framer (OPTIONAL — not installed by default)` introduces a Framer Motion dependency, and `ponytail` on the same lane argues against adding new dependencies — resolve it by adding motion only where DESIGN.MD or the approved mockup actually calls for animation; `ponytail` wins by default when neither does.

**Microcopy, states, sensible defaults (frontend briefs):** UI copy is checked against DESIGN.MD's microcopy/tone section (init now writes one); an atom's acceptance includes the screen's declared empty/loading/error/disabled states when the DESIGN.MD state matrix names them; and forms pre-fill from known data with minimal required input when returning-user data exists.

**External-call resilience (Backend + AI-ML lane briefs):** every third-party or LLM API call carries an explicit timeout and bounded retry-with-backoff; a tight retry loop is a defect, not diligence. Phase 4's Security review (`sharp-edges`) checks lane output against this standard for violations.

---

## PHASE 4 — QA ∥ DEVOPS ∥ SECURITY (parallel, always + conditional)

One message: QA, DevOps, Security — plus Performance if it applies, all running at once. Each agent's own PASS/FAIL below is per-DoD-item / per-finding; each also returns its overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal (see AGENT RETURN SIGNAL) — route on that signal first, then act on the per-item findings.
- **QA:** `webapp-testing` (Playwright) + `tdd`; validate every DoD item; PASS/FAIL per item with reproduction steps.
- **DevOps:** `github-actions-docs`; migrations apply, env vars documented, CI + clean boot; lint + typecheck (ESLint/Prettier/tsc or the stack's equivalent) green before integration is declared done; PASS/FAIL. If `.devin/sprint-deploy.md` declares a `glitchtip_*` section, also verify the app has its GlitchTip DSN env var (`glitchtip_dsn_env`) actually set/wired via the Sentry SDK — for a NEW service this is part of deploy readiness, not optional polish, so a missing DSN on a declared-GlitchTip service is a DevOps FAIL, not a note.
- **Security (intended model glm-5-2, blocks):** `requesting-code-review`; audit for auth/authz, data exposure, injection, OWASP Top 10, plus the security-headers audit — CSP, HSTS, and CORS configuration checked alongside the existing semgrep/OWASP sweep; PASS or BLOCK with severity-tagged findings. Overall signal follows the Security exception in AGENT RETURN SIGNAL (any concern above low severity — medium, high or critical — = `BLOCKED`).
- **Conditional:** Performance if DB/data-heavy. Advisory. The lane asserts a performance budget — LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1 (Core Web Vitals "good") — measured with Lighthouse or the stack's equivalent against the built app, reporting numbers rather than adjectives; the budget is overridable per project config. It also walks the performance-antipattern checklist for DB/data-heavy sprints: N+1 queries, chatty I/O, extraneous data fetching, a busy database, monolithic persistence, and missing caching where hot reads repeat.

### Security scan depth (gates the four conditional Security skills)

Use the Architect's file-ownership map (Phase 2b) to decide — don't re-derive it.

- **Deep scan** (invoke all four — `semgrep`, `sharp-edges`, `supply-chain-risk-auditor`, `fp-check`, on top of `requesting-code-review`) when the sprint's changed files touch ANY of: authentication/session handling, authorization/permissions/row-level-security/tenant isolation, handling of personal or sensitive data, payment/billing, file upload, or when dependencies were added/updated (that last one specifically triggers `supply-chain-risk-auditor`).
- **Standard scan** otherwise: `requesting-code-review` alone, as today.
- **`fp-check` is mandatory whenever `semgrep` ran:** every scanner finding must be verified TRUE/FALSE positive before it becomes a BLOCK — an unfiltered scanner floods the gate with false positives and a pipeline that cries wolf gets ignored.
- A `semgrep` finding confirmed by `fp-check` as a true positive is a Security BLOCK, same as any other finding (Security must PASS before deploy; BLOCK is a hard stop; the Security exception in AGENT RETURN SIGNAL still applies). A false positive is recorded and dropped, never re-filed.

### Fix loop
- Route each failure to the owning engineer; the engineer invokes `receiving-code-review` before fixing. Re-run QA + Security per round; track per-issue attempts. A fix lane's definition of done includes lint+typecheck green, not just build green.
- **Before Expert QA fires — MANDATORY drift/flake pre-check:** when QA fails the same issue ≥5×, do NOT go straight to Expert QA. First spawn `run_subagent(profile='subagent_general', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-triage] + Before classifying, invoke ai-bug-triage to fingerprint this issue off a stable anchor (stack frame / error template) rather than its free-text title — round-to-round title drift must not hide that it is the same root cause. Then invoke selector-drift-recovery and test-reliability and classify the fingerprinted issue as exactly one of: drift (the test selectors broke because the UI markup changed — not an app bug), flake (non-deterministic test, passes and fails on identical code), or real-bug. Return the classification, the fingerprint, and the evidence that establishes it.')` as **Triage**:
  > Before classifying, invoke `ai-bug-triage` to fingerprint this issue off a stable anchor (stack frame / error template) rather than its free-text title — round-to-round title drift must not hide that it's the same root cause. Then invoke `selector-drift-recovery` and `test-reliability` and classify the fingerprinted issue as exactly one of: `drift` (the test's selectors broke because the UI markup changed — not an app bug), `flake` (non-deterministic test, passes and fails on identical code), or `real-bug`. Return the classification, the fingerprint, and the evidence that establishes it.

  Routing:
  - `drift` → regenerate the selectors via `selector-drift-recovery`, re-run QA, **reset that issue's attempt counter to 0**, do NOT escalate.
  - `flake` → quarantine the test per `test-reliability`, re-run QA, **reset that issue's counter to 0**, do NOT escalate.
  - `real-bug` → proceed to Expert QA as below.

  Rationale: Expert QA runs at premium cost, and selector drift after a frontend refactor is indistinguishable from a persistent bug by failure count alone. The 5× counter is keyed by issue identity, so if the same root cause gets described differently across rounds it never reaches 5 and never escalates — `ai-bug-triage` fingerprinting is what makes that counter trustworthy.
- **QA fails the same issue ≥5× (and Triage classified it `real-bug`) → Expert QA** (`run_subagent(profile='subagent_explore', is_background=true, ...)` with the `dev-team-qa-expert` charter, intended model `glm-5-2`): set `expert_qa_active: true`; "Invoke `diagnosing-bugs` for a deterministic repro, then `systematic-debugging` for root cause. Return the root cause and exact fix. Append the lesson to `.devin/sprint-lessons.md`." Apply, run one final QA round, `expert_qa_active: false`.
- **Security BLOCKs the same finding ≥5× → Expert Security** (`run_subagent(profile='subagent_explore', is_background=true, ...)` with the `dev-team-security` charter, intended model `glm-5-2`): "Invoke `diagnosing-bugs` and `requesting-code-review`. Deep root-cause this vulnerability — why do repeated fixes not clear it? Return root cause + exact remediation." Apply, re-run Security.
- **Still failing after 10 total rounds on any track → PHASE P (PARK).** This cap is what bounds the drift/flake gate — a drift/flake classification that keeps recurring will hit the 10-round PARK rather than looping forever. The 10-round cap counts ALL rounds, including rounds whose per-issue attempt counter Triage reset to 0 — the reset only zeroes the "5× → escalate" counter, not the round total.

### Rollback plan (conditional — migrations or infra changed)
Spawn `run_subagent(profile='subagent_general', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-rollback] + Produce a step-by-step rollback guide (DB rollback, env-var removal, restart sequence, restore verification). Save it to .devin/sprint-rollback.md.')`: produce a step-by-step rollback guide (DB rollback, env-var removal, restart sequence, restore verification). **Save it to `.devin/sprint-rollback.md`** — PHASE P executes it if needed.

Security must PASS before deploy. Update `phase: deploy`.

---

## PHASE 5 — DEPLOY (spawned) — safe target, branched on platform

Read `.devin/sprint-deploy.md` (Phase 0.D). Keep the existing safe-target default — **test/staging only** (deploy_target=test) unless the sprint spec explicitly names prod/live — and the existing "unrecoverable deploy failure → PHASE P" rule, for every branch below.

- **`platform: vercel`** → spawn `run_subagent(profile='subagent_general', is_background=true, task='Deploy per .devin/sprint-deploy.md. Invoke deploy-to-vercel to deploy, and vercel-cli-with-tokens for auth — this pipeline runs unattended, and an interactive auth prompt with nobody awake is a stall; the token skill reads credentials from the environment and never passes them as command-line arguments (where they would leak into process listings). Deploy to TEST/STAGING only unless the spec names prod/live. Confirm reachable, return the deployed URL and logs.')`:
  > Deploy per `.devin/sprint-deploy.md`. Invoke `deploy-to-vercel` to deploy, and `vercel-cli-with-tokens` for auth — this pipeline runs unattended, and an interactive auth prompt with nobody awake is a stall; the token skill reads credentials from the environment and never passes them as command-line arguments (where they'd leak into process listings). **Deploy to TEST/STAGING only** unless the spec names prod/live. Confirm reachable, return the deployed URL and logs.

- **`platform: vps`** → **MANDATORY PRE-DEPLOY GUARD, checked BEFORE the deploy command runs:** unlike a platform that stands up a separate preview and leaves the old one running, a VPS deploy changes the live machine in place with no automatic undo. Spawn `run_subagent(profile='subagent_general', is_background=true, task='Before running the deploy command in .devin/sprint-deploy.md: confirm .devin/sprint-rollback.md exists and covers THIS deploy (service restart, previous artifact/release restore, DB rollback if migrations ran). If it does not exist or does not cover this deploy, write it first — do not skip it, do not deploy without one. Once confirmed/written, set rollback_verified: true in .devin/sprint-deploy.md, then run the deploy command. Unattended VPS deploys are permitted (explicit owner decision) — the rollback precondition is what makes that safe, and it is not optional. Confirm reachable, return the deployed URL and logs.')`:
  > Before running the deploy command in `.devin/sprint-deploy.md`: confirm `.devin/sprint-rollback.md` exists and covers THIS deploy (service restart, previous artifact/release restore, DB rollback if migrations ran). If it does not exist or does not cover this deploy, **write it first** — do not skip it, do not deploy without one. Once confirmed/written, set `rollback_verified: true` in `.devin/sprint-deploy.md`, then run the deploy command. Unattended VPS deploys are permitted (explicit owner decision) — the rollback precondition is what makes that safe, and it is not optional. Confirm reachable, return the deployed URL and logs.

- **`platform: other` / unknown** → current behaviour: spawn `run_subagent(profile='subagent_general', is_background=true, task='Read project docs and deploy scripts. Deploy to the TEST/STAGING target only unless the sprint spec explicitly names prod/live. Confirm the deploy succeeded and the app is reachable. Return the deployed URL and logs. If deploy fails, return the exact error — do not retry destructively.')`:
  > Read project docs and deploy scripts. **Deploy to the TEST/STAGING target only** unless the sprint spec explicitly names prod/live. Confirm the deploy succeeded and the app is reachable. Return the deployed URL and logs. If deploy fails, return the exact error — do not retry destructively.

  Mark the run `unverified-platform` in `.devin/sprint-state.md`.

On unrecoverable deploy failure → **PHASE P**. Otherwise update `phase: critique, url: <deployed_url>`.

---

## PHASE 6 — CRITIQUE + VISUAL GATE — HARD GATE (dispatched)

### Part A — Code critique (spawned)
Spawn `run_subagent(profile='subagent_general', is_background=true, task='Critique all changed files line-by-line against the DoD. Invoke web-design-guidelines for frontend compliance. Run the backend clean-code rubric too: meaningful names, small methods, no boolean/null-flag parameters, command-query separation, no business logic entangled in route handlers. Run a dark-pattern check: flag fake scarcity, false urgency, loss-aversion bait, confirm-shaming, and hidden costs — urgency mechanics must be truthful per DECISIONS.MD. Check completion-feedback: every success/progress outcome is visibly confirmed by the UI (a message or state change), not just by the data changing. Return PASS/FAIL per DoD item with findings (this is the per-item verdict; also return your overall DONE/DONE_WITH_CONCERNS/NEEDS_CONTEXT/BLOCKED signal per AGENT RETURN SIGNAL). Findings only — do not modify code.')`:
> Critique all changed files line-by-line against the DoD. Invoke `web-design-guidelines` for frontend compliance. Run the backend clean-code rubric too: meaningful names, small methods, no boolean/null-flag parameters, command-query separation, no business logic entangled in route handlers. Run a dark-pattern check: flag fake scarcity, false urgency, loss-aversion bait, confirm-shaming, and hidden costs — urgency mechanics must be truthful per DECISIONS.MD. Check completion-feedback: every success/progress outcome is visibly confirmed by the UI (a message or state change), not just by the data changing. Return PASS/FAIL per DoD item with findings (this is the per-item verdict; also return your overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal per AGENT RETURN SIGNAL). Findings only — do not modify code.

### Anti-sampling guard (binding — the orchestrator owns the checklist, the lane owns the verdict)

**OPEN-EVERYTHING RULE (BINDING — no sampling): open EVERY SINGLE THING, don't spot-check.** This discipline must survive delegation, so it is split into two owners:

1. **The orchestrator enumerates the checklist before spawning the Part B lane** — from the DoD Visual acceptance criteria (Phase 2a) plus the sprint's actual routes/components: every page, every tab, every panel/sub-view, every modal/dialog, every button/menu/toggle, every `?state=`/`?view=` variant, every loading/error/empty state, and dark-mode variants when DESIGN.MD declares theme variants. It writes this as an explicit **numbered checklist** into the lane's prompt.
2. **The lane MUST return a ✓/✗ verdict with evidence (screenshot reference or observed state) for every numbered item.** Not a sample — every item.
3. **Any item the lane does not return a verdict for is a gate FAILURE, not a pass.** An unanswered item is treated identically to a ✗.
4. Reasoning: the lane never owns the list, so it cannot shrink the denominator by quietly dropping items. This is what replaces the old orchestrator-personally-ticks-items behavior now that the browsing itself is delegated — never sample "2 of 8 panels" or "3 of 6 tabs"; if a hub has 8 panels, all 8 come back with a verdict; if a profile has 6 tabs, all 6 come back with a verdict.
5. The lane MAY report additional surfaces it discovered mid-sweep that were not on the orchestrator's list — those are logged as extra findings, never as substitutes for enumerated items.

Deep-link `?view=`/`?state=` params can silently fall back to a default — the checklist item for each variant is only a ✓ if the lane confirms the intended view actually rendered (active nav/state checked), not merely that the URL was reachable.

### Part B — Visual gate (spawned lane)

Read `.devin/sprint-verify.md` (Phase 0.E) before enumerating — it supplies the project facts this gate needs: `sign_in_route`, `must_render_real`, and the console-noise `ignore` list.

The orchestrator first calls `browser_preview` to open the deployed URL for live review. Then the lane drives Playwright via the `webapp-testing` skill for the automated checklist verification. Record `browser_driver: browser_preview` (for the live review) and `browser_driver: webapp-testing-playwright` (for the automated sweep) in `.devin/sprint-state.md`.

Spawn a **fresh** `run_subagent(profile='subagent_general', is_background=true, ...)` each time this phase runs:
> You are the Visual-Critic; the app is at <deployed_url>. The orchestrator has opened the URL via `browser_preview` for live review. You drive Playwright via the `webapp-testing` skill for the automated checklist verification.
>
> Here is the orchestrator-enumerated checklist — return a ✓/✗ verdict with evidence for EVERY numbered item below; you do not own this list, do not shrink it, do not reinterpret it. An item you don't return a verdict for counts as a ✗:
> [numbered checklist: every page/tab/panel/modal/control/`?state=`-`?view=` variant/loading-error-empty state, dark-mode variants when DESIGN.MD declares theme variants, from the DoD Visual acceptance criteria + actual routes/components]
>
> Work down the checklist item by item using `webapp-testing` (Playwright): navigate, screenshot, read the DOM/text; open/click/exercise every tab, panel, modal, button, and control — not merely view it; drive every loading/error/empty state (`?state=` fixtures + real invalid input) and confirm it renders; for every `?view=`/`?state=` variant, confirm the intended view actually rendered (check the active nav/state — a deep link can silently fall back to a default, don't trust the URL alone).
> - Read console messages on every page — zero unexpected errors/warnings, ignoring only what `.devin/sprint-verify.md`'s console-noise allowlist names (say so explicitly).
> - Sweep the checklist for dark patterns — fake scarcity, false urgency, loss-aversion bait, confirm-shaming, hidden costs — and confirm urgency mechanics are truthful per DECISIONS.MD.
> - Token-conformance and microcopy: flag hard-coded hex/px values diverging from DESIGN.MD tokens, and UI copy diverging from DESIGN.MD's microcopy/tone section.
> - Completion-feedback: every success/progress action shows a visible UI confirmation (message or state change), not just changed data.
> - Theme-flip check, only when DESIGN.MD declares theme variants: flip to dark mode and verify contrast, tokens, and no unstyled surfaces.
> - Confirm CI green, surface the suite counts.
> - Assert the real values named in `.devin/sprint-verify.md`'s `must_render_real` actually render, not a hardcoded placeholder string.
> - Invoke `accessibility-testing`: run an axe-core/WCAG 2.2 AA pass and a keyboard-only navigation pass, reported as its own PASS/FAIL line.
> - Determine and report an `AUTH:` line — did you reach a real authenticated screen, or get bounced to `.devin/sprint-verify.md`'s `sign_in_route`? If so, note it — never type credentials; real sign-ins are the owner's one-time manual login, and TEST-handle sign-ins belong to the provision/e2e flow.
> - If `.devin/sprint-deploy.md` declares a `glitchtip_*` section and `GLITCHTIP_TOKEN` is available, query `GET <glitchtip_url>/api/0/organizations/<glitchtip_org>/issues/?query=is:unresolved` (Bearer token from the env var, never inline) for issues in `glitchtip_project` first-seen after this deploy's start timestamp. Report a `GLITCHTIP:` line — any new unresolved issue found (with its permalink) is a finding, routed the same as any other Phase 6 failure. No token or no config → `GLITCHTIP: skipped (not configured)`, not a failure.
>
> Return: a ✓/✗-with-evidence line for every numbered checklist item; the console line; the CI line; the `must_render_real` line; the accessibility PASS/FAIL line; the `AUTH:` line; the `GLITCHTIP:` line; any extra surfaces discovered (additional findings, never a substitute for an enumerated item); overall `VISUAL: PASS/FAIL`; and your overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal per AGENT RETURN SIGNAL. Do not modify code. Close your browser context on every exit path.

Spawn a **fresh** lane each time Phase 6 runs. The lane does not modify code.

### Part C — Verdict (orchestrator)

The orchestrator still owns the verdict and the merge decision — it just no longer drives the browser itself. Its role in this gate: call `browser_preview` to open the deployed URL, enumerate the checklist (anti-sampling guard above), spawn the Part B lane (which drives Playwright via `webapp-testing`), verify the returned checklist is complete, own the verdict, decide the merge.

**Checklist-completeness check comes first.** Before reading the verdict at all, confirm every item the orchestrator enumerated has a ✓/✗ back from the lane. An incomplete checklist is itself a gate failure — re-spawn the Part B lane for the missing items only (not the whole sweep) before proceeding.

Per-item PASS/FAIL from Parts A and B feeds this verdict; the verdict itself maps onto the AGENT RETURN SIGNAL states (`DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED`) for reporting into `.devin/sprint-state.md`.

- **Checklist complete, `AUTH:` authenticated, every item ✓, tests green** → **PASS (`DONE`)** → Phase 8, MERGE, proceed. No owner wait needed.
- **FAIL (`NEEDS_CONTEXT`-style re-route, not a park)** — any code DoD item fails (Part A), or ANY checklist item is ✗ or unanswered, or a console error, a red test, a placeholder-not-real-value, or a new GlitchTip issue is reported → Phase 7 (fix loop), re-verify, then proceed. Fix it; don't wait on the owner.
- **Fallback driver after 5 failed connectivity retries** — the gate can still **PASS and merge**, but record the verdict as **`DONE_WITH_CONCERNS`, never plain `DONE`**, with the concern naming the degraded driver and `browser_retries` count. The degraded state must appear prominently in `.devin/sprint-REPORT.md` — a one-line banner at the top saying this sprint merged on fallback verification, so the owner sees it on wake without hunting. State honestly, in one line, what the fallback cannot cover: Playwright does not have the owner's existing authenticated browser session, so anything only reachable behind that login is unverified in a degraded run — a stated limitation, not a blocker.
- **CANNOT PROCEED with the visual check (`BLOCKED`)** — the lane reported `AUTH:` not-authenticated per Phase 0 §F (not authenticated and unable to proceed) → put the blocker at the top of the Phase 9 wake report, PARK, wait. The owner types password/2FA themselves — the agent NEVER types credentials. This is the ONLY scenario that parks/waits — never park just to have the owner "review," and never park merely because the browser preview failed to connect (that degrades to fallback per above, it does not park).

**CI is a merge gate:** lint+build+tests green on CI before any squash-merge — red CI blocks the merge regardless of local verification.

The visual gate is a **hard advancement gate** — never merge the sprint PR or begin the next sprint without it.

---

## PHASE 7 — LOOP DECISION (route to the defect)

**If FAIL:** log failures, increment `loop_count`, compact (flush state instead if mid-wave). Route to the phase that owns the defect (do NOT full-restart):
- Visual/design (layout, spacing, states, aesthetics) → **Phase 3 Frontend**, re-spawned with the visual-critic's findings + screenshots as context → re-run Phase 6. This re-spawned lane also carries `redesign-existing-projects` alongside its normal design skills (`frontend-design`, `ui-ux-pro-max`, `design-taste-frontend`, `motion-framer (OPTIONAL — not installed by default)`) — its scan/diagnose/fix sequence is exactly what a failed visual gate needs. When the design skills disagree, follow the Design-skill tie-break rule in Phase 2.5. This is the lane where design fixes are actually applied — the Phase 6 Part A critique lane stays findings-only and never applies them.
- Structural (wrong data flow, missing screen, contract mismatch) → **Phase 2b Architect** → affected Phase 3 engineers → Phase 6.
- Logic bug → **Phase 3** owning engineer (invoke `systematic-debugging`) → Phase 6.
- New GlitchTip unresolved issue → **Phase 3** owning engineer for the affected surface (invoke `systematic-debugging`, using the GlitchTip permalink/stack trace as the repro) → Phase 6.

Re-run Phase 6 after every fix. Re-enter immediately.

**`loop_count > 5` → PHASE P (PARK).**

**If PASS:** update `phase: docs`.

---

## PHASE 7.5 — CONVERGE (full-sprint only)

**Skipped on patch-class runs.** Read `kind` from Phase 0.5's classification. If it is `patch`, skip this phase entirely and record `converge: skipped-patch` in `.devin/sprint-state.md`. A patch has no numbered Definition of Done to check against, and re-deriving requirements from a one-line spec would be guessing — exactly what the numbered list exists to prevent, and a wrong guess would burn a `loop_count` round on nothing. QA against the spec plus the Phase 6 visual gate, which stays hard on patch runs, already covers a change that small.

Runs after the Phase 6 gate passes and before Phase 8 documentation.

Spawn `run_subagent(profile='subagent_general', is_background=true, task='You are Converge. Read .devin/sprint-DoD.md (the numbered requirement list) and .devin/sprint-plan.md, then read the code actually on disk and the diff this sprint produced. For EVERY requirement ID, return one of: BUILT (with the files that deliver it), PARTIAL (with exactly what is missing), or MISSING. Do not take the plan word for it — check the code. Also list anything built that no requirement asked for. Return your overall DONE/DONE_WITH_CONCERNS/NEEDS_CONTEXT/BLOCKED signal per AGENT RETURN SIGNAL. Do not modify code.')`:
> You are Converge. Read `.devin/sprint-DoD.md` (the numbered requirement list) and `.devin/sprint-plan.md`, then read the code actually on disk and the diff this sprint produced. For EVERY requirement ID, return one of: `BUILT` (with the files that deliver it), `PARTIAL` (with exactly what is missing), or `MISSING`. Do not take the plan's word for it — check the code. Also list anything built that no requirement asked for. Return your overall `DONE`/`DONE_WITH_CONCERNS`/`NEEDS_CONTEXT`/`BLOCKED` signal per AGENT RETURN SIGNAL. Do not modify code.

**Orchestrator routing:** every requirement `BUILT` → record `converge: pass`, proceed to Phase 8. Any `PARTIAL` or `MISSING` → record `converge: fail`, treat exactly like a Phase 6 gate failure: route to PHASE 7 loop decision against the owning phase, increment `loop_count`, re-run Phase 6 after the fix, then re-run Converge. The `loop_count > 5` PARK cap bounds this the same as any other loop.

Rationale: Phase 8 documents what was built; nothing until now checked what was quietly not built.

---

## PHASE 8 — DOCUMENTATION / KNOWLEDGE GRAPH (always)

Spawn `run_subagent(profile='subagent_general', is_background=true, task='[paste charter from _shared/agent-charters.md section for dev-team-docs] + Invoke the graphify skill (https://github.com/Graphify-Labs/graphify). Turn this sprint output into the knowledge graph: what was built, what changed, decisions made, and the file-ownership map — as nodes/edges per graphify. Run the architecture-drift re-check: compare the landed structure against PLAN.MD architecture summary and flag any divergence. Also emit a short PR-description draft (summary, test plan, visual-critic screenshot references), and append any durable lesson to .devin/sprint-lessons.md. Return the graph artifacts and PR draft.')`:
> Invoke the `graphify` skill (https://github.com/Graphify-Labs/graphify). Turn this sprint's output into the knowledge graph: what was built, what changed, decisions made, and the file-ownership map — as nodes/edges per graphify. Run the architecture-drift re-check: compare the landed structure against PLAN.MD's architecture summary and flag any divergence. Also emit a short PR-description draft (summary, test plan, visual-critic screenshot references), and append any durable lesson to `.devin/sprint-lessons.md`.
>
> Return the graph artifacts and PR draft.

Update `phase: capture`.

---

## PHASE 8.5 — WRAP-UP / CAPTURE (self-improvement, autonomous, append-only)

A **separate step from execution** — do not fuse execute/eval/learn into Phase 8. This phase only reads and appends; it never edits an agent definition and never runs git.

**Path binding (required):** Let `<sprint-skill-root>` be `.devin/skills/devin-sprint` and let `<project-state>` be `.devin`. If either binding is absent, do not read or write a path; report the unresolved binding and stop this phase.

Spawn `run_subagent(profile='subagent_general', is_background=true, task='You are the Reflector. Read this run artifacts: <project-state>/sprint-state.md, <project-state>/sprint-DoD.md, <project-state>/sprint-REPORT.md (if present), and the QA/Security/visual-critic verdicts captured this run. Score EVERY check in <sprint-skill-root>/evals.md pass/fail (binary), citing the artifact evidence for each. For each FAIL (and each Expert-QA / visual-critic root-cause finding), write or update an agent-attributed entry in <sprint-skill-root>/lessons/<agent>.md per its README schema — increment seen: and merge if the lesson already exists there, create the file if missing. Role-general lessons go here; project-specific quirks still go to <project-state>/sprint-lessons.md. For each lesson now at seen >= 2 that has no existing pending proposal, draft one proposal file per <sprint-skill-root>/proposals/README.md schema (status: pending) — but ONLY for lessons attributed to a real dev-team-* agent. Lessons from phase-attributed evals (agent: phase-5/6/7) have no agent definition to promote into, so capture them in <sprint-skill-root>/lessons/<phase>.md (e.g. lessons/phase-5.md) as usual but do NOT draft a proposal for them (there is no valid target:). Append exactly one row to <sprint-skill-root>/metrics.md per its schema. You must NOT edit any agents/dev-team-*.md file and must NOT run git. Return: evals_pass/evals_total, how many lesson files you touched, how many proposals you drafted.')` as the **Reflector**:
> You are the Reflector. Read this run's artifacts: `<project-state>/sprint-state.md`, `<project-state>/sprint-DoD.md`, `<project-state>/sprint-REPORT.md` (if present), and the QA/Security/visual-critic verdicts captured this run. Score EVERY check in `<sprint-skill-root>/evals.md` pass/fail (binary), citing the artifact evidence for each. For each FAIL (and each Expert-QA / visual-critic root-cause finding), write or update an agent-attributed entry in `<sprint-skill-root>/lessons/<agent>.md` per its README schema — increment `seen:` and merge if the lesson already exists there, create the file if missing. Role-general lessons go here; project-specific quirks still go to `<project-state>/sprint-lessons.md`. For each lesson now at `seen >= 2` that has no existing pending proposal, draft one proposal file per `<sprint-skill-root>/proposals/README.md`'s schema (`status: pending`) — but ONLY for lessons attributed to a real `dev-team-*` agent. Lessons from phase-attributed evals (`agent: phase-5/6/7`) have no agent definition to promote into, so capture them in `<sprint-skill-root>/lessons/<phase>.md` (e.g. `lessons/phase-5.md`) as usual but do NOT draft a proposal for them (there is no valid `target:`). Append exactly one row to `<sprint-skill-root>/metrics.md` per its schema. You must NOT edit any `agents/dev-team-*.md` file and must NOT run git. Return: evals_pass/evals_total, how many lesson files you touched, how many proposals you drafted.

After the Reflector returns, the **orchestrator** (not the Reflector) commits the capture — see the note in Phase 9. This phase is autonomous-safe because it is append-only and never touches agent brains.

Update `phase: done`.

---

## PHASE 9 — CLEANUP + WAKE REPORT

Clear the prose stop-condition — the sprint is done, so a stop-condition left standing would make the harness refuse to let some later, unrelated turn end.

Rename `.devin/sprint-state.md` → `.devin/sprint-archive-<YYYY-MM-DD-HHMM>.md`. Write `.devin/sprint-REPORT.md` (the wake-up summary): what was built (files/features), deployed URL + target, docs/graph written, `loop_count`, any `expert_qa_escalation`, advisory Performance findings, the final visual-critic verdict with screenshot references, **plus the Phase 8.5 capture summary**: the eval pass count (`evals_pass/evals_total`), how many new pending lessons and new proposals this run produced, and a one-line metrics trend (this run's pass-rate vs the previous row in `metrics.md`). Then compact (the archive plus canon docs carry the durable state).

**Capture commit (orchestrator-only):** after Phase 8.5 returns, the orchestrator runs a single git commit of ONLY the `.devin/skills/devin-sprint/lessons/`, `.devin/skills/devin-sprint/proposals/`, and `.devin/skills/devin-sprint/metrics.md` changes, with a `[capture]` message — never `agents/dev-team-*.md`. The Reflector itself never commits.

---

## PHASE P — PARK (autonomous safe-stop; the "surface to user" replacement)

Reached on: 10 failed QA/Security rounds, `loop_count > 5`, unrecoverable deploy failure, or VISUAL: BLOCKED.

1. **Auto-rollback if the system was mutated.** If migrations/infra changed or a deploy happened and the state is unsafe, spawn `run_subagent(profile='subagent_general', is_background=true, task='Execute .devin/sprint-rollback.md step by step and verify the previous state is restored. Record the rollback outcome.')` to **execute `.devin/sprint-rollback.md`** step by step and verify the previous state is restored. Record the rollback outcome. **For a VPS deploy, this rollback file is the primary recovery path** — Phase 5's pre-deploy guard exists precisely so it's ready here.
2. **Write `.devin/sprint-BLOCKED.md`:** the phase, exactly what failed, the attempt history, the rollback status, and the single most useful next step for the user.
3. **Stop the machine:** set `phase: blocked` in state. Clear the prose stop-condition — this is the case that matters most, because PARK is a deliberate stop, and a stop-condition still set would push the model to keep working past it instead of ending the turn.
4. **End the turn.** Do not spin, do not ask — the user reads BLOCKED.md on wake and re-invokes `/devin-sprint` (or fixes and resumes) themselves.

---

## RESUME BEHAVIOR

If `/devin-sprint` is invoked again after a session died mid-run (token reset, crash, closed terminal): read state; if `phase` is `done`/`blocked`, stop; else skip completed phases and resume from `phase` with the original spec, recreating the 15-minute agent check discipline if it is not already active. Do the same check for the stop-condition: if `goal_set` is missing or `false` in the state file, set it again per Phase 0 step C2 before continuing — a resumed run needs the harness enforcing "don't stop early" just as much as the original run did.

---

## EVOLVE MODE — /devin-sprint evolve (gated apply; run awake)

The human-in-the-loop tier. **Interactive, run-awake only — never run this from inside an autonomous sprint.**

**Path binding (required):** Let `<sprint-skill-root>` be `.devin/skills/devin-sprint`. If the binding cannot be verified, report it and stop without reading or changing proposals.

1. Read all `<sprint-skill-root>/proposals/*.md` with `status: pending`. Also read the phase-attributed pending lesson files (`<sprint-skill-root>/lessons/phase-*.md`) with entries at `seen >= 2` and present those to the user **READ-ONLY** as "skill-level observations (no agent to promote into — consider hand-editing the skill/orchestration yourself)." These are surfaced for awareness only: evolve never auto-applies them and there is nothing to commit for them. If there are neither pending proposals nor phase-level observations: report "nothing to review," show the last few `<sprint-skill-root>/metrics.md` rows as the trend, stop.
2. For each pending proposal, present it to the user for a decision: target agent, eval id, `seen` count, the Evidence section, and the exact "Proposed Standing-lessons addition" line. Collect approve/reject decisions, batching proposals; anything unreviewed stays `pending`. **This human gate is mandatory — never auto-apply.**
3. For each **APPROVED** proposal, spawn `run_subagent(profile='subagent_general', is_background=true, task='Edit the target agents/dev-team-*.md: append the addition under its ## Standing lessons (auto-curated) section (create the section per the format below if absent), preserving frontmatter and writing no BOM. Then set that proposal status to applied.')` to edit the target `agents/dev-team-*.md`: append the addition under its `## Standing lessons (auto-curated)` section (create the section per the format below if absent), preserving frontmatter and writing **no BOM**. Then set that proposal's `status: applied`. For each **REJECTED** proposal: set `status: rejected`.
4. **Curate/decay** (same subagent): cap each agent's `## Standing lessons` at ~10 entries (merge duplicates, drop entries proven wrong), remove promoted entries from the corresponding pending `lessons/<agent>.md`, and cap each pending file. This keeps signal from degrading over time.
5. **Orchestrator-only git:** after the edits land, the orchestrator commits each applied promotion with a message like `[evolve] promote <lesson> -> dev-team-<x> (eval:<id>, seen:<n>)`, plus one commit for the curation pass. Then it re-verifies every edited agent file has no BOM and an intact frontmatter block (this repo's known failure mode).
6. **Optional light trigger check (advisory only, no auto-edit):** note whether the skill `description` still matches how sprints were actually invoked recently; surface a suggestion, don't apply it.
7. Report: what was promoted, what was rejected, curated counts, and the current eval pass-rate baseline.

**Standing lessons section format** (evolve appends this to a target agent file if it lacks the section yet):
```
## Standing lessons (auto-curated)
<!-- Promoted from devin-sprint captures via `/devin-sprint evolve` (human-approved). Durable role guidance. Curated: cap ~10, merge dups, drop proven-wrong. -->
- [<date>] <lesson fix text>  (eval:<id>, seen:<n>)
```

Git/BOM verification is the orchestrator's job; the file edits themselves are the subagent's. Evolve as a whole is gated and awake-only — it never fires inside an autonomous sprint.

---

## NOTES

- **The watchdog report is identical on every run** — the three task lists, the Sprint progress %/ETA, then blockers and decisions (from `BLOCKERS.MD` plus `blocked`/`decision_needed` state-file entries, or 'none open').
- **Fully autonomous, orchestrator-only, with two waits.** The main loop never writes code and never drives a browser itself — the Phase-6 visual gate, including the final pre-merge driver verification, is dispatched to a subagent lane (Part B) against a checklist the orchestrator enumerates up front (Part C owns the verdict) — see BROWSER DRIVER POLICY. The only two human stops are the INTAKE grilling (Phase 1.5c) and the greenfield-only mockup approval (Phase 2.5) — both wait for the founder, neither is a PARK. Hard blocks PARK safely, they don't wait.
- **INTAKE (Phase 1.5) fires only when the run starts from a raw task list with no plan yet** — no `.devin/sprint-plan.md` and no filled `PLAN.MD`. It fans out parallel code recon plus a visual recon lane, grills the founder until every ambiguity is resolved, then has the Architect produce the numbered Definition of Done and the atomic plan in one pass. When INTAKE runs, Phases 2, 2b, and 2.7 are skipped — INTAKE already produced what they would have.
- **Requirement IDs (`R1..Rn`) make the Definition of Done traceable.** Every atom carries a `Satisfies:` line naming the requirement IDs it delivers, and the plan gate now checks coverage as well as shape: it rejects a plan if any requirement has no owning atom, any atom cites a requirement that doesn't exist, or an atom contradicts `DECISIONS.MD`. This catches a plan that looks atomic but quietly ships only part of the feature.
- **Converge (Phase 7.5) runs after the Phase 6 gate passes and before documentation.** It re-checks every requirement ID against the code actually on disk — not the plan's word for it — and any `PARTIAL` or `MISSING` routes back through the Phase 7 loop like any other gate failure.
- **Expert QA = escalation-only.** The Architect runs on `glm-5-2` unconditionally. Every Expert QA call is wrapped in the orchestrator refusal fallback.
- **Security stays on `glm-5-2`** (Security + Expert Security).
- **Visual gate = one dispatched subagent lane (Phase 6 Part B; `browser_preview` for live URL review, `webapp-testing` Playwright for automated sweep; also `accessibility-testing` axe-core + keyboard-only) against a checklist the orchestrator enumerates up front (anti-sampling guard), THEN the orchestrator's own verdict (Phase 6 Part C).** The lane returns a ✓/✗ verdict per enumerated item — an unanswered item counts as a failure. The orchestrator verifies the checklist came back complete, then owns PASS/FAIL. The sprint does NOT merge or advance to the next sprint until every page/tab/panel/modal/button/error/log + tests are verified, per `.devin/sprint-verify.md` (Phase 0.E). On the fallback driver the gate can still PASS and merge, but it is recorded `DONE_WITH_CONCERNS` with the driver/retry count named, and the REPORT gets a banner. Only an authentication failure PARKs this gate — a disconnected browser preview degrades to fallback instead.
- **Deploy defaults to test/staging;** prod only on explicit spec. **Phase 5 branches on `.devin/sprint-deploy.md`'s `platform`** (vercel / vps / other-unknown) — written once per project (Phase 0.D), never guessed fresh each run. VPS deploys additionally require a verified `.devin/sprint-rollback.md` covering that deploy BEFORE the deploy command runs, since a VPS has no separate-preview undo; unknown platform marks the run `unverified-platform`.
- **Security scan depth is conditional, not blanket.** `requesting-code-review` always runs; `semgrep`/`sharp-edges`/`supply-chain-risk-auditor`/`fp-check` only fire when Phase 2b's file-ownership map shows the sprint touching auth, authz/RLS/tenant isolation, personal/sensitive data, payment, file upload, or a dependency change. `fp-check` is mandatory whenever `semgrep` ran — an unfiltered scanner floods the gate and gets ignored.
- **Parallel dispatch = one message, multiple `run_subagent` calls.** Sequential = separate messages. Never batch independent dispatches into separate messages when they could go together — send every independent lane in one message so they run at the same time.
- Security BLOCK and the visual gate are hard stops; neither is bypassable.
- **Every agent return is one of four states — `DONE` / `DONE_WITH_CONCERNS` / `NEEDS_CONTEXT` / `BLOCKED`** (see AGENT RETURN SIGNAL), layered on top of any per-item PASS/FAIL. `NEEDS_CONTEXT` re-spawns without burning an attempt; `DONE_WITH_CONCERNS` advances but logs; `BLOCKED` PARKs; a Security concern above low severity is `BLOCKED`, not a pass.
- **Triage (drift/flake/real-bug) gates Expert QA escalation** at the 5× mark — `selector-drift-recovery`/`test-reliability` reset a misclassified issue's counter instead of burning a premium Expert QA call; the 10-round PARK cap still bounds everything.
- **Accessibility is authored-in and detected.** Frontend authors it via `frontend-design`; the Visual-Critic catches what slips through (`accessibility-testing` on the Visual-Critic lane).
