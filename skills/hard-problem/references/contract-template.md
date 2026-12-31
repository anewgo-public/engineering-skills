# Completion Contract Template

Complete the contract before launch. Adapt edge cases to the problem. Record agreed limits and what counts as evidence.

## Contents

- [Contract template](#contract-template)
- [Worked engineering example](#worked-engineering-example)

## Contract template

```markdown
## Problem contract: <one-line name>

Contract version: 1
Status: DRAFT
User approval: <pending | approving message/date>
Durable ledger: <approved path or harness-persisted artifact>

### 1. Task packet, definitions, and edge cases
- Exact task statement: <verbatim text or canonical immutable pointer>
- Immutable baseline and inputs: <commit + approved patch, dataset, theorem
  statement, logs, fixtures, environment/version facts, …>
- Load-bearing definitions: <each term, defined precisely>
- Degenerate inputs and how each is handled:
  - empty / zero-length: <counts as trivially satisfied? excluded?>
  - disconnected / partial state: <permitted? handled how?>
  - duplicates / parallel elements: <distinct? merged?>
  - concurrent / repeated invocation: <in scope?>

### 2. Success criterion and near-misses
A complete solution must <exactly this, one sentence>, without additional
assumptions such as <the tempting simplifications: happy path only, single-node
only, one platform, "in practice", …>.

Near-misses that do not count. List only outcomes that fail the criterion above.
Do not import another domain's standard of proof.
- <domain-specific near-miss and why it fails the criterion>
- <special case, mitigation, bounded check, or empirical result, only if the
  criterion requires something stronger>

Refutation or impossibility: <not admitted | admitted with <complete certificate>>.
"Probably false" or "probably impossible" never counts.

### 3. Trap list (mandatory, not complete)
Derive these checks from sections 1 and 2. Auditors also run an open-ended audit and
can append new traps.
- [ ] <each definitional subtlety, e.g. "exactly two, counted with multiplicity">
- [ ] <each degenerate input from section 1>
- [ ] every transformation preserves the problem's preconditions and invariants
- [ ] no step assumes a statement equivalent in strength to the goal
- [ ] <domain traps: flaky repro, fix-by-coincidence, benchmark noise, …>

### 4. Evidence and source policy
Mode: <closed-book independent | sourced engineering | custom>
- Tool and write permissions: <permitted tools, destinations, isolated experiments,
  and whether the final patch may be applied>
- Allowed sources: <background, exact errors, upstream issues, advisories, docs, …>
- Forbidden sources: <exact-solution lookup, unverified posts, none, …>
- Provenance and applicability evidence: <URLs, versions, environment match, …>
- Sourced findings never reach blind explorers. Integration workers get them only
  through a recorded cross-pollination gate.

### 5. Budget and stop rule
- Concurrency cap: <N simultaneous agents; note any lower harness limit>. It is a
  limit, not a quota.
- Spend ceiling: <quantity and unit: tokens, agent turns, cost, or wall clock>.
- Audit reserve: <quantity in the ceiling's unit, enough for one complete
  independent audit>. Exploration never spends it.
- What counts: <which explorer, integrator, auditor, orchestrator, retry, and tool
  costs count toward the ceiling>.
- Measurement and enforcement: <how to count spent and in-flight work and cap each assignment>.
- Feasibility: <ceiling covers useful search, audit, and any required re-audit | revise>.
- Before the reserve is at risk: <ask for more budget | return the best partial,
  labeled incomplete>.
- Fixed by the skill: an audited solution returns at once. Cancellation or lost
  access gives a PAUSED or BLOCKED handoff with a resume condition.
```

## Worked engineering example

**Problem:** checkout double-charges about 1 in 10,000 orders. Three fixes shipped,
but the issue persists.

1. **Task packet and definitions:** exact scoped repository state, the production
   trace schema, and the provider API version. "Double charge" means two settled
   captures against one order id in the payment ledger. Two authorizations or a
   duplicate UI row do not count. Retried webhooks are expected and must be
   idempotent. Refund-then-recharge is not a double charge.
2. **Criterion and near-misses:** a deterministic repro script that produces a double
   charge from the approved baseline, plus a fix under which the same script and the
   agreed invariant checks pass. No assumptions such as "single replica" or "no client
   retries." These do not count: reduced frequency, retry-suppression mitigations,
   "cannot reproduce," a suspect commit without a repro tied to the ledger effect,
   and "inherently random" without evidence that meets this contract.
3. **Initial traps:** idempotency-key scope; retry storm × timeout; read-replica
   lag; clock skew; webhook replay; double-submit UI; machine-specific repro;
   fix-by-coincidence. Audits can add more.
4. **Evidence and sources:** sourced engineering mode. Provider docs, exact upstream
   issues, changelogs, and advisories are allowed with URLs, versions, and
   applicability checks. Keep that family isolated from blind explorers.
   Use local fixtures and isolated worktrees. Deliver a patch for review. Do not contact a payment provider.
5. **Budget and stop rule:** cap 8 concurrent agents. Ceiling 28 total agent turns,
   with 4 reserved for the final audit. Every worker and orchestrator turn counts.
   Schedule one turn at a time per active worker. Count each launch against the limit immediately.
   Before the reserve is at risk, ask the user for more budget. Store the ledger at
   the approved task-artifact path.
