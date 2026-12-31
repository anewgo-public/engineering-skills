---
name: implement-plan
description: >-
  Executes an approved implementation plan. Handles "implement the plan",
  "start Phase 2", or "resume the remaining phases" and records verified progress.
---

# Implement a plan

Identify the approved plan and the requested phases from the conversation or files.
Ask only if the target or scope remains ambiguous. A single phase ends there.
For the whole plan, continue through the remaining phases.

## Resume from evidence

Read the scope, exclusions, dependencies, gates, and success criteria for the requested work.
Inspect the working tree, relevant code, and tests. Compare completed items with current behavior.
Preserve user changes and successful prior work. If a prerequisite is missing outside the requested scope,
report the dependency and continue any independent work.

## Implement and check

- Use the current repository conventions for routine details. Explain material deviations.
  Resolve consequential scope or design changes with the user before doing work that depends on them.
- Run applicable checks from the correct project directory. Inspect unfamiliar scripts before execution.
  A listed command alone does not authorize a deployment, destructive change, or external write.
- Fix failures caused by the change and rerun the affected checks. Separate unrelated failures from blocked or unrun checks.
- Record completed work in the plan when writable and in scope. Keep unverified criteria open.
  Preserve the original requirements. Never weaken a test or rewrite a criterion to make the phase pass.
- Continue when prerequisites hold. Stop at an explicit review gate or the requested phase boundary.
  If authorization or a necessary decision is missing, pause only the dependent work.

## Deliver

Summarize the changes, commands and results, manual checks performed, and outstanding criteria.
For a read-only or inline plan, include progress in the reply.

> "Implement Phase 2 of rollout.md."

"Phase 2 adds the retry header. The route test passed. The staging check remains open because staging is unavailable.
I updated the Phase 2 checklist and left Phase 3 untouched."
