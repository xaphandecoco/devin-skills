---
name: devin-audit
description: "Callable audit skill — NOT a pipeline stage. Runs parallel read-only audit lanes against any target (local app, branch, codebase) and reports severity-ranked findings; fixes are proposals routed back through the orchestrator to owning dev-team-* engineer profiles, never edited by audit lanes. Seven audit types: UI/UX (webapp-testing + design-taste-frontend critique + WCAG 2.2 AA), performance (web.dev metrics + best-practices sweeps + measurable baseline), invariant/property (bug-history mining + property-test proposals shown able-to-fail), security (semgrep + sharp-edges + fp-check triage + supply-chain audit), delusional playbooks (four contract shapes from _shared/delusional-contract.md), prose audit (agent-facing docs audited against _shared/pstack/no-prose.md — restated claims classified and proposed for deletion or enforcement), and skill eval (blind A/B prune-or-keep per skill, on a manual cadence). Invocable standalone via /devin-audit <target>, or referenced by devin-sprint, devin-e2e, and devin-qa. Trigger: /devin-audit."
---

# /devin-audit — callable audit skill

`devin-audit` is a **callable skill, not a pipeline stage**. It can be invoked standalone (`/devin-audit <target>`) or referenced by `devin-sprint`, `devin-e2e`, and `devin-qa` when they need a targeted audit instead of a full sweep. It runs audit lanes in parallel, collects evidence, and reports findings. **It is read-only on product code** — audit lanes may write evidence and reports under `.devin/` only. Every fix is a *proposal* the orchestrator routes to the owning engineer profile (`dev-team-frontend`, `dev-team-backend`, `dev-team-db`, `dev-team-performance`, `dev-team-qa`); audit lanes never edit product code, and this skill itself never edits product code.

You (the main loop) are the **orchestrator only** — a thin dispatcher and report writer. You classify the target, dispatch audit lanes, adjudicate their findings against the canon docs, and produce the findings report. Judgment-heavy lanes (critics, security triage) go to the judgment-tier profiles; recon and evidence lanes go to utility-tier profiles.

## OPERATING MODES

- **`/devin-audit <target>`** — classify the target, pick the audit type(s), run the lanes, report findings. Target can be a URL/surface, a route, a module, a branch/PR, a dependency set, or "everything" (full audit).
- **`/devin-audit <target> --type <ui|perf|invariant|security|delusional|prose|skill-eval>`** — force a specific audit type.
- **`/devin-audit status`** — print current audit state from `.devin/audit-state.md` if present; take no action.

When invoked by another skill (e.g. devin-e2e mid-journey, devin-qa on a suspect surface), the caller names the audit type and target; run exactly that scope and return the findings report to the caller — do not start a full audit.

## CANON DOCS (read first, every run)

Before dispatching anything, read the project's eight canon docs at the project root. If the project is large, delegate the reading: spawn read-only `subagent_explore` or `dev-team-recon` lanes to summarize them against the code rather than loading all eight raw into the orchestrator.

`PRD.MD` · `TRD.MD` · `APP-FLOW.MD` · `DESIGN-BRIEF.MD` · `BACKEND-SCHEMA.MD` · `IMPLEMENTATION-PLAN.MD` · `DECISIONS.MD` · `BLOCKERS.MD`

`DECISIONS.MD` is binding: behavior it adjudicates as intended is not a bug, no matter how it looks in an audit. A finding that contradicts a recorded decision is reported as a *decision-conflict*, not a defect.

## STATE AND EVIDENCE PATHS

All audit state and evidence lives under `.devin/`:

- `.devin/audit-state.md` — current run state: target, type(s), lanes dispatched, findings ledger, status.
- `.devin/audit/<YYYY-MM-DD>/<run-id>/` — per-run evidence directory. Each lane owns exactly one subdirectory (e.g. `.devin/audit/2026-02-14/run-1/ui-sweep/`) and writes screenshots, DOM snapshots, command output, and logs there. **Audit lanes own nothing else** — no product files, no shared config.
- `.devin/audit/<YYYY-MM-DD>/<run-id>/FINDINGS.md` — the orchestrator's final findings report (written by the orchestrator, not lanes).

## AUDIT TYPES

Pick by request (`--type`) or classify the target. Multiple types may run in one invocation when the target warrants it (e.g. a full audit = the four evidence types UI/perf/invariant/security; delusional playbooks run separately, each under its own contract and approval gate; prose audit and skill eval run on their own cadence — see below).

### 1. UI/UX audit

Drives the **real app** — not a mockup — through the `webapp-testing` skill (Playwright) and judges what it sees.

- **Driver:** `webapp-testing` (Playwright) inside each sweep lane; the orchestrator may open the target once with `browser_preview` for its own sanity check. Localhost / non-production targets only for anything that mutates state; read-only browsing of any reachable target is fine.
- **Design critique:** apply the `design-taste-frontend` skill's critique/scoring procedure against `DESIGN-BRIEF.MD` — this is the ONLY design skill; do not substitute `frontend-design`, `ui-ux-pro-max`, `web-design-guidelines`, or any other name. Judge composition, type, palette, and house-style tells against the brief, not against generic taste.
- **Accessibility:** check the `accessibility-testing` skill's checklist — WCAG 2.2 AA: contrast, keyboard navigation, focus order, ARIA labels, form labels, reduced-motion.
- **Evidence:** screenshots at desktop and mobile widths, console errors, DOM snapshots — all under the lane's evidence dir.
- **Severity ladder:** **SEV1** = broken/unusable flow, data loss, or WCAG A failure blocking a task; **SEV2** = degraded experience, WCAG AA failure, or clear design-brief violation; **SEV3** = polish nit, minor inconsistency.
- **Lanes:** sweep lanes (`subagent_explore` or `dev-team-frontend` in read-only mode per model routing) for evidence capture; the UI/UX critique judgment goes to `dev-team-qa-expert` or `dev-team-adjudicator` (swe-2-1-high).

### 2. Performance audit

web.dev-style measurement plus static anti-pattern sweeps. **A measurable baseline comes before any recommendation** — no baseline, no findings, only hypotheses (labeled as such).

- **Metrics:** LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1 (or the project's recorded budget). Measure with real tooling (Playwright trace / performance timing / the browser's own metrics) against the running app; record raw numbers in evidence.
- **Frontend sweep:** `vercel-react-best-practices` anti-pattern review — unnecessary re-renders, oversized client payloads, missing code-splitting, waterfall fetching.
- **Database review:** `supabase-postgres-best-practices` query/index review **where a DB exists** — N+1 queries, missing indexes, unbounded fetches. Skip cleanly if the project has no DB layer.
- **Root cause:** `systematic-debugging` for any metric that misses budget — find the cause, don't just report the number.
- **Lanes:** measurement/evidence lanes (`dev-team-performance` profile exists for advisory perf review — it is read-only advisory by charter); static-analysis lanes via `subagent_explore` with the named helper skills; root-cause judgment via `dev-team-qa-expert` or `dev-team-adjudicator`.

### 3. Invariant / property audit

Mines bug history and code for implicit invariants, classifies existing test coverage, and proposes property tests.

- **Mining:** read the bug ledger / `BLOCKERS.MD` history / fixed-bug records plus the code itself for invariants nobody wrote down ("this list is always sorted", "user can only see own rows", "this sum never goes negative").
- **Coverage classification:** for each candidate invariant, classify existing test coverage: proven / partially covered / untested / contradicted.
- **Property-test proposals:** each proposed test must be **shown able-to-fail** — run it against the pre-fix code or a deliberately broken variant and capture the failure, per `_shared/delusional-contract.md` shape 3. A proposed test that has never been seen to fail is a hypothesis, labeled as such.
- **Lanes:** mining/recon via `subagent_explore` or `dev-team-recon`; coverage judgment and test-design proposals via `dev-team-qa-expert` / `dev-team-adjudicator`; helper skills `fp-check`, `test-reliability`, `tdd` may be invoked inside lanes where relevant.

### 4. Security audit

Read-only security review of the target's changed or exposed surface.

- **Scan:** `semgrep` skill for SAST-style pattern scanning; `sharp-edges` for framework/runtime sharp edges; `fp-check` for false-positive triage discipline.
- **Dependencies:** `supply-chain-risk-auditor` for dependency/supply-chain risk.
- **Judgment:** `dev-team-security` (swe-2-1-high) does the OWASP/STRIDE adjudication of raw scan output — semgrep output is noise until triaged; every reported finding needs a verdict (real / false-positive / accepted-risk) with evidence.
- **Scope rule:** audit what the target exposes — auth, RBAC boundaries, injection surfaces, secrets handling, user-input paths. Do not report theoretical issues with no reachable path; label unreachable concerns as informational.

### 5. Delusional playbooks

Ambitious specs executed under `_shared/delusional-contract.md` — read that file; it is the binding contract. Four canonical shapes:

1. **Performance hillclimb** — "100x faster": named metric, measured baseline, equivalence-checked outputs, keep-or-revert.
2. **Deletion / refactor** — "delete half the code": size metric + unmodified test suite + proof removed code was dead.
3. **Property-test backfill** — "every bug → property test": each test shown able-to-fail.
4. **Invariant discovery** — "find implicit invariants": read-only discovery; each invariant proved or counterexampled.

Each playbook run fills the full contract (target, baseline, hard invariant, proof bar, honest floor, scope boundary, approval point) **before dispatch**, and stops at its `APPROVAL POINT` for founder sign-off. Non-production targets only for anything that mutates; hillclimb/deletion lanes that touch code are dispatched to the owning engineer profiles (`dev-team-performance`, `dev-team-backend`, `dev-team-frontend`) as normal fix lanes — the audit skill writes the contract and judges the result, it does not implement.

### 6. Prose audit

Agent-facing markdown — `AGENTS.md`, skill files, rules files, canon docs — is a liability when it restates what code, tests, or lint could enforce: every redundant line is context the agent pays for on every run, and prose drifts from code silently. Reference procedure: `_shared/pstack/no-prose.md` (being added concurrently — read it before running this audit type).

- **Inventory:** every claim in the project's agent-facing docs, enumerated claim-by-claim in a lane's evidence file — not skimmed.
- **Classify** each claim into exactly one bucket:
  - **restates-code** — the code/tests already say it → propose deletion.
  - **mechanically-enforceable** — a lint, test, or CI check could enforce it → propose the enforcement *and* the prose deletion (prose kept until enforcement lands).
  - **irreducible-judgment** — genuinely requires agent judgment → keep, but propose compression to the shortest form that still carries the judgment.
- **Blinded ablation before deleting anything load-bearing:** where feasible, run the agent on a representative task with and without the candidate passage and compare outcomes. If the agent performs no worse without it, the passage was not earning its context → deletion is justified. Record the ablation evidence in the lane's evidence dir.
- **Findings as proposals, never auto-applied:** prose audit output is a findings report with proposed edits — canon doctrine and `AGENTS.md` changes go through the normal adjudication/proposal path like every other audit fix. The audit skill does not edit these docs.
- **Lanes:** inventory/classification via `subagent_explore` or `dev-team-recon` (utility tier); ablation design and judgment via `dev-team-qa-expert` / `dev-team-adjudicator`.

### 7. Skill eval (prune-or-keep)

Skills must earn their context — they get pruned when they don't. This is a **manual cadence** audit (e.g. per quarter, or when the skill list grows), not a per-sprint check.

- **Procedure:** pick one skill → devise a small representative task that exercises what the skill claims to do → run a blind A/B: one agent with the skill loaded, one without → score both outputs against a written rubric by a judge who does not know which output is which → record a keep/prune recommendation with the rubric scores and the task used as evidence.
- **Judge blindness is load-bearing:** the scoring lane must not know which output came from which condition; anonymize outputs before scoring.
- **Output:** one recommendation per skill evaluated — `keep`, `prune`, or `revise` — each with evidence, recorded in the run's `FINDINGS.md`. Pruning itself is a separate proposal routed through the normal fix path; the audit recommends, it does not delete skills.
- **Lanes:** task design and A/B execution via `subagent_explore` / `dev-team-recon`-style utility lanes (the agent-under-test can be `subagent_general`); rubric scoring via a judgment-tier lane (`dev-team-qa-expert` / `dev-team-adjudicator`) kept blind to condition.

## FORMAL-VERIFICATION TRIGGER

When an audit surface involves **races, state machines, parsers, money/math invariants, or high-blast-radius concurrency**, the audit **MAY recommend formal verification** — TLA+/Lean-style model checking of the specific property in question. This is a **documented gate, not a capability**: the tooling is heavy and is adopted only per explicit decision.

- **The trigger must name the specific property** (e.g. "no two concurrent checkouts oversell the last unit") and **why empirical tests are insufficient** (the failure needs an interleaving/property tests can't reach, the state space defeats example-based coverage, a money invariant must hold under all inputs).
- **Reference, not vendored:** upstream pstack has a `create-formal-verification-skill`; it is **NOT currently vendored** in this repo. A recommendation names the property and the gap — adoption is a separate explicit decision, never an automatic follow-on.
- Findings of this kind are reported as `hypothesis`-class proposals with the named property and insufficiency argument in EVIDENCE, routed for adjudication like any other finding.

## DISPATCH

Background-only dispatch — every lane uses `run_subagent(is_background=true)`; collect with `read_subagent(agent_id=...)`. Never `Agent(subagent_type=...)`, never foreground.

**Lane briefs must carry:**
- The role charter (the `dev-team-*` profile supplies its own charter — paste the profile's task instructions, not a duplicate).
- Intended model from `_shared/model-routing.md` as guidance (tiers, not pins): evidence/recon/measurement lanes → TIER_UTILITY (`swe-2-flash-medium`: `dev-team-recon`, `dev-team-classifier`, `subagent_explore`); static sweeps and test design → TIER_ENGINEER (`swe-2-flash-high`); all judgment — UI/UX critic, security adjudication, invariant/property judgment, delusional-contract adjudication → TIER_JUDGMENT (`swe-2-1-high`: `dev-team-qa-expert`, `dev-team-security`, `dev-team-adjudicator`, `dev-team-architect`). Fix *proposals* are routed by the orchestrator afterward to `dev-team-frontend` / `dev-team-backend` / `dev-team-db` / `dev-team-performance` — audit lanes themselves own no product files.
- **File ownership:** audit lanes own nothing but their evidence subdirectory under `.devin/audit/<date>/<run-id>/`. State this explicitly in every brief — "you may write ONLY under `<evidence-dir>`; product code is read-only."
- **Acceptance target:** what "done" looks like for the lane (e.g. "screenshots at 3 widths + console log captured", "semgrep JSON output saved to evidence dir", "each candidate invariant has a coverage classification").
- **Context:** canon-doc summaries, `DECISIONS.MD` binding decisions, prior findings from this run's ledger.

**Parallelism:** dispatch all independent lanes in one message. Sequential only when (a) a lane needs another lane's output first (baseline measurement before a hillclimb recommendation), or (b) two lanes would write the same evidence file — give each lane its own subdirectory to avoid even that.

**Helper skills** (at `~/.agents/skills/` or the host's skills home — use ONLY these valid names): `webapp-testing`, `design-taste-frontend`, `accessibility-testing`, `vercel-react-best-practices`, `supabase-postgres-best-practices`, `systematic-debugging`, `bug-reproduction`, `semgrep`, `sharp-edges`, `test-reliability`, `fp-check`, `ai-bug-triage`, `risk-based-testing`, `diagnosing-bugs`, `tdd`, `ai-research-explore`. Never use `to-prd`, `frontend-design`, `ui-ux-pro-max`, `web-design-guidelines`, `caveman`, or any `trnkey-*` name.

## FINDINGS FORMAT

Every finding in `FINDINGS.md` and in the returned report carries:

```
SEVERITY: SEV1 | SEV2 | SEV3  (UI/UX); or audit-type-appropriate rank
LOCATION: file path / route / component / endpoint
EVIDENCE: command output, screenshot path, DOM snapshot, or log excerpt — REQUIRED
PROPOSED FIX: concrete change description + owning profile (dev-team-frontend / backend / db / performance / qa)
STATUS: verified-with-repro | hypothesis
```

- **A finding without reproduction evidence is a hypothesis** — label it `hypothesis`, never report it as a defect. For UI findings the screenshot/DOM capture IS the reproduction; for perf findings the measured numbers ARE the reproduction; for security findings the reachable-path trace IS the reproduction.
- **Decision conflicts** are reported separately: finding + the `DECISIONS.MD` entry it contradicts + recommended action (change code / change decision / leave as-is).
- **Deduplicate** across lanes before reporting (the same root cause found by two lanes is one finding — `ai-bug-triage` fingerprinting may be used inside the adjudication lane).

## RULES

1. **Read-only on product code.** Audit lanes and this skill write only under `.devin/`. Fixes are proposals routed by the orchestrator to owning engineer profiles through the normal lane machinery — the audit skill ends at the report.
2. **Non-production targets only for anything that mutates.** UI sweep lanes may create test data only on local/dev targets; never point a mutating audit at production. Read-only audits of any reachable target are fine.
3. **Canon docs first.** The eight canon docs are read (or delegated-read) before any dispatch; `DECISIONS.MD` adjudicates intended-vs-bug.
4. **Evidence or it's a hypothesis.** No finding ships without captured evidence; unevidenced observations are labeled `hypothesis`.
5. **Baseline before recommendation.** Performance findings require measured numbers captured before the audit proposes anything.
6. **Proof bars must be able-to-fail.** Any test, benchmark, or check proposed or executed under this skill is demonstrated able-to-fail (run against known-bad input) or explicitly labeled unproven.
7. **Honest floor is reported.** Delusional playbooks report the honest floor when the full target isn't reached — never hidden, never rounded up.
8. **Clean up.** Close every browser preview, Playwright instance, and local server this run started. Audit lanes close their own browser handles on every exit path including failure; the orchestrator sweeps orphans at run end.
9. **Background-only, parallel dispatch.** All lanes `is_background=true`, all independent lanes in one message.
10. **State under `.devin/`.** `.devin/audit-state.md` + `.devin/audit/<date>/<run-id>/` — nothing under `.claude/` or `.trnkey/`.
