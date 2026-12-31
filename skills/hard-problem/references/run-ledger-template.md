# Hard-Problem Run Ledger Template

Use this private ledger as the orchestration source of truth. Store it at the
approved durable location, checkpoint it after every state change, and keep it out
of blind explorer prompts. Store references, not secrets, credentials, PII, or
restricted raw evidence.

```markdown
# Run ledger: <problem name>

## Run header
- Run id: <stable id>
- Status: <DRAFT | ACTIVE | PAUSED | BLOCKED | PARTIAL | SOLVED>
- Contract: <path or artifact id>
- Contract version/hash: <value>
- Approval evidence: <message/date>
- Immutable baseline: <commit + approved patch / dataset / theorem / environment>
- Ledger updated: <timestamp>

## Budget
| Control | Unit and counting rule | Limit | Spent / in use | Remaining |
|---------|------------------------|-------|----------------|-----------|
| Concurrency cap | simultaneous active agents | … | … | … |
| Spend ceiling | tokens / agent turns / cost / time | … | … | … |
| Audit reserve | ceiling unit, held for the final audit | … | … | … |

Count committed work once. Replace its reservation with actual spend when the job settles.
For additive budgets, available exploration = ceiling minus spent, outstanding commitments,
and the uncommitted part of the audit reserve. For wall time, record the deadline and latest safe audit start.

Stop rule before the reserve is at risk: <ask for more budget | return best partial>

## Approach registry
| Family | Underlying idea | State | Coverage | Best immutable artifact | Exact gap | Reopen evidence |
|--------|-----------------|-------|----------|-------------------------|-----------|-----------------|
| … | … | live / blocked | sparse / balanced / crowded | … | … | … |

## Worker log
| Worker / job id | Role | Family / objective | Context isolation | Inputs disclosed | Expected artifact | State / outcome | Reserved | Spent |
|---|---|---|---|---|---|---|---|---|
| … | explorer / integrator / auditor | … | fresh / degraded-approved | … | … | pending / running / finished / cancelled | … | … |

## Artifact index
| Artifact id | Immutable location/hash | Producer | Contract version | Claim | Evidence status | Dependencies |
|-------------|-------------------------|----------|------------------|-------|-----------------|--------------|
| … | … | … | … | … | raw / checked / audited / stale | … |

## Cross-pollination gates
| Gate id | Independent families | Selected artifact ids | Complementary gaps | Integration objective | Disclosures approved |
|---------|----------------------|-----------------------|--------------------|-----------------------|----------------------|
| … | … | … | … | … | … |

## Audit log
| Candidate | Revision/hash | Contract audit | Open-ended audit | New traps | Verdict | Re-audit required |
|-----------|---------------|----------------|------------------|-----------|---------|-------------------|
| … | … | <artifact> | <artifact> | … | pass / fail / inconclusive | yes / no |

## Append-only trap additions
| Trap id | Failure mode | Source/evidence | Existing contract clause | Added in version |
|---------|--------------|-----------------|--------------------------|------------------|
| … | … | … | … | … |

## Contract and budget decisions
| Version | Change | Reason | Approval evidence | Artifacts made stale | Required revalidation |
|---------|--------|--------|-------------------|----------------------|-----------------------|
| … | … | … | … | … | … |

## Current checkpoint
- State: <ACTIVE | PAUSED | BLOCKED | PARTIAL | SOLVED>
- Strongest validated artifact: <id and claim>
- Exact remaining gap: <precise statement>
- Next highest-information assignments: <ordered list>
- Blocked families and reopen conditions: <list>
- Spend / ceiling remaining / audit reserve: <values>
- Resume condition or final disposition: <condition>
```

Checkpoint after every launch, result, registry change, audit, new trap,
cross-pollination gate, contract revision, and stop decision. When the contract
version changes, mark dependent artifacts stale until their assumptions and audits
are revalidated against the new version.
