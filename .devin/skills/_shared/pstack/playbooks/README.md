# pstack playbooks — compressed reference

Vendored index of the Cursor-agnostic subset of `pstack/skills/poteto-mode/playbooks/` (cursor/plugins, MIT, © 2026 Lauren Tan; see `../UPSTREAM.md`). Each entry compresses the upstream playbook to purpose, ordered steps, and done-predicate guidance. Where upstream says "the control skill" (Cursor UI/CLI drivers), substitute the Devin equivalent: `browser_preview`/`webapp-testing` for UI, direct CLI invocation for CLIs, `run_subagent` for subagent dispatch, `model-routing.md` tiers for per-role model choice.

## Investigation

**Purpose:** read-only question answering — produce a cited explanation or a recommendation, never a code change.

**Steps:**
1. Trace the code the question is about (route motivation questions through a "why" trace).
2. Output the investigation shape: Overview / Key Concepts / How It Works / Where Things Live / Gotchas — or a recommendation with a tradeoffs table for decision questions.
3. Apply `../unslop.md` to the reply.

**Done when:** the answer cites real `file:line` evidence and states a real judgment, pushing back if the premise is wrong. If the investigation precedes a code change, hand back and re-route to Bug fix or Feature. No PR, no subagents unless the trace needs them.

## Bug fix

**Purpose:** fix a confirmed defect with every shipped line tracing to runtime evidence — no "might help" belt-and-suspenders.

**Steps:**
1. Reproduce it yourself on the matching surface. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires. Ask the user only with a stated, specific reason the surface cannot reach the target.
2. Binary-search the cause: seed hypotheses from a trace of the affected subsystem and regression history, rule them out until one survives. Add instrumentation and read actual state rather than guessing; drive long hunts with an automated loop.
3. Confirm the surviving mechanism with runtime evidence before planning. If the fix crosses a function boundary, run an architect pass first.
4. Implement via a subagent with a tight scope (engineering tier per `../model-routing.md`).
5. Verify on the same surface — the original repro now passes. Unit tests show branch behavior, not bug absence.
6. Stage commits so the failing repro lands before the fix.

**Done when:** failing-then-passing repro output is pasted verbatim in the reply, plus what was broken, root cause, fix, and how it was verified.

## Perf hillclimb

**Purpose:** sustained, iterative improvement of one measurable thing against a target — one change, one measurement, keep or revert. (A one-off perf fix is Perf issue; this is the loop.)

**Steps:**
1. Ground the workload and architecture before choosing the metric: trace the target, name the realistic workload dimensions that move the result, pick a case that reproduces the complaint. Fix one metric, the direction that counts as better, and a checkable stop predicate pairing a target with a floor on attempts.
2. Build the measurement harness, prove its sensitivity on contrasting workloads, then freeze it. One repeatable command emits the metric, sampled enough to clear noise. Record baseline and a green regression gate before any change.
3. Open a decision log (`decision.tsv`: id, hypothesis, change, before, after, delta, tests, verdict, note), gitignored, one row per attempt.
4. Loop, one hypothesis per iteration: each hypothesis names a specific mechanism grounded in the architecture model, not "try memoizing something". Hand each change to a subagent; measure before and after with the frozen harness and run the gate. Accept only when the metric moves past noise and the gate stays green; otherwise revert in full. One commit per accepted fix.
5. Push past the first plateau: on a stall, pivot category, combine near-misses, or go more radical before concluding. Correctness and simplicity outrank the number.

**Done when:** the stop predicate is met or remaining ideas are marginal and not worth their cost — never relax the predicate to meet it. Reply with metric/target, baseline-to-final delta, iterations kept vs reverted, accepted fixes on one line each, and the decision-log path.

## Runtime forensics

**Purpose:** diagnose a live-process problem — the deliverable is a cited diagnosis, not a fix.

**Steps:**
1. Capture the live signal on the matching surface: CPU profile for a spin, heap snapshot for a leak, trace for a visual glitch. A real artifact, not a guess.
2. Reduce the artifact to the smoking gun (hot function, retainer chain, loop firing without input). Parse large artifacts in a subagent; keep the reduced finding in the main thread.
3. Prove the mechanism before believing it: inject instrumentation or hotfix the live process to confirm cheaply.
4. Map the finding back to source: file, symbol, the line that allocates or schedules.

**Done when:** the reply names the signal captured, the reduced finding, how the mechanism was proven, and the source location with artifact paths. No fix unless asked — hand back to Bug fix or Perf once the cause is known.

## Prototype

**Purpose:** answer a design decision cheaply — the prototype is a throwaway instrument; the real build follows Feature. The one place where "smallest change" and the verification bar invert: speed over polish, no planning.

**Steps:**
1. Scope the decision the prototype exists to make (which layout, interaction, density, or behavior/timing). No decision means no prototype — route to Feature.
2. Gather references when the design space is open (prior art, moodboard); skip when the direction is set.
3. Build throwaway in an isolated scratch dir, separate from production source: vanilla HTML/CSS/JS or the lightest stack that renders the idea for visual decisions; the smallest script that exercises the question for behavioral ones. No production framework, no tests, no abstractions.
4. When comparing alternatives, put them behind one switcher, each variant labeled.
5. Verify on the matching surface: screenshot each variant and drive the interaction for visual decisions; observe the actual timing/output/render for behavioral ones. The observation is the test.
6. Present alternatives, tradeoffs, and a recommendation.

**Done when:** the reply lists variants explored, the evidence, tradeoffs, recommendation, and scratch path — stated plainly as throwaway. Hand the chosen direction to Feature (or architect) for the real build.

## Visual parity

**Purpose:** pixel-exact equivalence during a UI migration — the baseline is the spec and is never touched.

**Steps:**
1. Establish the baseline first, before any migration: a visual regression harness that screenshots the current component across its states, plus the target when matching two implementations. No baseline, no parity claim.
2. Hold the anti-shortcut clauses: no harness modifications, no baseline tampering, no component restructuring to make a diff pass. If the baseline looks wrong, stop and ask.
3. Migrate one component at a time; shared primitives migrate first as a blocking phase. Parallelize across worktrees with one owner per component.
4. Verify each component against its baseline via image diff on the real rendered surface. A nonzero diff is a fail — investigate the pixel delta and iterate until zero.

**Done when:** every migrated component reports a zero diff against baseline, the harness location is named, and what's left is stated.

## Pause safely

**Purpose:** leave a clean, resumable stop — a checkpoint a cold-start agent can pick up. Explicit only: on "keep going" or "going to bed, keep going", do not pause.

**Steps:**
1. Stop at a safe boundary — finish or back out of the current atomic step; start nothing new; cancel nested subagents.
2. Take no irreversible action to pause: no PR, no push, unless one was already out.
3. Make the work durable: commit uncommitted edits as one clear `wip:` commit on the current branch. If the tree is broken, say so in the commit body in one line.
4. Write the resume note off-context: intent, what you were doing, progress and what's verified, current state, next steps, key files, gotchas. Point at any show-me-your-work trail instead of duplicating it.

**Done when:** the reply states where you are in the loop, what's on disk versus still in your head (paths, no diff dumps), commits made and whether the tree is clean, and the first action on resume. This is a pause, not a final report.

## Session pickup

**Purpose:** resume prior work from its trail — read it, don't redo it.

**Steps:**
1. Locate the prior trail: the session narrative or transcript the caller supplies, a pushed branch, or a Devin state file under `.devin/`. Read the overview and last entries first, then scan back for decision points. Parse a long trail in a subagent and keep the reduced timeline in the main thread.
2. Reconstruct operational state: branch and worktree, what already landed (`git log`, `git diff` against base), open todos, decisions made. The prior trail is authoritative input — resist re-deriving it.
3. Diff done vs pending: compare what shipped against what was planned, name the resume point, do not re-run completed work.
4. Route the remaining work to the matching playbook and pick the verdict: continue execution, ship a finished recommendation, ratify or override a prior conclusion, or postmortem a failed run.
5. Verify the inherited claims against the original goal on the real artifact — a passing prior self-report is not proof.

**Done when:** the reply states where the prior agent stopped, what was inherited vs redone (ideally nothing redone), the resume point, and the outcome.

## Multi-phase plan

**Purpose:** produce the plan, not the code — a checklist an owner runs box by box and the operator audits from evidence.

**Steps:**
1. Skip the plan when the change is one or two files with an obvious approach — say so and stop.
2. Settle open questions by prototype before writing; ask the operator only about a product or preference call no run can settle.
3. Write the plan file: open with what changes, the PR ids in landing order, and the dependency graph (which PRs are independent, which wait for which, which files each may touch). One section per PR: checkboxes for dependencies, files edited, the one change, the result you see, and its verification.
4. Tests alone are not sufficient verification — a PR is verified only when its unit, live, and perf boxes are all checked. Each live box drives the real surface with a concrete scenario and pass predicate; the perf box names the metric, the probe, the trunk baseline, and the failing number. A PR that changes an interaction waits for operator review before merge.
5. Hand back the plan path and stop.

**Done when:** execution has not started — the plan path, PR ids with dependencies and the review-gated set, and what stays unproven are reported. Execution starts on the operator's explicit go.

## Shipping

**Purpose:** land only verified work — verify each PR independently, land the contiguous verified run from the bottom, then keep hands off the stack.

**Steps:**
1. Resolve the forge (`gh` by default; Devin has no Origin CLI). Verify each PR independently before it lands: one verifier per PR, dispatched as a `run_subagent` lane that did not write the code, drives the change the way a user would on the matching surface, and posts PASS / PASS+NOTES / FAIL on the PR. Green CI and approving bot reviews are not verdicts.
2. Land only the contiguous verified run rooted at the bottom: walk up from the lowest unmerged PR and stop at the first without a passing verdict. A verified PR above an unverified one waits. A PR whose branch neither holds nor needs the blocked code can move onto trunk and land on its own after a fresh verdict.
3. Re-check that verdicts still describe the code: compare `git patch-id` at the verdict SHA with the current head before trusting an older verdict; a chain rebase moves every PR above it to a new SHA without failing any check. Rerun lanes with no build output (dev servers) and anything else that drifted.
4. Land bottom-up, one PR at a time: merge the run's lowest unmerged PR, read it back for the result (a merge command can report success when a queue only queued it). Arm auto-merge only on a PR whose verdict covers its current head. After a merge lands, retarget the dependent PR to trunk, move its patch onto the merge result, and push with `--force-with-lease`.
5. Leave the stack alone while it lands — a merge lands whatever its branch and base hold at that moment. Watch until the ceiling reports merged.
6. Stop at the ceiling; extending the run takes new verdicts — a new pass through step 1.

**Done when:** the reply names the verified run and its ceiling, each PR's verdict and who produced it, what landed and how it was confirmed, and what the next gap needs.

## Skipped upstream playbooks (and why)

- **autopilot-full / autopilot-stack / autonomous-run** — built around Cursor cloud agents and unattended Cursor loops; Devin's equivalent is the orchestrator's rolling `run_subagent` dispatch plus the devin-sprint/devin-e2e/devin-qa skills, which own their own autonomy contracts.
- **worktree-cleanup** — Cursor worktree/git-worktree mechanics don't map to Devin's file-ownership lane model; lanes own disjoint files in one tree.
- **babysit, opening-a-pr, eval, feature, refactoring, perf-issue, trace-forensics, authoring-a-skill** — not vendored in this pass (scope). `perf-issue` and `eval` are referenced by entries above; fetch `pstack/skills/poteto-mode/playbooks/<name>.md` upstream if a lane needs the full text. `trace-forensics` and `eval` remain the natural companions to Runtime forensics and the no-prose ablation.
