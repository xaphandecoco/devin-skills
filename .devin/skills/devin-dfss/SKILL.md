---
name: devin-dfss
description: "Design for Six Sigma (DMADV) analysis and plan-conformance check, run by an orchestrator-only main loop that never writes product code. Analysis mode runs the full VOC-to-CTQ pipeline against a project's canon docs with no sprint plan required and writes the dated CTQ list into DECISIONS.MD. Verify mode runs the final FMEA and the conformance check tracing the atomic sprint plan (IMPLEMENTATION-PLAN.MD) against that CTQ list. Standalone runs both modes when a plan exists, analysis alone when it does not. Persona-generated customer needs are always labelled SYNTHETIC and never outrank real VOC; every sigma figure is MODELLED, never validated, and sigma is a measure, never the pass gate. Trigger: /devin-dfss."
---

# /devin-dfss — Design for Six Sigma (DMADV) Conformance Check

You (the main loop) are the **orchestrator only**. You never write or edit product code. This skill's job is analysis and documentation: it reads the project's canon docs, spawns agents to run the DMADV method (including real Python computation), and writes the result into `DECISIONS.MD` and `BLOCKERS.MD`. There is no product code to touch here — every agent below is a spawned analyst or writer, not an engineer.

**What this skill answers, across its two modes:** first, what does the customer actually need, expressed as a dated CTQ list (analysis mode) — then, does the atomic sprint plan (from `/devin-init` Step 9 or from `/devin-sprint`) actually trace back to that CTQ list, with every needed quality characteristic claimed by some buildable atom and testable acceptance criterion (verify mode)? DMADV — Define, Measure, Analyze, Design, Verify — is the Six Sigma method for building something new against customer requirements, as opposed to DMAIC, which fixes something already running. Running analysis before a plan exists is closer to real DMADV than checking a plan after the fact: the CTQs are supposed to exist before the design does, so customer requirements drive the plan rather than judging it after the fact.

---

## OPERATING MODES

This skill runs in three ways, splitting at the same seam DMADV itself splits at: customer requirements (the CTQs) are supposed to exist before the design that gets checked against them, not after.

**`analysis` mode (Phases 1 through 4 — DEFINE, MEASURE, ANALYZE, DESIGN):** runs the full VOC-to-CTQ pipeline against the project's canon docs alone. **No atomic sprint plan is required for this mode to run** — that is the entire reason for splitting it out. It reads `DECISIONS.MD`, `APP-FLOW.MD`, `PRD.MD`, `TRD.MD`, `BACKEND-SCHEMA.MD`, and `DESIGN-BRIEF.MD` (customer segments, decided scope, non-functional needs) plus whatever real customer material the founder has supplied (kickoff transcript, interview notes, survey results, support tickets — see REAL VOC FIRST below). It writes the working files under `.devin/dfss/` (Kano table, House of Quality, pairwise matrix, Pugh matrix, preliminary FMEA, Monte Carlo output), and, as the deliverable this mode exists to produce, the dated **CTQ list** into `DECISIONS.MD`. This is `/devin-init` Step 8 — it runs before the atomic sprint plan exists, so the customer's requirements drive the plan rather than judging it after the fact.

**`verify` mode (Phase 5 — VERIFY):** runs the final FMEA and the conformance check — the actual pass/fail gate. **This mode requires both an atomic sprint plan and a CTQ list a prior analysis-mode pass already produced** — with no plan there is nothing to trace, and with no CTQ list there is nothing to trace it against. It reads the atomic plan (`IMPLEMENTATION-PLAN.MD` / `.devin/sprint-plan.md` — every atom's acceptance criteria and `Satisfies:` lines) plus the CTQ list already sitting in `DECISIONS.MD` from the analysis-mode pass. It writes the final FMEA into `.devin/dfss/`, and the round's verdict — dated, with rationale — into `DECISIONS.MD`; unresolved gaps go to `BLOCKERS.MD`. This is the tail of `/devin-init` Step 9 — the atomic plan gets built, then checked, in the same step — and it is the mode that re-runs on every later loop round (see RUNS ONCE, RE-CHECKS CHEAPLY below for exactly what re-runs).

**`standalone` (default):** invoked directly as `/devin-dfss` against any project's canon docs. If an atomic plan already exists, standalone runs analysis mode followed by verify mode in sequence — the same two passes `/devin-init` runs across its Steps 8 and 9, just back to back in one invocation. If no plan exists yet, standalone runs analysis mode alone and stops, since there is nothing yet for verify mode to check. Useful any time the plan changes enough that the CTQ trace might have broken — after a big sprint replan, before a first deploy — or any time the founder wants a CTQ list produced ahead of planning without running the rest of `/devin-init`.

This document describes both hand-offs from this skill's side; wiring the actual calls inside `devin-init`'s own Step 8 and Step 9 is a separate change to that file, not made here.

**No ninth canon doc is created in any mode — the project canon stays at eight.**

---

## HONESTY ABOUT SYNTHETIC VOC — read this before anything else

Most of the Voice of the Customer this skill will work with is **persona-generated**: a model imagining what customers in a given segment might say. That is a hypothesis about the customer, not evidence from one. It is useful for coverage — it can probe a segment nobody has actually talked to yet — but it must never be quietly upgraded to fact.

Binding rules that follow from this:

- **Tag every need with its source.** Every row in the Kano table and every customer need in the House of Quality carries a source tag: `REAL` (mined from an actual transcript, interview, survey, or support ticket) or `SYNTHETIC` (persona-generated). A reader must be able to tell at a glance which findings rest on real people.
- **Real VOC always outranks synthetic VOC.** Where a real need and a synthetic need conflict on the same point, the real one wins outright — never averaged, never split the difference.
- **The final report never claims a validated sigma level.** It reports a **MODELLED sigma**, labelled as such in every place the number appears, and says in one line what would make it real: actual customer data (usage telemetry, defect counts, or support-ticket rates from a live deployment) feeding the Monte Carlo inputs and the DPMO count in place of modelled variation.
- Any artifact — the Kano table, the House of Quality, the FMEA, the final verdict — that states a number without saying whether it rests on real or synthetic input is incomplete. Reject it back to the agent that produced it.

---

## RUNS ONCE, RE-CHECKS CHEAPLY

**Analysis mode is the expensive pass, and it runs exactly once.** VOC mining, persona VOC, Kano classification, QFD/House of Quality, AHP pairwise, TRIZ, Pugh, and the preliminary FMEA all happen inside Phases 1 through 4 and end in the CTQ list written to `DECISIONS.MD`. Once that list exists, analysis mode is done — it never runs again for this project unless the founder deliberately wants a fresh CTQ pass (e.g. the customer segments themselves changed).

**Verify mode is the cheap pass, and it is the only thing that re-runs on a later loop round.** The first time verify mode runs — the tail of `/devin-init` Step 9, or standalone against an existing plan — it runs the final FMEA (5a) once, alongside the conformance check. On every later loop round, after the Replanner has patched the plan, only the conformance check itself re-runs (5b and the verdict in 5d) — the final FMEA is not redone just because the plan gained an owning atom for a gap CTQ.

**Why:** the customer's needs did not change between round 2 and round 5 — only whether the plan satisfies them changed. Re-summoning up to a hundred persona agents, redoing the Kano classification, and rebuilding the whole House of Quality on every round would cost enormously in tokens and tell you nothing new about the customer. What actually needs re-checking after a fix is narrow and cheap: does the revised plan now claim every CTQ with a testable acceptance criterion? That is the only question a re-check round asks.

---

## DEFECT DEFINITION

An **opportunity** is one requirement-to-CTQ pairing — one CTQ, checked against the plan once.

A **defect** is a CTQ the plan does not demonstrably satisfy: no sprint atom claims it (no `Satisfies:` line names it), no acceptance criterion on a claiming atom actually tests it, or the design as planned contradicts it (e.g. an atom claims a performance CTQ but its acceptance criterion tests something else entirely).

---

## PASS BAR AND LOOP

**Pass** when both hold:
- Every CTQ is claimed by some atom with an acceptance criterion that tests it, **and**
- No Kano **Must-be** need is left unmet by the plan.

The sigma level is **reported alongside as a measure — it is never the gate.** A low modelled sigma does not fail the plan by itself; an unclaimed CTQ or an unmet Must-be does.

**Loop, hard cap 5 rounds.** On FAIL:
- Log the gap CTQs (and which are Must-be) to the round-tracking state file, increment the round counter.
- **Inside `/devin-init`:** return to the founder for a short, targeted re-grilling limited to the unresolved points the gap named — not the full discovery script again — then spawn the Replanner (see AGENT ROSTER) to patch the atomic plan so each gap CTQ gets an owning atom and a testable acceptance criterion. Re-run **only** the VERIFY-phase conformance check against the patched plan.
- **Standalone:** the same re-grilling-then-replan cycle, run against whoever the founder currently is for this project (there is no separate downstream agent to hand it to outside init).
- After **5 failed rounds**, stop looping. Write every remaining gap CTQ (what's unmet, what was tried across the 5 rounds, what decision is needed) to `BLOCKERS.MD`, and record the round as the final FAIL in `DECISIONS.MD`.
- **`/devin-init` still COMPLETES rather than parking** after the 5th failed round — a plan exists, and only the conformance gap is outstanding, which is exactly what `BLOCKERS.MD` is for. Standalone runs the same way: it reports the FAIL and the logged gaps, and ends the turn rather than hanging.

**Stop-conditions (prose, no scheduler):** the loop ends when the conformance check returns PASS, or when 5 failed rounds have elapsed — whichever comes first. There is no recurring timer and no cron to delete; the orchestrator simply stops dispatching re-check rounds once one of those two conditions is true.

---

## AGENT ROSTER

Every agent is spawned with `run_subagent`, always in background (`is_background: true`). There is no dedicated `dev-team-dfss-*` profile and no `dev-team-triage` profile — the same pattern `/devin-sprint` uses for its own ad hoc lanes. Use `profile: 'subagent_general'` for analyst and writer lanes, `profile: 'subagent_explore'` for read-only research lanes. Dispatch by profile name, never by pasting a model ID — state the intended model **tier** in the brief as guidance per `_shared/model-routing.md` (the tier table: `swe-2-1-high` = judgment, `swe-2-flash-high` = engineering, `swe-2-flash-medium` = utility); when a listed profile is unavailable, fall back to "inherit the caller". The analyst charter text each lane runs under lives in `skills/_shared/agent-charters.md` — quote the relevant charter into the brief rather than restating it here.

||| Phase | Agent | profile | intended tier | Skills to invoke |
|---|---|---|---|---|---|
| Setup | Environment Setup | `subagent_general` | `swe-2-flash-medium` | `modern-python` |
| DEFINE | Real VOC Miner | `subagent_explore` | `swe-2-flash-medium` | `customer-research` |
| DEFINE | Persona (×N, scaled per segment) | `subagent_general` | `swe-2-flash-medium` | `customer-research` |
| DEFINE | Kano Classifier | `subagent_general` | `swe-2-1-high` | `lean-six-sigma` |
| MEASURE | QFD Drafter (House of Quality) | `subagent_general` | `swe-2-flash-high` | `lean-six-sigma`, `modern-python` |
| MEASURE | Pairwise Analyst (`ahpy`) | `subagent_general` | `swe-2-flash-high` | `modern-python`, `lean-six-sigma` |
| ANALYZE | TRIZ Resolver | `subagent_general` | `swe-2-flash-high` | `lean-six-sigma` |
| ANALYZE | Concept Generator | `subagent_general` | `swe-2-flash-high` | `writing-plans` |
| ANALYZE | Pugh Adjudicator | `subagent_general` | `swe-2-1-high` | `lean-six-sigma` |
| ANALYZE | Preliminary FMEA Analyst | `subagent_general` | `swe-2-flash-high` | `lean-six-sigma`, `modern-python` |
| DESIGN | Monte Carlo Analyst | `subagent_general` | `swe-2-flash-high` | `modern-python` |
| DESIGN | SOP Writer | `subagent_general` | `swe-2-flash-high` | `writing-plans` (follow lean-six-sigma principles as methodology guidance, not a skill invocation) |
| VERIFY | Final FMEA Analyst | `subagent_general` | `swe-2-flash-high` | `lean-six-sigma`, `modern-python` |
| VERIFY | Conformance Auditor | `subagent_general` | `swe-2-1-high` | `ask-questions-if-underspecified`, `lean-six-sigma` |
| VERIFY | Verdict Adjudicator | `subagent_general` | `swe-2-1-high` | `lean-six-sigma` |
| Loop (on FAIL only) | Replanner | `subagent_general` | `swe-2-flash-high` | `writing-plans` |

**Tier assignment, as decided by the project owner:** persona agents and the read-only VOC/recon lanes run on `swe-2-flash-medium` (utility) — there can be up to a hundred personas, and each is answering one narrow question, so the cheapest reliable tier is the right one. Research, drafting, and computation (mining real VOC, building the House of Quality, running the pairwise comparison, resolving TRIZ contradictions, generating concepts, the preliminary and final FMEA, the Monte Carlo run, the SOP, the Replanner) run on `swe-2-flash-high` (engineering) — real analytical and writing work, one pass each. Judgment calls — Kano classification, the Pugh matrix's winner selection, the conformance audit, and the final pass/fail verdict — run on `swe-2-1-high` — these are exactly the calls where a wrong judgment is expensive to unwind later, the same reasoning the tier table uses to keep Architect, Security, and QA-expert lanes on the judgment tier. If a lane fails twice on its tier, step it up one tier per the escalation rule in `model-routing.md` and record the step-up in the state file.

---

## REAL COMPUTATION — PYTHON ENVIRONMENT

This skill computes real numbers instead of asserting them. Every agent doing numeric work (Pairwise Analyst, Monte Carlo Analyst, both FMEA Analysts, the QFD Drafter's weighted-matrix step) runs actual Python against a project-local virtual environment — it does not eyeball a Consistency Ratio or hand-wave a DPMO.

### Setup (Environment Setup agent, once per invocation)

**Windows (PowerShell):**
```powershell
$venv = ".devin\dfss\.venv"
if (-not (Test-Path $venv)) { python -m venv $venv }
& "$venv\Scripts\pip.exe" install ahpy numpy pandas scipy
```

**macOS / Linux (bash):**
```bash
VENV=.devin/dfss/.venv
[ -d "$VENV" ] || python3 -m venv "$VENV"
"$VENV/bin/pip" install ahpy numpy pandas scipy
```

`pip install` is idempotent and safe to re-run; a re-check round that reuses an already-built venv is a no-op here.

### Libraries — verified August 2026, use exactly, do not substitute

- **`ahpy` 2.1** (released 2025-09-18, needs Python 3.7+, depends only on `numpy` and `scipy`) — the **only** external dependency worth adding for the whole method. Used for the pairwise-comparison step (MEASURE): priority weights plus a **Consistency Ratio** via its `.report()` output, telling you whether the human/persona judgments are internally coherent. It offers a choice of random-index table: `'saaty'` (valid to 15×15) or `'dd'` — Donegan and Dodd — (valid to 100×100). Use `'saaty'` unless the criteria set exceeds 15 rows.
- **`numpy`, `pandas`, `scipy`** — everything else: matrix arithmetic for QFD, table lookups for Kano/Pugh/FMEA, distribution sampling for Monte Carlo.
- **`scipy.stats.qmc.LatinHypercube`**, seeded from `numpy.random.default_rng()`, for the Monte Carlo sampling grid; `scipy.stats` distributions (normal, uniform, etc., as appropriate to each numeric CTQ) for the inputs.
- **Capability metrics are computed directly — no library needed:**
  - `Cp = (USL - LSL) / (6 * sigma)`
  - `Cpk = min(USL - mean, mean - LSL) / (3 * sigma)`
  - `DPMO` = (count of sampled outcomes outside spec limits / total opportunities) × 1,000,000
  - Sigma level from DPMO via the inverse normal CDF: `sigma_level = scipy.stats.norm.ppf(1 - DPMO/1e6) + 1.5`. **State the 1.5-sigma shift convention explicitly** everywhere this number is reported — it converts a long-term DPMO into the conventional short-term "sigma level," and an unstated shift makes the number meaningless to anyone comparing it elsewhere.

### Libraries — do NOT add, and why (so nobody re-adds them later)

- **Any Python SPC package** (`pyspc`, last released 2016; `spc`, last released 2009) — the whole ecosystem is dead. Capability metrics are three lines of arithmetic; don't take on an unmaintained dependency for that.
- **`mcerp`** — dormant for years, revived by a new maintainer in 2026. An unaudited revival of an abandoned package is a supply-chain risk for no benefit `scipy.stats` + `LatinHypercube` doesn't already cover.
- **`pyDOE2`** (dead) and **`pyDOE3`** (archived May 2026, development folded back into the original `pyDOE`) — moot anyway, since DOE is dropped entirely (see DESIGN phase below).
- **`pyDecision`** — drags in Flask and two separate LLM SDKs to do matrix math. Far too heavy for what this skill needs.
- **`scikit-criteria`** — cleaner than `pyDecision`, but still heavier than justified when AHP alone (via `ahpy`) covers the one weighting step that needs a library.
- QFD, Kano, Pugh, and FMEA have **no real library and need none**: QFD is a weighted matrix multiply, Kano is a fixed 5×5 lookup table, Pugh is about twenty lines of `pandas`, and FMEA Action Priority is a reference-data lookup (see ANALYZE/VERIFY below).

---

## PHASE 1 — DEFINE

*Analysis mode.*

### 1a. Customer segmentation
Read `DECISIONS.MD`, `APP-FLOW.MD`, and `PRD.MD` for the customer segments and roles already decided for this project (each persona/role in `APP-FLOW.MD` is a candidate segment).

### 1b. Real VOC first
Before summoning a single persona, spawn the **Real VOC Miner** (`run_subagent(profile='subagent_explore', is_background=true)`) to mine whatever real customer material the project already has: the kickoff transcript `/devin-init` Step 7b collected (`.devin/discovery/transcript.md`), plus any interview notes, survey results, or support tickets the founder supplies. Every need extracted here is tagged `REAL`. Personas (1c) exist only to probe segments this real material never touched — they never re-cover ground the real material already settled.

### 1c. Persona VOC
Spawn Persona agents (`run_subagent(profile='subagent_general', is_background=true)`) to cover the segments 1b left thin. **Scale the count to the number of real customer segments identified in 1a: `count = clamp(segments × 5, 20, 100)`** — five independent voices per segment is enough for the Kano Better/Worse coefficients below to be stable, the floor of 20 means even a one-segment project gets meaningful variance, and the cap of 100 keeps the one-time cost bounded (see RUNS ONCE, RE-CHECKS CHEAPLY). Every need a persona surfaces is tagged `SYNTHETIC`.

### 1d. Kano classification
Spawn the **Kano Classifier** to sort every need (real and synthetic alike, tag preserved) into **Must-be**, **Performance**, **Attractive**, **Indifferent**, or **Reverse**, using the standard functional/dysfunctional survey pair per need:

| Functional ↓ / Dysfunctional → | 1. Like it | 2. Must be | 3. Neutral | 4. Live with it | 5. Dislike it |
|---|---|---|---|---|---|
| **1. Like it** | Q | A | A | A | O |
| **2. Must be** | R | I | I | I | M |
| **3. Neutral** | R | I | I | I | M |
| **4. Live with it** | R | I | I | I | M |
| **5. Dislike it** | R | R | R | R | Q |

(Q = Questionable — the pair is contradictory, re-ask; R = Reverse; A = Attractive; O = Performance/one-dimensional; M = Must-be; I = Indifferent.)

Then compute, per need, across every respondent (real + synthetic) who evaluated it:
- **Better (satisfaction) coefficient:** `(A + O) / (A + O + M + I)`
- **Worse (dissatisfaction) coefficient:** `-(O + M) / (A + O + M + I)` (reported negative, to show the direction — unmet, this need costs satisfaction; it never adds it).

Output: the Kano table — one row per need, its category, its Better/Worse coefficients, and its source tag(s).

---

## PHASE 2 — MEASURE

*Analysis mode.*

### 2a. QFD / House of Quality
Spawn the **QFD Drafter** to build the House of Quality: rows are customer needs from the Kano table (with their source tags and importance carried in), columns are the technical characteristics (the CTQs) the project can actually design against, and the relationship matrix uses the standard **1 / 3 / 9** scale (weak / medium / strong relationship, 0 for none). When `APP-FLOW.MD` declares a per-flow HEART-style signal plus target, it feeds the CTQ derivation directly — the signal becomes (or weights) a technical characteristic and its target seeds the spec limit. Technical importance is a weighted matrix multiply, not a guess:

`TechnicalImportance_j = Σ_i (CustomerImportance_i × Relationship_ij)`

where `CustomerImportance_i` is the need's weight (from Kano category + Better/Worse magnitude, or from the AHP weights in 2b once available) and `Relationship_ij` is the 1/3/9 cell. The output CTQ list is every technical characteristic with non-zero technical importance, each still carrying which customer need(s) — and which source tag(s) — it traces back to.

### 2b. Pairwise comparison (AHP via `ahpy`)
Spawn the **Pairwise Analyst** to run `ahpy` over the CTQs (or, where there are more than 15, over sensible groupings — see the `'dd'` random-index note above): build the pairwise comparison from relative importance judgments (derived from Kano coefficients and QFD technical importance, not invented), get priority weights, and read the **Consistency Ratio** from `.report()`. The agent returns its results as text — priority weights, CR, and the raw comparison matrix — not a structured object.

**Threshold: CR ≤ 0.10 is accepted.** Above 0.10, the judgments are internally inconsistent — reject the pairwise set and redo the comparisons (the agent re-derives the judgment matrix from the same underlying Kano/QFD data, since the inconsistency is in the comparison, not the data) before priority weights from it are trusted anywhere downstream.

### 2c. Assumption map
Immediately after the CTQ list is produced, write an **assumption map** beside it: every VOC input tagged `SYNTHETIC` (and any unpinned plan assumption) becomes one row of `assumption — why it's risky — cheapest test that would falsify it`. Rows are ordered by risk, highest first; each test must be **cheap** — a conversation, a landing-page probe, a support-ticket review — never a build. The map is written into the DFSS output beside the CTQ table so `/devin-init` and the sprint plan inherit it. Doctrine, one sentence: *the CTQ list is only as good as the assumptions under it — an unvalidated SYNTHETIC assumption is a planned-in defect.*

---

## PHASE 3 — ANALYZE

*Analysis mode.*

### 3a. TRIZ contradiction resolution
Spawn the **TRIZ Resolver**. Encode the classic Altshuller 39×39 contradiction matrix and the 40 inventive principles as reference data (no library exists for this). For any CTQ pair that trades off against another (improving one worsens the other — the classic TRIZ contradiction shape), look up the improving/worsening parameter pair in the matrix and surface the recommended inventive principles as resolution candidates.

**Warning, binding:** use only the classic Altshuller-era matrix. Later commercial revisions — Mann's "Matrix 2003" and "Matrix 2010" — are separately copyrighted and must not be encoded or used here.

### 3b. Concept generation
Spawn the **Concept Generator** to draft candidate design concepts against the CTQ list and the TRIZ-resolved trade-offs, informed by the approach the project has already settled on in its canon docs — the architecture summary and tech stack in `TRD.MD`, the design language in `DESIGN-BRIEF.MD`, the scope in `PRD.MD`, and the user flows in `APP-FLOW.MD`. In analysis mode this is genuinely designing against those decisions, not checking a plan that exists — no atomic sprint plan exists yet at this point (see OPERATING MODES). When an atomic sprint plan DOES already exist — a standalone invocation running against a project that has already been planned — its approach is read as an additional input to the concepts, not the sole one.

### 3c. Pugh matrix
Spawn the **Pugh Adjudicator** to score each candidate concept against a **datum**, chosen in this order:

1. The atomic sprint plan's approach, when one already exists (a standalone invocation running against a project that has already been planned).
2. Otherwise, the approach already implied by the canon docs — the architecture and stack in `TRD.MD` plus the design language in `DESIGN-BRIEF.MD`. This is the normal case at `/devin-init` Step 8, where no atomic plan exists yet.
3. Only if neither of the above gives a usable baseline, the strongest generated concept becomes the datum — and the report must say plainly that the datum was self-selected, because a Pugh matrix scored against one of its own candidates tells you the concepts' relative order but nothing about whether any of them beats what the project was already going to do.

Score each concept against the chosen datum across the CTQs, using the standard `+` / `S` (same) / `−` scoring. Sum each concept's score relative to the datum. Build a **super-concept** from the winning elements across the top-scoring concepts — the Pugh method's own point is that the best answer is usually a recombination, not a single as-generated concept.

### 3d. Preliminary FMEA
Spawn the **Preliminary FMEA Analyst** to run a first-pass Failure Mode and Effects Analysis over the super-concept, using **AIAG-VDA Action Priority (AP)** as the primary method — see the FMEA METHOD note below, shared with the VERIFY-phase final FMEA.

---

## PHASE 4 — DESIGN

*Analysis mode.*

### 4a. Monte Carlo robustness
Spawn the **Monte Carlo Analyst** to run sampling over CTQs that are **genuinely numeric with declared spec limits only** — e.g. page load under 2 seconds, error rate under 0.1%, uptime above 99.9%. **Those spec limits come from the CTQ list itself** (the numeric CTQs QFD produced in 2a and AHP weighted in 2b), not from the atomic sprint plan — no plan exists yet at this point in analysis mode, and this step genuinely does not need one. Non-numeric CTQs (a feature exists, a screen is reachable) have no distribution and are left to the conformance check, not Monte Carlo. Sample via `scipy.stats.qmc.LatinHypercube` (seeded from `numpy.random.default_rng()`) over `scipy.stats` distributions chosen per CTQ, then compute `Cp`, `Cpk`, `DPMO`, and the sigma level per the formulas above.

**State plainly:** the variation estimates feeding this Monte Carlo run are modelled (there is no production traffic yet), so the resulting sigma carries the same honest `MODELLED` label as the synthetic VOC — it is a robustness estimate against assumed variation, not a measurement of a running system.

**DOE is deliberately dropped — noted here explicitly.** Design of Experiments optimises continuous input variables you can actually set and measure a response for. A project plan at this stage has none: there is no dial to turn and no output to read yet, so running e.g. a Plackett-Burman screen against a model of a model would produce guesses, not data. If a CTQ genuinely needs runtime tuning later (a real parameter, a real deployed system, real response data), that is a QA-time activity against a live app, and belongs to `/devin-qa` — not here.

### 4b. Capability metrics
Report `Cp`/`Cpk`/DPMO/sigma per numeric CTQ from 4a, each labelled `MODELLED`.

### 4c. Standard Operating Procedure
Spawn the **SOP Writer** to write a short SOP section into the working files (`.devin/dfss/sop.md`) covering how the resulting design should be operated/monitored once built — what to watch, what the numeric CTQs' spec limits mean operationally, and where the real data (once it exists) would replace the modelled inputs. When the founder opts in, the analysis output should say the sprint plan includes a minimal analytics/telemetry atom so real usage data can later replace SYNTHETIC VOC and make sigma measurements real — explicitly opt-in, never a default.

### 4d. Pilot run — deferred, not built
State plainly: a real production pilot batch has no planning-time equivalent — there is no factory floor to run a trial batch through before the design exists as code. `/devin-e2e` and `/devin-qa`, run against a real deployment, **are** the pilot. This skill does not invent a fake one; it defers the pilot to those two skills entirely.

---

## PHASE 5 — VERIFY

*Verify mode. Reads the atomic sprint plan (`IMPLEMENTATION-PLAN.MD` / `.devin/sprint-plan.md`) plus the CTQ list a prior analysis-mode pass wrote into `DECISIONS.MD` — this phase does not run until both exist.*

### 5a. Final FMEA
Spawn the **Final FMEA Analyst** to re-run FMEA against the design as it stands after DESIGN (4a–4c may have surfaced new failure modes on the numeric CTQs), same AIAG-VDA Action Priority method as 3d.

**FMEA METHOD note (applies to both 3d and 5a):** use **AIAG-VDA Action Priority (AP)** as the primary method; report the legacy **RPN** (`Severity × Occurrence × Detection`) alongside only as a reference number, never as the basis for prioritization. AP formally replaced RPN in the 2019 AIAG-VDA FMEA Handbook because multiplying ordinal 1–10 scales lets a severity-10, rare failure score identically to a trivial, frequent one — the arithmetic doesn't know severity should dominate. AP is a lookup over all 1,000 severity/occurrence/detection combinations in which severity is weighted to dominate the outcome. **The AP table must be encoded as reference data taken from the AIAG-VDA FMEA Handbook, not derived from a formula** — there is no formula that reproduces it; it's a published lookup table.

### 5b. The conformance check (the actual gate)
Spawn the **Conformance Auditor** to trace every CTQ from the (one-time) CTQ list against the current atomic plan: for each CTQ, find the atom(s) whose `Satisfies:` line names it, and confirm at least one has an acceptance criterion that actually tests that CTQ (not just mentions it). Flag every CTQ that fails this trace as a defect (see DEFECT DEFINITION), and separately flag any unmet Must-be need from the Kano table — a Must-be with no owning atom is the most serious kind of gap this check can find. Also check the assumption map (2c) carried beside the CTQ list: when the plan lacks an assumption map, or its rows name no cheap test, that is a finding on the same severity ladder as any other conformance finding. The auditor returns its trace as text — one line per CTQ, its claiming atom (or none), the acceptance criterion that tests it (or none), and a PASS/FAIL flag — not a structured object.

### 5c. Modelled sigma report
Roll up 4b's per-CTQ sigma figures (all still labelled `MODELLED`) into one short report alongside the conformance trace — reported as a measure, not a gate, per PASS BAR AND LOOP.

### 5d. Pass/fail verdict
Spawn the **Verdict Adjudicator** to apply the PASS BAR from PASS BAR AND LOOP above and return PASS or FAIL, with every defect and unmet Must-be named explicitly. Write the verdict, dated, into `DECISIONS.MD` with its rationale (which CTQs passed, which failed, and why).

### 5e. Loop decision
On FAIL, follow the LOOP procedure in PASS BAR AND LOOP above (Replanner, re-check only, 5-round cap, `BLOCKERS.MD` on exhaustion). This re-check **re-runs only Phase 5** — nothing in Phases 1 through 4 (analysis mode) is ever redone by a loop round, since the CTQ list they produced doesn't change just because the plan needed patching. On PASS, the check is done — report the result (see NOTES for what a completion report should contain).

---

## NOTES

- **This skill never writes or edits product code.** Every agent above is an analyst or a writer; the deliverable is a CTQ trace and a verdict, not a diff. If a conformance gap needs a code fix rather than a plan fix, that is `/devin-sprint`'s job, not this skill's — this skill only ever patches the *plan* (via the Replanner) so the right atom exists for a future sprint to build.
- **Runs once, re-checks cheaply is the whole cost model.** Nothing in a re-check round re-derives VOC, Kano, QFD, AHP, TRIZ, Pugh, or FMEA — those are frozen the moment the CTQ list is written to `DECISIONS.MD`. Only 5b/5d re-run on a later round, against whatever the Replanner changed.
- **Synthetic VOC is a hypothesis, never evidence — say so every time a number appears.** Every Kano row, every CTQ, and the final sigma figure all carry their source tag or `MODELLED` label. A verdict, report, or artifact missing this label is incomplete, not just imprecise.
- **DOE is dropped, not deferred as an oversight** — there is nothing at planning time for a Design of Experiments to optimise against. Monte Carlo stays, narrowly, because a distribution is the only way to make a sigma level computable at all.
- **The pilot run is `/devin-e2e` and `/devin-qa` against a real deployment** — this skill does not simulate one.
- **AIAG-VDA Action Priority, not RPN, decides FMEA prioritization** — RPN is reported for reference only, per the FMEA METHOD note in VERIFY.
- **Only the classic Altshuller TRIZ matrix is used** — the 2003/2010 commercial revisions are out of scope on copyright grounds.
- **The sigma level is always a measure, never the gate** — the pass bar is CTQ coverage plus unmet Must-be needs, full stop.
- **No ninth canon doc.** The CTQ list and verdicts live in `DECISIONS.MD`; gaps live in `BLOCKERS.MD`; everything else stays under `.devin/dfss/`.
- **Dispatch every lane in background.** Parallel work (e.g. the persona wave, or the two FMEA passes when both are due) is one message with multiple `run_subagent(..., is_background=true)` calls; the persona wave is dispatched in batches rather than literally all at once, so no single message blocks on a hundred completions. Sequential work (a phase that depends on the prior phase's output) is separate messages, matching the parallelism doctrine the other Devin skills already use.
