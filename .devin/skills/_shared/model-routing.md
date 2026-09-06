# Model routing policy (Devin CLI)

## Tier table (free models only)

| Tier | Roles | Devin model | Model ID | Profile |
|------|-------|-------------|----------|---------|
| TIER_ARCHITECT | Architect, Security | GLM-5.2 High (free) | glm-5-2 | subagent_general |
| TIER_EXPERT | Expert QA (escalation) | GLM-5.2 High (free) | glm-5-2 | subagent_general |
| TIER_ADJUDICATOR | QA/E2E adjudicator-strategist | GLM-5.2 High (free) | glm-5-2 | subagent_general |
| TIER_ENGINEER | Backend, DB, AI/ML, Frontend, QA, DevOps, Docs, Performance, Researcher, Rollback | SWE-1.7 Medium (free) | swe-1-7-medium | subagent_general |
| TIER_UTILITY | Classifier, Recon | SWE-1.7 Medium (free) | swe-1-7-medium | subagent_explore |

## Concurrency

Devin CLI has no hard concurrency cap on background subagents. Dispatch every independent lane in one message. Background subagents (run_subagent with is_background=true) run concurrently and return agent_ids immediately. Results arrive as completion notifications. Use read_subagent(agent_id=...) to retrieve any straggler.

## Model pinning constraint

The run_subagent tool takes a profile (subagent_explore or subagent_general), NOT a model parameter. Model selection is inherited from the session or chosen by Devin's routing. Each lane brief should state the intended model as guidance ("this role is intended for swe-1-7-medium"). The user picks the session model at runtime based on the task.

## Tool replacements (Trnkey -> Devin)

| Trnkey tool | Devin equivalent |
|-------------|-----------------|
| Agent(subagent_type=, model=) | run_subagent(profile=, is_background=true) |
| CronCreate / CronDelete | prose stop-conditions, manual boundary checks |
| /goal | prose stop-conditions in skill body |
| PushNotification | prose report |
| TaskList / TaskOutput | read_subagent(agent_id=) |
| StructuredOutput | text return |
| ToolSearch | fixed tool set (none) |
| Workflow | multiple run_subagent calls in one message |
| Claude Chrome extension | browser_preview / webapp-testing skill |
| claude plugin / claude-mem | devin plugins / skip |

## State paths

All project state goes under .devin/ (not .claude/ or .trnkey/):
- Sprint state: .devin/sprint-state.md
- Sprint plan: .devin/sprint-plan.md
- Sprint DoD: .devin/sprint-DoD.md
- Sprint lessons: .devin/sprint-lessons.md
- Sprint rollback: .devin/sprint-rollback.md
- Sprint report: .devin/sprint-REPORT.md
- Sprint blocked: .devin/sprint-BLOCKED.md
- E2E config: .devin/e2e-config.md
- E2E state: .devin/e2e-state.md
- QA config: .devin/qa-config.md
- QA state: .devin/qa-state.md
- DFSS venv: .devin/dfss/.venv
- Auth sessions: .devin/auth/
