# How to use skills in your coding harness

These examples use Claude plugin commands. For a personal Claude Code skill, omit the `coding-harness:` prefix.
In other clients, name the skill in chat. See the [catalog](README.md#skills-catalog) for installation and dependencies.

## Understand the existing code

```text
/coding-harness:research-codebase Document how the app authenticates a user.
Show the data flow and cite the source files.
```

For a quick answer, add “Keep the answer in chat.”
For a saved report, name a destination or use the default `thoughts/shared/research/`.

## Implementing a new feature

Start at the step that matches the work you already have. Each example is a separate request.

```mermaid
flowchart LR
    Research[Map current behavior] --> Plan[Write or revise the plan]
    Plan --> Build[Implement approved phases]
    Build --> Validate[Verify against the plan]
    Build --> Review[Review the diff]
    Validate -->|Unmet requirement| Build
    Review -->|Requested fix| Build
```

### Write the plan

```text
/coding-harness:create-plan Plan multilingual routing using
thoughts/shared/research/2026-06-03-multilingual-multi-tenant-routing.md.
Include a test for each language fallback and a rollback procedure.
Save it in thoughts/shared/plans/2026-06-04-multilingual-support.md.
```

### Revise and check the plan

```text
/coding-harness:iterate-plan Add form validation to the same plan.
Use existing UI patterns for errors. Update the automated and manual checks.
```

The alias needs `create-plan`. You can also ask `create-plan` to revise the file directly.
If you use external skills such as `tdd` or `grill-with-docs`, install them separately.

### Check your understanding

```text
/coding-harness:learn-quiz Quiz me on language fallback and tenant isolation.
Ask one question at a time.
```

### Implement the approved work

```text
/coding-harness:implement-plan Implement Phases 1 through 3 of the approved plan.
Run the applicable checks. Record progress and stop before Phase 4.
```

### Validate the result

```text
/coding-harness:validate-plan Check Phases 1 through 3 of
thoughts/shared/plans/2026-06-04-multilingual-support.md against main.
Include local changes and flag any acceptance criteria removed during implementation.
```

### Review the change

Choose the review that answers your question.

| Need | Example request |
|---|---|
| Routine review | `/coding-harness:pr-review-toolkit Review my local changes.` |
| Specific concern | `/coding-harness:pr-review-toolkit Check only error handling on PR #123.` |
| Independent challenge | `/coding-harness:adversarial-review Challenge the rollback plan.` |
| Five independent reviews | `/coding-harness:comprehensive-review Review this branch against main.` |

### Adversarial review: cross-model setup

Use a different model family when the route, cost, and sharing of the relevant code are authorized.
A managed reviewer may already be available. For a CLI route, see
[client setup and credentials](skills/adversarial-review/references/cross-model-auth.md).
Keep secrets in an approved credential store.

```text
/coding-harness:adversarial-review Review all local changes. Use the current harness only.
```

The report identifies the actual review mode, including same-harness or sequential self-review.
If a required model or lens is unavailable, the verdict is `INCOMPLETE`.

## Debug an issue

Give the agent the failing route, observed symptom, and relevant stack frames.
For example, use this request to narrow a failure in a Next.js page.

```text
/coding-harness:research-codebase Trace where the product list page reads an id.
Include components imported from shared packages. Identify which values can be undefined.
Distinguish confirmed paths from possible causes. Do not change files.

TypeError: Cannot read properties of undefined (reading 'id')
    at /app/.next/server/chunks/8850.js:2419:8059
    at Array.map (<anonymous>)
    at i (/app/.next/server/app/products/page.js:1:3824)
```

## Attack a very hard problem

Use this workflow when repeated attempts failed and a complete result can be verified.

```text
/coding-harness:hard-problem Checkout double-charges about 1 in 10,000 orders.
Three fixes failed. Produce a deterministic reproduction and a patch that makes it pass.
Use at most 8 concurrent agents and 24 worker turns total. Reserve 4 turns for audit.
Ask before spending more. A mitigation or likely cause is insufficient.
```

The agent drafts a completion contract and obtains your approval before launch.
It records the baseline, evidence policy, budget, and stop rule.
Explorers work independently. Authorized experiments use isolated copies.
The ledger records active work and spend for later sessions.
Auditors check every requirement and challenge the candidate for other failure modes.
Failed or inconclusive checks block acceptance.
