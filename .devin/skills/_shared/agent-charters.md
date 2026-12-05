# Agent charters — legacy index

**The canonical charters now live in `.devin/agents/dev-team-*.md`** (sixteen profiles, each with a pinned `model:`). This file is kept only for backward compatibility — skills should dispatch `run_subagent(profile="dev-team-<role>", ...)` and let the profile supply the charter. Do not paste charter text from this file; it is no longer maintained and will drift.

| Profile | Tier | Role |
|---|---|---|
| `dev-team-adjudicator` | `swe-2-1-high` | QA/E2E adjudicator-strategist |
| `dev-team-aiml` | `swe-2-flash-high` | AI/ML engineer |
| `dev-team-architect` | `swe-2-1-high` | Lead architect — plans, contracts, atoms |
| `dev-team-backend` | `swe-2-flash-high` | Backend developer |
| `dev-team-classifier` | `swe-2-flash-medium` | Spec/round classifier |
| `dev-team-db` | `swe-2-flash-high` | Database manager |
| `dev-team-devops` | `swe-2-flash-high` | DevOps engineer |
| `dev-team-docs` | `swe-2-flash-medium` | Docs engineer / knowledge graph |
| `dev-team-frontend` | `swe-2-flash-high` | Frontend developer |
| `dev-team-performance` | `swe-2-flash-high` | Performance engineer |
| `dev-team-qa` | `swe-2-flash-high` | QA engineer |
| `dev-team-qa-expert` | `swe-2-1-high` | Expert QA (escalation-only) |
| `dev-team-recon` | `swe-2-flash-medium` | Project recon |
| `dev-team-researcher` | `swe-2-flash-medium` | Tech/market researcher |
| `dev-team-rollback` | `swe-2-flash-high` | Rollback engineer |
| `dev-team-security` | `swe-2-1-high` | Security reviewer |

Ad-hoc lanes with no profile (Converge, Reflector, Triage, Deploy, smoke checks, DFSS analysts) dispatch as `subagent_general` or `subagent_explore` with the brief inline; intended model per `_shared/model-routing.md`.
