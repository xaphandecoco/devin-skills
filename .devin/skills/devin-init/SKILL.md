---
name: devin-init
description: "Initialize a new Devin project — creates the project folder and the eight canon docs (PRD.MD, TRD.MD, APP-FLOW.MD, DESIGN-BRIEF.MD, BACKEND-SCHEMA.MD, IMPLEMENTATION-PLAN.MD, DECISIONS.MD, BLOCKERS.MD), verifies the Devin skills, the 16 dev-team agent profiles, and the helper skills, then builds the initial knowledge graph with graphify. Trigger: /devin-init [project-name]."
---

# /devin-init — Initialize a Devin project

Trigger: `/devin-init [project-name]`. If a project name is given, create (or reuse) a subfolder of that name and treat it as the project root; if no name is given, initialize in the current working directory. This skill runs inline in the orchestrator — no subagent needed for these first steps.

## STEP 0 — SELF-UPDATE CHECK (always run first)

Before anything else, verify the Devin skills are current. The Devin skills live at `.devin/skills/` in the project directory (or globally at `%APPDATA%\devin\skills\` on Windows, `~/.local/share/devin/skills/` on macOS/Linux). They are updated by re-running `/devin-setup` — there is no git clone step in this skill.

1. Check that the six Devin skills are present and readable at `.devin/skills/`: `devin-init`, `devin-sprint`, `devin-e2e`, `devin-qa`, `devin-dfss`, `devin-setup` (plus `devin-audit` where installed). Each should have a `SKILL.md` at minimum.
2. Check that the sixteen `dev-team-*.md` agent profiles are present and readable at `.devin/agents/` — `dev-team-adjudicator`, `dev-team-aiml`, `dev-team-architect`, `dev-team-backend`, `dev-team-classifier`, `dev-team-db`, `dev-team-devops`, `dev-team-docs`, `dev-team-frontend`, `dev-team-performance`, `dev-team-qa`, `dev-team-qa-expert`, `dev-team-recon`, `dev-team-researcher`, `dev-team-rollback`, `dev-team-security`.
3. If any skill or profile is missing or unreadable, tell the user to run `/devin-setup` to restore the full set, then continue with whatever is available — a missing skill never blocks the run for the skills that are present.
4. If THIS skill's own `SKILL.md` was recently updated by `/devin-setup`, re-read it and follow the updated instructions from this point on.
5. A failed check (missing skills, no `.devin/` directory) is not fatal — log it in the report at Step 11 and continue with the installed copy.

## Running on an existing project

These steps are non-destructive: init never overwrites canon docs that already exist (it only creates missing ones, and discovery merges rather than replaces). Note, though, that discovery and the `/devin-sprint` mockup are geared toward NEW builds. To extend or test an app that already exists, `/devin-qa` and `/devin-e2e` are the safer entry points — they are built to run against an existing deployed app.

**Migration from the old seven-doc canon.** If the project already has the retired docs (`PLAN.MD`, `DESIGN.MD`, `SPRINT.MD`, `JOURNEY.MD`, `MEMORY.MD`), do not delete them and do not leave the project half-migrated. In Step 6, create whichever of the eight new docs are missing, seeding each from the old content per this mapping — `PLAN.MD` → `PRD.MD` (scope, features, users) + `TRD.MD` (stack, architecture, integrations) + `IMPLEMENTATION-PLAN.MD` (the arc and sprint list); `DESIGN.MD` → `DESIGN-BRIEF.MD`; `JOURNEY.MD` → `APP-FLOW.MD`; `SPRINT.MD` → `IMPLEMENTATION-PLAN.MD` build record; `MEMORY.MD` → dated entries folded into `DECISIONS.MD` / `IMPLEMENTATION-PLAN.MD` notes. New docs come from the old content — never a blind copy that leaves two divergent versions. Then append one dated note to `DECISIONS.MD` recording the migration: which old docs were superseded, which new docs replaced them, and that the old files remain on disk for history. This migration note is written once per project.

## Step 1 — Project folder

If `[project-name]` was given, create the folder if it doesn't already exist and `cd` into it for the rest of this skill. If no name was given, use the current directory as-is.

Detect the OS first and use the matching command.

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "[project-name]" | Out-Null
Set-Location "[project-name]"
```

**macOS / Linux (bash):**
```bash
mkdir -p "[project-name]"
cd "[project-name]"
```

## Step 2 — Verify the Devin skills and agent profiles are installed

The Devin skills and agent profiles are installed at `.devin/skills/` and `.devin/agents/` by `/devin-setup`. This step verifies they are present and readable — it does not clone or copy anything.

1. List the skill directories under `.devin/skills/` and confirm the core Devin skills are present:
   - `devin-init` (this skill)
   - `devin-sprint`
   - `devin-qa`
   - `devin-e2e`
   - `devin-dfss`
   - `devin-setup`
   - `devin-audit` (where installed)

2. For each, verify `SKILL.md` exists and is readable. If any is missing, note it in the report (Step 11) and tell the user to run `/devin-setup` — but continue with the rest of this skill regardless.

3. Verify `_shared/` exists under `.devin/skills/` and contains `model-routing.md` (the model tier table) and `agent-charters.md` (the agent role charters index). These are referenced by Step 7 and by the other Devin skills.

4. Verify `.devin/agents/` exists and contains the sixteen `dev-team-*.md` profiles listed in Step 0. Count them — a partial set means `/devin-setup` needs to re-run; note it and continue.

**Windows (PowerShell):**
```powershell
$skills = @("devin-init","devin-sprint","devin-qa","devin-e2e","devin-dfss","devin-setup","devin-audit")
foreach ($s in $skills) {
  $p = ".\.devin\skills\$s\SKILL.md"
  if (Test-Path $p) { Write-Host "OK: $s" } else { Write-Host "MISSING: $s — run /devin-setup" }
}
$shared = ".\.devin\skills\_shared"
if (-not (Test-Path $shared)) { Write-Host "MISSING: _shared/ — run /devin-setup" }
$profiles = Get-ChildItem ".\.devin\agents\dev-team-*.md" -ErrorAction SilentlyContinue
Write-Host "dev-team profiles: $($profiles.Count) (expected 16)"
```

**macOS / Linux (bash):**
```bash
for s in devin-init devin-sprint devin-qa devin-e2e devin-dfss devin-setup devin-audit; do
  if [ -f ".devin/skills/$s/SKILL.md" ]; then echo "OK: $s"; else echo "MISSING: $s — run /devin-setup"; fi
done
[ -d ".devin/skills/_shared" ] || echo "MISSING: _shared/ — run /devin-setup"
ls .devin/agents/dev-team-*.md 2>/dev/null | wc -l   # expect 16
```

Notes:
- The Devin skills and profiles are markdown, no build step, and are available immediately through the Devin CLI command surface.
- Skills and profiles are updated by re-running `/devin-setup`. This skill does not clone or copy anything from GitHub.
- If the project was created by `/devin-setup`, all skills, `_shared/`, and the sixteen profiles should already be present — this step is a confirmation, not an installation.

## Step 3 — Install + run graphify

```
uv tool install graphifyy
graphify install
```

If `uv` is not installed, tell the user to install it first from https://docs.astral.sh/uv/, skip running the two commands above, and log this as the one manual step the user needs to complete — then continue with the rest of this skill regardless.

Reference: https://github.com/Graphify-Labs/graphify

## Step 4 — Install the companion toolchain

These tools make the Devin skills work better across sessions — context compression and a self-improvement observer. They install per-machine, so skip any that are already present. If one fails, log it and move on to the next — do not halt.

1. **headroom** — context/token compression proxy with Serena code navigation (github.com/headroomlabs-ai/headroom). Install:
```
uv tool install --python 3.13 "headroom-ai[all]"
headroom doctor
```
Requires Python 3.10+ (via uv). Optional: launch Devin through it with `headroom wrap devin` when you want the compression proxy active — this is a launch-time choice, not required per project.

2. **task-observer** — a meta-skill that watches work sessions and logs skill-improvement observations (github.com/rebelytics/one-skill-to-rule-them-all). It is already installed as a user-level skill at `~/.agents/skills/task-observer/` (Windows: `C:\Users\<you>\.agents\skills\task-observer\`) — Devin reads this directory as user-level skills. Verify it is present:
   - Check for `~/.agents/skills/task-observer/SKILL.md`. If missing, clone the repo and copy its `SKILL.md` and `references/` folder into `~/.agents/skills/task-observer/`.

**Windows (PowerShell) — only if task-observer is missing:**
```powershell
$tmp = Join-Path $env:TEMP "task-observer-clone"
Remove-Item -Recurse -Force $tmp -ErrorAction SilentlyContinue
git clone https://github.com/rebelytics/one-skill-to-rule-them-all $tmp
$dest = Join-Path $env:USERPROFILE ".agents\skills\task-observer"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Path (Join-Path $tmp "SKILL.md") -Destination $dest -Force
Copy-Item -Path (Join-Path $tmp "references") -Destination $dest -Recurse -Force
```

**macOS / Linux (bash) — only if task-observer is missing:**
```bash
tmp=$(mktemp -d)
git clone https://github.com/rebelytics/one-skill-to-rule-them-all "$tmp"
dest="$HOME/.agents/skills/task-observer"
mkdir -p "$dest"
cp "$tmp"/SKILL.md "$dest"/
cp -R "$tmp"/references "$dest"/
```

These are a recommended companion stack, not hard requirements — skip whatever is already installed, log whatever fails, and continue with the rest of this skill regardless.

## Step 5 — Verify the helper skills and agent profiles

`/devin-sprint`, `/devin-qa`, and `/devin-e2e` assign helper skills to their lanes (bug reproduction, accessibility testing, semgrep, deploy helpers, and so on). All helper skills are ALREADY installed at `~/.agents/skills/` (user-level; Windows: `C:\Users\<you>\.agents\skills\`) — Devin reads this directory as user-level skills. This step is a verification check, not a fresh install.

Run `devin skills list` to verify the helper skills are present. The expected helper skills (the only valid set — anything else found installed is stale and should be removed by `/devin-setup`) are:

- `_shared` — shared skill helpers
- `accessibility-testing` — a11y testing
- `ai-bug-triage` — AI bug triage
- `ai-research-explore` — AI research exploration
- `api-testing` — API testing
- `ask-questions-if-underspecified` — spec clarification
- `bug-reproduction` — bug reproduction
- `customer-research` — customer research
- `database-testing` — database testing
- `deploy-to-vercel` — Vercel deployment
- `design-taste-frontend` — the ONLY design skill; design taste for marketing/product surfaces
- `devcontainer-setup` — dev container setup
- `diagnosing-bugs` — systematic bug diagnosis
- `fp-check` — false-positive checking
- `gh-cli` — GitHub CLI
- `graphify` — knowledge graph building
- `improve-codebase-architecture` — architecture analysis
- `lean-six-sigma` — Lean Six Sigma methodology (also used as methodology guidance by `/devin-dfss`)
- `modern-python` — modern Python practices
- `ponytail` — engineer helper
- `receiving-code-review` / `requesting-code-review` — code review workflows
- `risk-based-testing` — risk-based testing
- `selector-drift-recovery` — browser selector recovery
- `semgrep` — static analysis
- `sharp-edges` — security edge detection
- `supabase-postgres-best-practices` — Supabase/Postgres patterns
- `supply-chain-risk-auditor` — supply chain risk
- `systematic-debugging` — structured debugging
- `tdd` — test-driven development
- `task-observer` — session observation meta-skill
- `test-environments` — test environment setup
- `test-reliability` — test reliability analysis
- `test-suite-curation` — test suite curation
- `to-spec` — writing specs from rough ideas
- `vercel-cli-with-tokens` — Vercel CLI with tokens
- `vercel-react-best-practices` — React/Vercel patterns
- `webapp-testing` — Playwright browser testing (also the fallback browser driver for `/devin-qa` and `/devin-e2e`)
- `writing-plans` — plan drafting

**Windows (PowerShell):**
```powershell
devin skills list
```

**macOS / Linux (bash):**
```bash
devin skills list
```

If any are missing, note them in the report (Step 11) and tell the user to run `/devin-setup` — missing helper skills do not block init. If stale helper names turn up in `devin skills list` (`to-prd`, `frontend-design`, `ui-ux-pro-max`, `web-design-guidelines`, `caveman`, `motion-framer`, `redesign-existing-projects`, `github-actions-docs`, `impeccable`, `six-sigma-agent`, or anything `trnkey-*`, `source-command-*`, `pinokio`, or `gepeto`), they are dead weight from an older install — `/devin-setup` removes them; flag them in the report.

**Design skill note.** `design-taste-frontend` is the ONLY design skill in the valid set. Wherever older docs or memories mention choosing among several design skills, that choice is already made: everything design-related goes through `design-taste-frontend`.

## Step 6 — Create the eight canon docs

**Never overwrite an existing doc.** Before writing each file, check whether it already exists at the project root; if it does, leave it exactly as-is and skip it. Only create the ones that are missing — on an existing project this preserves any real canon docs already there. If the project carries the retired seven-doc set, apply the migration mapping from "Running on an existing project" above and write the one-time migration note into `DECISIONS.MD`.

Create these eight files at the project root exactly as named (uppercase `.MD`). Each file is a short starter: an `# <NAME>` heading, the purpose line as a blockquote, and a `## TODO` stub — nothing more.

**PRD.MD**
```markdown
# PRD

> Product requirements — features, users, acceptance criteria, scope boundaries.

## TODO
- [ ] Write the product requirements.
```

**TRD.MD**
```markdown
# TRD

> Technical requirements — stack, architecture, integrations, env vars, constraints.

## TODO
- [ ] Write the technical requirements.
```

**APP-FLOW.MD**
```markdown
# APP-FLOW

> Per-role user flows — what each click does, which page comes next, error/empty/loading states.

## TODO
- [ ] Map the first user flow.
```

**DESIGN-BRIEF.MD**
```markdown
# DESIGN-BRIEF

> Design language/system — tokens, type, color, spacing, components, patterns, microcopy tone.

## TODO
- [ ] Define the design system.
```

**BACKEND-SCHEMA.MD**
```markdown
# BACKEND-SCHEMA

> Data model — tables/collections, relationships, role × data-access matrix.

## TODO
- [ ] Sketch the data model.
```

**IMPLEMENTATION-PLAN.MD**
```markdown
# IMPLEMENTATION-PLAN

> The atomic sprint plan, build record, and session notes. The arc plus running history.

## TODO
- [ ] Write the sprint plan (filled by /devin-init Step 9).
```

**DECISIONS.MD**
```markdown
# DECISIONS

> Every decision made on the project, dated, with rationale. Supersessions annotated inline, never deleted.

## TODO
- [ ] Log the first decision.
```

**BLOCKERS.MD**
```markdown
# BLOCKERS

> Open blockers and decisions needed to proceed. Written by autonomous loops; cleared by the founder.

## TODO
- [ ] No blockers yet.
```

## Step 7 — Discovery & grilling (fill the canon docs)

Step 6 created the eight canon docs as empty stubs. This step is the front half of the product lifecycle — the delivery process's Phase 1, Discovery — and it FILLS seven of those stubs (PRD.MD, TRD.MD, APP-FLOW.MD, DESIGN-BRIEF.MD, BACKEND-SCHEMA.MD, DECISIONS.MD, BLOCKERS.MD) by turning a stakeholder meeting into decided, documented direction, then running an AI grilling loop until every question is exhausted. `IMPLEMENTATION-PLAN.MD` stays a stub until Step 9 writes the atomic sprint plan into it. Init does not finish until this step is done. Run it inline as the orchestrator, delegating research and writing to background subagents via `run_subagent(..., is_background=true)` — dispatch by profile name per `_shared/model-routing.md` (never paste a model ID into a brief as a parameter; state the intended tier as fallback guidance). (BLOCKERS.MD is filled only with real blockers — it is not a discovery output doc.)

### 7a. Open the conversation — ask what the project is about

YOU open the grilling, not a document. Ask the user directly, in plain words: "What is this project about?" Accept whatever comes back — a one-liner, a vague idea, a full brief — and ask natural follow-ups to get the rough shape (what it is, who it's for, why now). This answer seeds the grilling in 7c. Never skip this step, even when a transcript exists — the user's own framing comes first.

### 7b. Ask for a meeting / transcript (never fetch automatically)

Ask the user whether there was a kickoff or discovery meeting and whether they can share it — a Fathom link, a pasted transcript, or notes. Do NOT search Fathom or pull meetings automatically; only touch Fathom tools after the user hands over a specific link or names a specific meeting. If there is no meeting or nothing to share, that's fine — the grilling simply continues live as a Q&A. Save whatever was gathered (transcript or the live notes) to `.devin/discovery/transcript.md`.

### 7c. Grill until exhausted

**Use the canonical grilling script:** `references/discovery-questions.md` (in this skill folder) — 19 sections, ~90 questions with follow-up probes and a "why we ask" note on each, covering web/SaaS, internal tools, marketing/e-commerce, mobile, and AI products, plus commercial and legal/compliance. Work through the sections that apply to this project type; skip the ones that don't.

Using the user's answers from 7a plus any transcript from 7b as the base, run an exhaustive grilling session. Cover at minimum:
- What problem are we solving
- Who uses it (each role)
- What each role can do
- What data is collected
- What reports are needed
- What automations are needed
- What integrations are needed
- What defines success
- Non-functional needs: scale, security, compliance, budget
- Persuasion mechanics: does the product intentionally use urgency, scarcity, or streak mechanics? If yes, they must be truthful (real counts, real deadlines) — record it in `DECISIONS.MD`; the visual gate audits for deceptive variants

**Backend capability checklist.** Before discovery closes, each of these must have a decision in `DECISIONS.MD` or an explicit "not needed": auth mechanism · caching layer (or "none") · file/media storage · email/SMS delivery · background/long-running jobs (inline vs scheduled vs queued). These surfacing mid-sprint become `BLOCKERS.MD` stalls — decide them here.

Challenge vague or hand-wavy answers with follow-ups. Keep going until there are NO open questions left — that is the exhaustion bar. Anything genuinely undecidable (needs a credential, an external decision, a human judgment call) goes to `BLOCKERS.MD`; everything else becomes a recorded decision.

### 7d. Research the stack / APIs

For every technology, framework, third-party API, or integration named, research it (web search plus the relevant best-practices skills — e.g. `supabase-postgres-best-practices`, `vercel-react-best-practices`) for feasibility, rate limits, auth model, pricing tier, and known gotchas. Decisions must be grounded in this research, not assumed. Delegate parallel research lanes to background subagents via `run_subagent(profile='dev-team-researcher', is_background=true)` — the researcher profile is the utility-tier research lane (`swe-2-flash-medium`); where a lane is purely read-only recon with no role charter needed, `profile='subagent_explore'` is the fallback. Send all research subagents in a single message so they run at the same time.

### 7e. Design system + branding

Delegate this step to a background subagent carrying `design-taste-frontend` — the ONLY design skill in the valid set; there is no skill choice to make here anymore. Dispatch via `run_subagent(profile='subagent_general', is_background=true)` (ad-hoc lane — no `dev-team-*` profile owns design briefs), intended tier `swe-2-flash-high` per `_shared/model-routing.md`. The subagent's job: if the user supplied a design system or brand, use it; if they did NOT, choose the best-fit open design system from https://github.com/topics/design-system for this product type and record why it was chosen. Write `DESIGN-BRIEF.MD` with: the chosen design system, design tokens, type scale, color, spacing, the component set, and branding (name, logo direction, voice) where known.

**Microcopy & tone.** DESIGN-BRIEF.MD also carries a short copy section: voice/tone rules, error-message style, empty-state copy, button-label conventions. Frontend lanes and every critique check UI copy against it.

**Interface-state matrix (conditional).** For each screen the project config declares as core, declare its empty / loading / error / disabled states in DESIGN-BRIEF.MD; skip for pure-static pages.

**Breakpoints & iconography as tokens (conditional).** Only when the project is responsive-heavy or icon-driven, record the named breakpoint list and the icon set, sizes, and naming as tokens; otherwise Tailwind defaults stand.

**What this step is actually deciding.** DESIGN-BRIEF.MD as written here is the design language in words — the system, tokens, type scale, color, spacing, component set, and brand voice — not a picture of any single screen. Sprint 0 (specified at Step 9, executed by `/devin-sprint` Phase 2.5) later takes this written language and renders it as three genuinely different visual directions (static design canvases covering every screen in APP-FLOW.MD), then asks the founder to pick one; DESIGN-BRIEF.MD is updated afterward to match whichever direction actually won. So 7e should nail down the real constraints — the words a designer would need to work from — without over-specifying a single visual treatment. There is deliberately still a visual choice left for the founder to make downstream.

### 7f. Fill the canon docs

Write real content into the stubs (delegate the writing to background subagents — `run_subagent(profile='subagent_general', is_background=true)`, intended tier `swe-2-flash-high` per `_shared/model-routing.md`; judgment-heavy synthesis may go to `dev-team-architect` on `swe-2-1-high` where the call is genuinely architectural):
- **DECISIONS.MD** — every decision from grilling + research, dated, with rationale; supersessions annotated inline, never deleted. If grilling (7c) decided the project wants centralized error tracking, record the decision here with the resolved settings: `glitchtip_url` (default the TrnKey instance, `https://glitchtip.trnkeyai.com`, unless the founder named another), `glitchtip_project` (this app's GlitchTip project name/id, or the DSN env var name it will be read from — e.g. `SENTRY_DSN`/`GLITCHTIP_DSN`), and `glitchtip_token_env` (the env var name holding the API token, e.g. `GLITCHTIP_TOKEN` — never the token value itself). New apps/services should be wired with the standard Sentry SDK for their stack (`@sentry/nextjs`, `@sentry/node`, `@sentry/react`, `sentry-sdk`, etc.) pointed at the GlitchTip DSN. If the founder opted out, record that instead so downstream sprints don't ask again.
- **APP-FLOW.MD** — per-role, step-by-step user flows for each real task (the delivery process's user-flow planning). Per flow: when the founder names a measurable outcome for it, declare one HEART-style signal + target (feeds the DFSS CTQ list); for form-heavy flows, when the app has returning-user data to prefill from, include the "form arrives pre-filled with sensible defaults" moment.
- **DESIGN-BRIEF.MD** — the design system + branding from 7e.
- **PRD.MD** — product requirements: the problem, each user role and what they can do, features in/out of scope, acceptance criteria per feature, and what defines success.
- **TRD.MD** — technical requirements: the chosen stack, architecture summary, every integration named in 7d with its researched constraints, env vars, and non-functional constraints.
- **BACKEND-SCHEMA.MD** — the initial data model: entities/tables implied by "what data is collected" in 7c, their relationships, and the role × data-access matrix.
- If a doc already has real content (an existing project whose docs Step 6 preserved), MERGE into it — append new decisions/flows and annotate changes rather than deleting or rewriting, exactly as the DECISIONS supersession rule requires. The exhaustion gate then means "no gaps remain," not "rewritten from scratch."

### 7g. Feature map

Before init hands off, generate `.devin/feature-map.md` — a compressed markdown index of the product: every feature, per-role where relevant, and how a user reaches it (entry point -> flow). Lanes read this map instead of grep-ing raw code during sprints: a raw grep drags tech debt and bad patterns into the context window, while the map is precomputed high-signal context. It is written from the now-complete canon docs (`APP-FLOW.MD`, `PRD.MD`, `BACKEND-SCHEMA.MD`) plus the discovery transcript — delegate the writing to a background subagent the same way 7f does.

**Verify-mode check.** At the exhaustion gate (7h) and again whenever the map is relied on, confirm it exists and covers the canon flows — every flow in `APP-FLOW.MD` has an entry, and no flow is described that the canon docs don't support.

**Refresh hook.** The map goes stale the moment a sprint ships a new flow. It must be regenerated at sprint close — the sprint-close docs lane owns this refresh — so downstream sprints always read a current map rather than a discovery-time snapshot.

### 7h. Exhaustion gate (end of discovery)

Do not finish discovery until ALL are true:
- Every grilling question is answered or logged to `BLOCKERS.MD`.
- `DECISIONS.MD`, `APP-FLOW.MD`, `DESIGN-BRIEF.MD`, `PRD.MD`, `TRD.MD`, and `BACKEND-SCHEMA.MD` contain real content — no `## TODO` stubs left in those six. (`IMPLEMENTATION-PLAN.MD` is exempt here — Step 9 fills it.)
- `.devin/feature-map.md` exists and covers the canon flows in `APP-FLOW.MD` (7g).

This is the end of discovery, not the end of init — Step 8 follows, running the DFSS analysis on these now-completed canon docs to produce the CTQ list. Step 9 then builds the atomic sprint plan into `IMPLEMENTATION-PLAN.MD` to satisfy that list, and its Verify gate at the end checks the finished plan for DFSS conformance; a failed check can send the process back to this grilling (7c) and then back into Step 9's drafting to replan before init moves on. Init doesn't finish until Step 9's Verify gate also completes. The next command after init is `/devin-sprint`, which — on a greenfield project — first presents three visual directions built from DESIGN-BRIEF.MD (Sprint 0 in the atomic plan Step 9 writes) for the founder to choose from, and only then builds the approved mockup and runs the sprints.

## Step 8 — DFSS analysis (Voice of the Customer to CTQs)

Step 7 filled the canon docs. This step turns them into the list of Critical to Quality (CTQ) characteristics the sprint plan at Step 9 has to satisfy, using a Design for Six Sigma (DMADV) analysis. It runs here, before any plan exists, because that is how DMADV is supposed to run: the CTQs exist before the design does, and the customer's requirements drive the plan instead of judging it after the fact.

Invoke `/devin-dfss` in **analysis mode** against the completed canon docs from Step 7 — `DECISIONS.MD`, `APP-FLOW.MD`, `DESIGN-BRIEF.MD`, `PRD.MD`, `TRD.MD`, and `BACKEND-SCHEMA.MD`. There is no sprint plan yet at this point, and none is needed for this step.

This step runs the Define, Measure, Analyze, and Design phases of DMADV — gathering the customer's voice, classifying needs with the Kano model, building the House of Quality, running a pairwise comparison, working through TRIZ, running a Pugh matrix, a preliminary FMEA, and a Monte Carlo capability estimate — and produces the **CTQ list**. That list is the deliverable this step exists for; sprint planning at Step 9 then builds to satisfy it.

**The analysis runs once.** Re-summoning a hundred persona agents on every later round would cost enormously and tell you nothing new, because the customer's needs don't change round to round — only whether the plan satisfies them. Only the cheap conformance check at the tail of Step 9 re-runs on later rounds; this analysis does not run again.

**Honesty requirement.** Real customer material — including the kickoff meeting or transcript collected at Step 7b — always outranks model-generated personas when the two disagree. Every customer need is tagged with its source (real vs. persona), and any sigma level reported here is modelled, not validated.

**Artifacts.** Working files live under `.devin/dfss/`. The CTQ list is appended to `DECISIONS.MD`, dated, with rationale. No new canon doc is created — the project canon stays at eight.

## Step 9 — Atomic sprint plan

Step 8 produced the CTQ list. This step turns the canon docs into a complete, atomic-level sprint plan spanning every sprint the project needs, from Sprint 0 to the last, before init hands off to `/devin-sprint`. **The plan is built to satisfy the CTQ list Step 8 produced** — customer requirements drive the plan, not the other way around.

**Shape of the work.** The orchestrator owns this step and does NOT write the plan itself: it spawns background subagents to draft the plan, then critiques what comes back, and loops until the plan passes. Dispatch by profile name per `_shared/model-routing.md` — never paste a model ID into a brief as a parameter. Drafting subagents are ad-hoc lanes: `run_subagent(profile='subagent_general', is_background=true)`, intended tier `swe-2-flash-high` (engineering — real drafting work); where a drafting piece is genuinely a judgment call (architecture-level sequencing), `profile='dev-team-architect'` on `swe-2-1-high` is the escalation. The critique pass carries `ask-questions-if-underspecified` as its helper skill. Run the drafting subagents in parallel — one per sprint or per area, as many at once as there are independent pieces — following the parallelism doctrine. See `_shared/agent-charters.md` for the agent role charters and `_shared/model-routing.md` for the model tier table.

**Stop condition (prose, not a tool call):** the step is complete when a full atomic sprint plan exists covering every sprint from Sprint 0 to the last, AND the critique pass finds nothing left to fix. State this condition in each drafting brief and track it in the run state; record it as met when the step completes.

### 9a. What "atomic" means here

Reuse the same bar `/devin-sprint` already applies to its own atomic plan, don't reinvent it: break the work into the smallest independently-shippable atoms. Every screen, component, endpoint, table, and integration is its own atom, carrying:
- acceptance criteria
- the exact files it owns, disjoint from every other atom
- its dependencies
- an explicit `Satisfies:` line naming the requirement IDs it delivers
- its place in the dependency order (schema/DB atoms first, then whatever depends on them — everything else builds together, not staged frontend-then-backend)

### 9b. The critique loop

The orchestrator checks every draft against the atomic bar above and sends anything failing back to be redrafted. At minimum it checks:
- every atom has acceptance criteria
- no two atoms claim the same file
- every requirement in `PRD.MD`, `APP-FLOW.MD`, and `TRD.MD` is claimed by some atom's `Satisfies:` line — a requirement no atom owns will simply never get built
- every CTQ from Step 8 is claimed by some atom — a CTQ no atom owns will simply never get built either
- dependencies are real and correctly ordered
- schema/DB atoms are ordered first, ahead of whatever depends on them

Loop until the critique pass comes back clean. Retrieve drafting subagent results via `read_subagent(agent_id=<id>)` as they complete.

### 9c. Sprint 0 (fixed) — the frontend mockup sprint

Sprint 0's spec must say:
- It builds a mockup of every page/flow in `APP-FLOW.MD`, using the `design-taste-frontend` skill — the only design skill in the valid set. Visual review uses `browser_preview` or the `webapp-testing` skill (Playwright) for live-site critique.
- Three genuinely distinct visual directions are produced — different typography, color, density, and personality, not three tints of one idea — each covering the complete page set, each published as its own canvas with a name and a one-line rationale.
- The founder picks one. No auto-picking. The chosen direction then becomes the visual contract for the 1:1 navigable code mockup, which holds its own approval gate.
- Multi-screen apps may add a component-catalog route to the mockup scope so the design system stays inspectable; single-screen apps skip it.
- **Init does NOT execute Sprint 0.** Init writes the spec; `/devin-sprint` Phase 2.5 runs it, because that is where the preview-deploy, visual-gate, and approval-gate machinery already lives. Init stays a planning command that produces documents, not screens.

### 9d. Sprint 1 (fixed) — the provisioning sprint

Sprint 1's spec must say:
- It covers every account, API, third-party service, credential, and environment variable the project needs, targeting whichever platform `DECISIONS.MD` actually chose (local, Vercel, a VPS, or otherwise). For each one: what it is, where its value belongs, and how to verify it works.
- **It is specification only. Nothing is provisioned during init.** Anything that needs a signup, a payment method, or a credential goes to `BLOCKERS.MD` as an entry for the founder to clear — agents never create paid accounts and never type credentials, the same rule the Devin skills already apply to the visual gate.
- Name the skills that apply, so the sprint spec can reference them: `deploy-to-vercel` and `vercel-cli-with-tokens` for Vercel targets, `gh-cli` for the repository and CI secrets, `supabase-postgres-best-practices` for a Supabase database, `devcontainer-setup` and `test-environments` for the local environment, and `sharp-edges` plus `supply-chain-risk-auditor` to check the resulting configuration. A VPS, DNS, or domain target can be provisioned through the connected Hostinger MCP tools instead of by shell.
- If `DECISIONS.MD` records a GlitchTip decision (Step 7f), this sprint's spec must also cover: creating the app's GlitchTip project (or confirming it exists), setting the DSN env var named in `DECISIONS.MD` (`SENTRY_DSN`/`GLITCHTIP_DSN`), adding the matching Sentry SDK dependency for the app's stack, and setting `GLITCHTIP_TOKEN` if the project will query the GlitchTip API later. Same rule as everything else in this sprint — specification only, nothing provisioned during init.

### 9e. Sprint 2 onward

Everything else: atomic, in dependency order (schema/DB atoms first, then whatever depends on them), per 9a.

### 9f. Where the plan is written

`IMPLEMENTATION-PLAN.MD` gets the full atomic plan — it IS the sprint plan now, not a summary of one — plus the build record and session notes it accumulates as sprints run. `.devin/sprint-plan.md` (the state-file copy `_shared/model-routing.md` defines) gets the same atomic plan because `/devin-sprint` looks for it there and only writes its own plan if one is not already present. `PRD.MD` gains the MVP-vs-future feature prioritization so scope order is visible next to the requirements it orders. `IMPLEMENTATION-PLAN.MD` was created as an empty stub back at Step 6 — this is the step that fills it.

### 9g. DFSS Verify gate

Once the plan above passes its own critique loop, invoke `/devin-dfss` in **verify mode**: the final FMEA plus the conformance check against the CTQ list Step 8 produced.

**The pass bar** (unchanged): every CTQ is claimed by some sprint atom carrying an acceptance criterion that actually tests it, and no Must-be customer need is left unmet. The sigma level is reported alongside this as a measure of quality, never as the gate itself — a low sigma level does not by itself fail the check.

**On failure, it loops.** Send the specific gaps back to the founder as new questions for Step 7c's grilling, then back into Step 9's drafting to replan around the answers, then re-run ONLY the conformance check — never the Step 8 analysis again. This is an authorized human stop, the same kind as Step 7c's grilling itself, so treat it that way: stop and wait for the founder's answers rather than guessing them.

**Hard cap: five rounds.** If the plan still fails conformance after five rounds, write the outstanding gaps to `BLOCKERS.MD` and stop looping. **Init still completes — it does not park.** A plan exists and only the conformance gap is outstanding, and the project's own doctrine reserves a hard stop for when every path is blocked, not for one unresolved item — so init hands off with the gap logged rather than stalling.

**Artifacts.** The verdict is appended to `DECISIONS.MD`. Any gaps go to `BLOCKERS.MD`.

## Step 10 — Build the initial knowledge graph

At the project root, run:
```
/graphify .
```
This produces `graph.html`, `GRAPH_REPORT.md`, and `graph.json` in the project root. Because Step 7 already filled the canon docs and the discovery transcript, graphify now ingests the completed decision docs — not empty stubs.

## Step 11 — Report

Print a summary of what was done:
- Project folder created (or reused) at `<path>`
- Devin skills verified at `.devin/skills/`: devin-init, devin-sprint, devin-qa, devin-e2e, devin-dfss, devin-setup (+ devin-audit where installed)
- `_shared/` verified: model-routing.md, agent-charters.md
- Agent profiles verified at `.devin/agents/`: 16 `dev-team-*.md` files (count reported; missing ones flagged for `/devin-setup`)
- graphify installed and run (or flagged as the one manual step if `uv` was missing)
- Companion toolchain: headroom (installed or already present); task-observer (verified at `~/.agents/skills/task-observer/`)
- Helper skills verified at `~/.agents/skills/` via `devin skills list` (the valid set listed in Step 5; missing or stale ones noted)
- Eight canon docs created: PRD.MD, TRD.MD, APP-FLOW.MD, DESIGN-BRIEF.MD, BACKEND-SCHEMA.MD, IMPLEMENTATION-PLAN.MD, DECISIONS.MD, BLOCKERS.MD — or, on a migrated project, which new docs were seeded from the old seven and the migration note written to DECISIONS.MD
- Discovery transcript captured (user-provided or live Q&A)
- Grilling exhausted — canon docs filled
- Feature map built: `.devin/feature-map.md` (refreshed at sprint close when flows ship)
- Design system chosen: `<name>`
- Knowledge graph built: graph.html, GRAPH_REPORT.md, graph.json

Then list next steps for the user:
- `/devin-sprint` — builds the 1:1 mockup (approval gate), then runs the atomic sprints.
- `/devin-qa` — run the deep-sweep QA loop
- `/devin-e2e` — run persona journey tests
- `/devin-audit` — run a UI/UX, performance, or invariant audit at any stage
- `/graphify "question"` — query the graph
