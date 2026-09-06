---
name: devin-init
description: "Initialize a new Devin project — creates the project folder and the seven canon docs (PLAN.MD, DECISIONS.MD, DESIGN.MD, SPRINT.MD, BLOCKERS.MD, JOURNEY.MD, MEMORY.MD), installs the Devin skills (devin-sprint, devin-qa, devin-e2e, devin-dfss) plus graphify, then builds the initial knowledge graph with graphify. Trigger: /devin-init [project-name]."
---

# /devin-init — Initialize a Devin project

Trigger: `/devin-init [project-name]`. If a project name is given, create (or reuse) a subfolder of that name and treat it as the project root; if no name is given, initialize in the current working directory. This skill runs inline in the orchestrator — no subagent needed for these first steps.

## STEP 0 — SELF-UPDATE CHECK (always run first)

Before anything else, verify the Devin skills are current. The Devin skills live at `.devin/skills/` in the project directory (or globally at `%APPDATA%\devin\skills\` on Windows, `~/.local/share/devin/skills/` on macOS/Linux). They are updated by re-running `/devin-setup` — there is no git clone step in this skill.

1. Check that the six Devin skills are present and readable at `.devin/skills/`: `devin-init`, `devin-sprint`, `devin-e2e`, `devin-qa`, `devin-dfss`, `devin-setup`. Each should have a `SKILL.md` at minimum.
2. If any skill is missing or its `SKILL.md` is unreadable, tell the user to run `/devin-setup` to restore the full set, then continue with whatever is available — a missing skill never blocks the run for the skills that are present.
3. If THIS skill's own `SKILL.md` was recently updated by `/devin-setup`, re-read it and follow the updated instructions from this point on.
4. A failed check (missing skills, no `.devin/` directory) is not fatal — log it in the report at Step 11 and continue with the installed copy.

## Running on an existing project

These steps are non-destructive: init never overwrites canon docs that already exist (it only creates missing ones, and discovery merges rather than replaces). Note, though, that discovery and the `/devin-sprint` mockup are geared toward NEW builds. To extend or test an app that already exists, `/devin-qa` and `/devin-e2e` are the safer entry points — they are built to run against an existing deployed app.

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

## Step 2 — Verify the Devin skills are installed

The Devin skills are installed at `.devin/skills/` by `/devin-setup`. This step verifies they are present and readable — it does not clone or copy anything.

1. List the skill directories under `.devin/skills/` and confirm the six Devin skills are present:
   - `devin-init` (this skill)
   - `devin-sprint`
   - `devin-qa`
   - `devin-e2e`
   - `devin-dfss`
   - `devin-setup`

2. For each, verify `SKILL.md` exists and is readable. If any is missing, note it in the report (Step 11) and tell the user to run `/devin-setup` — but continue with the rest of this skill regardless.

3. Verify the `_shared/` directory exists under `.devin/skills/` and contains `model-routing.md` (the model tier table) and `agent-charters.md` (the agent role charters). These are referenced by Step 9 and by the other Devin skills.

**Windows (PowerShell):**
```powershell
$skills = @("devin-init","devin-sprint","devin-qa","devin-e2e","devin-dfss","devin-setup")
foreach ($s in $skills) {
  $p = ".\.devin\skills\$s\SKILL.md"
  if (Test-Path $p) { Write-Host "OK: $s" } else { Write-Host "MISSING: $s — run /devin-setup" }
}
$shared = ".\.devin\skills\_shared"
if (-not (Test-Path $shared)) { Write-Host "MISSING: _shared/ — run /devin-setup" }
```

**macOS / Linux (bash):**
```bash
for s in devin-init devin-sprint devin-qa devin-e2e devin-dfss devin-setup; do
  if [ -f ".devin/skills/$s/SKILL.md" ]; then echo "OK: $s"; else echo "MISSING: $s — run /devin-setup"; fi
done
[ -d ".devin/skills/_shared" ] || echo "MISSING: _shared/ — run /devin-setup"
```

Notes:
- The six Devin skills are markdown, no build step, and are available immediately through the Devin CLI command surface.
- Skills are updated by re-running `/devin-setup`. This skill does not clone or copy anything from GitHub.
- If the project was created by `/devin-setup`, all six skills and `_shared/` should already be present — this step is a confirmation, not an installation.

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

2. **task-observer** — a meta-skill that watches work sessions and logs skill-improvement observations (github.com/rebelytics/one-skill-to-rule-them-all). It is already installed as a user-level skill at `~/.agents/skills/task-observer/` — Devin reads this directory as user-level skills. Verify it is present:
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

## Step 5 — Verify the dependency skills

`/devin-sprint`, `/devin-qa`, and `/devin-e2e` each assign helper skills to their agents (bug reproduction, accessibility testing, semgrep, deploy helpers, and so on). All 22+ helper skills are ALREADY installed at `~/.agents/skills/` — Devin reads this directory as user-level skills. This step is a verification check, not a fresh install.

Run `devin skills list` to verify the helper skills are present. The expected skills include:

- `to-prd` — writing specs from rough ideas
- `improve-codebase-architecture` — architecture analysis
- `diagnosing-bugs` — systematic bug diagnosis
- `tdd` — test-driven development
- `systematic-debugging` — structured debugging
- `requesting-code-review` / `receiving-code-review` — code review workflows
- `writing-plans` — plan drafting
- `webapp-testing` — Playwright browser testing (also the fallback browser driver for `/devin-qa` and `/devin-e2e`)
- `vercel-react-best-practices` — React/Vercel patterns
- `supabase-postgres-best-practices` — Supabase/Postgres patterns
- `ai-research-explore` — AI research exploration
- `customer-research` — customer research
- `graphify` — knowledge graph building
- `bug-reproduction` — bug reproduction
- `accessibility-testing` — a11y testing
- `selector-drift-recovery` — browser selector recovery
- `test-reliability` — test reliability analysis
- `ai-bug-triage` — AI bug triage
- `api-testing` — API testing
- `test-suite-curation` — test suite curation
- `database-testing` — database testing
- `risk-based-testing` — risk-based testing
- `deploy-to-vercel` — Vercel deployment
- `vercel-cli-with-tokens` — Vercel CLI with tokens
- `semgrep` — static analysis
- `sharp-edges` — security edge detection
- `supply-chain-risk-auditor` — supply chain risk
- `fp-check` — false-positive checking
- `caveman` — engineer helper
- `ponytail` — engineer helper
- `frontend-design` — frontend design
- `web-design-guidelines` — web design guidelines
- `ui-ux-pro-max` — UI/UX reference
- `design-taste-frontend` — design taste for marketing surfaces
- `redesign-existing-projects` — redesign
- `motion-framer` — motion/framer

**Windows (PowerShell):**
```powershell
devin skills list
```

**macOS / Linux (bash):**
```bash
devin skills list
```

If any are missing, note them in the report (Step 11). Missing helper skills do not block init — `/devin-sprint` self-installs them on first run if needed. The six design skills — `frontend-design`, `web-design-guidelines`, `ui-ux-pro-max`, `design-taste-frontend`, `redesign-existing-projects`, `motion-framer` — are shared by this skill and `/devin-sprint`: init's Step 7e uses `ui-ux-pro-max`, `frontend-design`, and `design-taste-frontend` for the initial design system and branding, while `/devin-sprint` draws on the full six as needed for the mockup and later sprints.

## Step 6 — Create the seven canon docs

**Never overwrite an existing doc.** Before writing each file, check whether it already exists at the project root; if it does, leave it exactly as-is and skip it. Only create the ones that are missing — on an existing project this preserves any real PLAN/DECISIONS/DESIGN/JOURNEY/MEMORY already there.

Create these seven files at the project root exactly as named (uppercase `.MD`). Each file is a short starter: an `# <NAME>` heading, the purpose line as a blockquote, and a `## TODO` stub — nothing more (MEMORY.MD uses a `## LOG` stub instead, since it is append-only rather than a TODO list).

**PLAN.MD**
```markdown
# PLAN

> The complete plan, start of project to end. The arc.

## TODO
- [ ] Write the plan.
```

**DECISIONS.MD**
```markdown
# DECISIONS

> Every decision made on the project, dated, with rationale. Supersessions annotated inline, never deleted.

## TODO
- [ ] Log the first decision.
```

**DESIGN.MD**
```markdown
# DESIGN

> The design language/system — frontend: tokens, type, color, spacing, components, patterns.

## TODO
- [ ] Define the design system.
```

**SPRINT.MD**
```markdown
# SPRINT

> Record of all sprints/iterations: what was built, what shipped, what regressed.

## TODO
- [ ] Log the first sprint.
```

**BLOCKERS.MD**
```markdown
# BLOCKERS

> Open blockers and decisions needed to proceed. Written by autonomous loops; cleared by the founder.

## TODO
- [ ] No blockers yet.
```

**JOURNEY.MD**
```markdown
# JOURNEY

> Step-by-step user journeys, per role — each real task a user performs.

## TODO
- [ ] Map the first user journey.
```

**MEMORY.MD**
```markdown
# MEMORY

> Running log of cross-session context and conversation memory — what was discussed, decided informally, or otherwise worth remembering across sessions. Append-only: add a new dated entry, never delete or rewrite history.

## LOG
- No entries yet.
```

## Step 7 — Discovery & grilling (fill the decision docs)

Step 6 created the seven canon docs as empty stubs. This step is the front half of the product lifecycle — the delivery process's Phase 1, Discovery — and it FILLS four of those stubs (DECISIONS.MD, JOURNEY.MD, DESIGN.MD, PLAN.MD) by turning a stakeholder meeting into decided, documented direction, then running an AI grilling loop until every question is exhausted. Init does not finish until this step is done. Run it inline as the orchestrator, delegating research and writing to background subagents via `run_subagent(profile='subagent_general', is_background=true)` — model guidance: swe-1-7-medium (SWE-1.7 Medium, free). (MEMORY.MD is not filled by discovery — it stays an empty log until sessions start appending to it.)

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

For every technology, framework, third-party API, or integration named, research it (web search plus the relevant best-practices skills — e.g. `supabase-postgres-best-practices`, `vercel-react-best-practices`) for feasibility, rate limits, auth model, pricing tier, and known gotchas. Decisions must be grounded in this research, not assumed. Delegate parallel research to background subagents when several stacks need checking — dispatch via `run_subagent(profile='subagent_explore', is_background=true)`, model guidance: swe-1-7-medium (SWE-1.7 Medium, free). Send all research subagents in a single message so they run at the same time.

### 7e. Design system + branding

Delegate this step to a background subagent carrying three skills: `ui-ux-pro-max`, `frontend-design`, and `design-taste-frontend` (all three — this is an explicit decision by the project owner, not a pick-one). Dispatch via `run_subagent(profile='subagent_general', is_background=true)`, model guidance: swe-1-7-medium (SWE-1.7 Medium, free). The subagent's job: if the user supplied a design system or brand, use it; if they did NOT, choose the best-fit open design system from https://github.com/topics/design-system for this product type and record why it was chosen. Write `DESIGN.MD` with: the chosen design system, design tokens, type scale, color, spacing, the component set, and branding (name, logo direction, voice) where known.

**Microcopy & tone.** DESIGN.MD also carries a short copy section: voice/tone rules, error-message style, empty-state copy, button-label conventions. Frontend lanes and every critique check UI copy against it.

**Interface-state matrix (conditional).** For each screen the project config declares as core, declare its empty / loading / error / disabled states in DESIGN.MD; skip for pure-static pages.

**Breakpoints & iconography as tokens (conditional).** Only when the project is responsive-heavy or icon-driven, record the named breakpoint list and the icon set, sizes, and naming as tokens; otherwise Tailwind defaults stand.

**Tie-break rule (sub-block of 7e).** Three opinionated design skills on one agent will disagree with each other, so settle conflicts in this order:
- Anything already decided in the project's own `DECISIONS.MD`, or already written into an existing `DESIGN.MD`, outranks all three skills — established ground truth always wins first.
- For questions with a concrete correct answer — palette values, type scale, spacing steps, contrast ratios, product-type conventions, which chart type fits which data — follow `ui-ux-pro-max`. It's a reference database, not an opinion, so it settles anything with a factual answer.
- For overall aesthetic direction and visual identity — the feel and personality of the product — follow `frontend-design`.
- `design-taste-frontend` applies only to marketing, landing, portfolio, and editorial surfaces — that is its own stated scope — and it must never override the other two on dashboards, data tables, or multi-step product UI.
- Never average the three into a compromise. Pick one per the order above for each call, and state in `DESIGN.MD` which skill the call came from.

**What this step is actually deciding.** DESIGN.MD as written here is the design language in words — the system, tokens, type scale, color, spacing, component set, and brand voice — not a picture of any single screen. Sprint 0 (specified at Step 9, executed by `/devin-sprint` Phase 2.5) later takes this written language and renders it as three genuinely different visual directions (static design canvases covering every screen in JOURNEY.MD), then asks the founder to pick one; DESIGN.MD is updated afterward to match whichever direction actually won. So 7e should nail down the real constraints — the words a designer would need to work from — without over-specifying a single visual treatment. There is deliberately still a visual choice left for the founder to make downstream.

### 7f. Fill the decision docs

Write real content into the four stubs (delegate the writing to background subagents — `run_subagent(profile='subagent_general', is_background=true)`, model guidance: swe-1-7-medium (SWE-1.7 Medium, free)):
- **DECISIONS.MD** — every decision from grilling + research, dated, with rationale; supersessions annotated inline, never deleted. If grilling (11.6) decided the project wants centralized error tracking, record the decision here with the resolved settings: `glitchtip_url` (default the TrnKey instance, `https://glitchtip.trnkeyai.com`, unless the founder named another), `glitchtip_project` (this app's GlitchTip project name/id, or the DSN env var name it will be read from — e.g. `SENTRY_DSN`/`GLITCHTIP_DSN`), and `glitchtip_token_env` (the env var name holding the API token, e.g. `GLITCHTIP_TOKEN` — never the token value itself). New apps/services should be wired with the standard Sentry SDK for their stack (`@sentry/nextjs`, `@sentry/node`, `@sentry/react`, `sentry-sdk`, etc.) pointed at the GlitchTip DSN. If the founder opted out, record that instead so downstream sprints don't ask again.
- **JOURNEY.MD** — per-role, step-by-step user journeys for each real task (the delivery process's user-flow planning). Per journey: when the founder names a measurable outcome for it, declare one HEART-style signal + target (feeds the DFSS CTQ list); for form-heavy journeys, when the app has returning-user data to prefill from, include the "form arrives pre-filled with sensible defaults" moment.
- **DESIGN.MD** — the design system + branding from 7e, plus its tie-break record: which skill (`ui-ux-pro-max`, `frontend-design`, or `design-taste-frontend`) decided each contested call.
- **PLAN.MD** — the arc: scope, architecture summary, tech stack, and MVP-vs-future feature prioritization + roadmap.
- If a doc already has real content (an existing project whose docs Step 6 preserved), MERGE into it — append new decisions/journeys and annotate changes rather than deleting or rewriting, exactly as the DECISIONS supersession rule requires. The exhaustion gate then means "no gaps remain," not "rewritten from scratch."

### 7g. Exhaustion gate (end of init)

Do not finish init until BOTH are true:
- Every grilling question is answered or logged to `BLOCKERS.MD`.
- `DECISIONS.MD`, `JOURNEY.MD`, `DESIGN.MD`, and `PLAN.MD` contain real content — no `## TODO` stubs left in those four.

This is the end of discovery, not the end of init — Step 8 follows, running the DFSS analysis on these now-completed decision docs to produce the CTQ list. Step 9 then builds the atomic sprint plan to satisfy that list, and its Verify gate at the end checks the finished plan for DFSS conformance; a failed check can send the process back to this grilling (7c) and then back into Step 9's drafting to replan before init moves on. Init doesn't finish until Step 9's Verify gate also completes. The next command after init is `/devin-sprint`, which — on a greenfield project — first presents three visual directions built from DESIGN.MD (Sprint 0 in the atomic plan Step 9 writes) for the founder to choose from, and only then builds the approved mockup and runs the sprints.

## Step 8 — DFSS analysis (Voice of the Customer to CTQs)

Step 7 filled the decision docs. This step turns them into the list of Critical to Quality (CTQ) characteristics the sprint plan at Step 9 has to satisfy, using a Design for Six Sigma (DMADV) analysis. It runs here, before any plan exists, because that is how DMADV is supposed to run: the CTQs exist before the design does, and the customer's requirements drive the plan instead of judging it after the fact.

Invoke `/devin-dfss` in **analysis mode** against the completed decision docs from Step 7 — `DECISIONS.MD`, `JOURNEY.MD`, `DESIGN.MD`, and `PLAN.MD`. There is no sprint plan yet at this point, and none is needed for this step.

This step runs the Define, Measure, Analyze, and Design phases of DMADV — gathering the customer's voice, classifying needs with the Kano model, building the House of Quality, running a pairwise comparison, working through TRIZ, running a Pugh matrix, a preliminary FMEA, and a Monte Carlo capability estimate — and produces the **CTQ list**. That list is the deliverable this step exists for; sprint planning at Step 9 then builds to satisfy it.

**The analysis runs once.** Re-summoning a hundred persona agents on every later round would cost enormously and tell you nothing new, because the customer's needs don't change round to round — only whether the plan satisfies them. Only the cheap conformance check at the tail of Step 9 re-runs on later rounds; this analysis does not run again.

**Honesty requirement.** Real customer material — including the kickoff meeting or transcript collected at Step 7b — always outranks model-generated personas when the two disagree. Every customer need is tagged with its source (real vs. persona), and any sigma level reported here is modelled, not validated.

**Artifacts.** Working files live under `.devin/devin-dfss/`. The CTQ list is appended to `DECISIONS.MD`, dated, with rationale. No new canon doc is created — the project canon stays at seven.

## Step 9 — Atomic sprint plan

Step 8 produced the CTQ list. This step turns the decision docs into a complete, atomic-level sprint plan spanning every sprint the project needs, from Sprint 0 to the last, before init hands off to `/devin-sprint`. **The plan is built to satisfy the CTQ list Step 8 produced** — customer requirements drive the plan, not the other way around.

**Shape of the work.** The orchestrator owns this step and does NOT write the plan itself: it spawns background subagents to draft the plan, then critiques what comes back, and loops until the plan passes. Model guidance for the orchestrator: glm-5-2 (GLM-5.2 High, free). Drafting subagents use swe-1-7-medium (SWE-1.7 Medium, free) — dispatch via `run_subagent(profile='subagent_general', is_background=true)`. Run the drafting subagents in parallel — one per sprint or per area, as many at once as there are independent pieces — following the parallelism doctrine. Drafting subagents carry the skills `to-prd`, `writing-plans`, and `improve-codebase-architecture`. The critique pass carries `ask-questions-if-underspecified`. See `_shared/agent-charters.md` for the agent role charters and `_shared/model-routing.md` for the model tier table.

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
- every requirement in `PLAN.MD` and `JOURNEY.MD` is claimed by some atom's `Satisfies:` line — a requirement no atom owns will simply never get built
- every CTQ from Step 8 is claimed by some atom — a CTQ no atom owns will simply never get built either
- dependencies are real and correctly ordered
- schema/DB atoms are ordered first, ahead of whatever depends on them

Loop until the critique pass comes back clean. Retrieve drafting subagent results via `read_subagent(agent_id=<id>)` as they complete.

### 9c. Sprint 0 (fixed) — the frontend mockup sprint

Sprint 0's spec must say:
- It builds a mockup of every page in `JOURNEY.MD`, using the installed design skills `frontend-design`, `ui-ux-pro-max`, and `design-taste-frontend`. Visual review uses `browser_preview` or the `webapp-testing` skill (Playwright) for live-site critique.
- Three genuinely distinct visual directions are produced — different typography, color, density, and personality, not three tints of one idea — each covering the complete page set, each published as its own canvas with a name and a one-line rationale.
- The founder picks one. No auto-picking. The chosen direction then becomes the visual contract for the 1:1 navigable code mockup, which holds its own approval gate.
- Multi-screen apps may add a component-catalog route to the mockup scope so the design system stays inspectable; single-screen apps skip it.
- **Init does NOT execute Sprint 0.** Init writes the spec; `/devin-sprint` Phase 2.5 runs it, because that is where the preview-deploy, visual-gate, and approval-gate machinery already lives. Init stays a planning command that produces documents, not screens.

### 9d. Sprint 1 (fixed) — the provisioning sprint

Sprint 1's spec must say:
- It covers every account, API, third-party service, credential, and environment variable the project needs, targeting whichever platform `DECISIONS.MD` actually chose (local, Vercel, a VPS, or otherwise). For each one: what it is, where its value belongs, and how to verify it works.
- **It is specification only. Nothing is provisioned during init.** Anything that needs a signup, a payment method, or a credential goes to `BLOCKERS.MD` as an entry for the founder to clear — agents never create paid accounts and never type credentials, the same rule the Devin skills already apply to the visual gate.
- Name the skills that apply, so the sprint spec can reference them: `deploy-to-vercel` and `vercel-cli-with-tokens` for Vercel targets, `gh-cli` for the repository and CI secrets (look up GitHub Actions docs inline), `supabase-postgres-best-practices` for a Supabase database, `devcontainer-setup` and `test-environments` for the local environment, and `sharp-edges` plus `supply-chain-risk-auditor` to check the resulting configuration. A VPS, DNS, or domain target can be provisioned through the connected Hostinger MCP tools instead of by shell.
- If `DECISIONS.MD` records a GlitchTip decision (Step 7f), this sprint's spec must also cover: creating the app's GlitchTip project (or confirming it exists), setting the DSN env var named in `DECISIONS.MD` (`SENTRY_DSN`/`GLITCHTIP_DSN`), adding the matching Sentry SDK dependency for the app's stack, and setting `GLITCHTIP_TOKEN` if the project will query the GlitchTip API later. Same rule as everything else in this sprint — specification only, nothing provisioned during init.

### 9e. Sprint 2 onward

Everything else: atomic, in dependency order (schema/DB atoms first, then whatever depends on them), per 9a.

### 9f. Where the plan is written

`SPRINT.MD` and `.devin/devin-sprint-plan.md` both get the full atomic plan — the second path matters because `/devin-sprint` looks for it and only writes its own plan if one is not already there. `PLAN.MD` gains a summary list of the sprints and what each delivers, without duplicating the atomic detail. `SPRINT.MD` was created as an empty stub back at Step 6 — this is the step that fills it.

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
This produces `graph.html`, `GRAPH_REPORT.md`, and `graph.json` in the project root. Because Step 7 already filled DECISIONS.MD, JOURNEY.MD, DESIGN.MD, and PLAN.MD, graphify now ingests the completed decision docs and the discovery transcript — not empty stubs.

## Step 11 — Report

Print a summary of what was done:
- Project folder created (or reused) at `<path>`
- Devin skills verified at `.devin/skills/`: devin-init, devin-sprint, devin-qa, devin-e2e, devin-dfss, devin-setup
- `_shared/` verified: model-routing.md, agent-charters.md
- graphify installed and run (or flagged as the one manual step if `uv` was missing)
- Companion toolchain: headroom (installed or already present); task-observer (verified at `~/.agents/skills/task-observer/`)
- Dependency skills verified at `~/.agents/skills/` via `devin skills list` (22+ helper skills; any missing noted)
- Seven canon docs created: PLAN.MD, DECISIONS.MD, DESIGN.MD, SPRINT.MD, BLOCKERS.MD, JOURNEY.MD, MEMORY.MD
- Discovery transcript captured (user-provided or live Q&A)
- Grilling exhausted — DECISIONS/JOURNEY/DESIGN/PLAN filled
- Design system chosen: `<name>`
- Knowledge graph built: graph.html, GRAPH_REPORT.md, graph.json

Then list next steps for the user:
- `/devin-sprint` — builds the 1:1 mockup (approval gate), then runs the atomic sprints.
- `/devin-qa` — run the deep-sweep QA loop
- `/devin-e2e` — run persona journey tests
- `/graphify "question"` — query the graph
