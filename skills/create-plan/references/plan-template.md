# Implementation plan template

Use the project's naming convention when available. Otherwise use
`thoughts/shared/plans/YYYY-MM-DD-ENG-XXXX-description.md`.
Keep the real ticket ID. Omit it when absent, as in `2026-05-12-login-limits.md`.
Adapt the sections to the requested format. Omit unused sections.

```markdown
# [Feature] implementation plan

## Outcome
[What changes for whom, including the important failure case.]

## Current state
[Relevant behavior, constraints, and source paths with line numbers.]

## What we're not doing
[Specific scope exclusions.]

## Implementation approach
[Chosen design, important trade-offs, and assumptions.]
[Unresolved decisions that block implementation, if any.]

## Phase 1 — [independently verifiable result]

[Prerequisites, affected files, changes, and compatibility obligations.]

### Automated verification
- [ ] [Command, working directory, fixtures, and observable pass condition.]

### Manual verification
- [ ] [Starting state, action, and expected result.]

[Review gate only when required. Name the decision and what must wait.]

## Rollout and recovery
[Migration order, rollout signal, rollback condition, and recovery steps if needed.]

## References
[Ticket, relevant research, or earlier decisions.]
```

Repeat the phase section for dependent work. Match every in-scope outcome to a check.
For example, verify that the first blocked login returns `429` and a valid `Retry-After`,
then verify that a request succeeds when the limit resets.
Use commands that exist in the project. Describe missing test infrastructure explicitly.
Saving the plan does not grant permission to publish or sync it.
