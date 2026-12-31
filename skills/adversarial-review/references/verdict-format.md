# Verdict format

Apply these rules in order. Coverage and severity are separate.

| Verdict | Condition |
|---|---|
| `INCOMPLETE` | A required lens, scope, or requested mode is missing or unusable. Still report any proven blockers. |
| `REJECT` | At least one high-severity issue survives verification, even if only one reviewer found it. |
| `CONTESTED` | A credible release blocker remains disputed and the available evidence cannot resolve it. |
| `PASS` | All required coverage is present and no accepted or unresolved high-severity issue remains. Include lower-severity findings. |

Report the intent, review mode, verdict, and a one-line reason.
Use `cross-model`, `cross-model partial`, or `same-harness fallback`.
Name the actual reviewers or self-review, parallel or sequential execution, fallback reason, and missing lenses.
If a specific provider was required but unavailable, state how to restore that route without disclosing credentials.

Order findings by severity. Give each a location, failure path, lens and principle, and concrete recommendation.
Include the lead's judgment for each issue. Distinguish rejected claims from unresolved ones.
State what would settle a dispute. Mention verified strengths only when useful.
