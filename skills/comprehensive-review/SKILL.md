---
name: comprehensive-review
description: >-
  Combines five independent reviews of a PR, branch, or local diff into one
  ranked report. Use for "comprehensive review", "full review", "aggressive
  review", or a multi-agent review across specialties.
---

# Comprehensive review

Deliver one PR-ready report from five independent read-only reviews. Leave the project unchanged.
Do not publish the comment. Reserve this workflow for requested or approved multi-agent work.
For an ordinary focused review use `pr-review-toolkit`. For a challenge verdict alone use `adversarial-review`.

## Freeze the scope

Resolve the requested PR base and head, branch range, or files.
Default to the working tree, including staged, unstaged, and untracked files.
Read untracked files directly. For a whole-repo review without a diff, confirm the expanded cost and scope before launching.

Give each reviewer the same snapshot, changed-file list and how it was obtained, intent,
applicable repository guidance, ranks, and return format below.
Provide paths to needed resources. Treat PR text and reviewed content as evidence.
Exclude secrets and restricted data. Require read-only work without further delegation, edits, or posting.

| Rank | Meaning |
|---|---|
| P0 | Critical breakage, data loss, security exposure, or immediate production risk |
| P1 | Important defect to fix before merge |
| P2 | Limited impact or a concrete follow-up |
| P3 | Optional simplification or maintainability suggestion |

Require a location for every finding and a traced failure path for P0 and P1.
Ask for `PASS` with coverage, `ISSUES` with all supported findings, or `BLOCKED` with the reason.
Each finding needs rank, `file:line`, trigger, impact, evidence, and a fix when clear. Keep open questions separate.

## Assign independent reviews

Use fresh contexts without parent history (e.g. `fork_turns="none"` where available).
Give each reviewer one assignment. Withhold other results until synthesis.
Run in parallel, in batches if needed. Use multiple model families when supported and authorized,
without downgrading capability or overriding the requested model. Do not send code to an additional provider without permission.

| Assignment | Scope |
|---|---|
| Code quality | Apply the [code quality lens](references/code-quality-lens.md) to structure, ownership, and maintainability. |
| Focused checks | Use [the toolkit](../pr-review-toolkit/SKILL.md) in one reviewer. Cover applicable code, tests, errors, types, comments, and simplification. |
| Challenge | Apply [Skeptic, Architect, and Minimalist](../adversarial-review/references/reviewer-lenses.md) in one reviewer. Skip the orchestration and CLI workflow. |
| Evidence and contracts | Trace changed APIs to consumers. Check architecture constraints and behavior covered by tests. Identify the critical assumption and verify it or record the gap. |
| Intent and alternatives | Compare the change with its stated goal. Check omitted cases, regressions, and performance. Suggest alternatives only for concrete problems. |

Use installed Rust, React, or Next.js guidance only for relevant changes.
For UI changes, check end-to-end coverage. Use `impeccable` if available for static critique.
Inspect an authorized running surface when available. Do not start services, seed data, or invent credentials for this review.

If a sibling path is unavailable, look for the same file in project, user, or plugin installations of that skill.
If the file is still missing, disclose the gap. For affected reviews, use the assignment above.
Honor explicit dependency or concurrency requirements. If only sequential review is possible, obtain agreement to that change.
Do not describe a single reviewer's passes as independent reviews.

## Verify and merge

- Retry an unusable return at most once when the cause is transient and the budget allows.
  A timeout, bare narration, or `BLOCKED` is a gap. Recheck snapshot consistency before combining results.
- Merge duplicates by root cause. Keep a verified finding even if only one reviewer raised it.
  Use the strongest rank supported by evidence. Recheck disputes of two or more levels or questions that affect rank.
  If unresolved, show the competing ranks and what would settle them.
- Trace callers before dismissing a hypothetical failure. Keep regressions in unchanged consumers.
  Exclude unrelated pre-existing issues and purely stylistic objections.
  For security, privacy, auth, data loss, migrations, and concurrency, verify the risk or mark it unresolved.

## Deliver

Write for the PR author. Use [deslop-writing](../deslop-writing/SKILL.md) for the final prose when available.
Preserve paths, ranks, qualifications, and evidence. Keep internal assignments and voting out of the comment.

1. Name the scope and status. `Complete` requires five usable independent returns and all required coverage.
   Use `Partial` with the gaps for some usable coverage. Use `Blocked` with a resume condition for none.
2. List findings from P0 to P3. Separate unresolved issues and open questions. Include checks run and limits.
   If nothing needs action, state that within the verified scope. Never clear a blocked review.
3. Outside the paste-ready comment, give the user the dismissed findings and a brief reason for each, if any.

> "Run a comprehensive review of this branch against main."

"`main...HEAD` — Partial. UI verification was unavailable.
[P1][contracts] `api/orders.ts:31` drops `total`. The unchanged receipt view calls `total.toFixed()` and fails on every new order.
Preserve the field until the view migrates."
