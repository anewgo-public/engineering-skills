---
name: create-plan
description: >-
  Writes or revises an implementation plan for a feature or ticket. Handles
  "plan this change", "update the plan", and "split Phase 2" before coding.
---

# Create or revise an implementation plan

Give the implementer a clear scope, a design grounded in the repository, and a way to verify each result.
Planning alone does not authorize implementation.

## Establish the scope

Use the request, ticket, and relevant decisions to identify the intended behavior and constraints.
Inspect the affected code, callers, tests, and build scripts. Cite paths for decisions that depend on existing behavior.
Check linked material only where it can change the plan.

Resolve routine choices from repository conventions. Record assumptions.
Ask only about choices that materially affect the outcome and cannot be resolved from the evidence.
Label the plan a draft while a blocking question remains.

## Write a new plan

Honor the requested format and destination, including an inline answer.
Save the plan by default. Follow the project convention or use `thoughts/shared/plans/`.
See [the plan template](references/plan-template.md) for naming and an adaptable layout.

- Describe the current behavior, desired result, exclusions, approach, and affected files.
- Split phases at dependencies or independently testable outcomes. One phase can be enough.
- Give each phase observable success criteria. Separate automated commands from manual scenarios.
  Verify commands against the repo. Check which behavior the test suite can actually exercise.
  Identify missing test support, required fixtures, services, and expected results.
- Include compatibility, migration, rollout, and rollback where relevant.
  Add a review gate only for a requested checkpoint, a real decision, or a required authorization.

## Revise an existing plan

Locate the plan from the request, conversation, or recent commits. Ask if the target remains ambiguous.
Edit that file in place unless the user wants a proposal or a separate version.
Check the affected phases and dependencies first. Flag conflicts before editing.
If the requested change settles a conflict, update dependent steps and checks together.

Apply the same verification standard to revised phases. Keep the exclusions, approach, and automated and manual criteria consistent.
Preserve unrelated sections and evidence of completed work. Identify any checks that the revision invalidates.

## Deliver

Give the plan or its path, important decisions, and remaining blockers. Stop there unless the user also requested implementation.

> "Plan login rate limiting. Keep it in chat."

An inline plan identifies the login handler and limiter, defines the limit and reset behavior,
and specifies tests for the last allowed request and the first `429` response. No files change.
