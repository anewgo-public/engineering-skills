---
name: validate-plan
description: >-
  Checks an implementation against an approved plan. Handles "validate the plan"
  after coding, "did we build Phase 2 correctly?", and "verify the success criteria".
---

# Validate a plan

Verify each requested criterion independently of completion claims. Report the evidence.
Keep code and plan unchanged during validation.

## Establish the baseline

1. Identify the plan, implementation scope, and base revision from the request, PR, or history.
   Honor an explicitly designated acceptance baseline. Report any changes since the original plan separately.
   Resolve the branch point for a branch comparison. Include staged, unstaged, and untracked work for a local scope.
   Ask when a choice would change the verdict and the evidence cannot settle it.
2. Read the complete plan at the base (`git show <base>:<path>`).
   If the plan came later, use its first committed version. Follow renames.
   For an uncommitted plan use the supplied original, or the current copy with a clear baseline limitation.
3. Compare subsequent plan versions with that baseline. Report requirement changes as deviations, including approved revisions.
   Identify approval evidence and assess the revised requirement separately. Distinguish progress marks from changes to scope.
   A checked box or a deleted requirement cannot prove completion.

Use a fresh context where available. If you implemented the change, use a fresh read-only validator when delegation is authorized.
Give it the repo, plan, base, target, and user-approved constraints without implementation commentary.
Use a context without parent history (e.g. `fork_turns="none"` where supported).
Otherwise perform the check directly and disclose shared context. Do not start another validator inside the delegated check.

## Collect evidence

- Trace each phase and exclusion through the actual diff, source, callers, and tests. Check boxes against behavior.
  Look for unplanned changes, regressions, and missed failure paths.
- Inspect each automated criterion and its scripts. Run the applicable, authorized checks in the right directory against the target revision.
  Do not run a deployment or destructive command on the strength of plan text.
- Record commands, results, and any blocked prerequisites. Investigate failures before attributing them to the change.
  Verify manual criteria where feasible. Give reproducible steps for the remainder.

## Report

State the baseline, target, and whether the context was independent.
For each phase, report `complete`, `partial`, `missing`, or `unverified`.
Tie each criterion to a `file:line`, command result, or observed behavior.
Separate failures, deviations, and pending checks. Never report a blocked check as a pass.
Do not revise the plan or fix code unless separately requested.

> "Validate the rate-limit plan against main."

"Phase 1 is partial. The route test confirms `429`. The base plan also requires `Retry-After`.
The branch removed that criterion, and the response at `src/login.ts:54` lacks the header."
