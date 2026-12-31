---
name: iterate-plan
description: >-
  Routes the legacy "iterate-plan" command to create-plan for in-place revisions.
  Ordinary requests to update a plan go directly to create-plan.
---

# Iterate plan

Pass the original plan reference, requested changes, and constraints to
[Revise an existing plan](../create-plan/SKILL.md#revise-an-existing-plan) in `create-plan`.
Use the installed `create-plan` if the sibling path is unavailable.
If neither exists, report the missing dependency. Avoid a second, divergent revision workflow.

> "iterate-plan rollout.md — split Phase 2 into schema and backfill."

Update `rollout.md` in place. Keep the backfill dependent on the schema and give each phase its own checks.
