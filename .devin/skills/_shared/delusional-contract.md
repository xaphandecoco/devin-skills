# Delusional contract — the shared spec shape for ambitious work

Every "delusional" prompt — an ambitious goal that sounds impossible — gets rewritten into this structure **before any execution**. `devin-sprint` intake uses it when a spec is ambitious enough to need a proof harness; `devin-audit` uses it verbatim for the delusional playbooks (performance hillclimb, deletion wave, property-test backfill, invariant discovery). If a spec cannot fill every field honestly, it is not ready to dispatch.

```
DELUSIONAL TARGET: falsifiable ambitious goal (numbered, checkable)
MEASURABLE BASELINE: real command + captured output BEFORE changes
HARD INVARIANT: behavior/API/RBAC/journey that must not break
PROOF BAR: benchmark, test, equivalence harness, or formal check that can FAIL
HONEST FLOOR: minimum acceptable result if the full target is impossible
SCOPE BOUNDARY: what is explicitly out of scope
APPROVAL POINT: where the founder must approve before dispatch
```

## Rules

1. **The proof bar must be shown able-to-fail.** A harness that cannot fail proves nothing. Before trusting it, either run it against the pre-change code and watch it fail, or explain concretely why it cannot (e.g. the check is a type system, not a runtime test). If the proof bar cannot be made to fail on a known-bad input, it is not a proof bar — fix the harness or drop the claim.
2. **Keep-or-revert discipline.** Optimization and refactor lanes run under this contract too. If the lane's own measurements do not beat the measured baseline at the end, the lane's changes are reverted and the honest floor is reported — the delusional target is never "achieved" by hiding a regression.
3. **Every claim cites its command output.** The final report for a delusional run quotes the actual command and its captured output for every number it reports. A claim without a command behind it is a hypothesis, labeled as such.
4. **Honest floor is reported, never hidden.** If the full target is impossible, the run reports what the honest floor actually was — with the same evidence bar — and never rounds it up to the target.
5. **Approval gates are binding.** The `APPROVAL POINT` field names exactly where the founder must approve before dispatch or before a result is treated as shipped. A delusional lane does not self-approve past its named gate.

## The four canonical shapes

A delusional prompt almost always reduces to one of these four. Each has a template filled into the contract above:

1. **Performance hillclimb** ("make it 100x faster"). Target = a named metric against a named benchmark. Baseline = a real timing command run before any change. Hard invariant = the outputs of the optimized path are byte-identical (or equivalence-checked) to the old path on the test corpus. Proof bar = the benchmark itself, run before (fails the target) and after (passes or honestly reports the achieved multiple). Honest floor = the best measured speedup, whatever it is.
2. **Deletion / refactor** ("delete half the code", "simplify this"). Target = a checkable size metric (lines, files, dependencies removed) plus unchanged behavior. Baseline = line/file counts and the current test suite result, captured before. Hard invariant = the full existing test suite passes unmodified. Proof bar = test suite + a diff review proving removed code was genuinely dead (no callers, no dynamic dispatch, no external contract). Honest floor = the deletable fraction actually found.
3. **Property-test backfill** ("every past bug becomes a property test"). Target = every bug in the bug history mapped to a failing-then-passing property or regression test. Baseline = the bug ledger (fixed bugs with repro steps) and current coverage of those paths. Hard invariant = no existing test weakened or deleted to make room. Proof bar = each new test shown able-to-fail (run against the pre-fix code or a deliberately broken variant and watch it fail). Honest floor = the subset of bugs for which a deterministic property test exists.
4. **Invariant discovery** ("find the implicit invariants and prove them"). Target = a documented set of invariants, each either proved or with a counterexample. Baseline = none required beyond the code read — but the first phase must produce candidate invariants before any proof work. Hard invariant = the code is not modified during discovery; this is read-only analysis until a fix lane is separately dispatched. Proof bar = for each invariant, either a formal/empirical proof artifact or a concrete counterexample input that violates it. Honest floor = the invariants found and their status (proved / counterexample / unknown).
