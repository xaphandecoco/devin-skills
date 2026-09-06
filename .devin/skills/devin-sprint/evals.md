# Devin-Sprint Evals

Binary (yes/no) self-checks. Phase 8.5's Reflector scores every check below against **this run's own artifacts** — never a subjective quality judgment. A check either has evidence in an artifact or it doesn't. Each FAIL becomes a lesson candidate (see `lessons/README.md`); repeated FAILs become a promotion proposal (see `proposals/README.md`).

Format (one entry per check):
```
- id: <phase>.<slug>
  agent: <dev-team-* name or phase>
  check: <a yes/no question answerable from run artifacts>
  source: <where to look — report file / state field / verdict>
```

---

## Architect (Phase 2)

- id: 2.dod-visual-criteria
  agent: dev-team-architect
  check: Does the DoD contain a "Visual acceptance criteria" subsection?
  source: .devin/sprint-DoD.md

- id: 2.file-ownership-disjoint
  agent: dev-team-architect
  check: Is the file-ownership map disjoint (no two same-wave agents assigned the same file)?
  source: Architecture output recorded in .devin/sprint-state.md / architect return

## Frontend (Phase 3)

- id: 3.async-ui-states
  agent: dev-team-frontend
  check: Does every async UI operation implement loading, error, and empty states per the DoD's Visual acceptance criteria?
  source: QA report cross-referenced against .devin/sprint-DoD.md Visual acceptance criteria

## QA (Phase 4)

- id: 4.qa-verdict-per-item
  agent: dev-team-qa
  check: Is a PASS/FAIL verdict listed per DoD item?
  source: QA report

- id: 4.qa-fail-repro
  agent: dev-team-qa
  check: Does every FAIL verdict include reproduction steps?
  source: QA report

## DevOps (Phase 4)

- id: 4.devops-verdict
  agent: dev-team-devops
  check: Did DevOps report a PASS/FAIL with migrations applied and new env vars documented?
  source: DevOps report

## Security (Phase 4)

- id: 4.security-verdict
  agent: dev-team-security
  check: Did Security emit a literal PASS or BLOCK verdict (not an ambiguous or partial statement)?
  source: Security report

- id: 4.security-severity-tagged
  agent: dev-team-security
  check: Is every Security finding severity-tagged?
  source: Security report

## Deploy (Phase 5)

- id: 5.deploy-safe-target
  agent: phase-5
  check: Was the deploy target the intended one (test/staging by default, prod only if the spec explicitly named it)?
  source: .devin/sprint-state.md deploy_target field + deploy agent return

## Visual gate (Phase 6)

- id: 6.visual-real-pass
  agent: phase-6
  check: Is the overall verdict a real "VISUAL: PASS" backed by screenshot evidence (not BLOCKED, not assumed or skipped)?
  source: Visual-critic return

## Docs (Phase 8)

- id: 8.graphify-artifacts
  agent: dev-team-docs
  check: Were graphify knowledge-graph artifacts (nodes/edges) produced this run?
  source: Docs/Graph agent return

- id: 8.pr-draft-present
  agent: dev-team-docs
  check: Is a PR description draft present in the docs output?
  source: Docs/Graph agent return

## Intake (Phase 1.5)

- id: 1.5.intake-grilling-recorded
  agent: phase-1.5
  check: When INTAKE ran, is there a full record of the founder's grilling answers, and does every requirement in the resulting Definition of Done trace back to either the original task list or a recorded answer?
  source: .devin/sprint-intake.md cross-referenced against .devin/sprint-DoD.md

## Plan gate coverage (Phase 2b / 1.5d)

- id: 2b.plan-gate-coverage
  agent: dev-team-architect
  check: Does every requirement ID in the Definition of Done have at least one atom whose Satisfies: line names it, with no atom citing a requirement ID that does not exist?
  source: .devin/sprint-DoD.md cross-referenced against .devin/sprint-plan.md

## Converge (Phase 7.5)

- id: 7.5.converge-all-built
  agent: phase-7.5
  check: Did Converge return BUILT for every requirement ID, with no PARTIAL or MISSING left unresolved before Phase 8 ran?
  source: .devin/sprint-state.md converge field + Converge agent return

## Loop health (Phase 7)

- id: 7.loop-count-bounded
  agent: phase-7
  check: Is loop_count <= 5?
  source: .devin/sprint-state.md loop_count field

- id: 7.expert-qa-resolved
  agent: phase-7
  check: Was every Expert QA escalation recorded in state actually resolved (the escalation ran to completion, nothing left dangling)?
  source: .devin/sprint-state.md expert_qa_active field + the phase it names