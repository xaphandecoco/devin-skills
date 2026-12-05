# pstack principles — named reasoning principles

Vendored index of the `principle-*` leaves under `pstack/skills/` in cursor/plugins (MIT, © 2026 Lauren Tan; see `../UPSTREAM.md`). Upstream ships **17** leaf skills at the pinned commit — not 24; the count in the vendoring brief was off.

These are **reasoning principles, not rules**: agents cite the ones that shaped a decision and name the specific choice each changed. Per the upstream poteto-mode contract, cite only principles whose leaf text you actually read this session — in Devin, read the leaf at `https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/principle-<name>/SKILL.md` or keep a local copy; the one-line summaries below are for routing, not citation.

## Core

| Principle (`principle-*`) | One-line principle | When it applies |
| --- | --- | --- |
| `laziness-protocol` | Consolidate decisions behind one source of truth; minimize the diff — fewer lines beat elegant boilerplate. | Refactoring, sizing a diff, tempted to add abstractions, layers, or signal threading. |
| `foundational-thinking` | Get the data shape right before logic; scaffold what every later phase needs first. | Before writing logic: core types and data structures, scaffold-vs-feature sequencing, what concurrent actors share. |
| `subtract-before-you-add` | Remove dead code, redundant validators, and stubs first, then build on the simpler base. | Sequencing an addition, refactor, or rewrite. |
| `attack-the-premise` | Two fixes sharing one premise failing the same gate means suspect the premise — write it down and test it before the next fix. | Repeated failures on the same check. |
| `minimize-reader-load` | Collapse layers that only forward; shrink mutable state scope; name invariants once at the boundary. | Reviewing or shaping code that's hard to trace. |
| `exhaust-the-design-space` | For novel interactions or architectural decisions with no precedent, build 2–3 competing prototypes and compare before committing. | A novel UI interaction, product design decision, or architecture with no precedent in the codebase. |
| `experience-first` | When convenience conflicts with user delight, choose delight — the user is whoever consumes the work (end user, importing colleague, next maintainer). | Product, UX, or feature-scope tradeoffs. |
| `build-the-lever` | Build the tool that does or proves the work (codemod, script, generator) instead of working by hand; commit it when the work outlives the session. | Any non-trivial work — edits, migrations, analyses, checks. |

## Architecture

| Principle (`principle-*`) | One-line principle | When it applies |
| --- | --- | --- |
| `model-the-domain` | Encode the domain in a structure (state machine, typed model, table/registry, reducer, normalized collection) instead of scattered conditionals. | Stateful logic, or code that branches a lot or repeats a shape assumption across files. Don't force it on boring local code. |
| `boundary-discipline` | Validate, narrow types, and handle errors where data crosses a system boundary; trust internal types, keep business logic pure. | Wiring validation, error handling, or framework adapters. |
| `type-system-discipline` | Make illegal states unrepresentable: brand semantic primitives, parse external data at boundaries, derive types from authoritative schemas, exhaust variants. | Designing types or a signature in any statically-typed language. |
| `sequence-verifiable-units` | Break work into small units that each end in a checkable state; verify each before the next, and order delivery so the sequence proves itself. | Multi-step work (sweeps, migrations, runs of similar edits) and how commits/PRs stack. |

## Verification

| Principle (`principle-*`) | One-line principle | When it applies |
| --- | --- | --- |
| `prove-it-works` | Verify against the real artifact — run the feature, read the actual value, inspect the diff — not a proxy, self-report, or "it compiles". | After a task, before declaring done. |
| `fix-root-causes` | Trace each symptom back to the first place the system went wrong and fix it there; a guard is a fix only when the state it handles is legitimate. | Debugging. Reproduce first; find every place with the same fault. |
| `explain-the-number` | Write the decision before measuring; name the limiter from a profile, rule out what else the number could measure, keep run count and spread with the number. | Before trusting, reporting, or acting on any measured number — speedup, regression, throughput, latency, eval result. |
| `test-behavior-not-implementation`* | Assert what the code's users can observe, so the test fails when that behavior breaks and keeps passing when only the internals change. | Writing, changing, or keeping a test. *Referenced by upstream poteto-mode; leaf directory not present at the pinned commit — treat as guidance, not a citable leaf. |

## Delegation and meta

| Principle (`principle-*`) | One-line principle | When it applies |
| --- | --- | --- |
| `guard-the-context-window` | Route bulk to subagents and keep summaries in the main thread; size phases and cap scope. | Context fills up: large outputs, long files, repeated reads, fan-out planning. |
| `never-block-on-the-human` | Proceed on reversible work, present the result, let the human course-correct; only irreversible writes pause. | Tempted to ask "should I do X?" on reversible work. |
| `encode-lessons-in-structure` | When you catch yourself writing the same instruction a second time, encode it as a lint, flag, runtime check, or script instead of more text. Corollary: if the fix is structural, only use the structural fix. | A recurring correction or repeated instruction. |

## Example citation (Devin form)

> "Chose to inline the wrapper rather than keep it — **principle-minimize-reader-load**: the function had one caller and added a layer between the question and the answer."

Adaptation notes: upstream leaves carry `disable-model-invocation` frontmatter (meaningless here — dropped). Several upstream principles named in poteto-mode (`outcome-oriented-execution`, `redesign-from-first-principles`, `separate-before-serializing-shared-state`, `migrate-callers-then-delete-legacy-apis`, `make-operations-idempotent`) have no leaf directory at the pinned commit either — they exist as prose principles only. `test-behavior-not-implementation` likewise. Where a leaf is missing, cite the principle by name with this file as the reference, or fetch the leaf before citing.
