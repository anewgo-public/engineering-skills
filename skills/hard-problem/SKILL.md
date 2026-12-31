---
name: hard-problem
description: >-
  Coordinates a budgeted, independently audited search for a checkable result
  after repeated failed attempts or on a frontier proof. Use for "hard-problem"
  or a requested portfolio of approaches to an elusive bug, proof, or performance regression.
---

<!-- Origin: distilled from a 64-agent prompt for the Cycle Double Cover Conjecture. -->

# Hard problem protocol

Use independent approaches when ordinary investigation has failed or the problem warrants a sustained search.
The result must be checkable. For an ordinary issue, use direct investigation.
For the origin of the proof-specific rules only, see [provenance](references/provenance.md).

## Establish the contract

Before launching workers, complete the [contract template](references/contract-template.md) with the user.
Copy supplied criteria exactly. Resolve ambiguities that affect acceptance or cost.

1. Fix the task, definitions, edge cases, and immutable inputs. For code, capture the commit,
   relevant local changes, untracked fixtures, versions, and reproduction data.
2. Define success and near-misses. Specify whether a refutation counts and the required certificate.
   For qualitative outcomes, agree on a judge and criteria first.
3. Turn each requirement into an audit check. Include preservation of hypotheses and a check for circular arguments.
4. Agree on sources, tool and write permissions, a private ledger location, and evidence requirements.
   Keep sourced research separate from blind exploration. Record source applicability.
5. Set a concurrency cap, measurable spend ceiling, counting rule, and reserve for a full independent audit.
   Agree whether to ask for more budget or return an incomplete result before the reserve is at risk.

Keep the contract `DRAFT` until explicitly approved. An existing request can supply that approval if it covers the whole contract.
Confirm that the budget can fund useful search and the audit. If the harness cannot measure or enforce a limit,
agree on an enforceable unit before launch. Never infer permission to spend from the concurrency cap.

## Checkpoint and resume

After approval, maintain a private [run ledger](references/run-ledger-template.md) outside worker contexts.
Record approval, the baseline, and contract version. Checkpoint each launch, result, audit, scheduling decision,
and change of state. Store restricted references in place of secrets, personal data, and sensitive logs.
If durable storage is unavailable, disclose the loss of resumability and obtain agreement before proceeding.

On resume, recover the ledger and approved contract. Reconcile running jobs and spend before scheduling anything.
Check the baseline and artifact versions. Resume at the recorded gap without repeating completed work.
If a required fact is missing, pause the affected work and state what would restore it.
Scope, evidence, budget, and stop-rule changes require approval and a new version.
Mark dependent artifacts stale until revalidated.

## Assign independent work

Use fresh contexts without parent history (e.g. `fork_turns="none"` where supported).
Sequential fresh contexts work when parallel capacity is limited.
If isolation is impossible, obtain approval for reduced independence or choose another workflow.
Give each worker the approved task packet, allowed tools and sources, its assignment and limit,
and a requirement for a checkable artifact. Workers may not launch more workers.

| Role | Additional inputs | Required output |
|---|---|---|
| Blind explorer | One approach family. Withhold the ledger, favored route, and other results. | Proof, counterexample, failing test, trace, benchmark, or other reproducible artifact and exact gap |
| Integrator | After a recorded gate, only selected immutable artifacts, provenance, audit status, and gaps | Combined candidate that labels imported claims and justifies each new connection |
| Auditor | Frozen candidate, baseline, full contract, current traps, claim inventory, and reproduction steps. Withhold the preferred verdict. | Both audit tables with evidence |

Workers are read-only by default. Use a separate sandbox or worktree per authorized writable experiment.
Reproduce the full baseline in each copy, including local inputs. Never share writable state or experiment in the user's checkout.
Without isolation return proposed patches. Applying a patch to the user's project requires authorization.

## Schedule by evidence

- Before each assignment, account for spent and committed work, including any applicable coordination and retry costs.
  Keep enough budget for a complete audit, including required verification after applying a patch.
  Cap each new assignment at the remaining uncommitted allowance. Never allocate the same funds to concurrent jobs.
- Start distinct families such as timing versus state corruption, or induction versus a counterexample search.
  Use available capacity where new evidence is most valuable. Group results by underlying idea as they arrive.
  Redirect crowded work while preserving incompatible routes.
- Record the best artifact and precise gap per family. A status update alone is insufficient.
  Block a route that reduces the problem to an equally hard unresolved claim.
  Reopen it only for a materially new mechanism, invariant, or construction.
- Share evidence across families only after at least two independent families have checkable artifacts and complementary gaps.
  Record the reason and selected inputs before launching a fresh integrator.
  A complete candidate can go directly to audit.

## Audit each candidate

Fresh auditors try to refute the candidate. Require two evidence tables, each with a row per check,
the challenge, reproducible evidence, and `pass`, `fail`, or `inconclusive`.

1. **Contract audit.** Cover each clause, edge case, trap, preserved hypothesis, and circularity check.
2. **Open-ended audit.** Inventory the candidate's essential claims, assumptions, dependencies, side effects,
   and regression risks. Challenge each for omissions, hidden preconditions, and counterexamples.

Reproduce executable claims from the frozen baseline. Record commands and results.
A demonstrated contradiction fails. Missing evidence, timeouts, or an untested claim are inconclusive.
Only all-pass rows in both tables qualify. Append newly discovered traps with their source.
Return failures to the registry. Restore a full audit reserve before further exploration.
After a correction, audit the revised candidate again.

If authorized to apply a solution, use one implementer. Preserve existing work and repeat the full audit on the applied result.
Otherwise deliver the audited artifact without changing the project.

## Stop and report

- `SOLVED` — Stop when all required audits pass. Give the solution and both evidence tables.
- A failed round or blocked family alone does not end the search. Seek a different approach within budget.
  If every route is blocked and no new mechanism is available, record what evidence would reopen the search.
- Before the reserve is at risk, follow the approved stop rule. Pause for more budget or return `PARTIAL`,
  clearly labeled incomplete. Include the best artifact and exact gap per family, blocked routes, and audit records.
- At a stop decision, stop scheduling and halt outstanding work where possible. Reconcile any remaining commitments.
  For cancellation, a pause, or lost capability, record `PAUSED` or `BLOCKED` with a reason and resume condition.

Include the final registry, ledger location, spend, remaining budget, and reserve.
Do not claim impossibility without the agreed certificate.

> "hard-problem — Three fixes failed to stop duplicate charges. Find a deterministic repro and fix.
> Limit the run to 28 worker turns, with 4 for audit. Return a partial if needed."

"Draft contract. Success requires two settled captures for one order on the baseline and one after the fix.
A lower failure rate is insufficient. Up to 24 worker turns are available before audit.
Confirm the definition, concurrency cap, evidence policy, ledger, and remaining contract terms before launch."
