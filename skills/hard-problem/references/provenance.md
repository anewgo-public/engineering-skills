# Provenance — the Cycle Double Cover prompt

This skill is distilled from a multi-agent prompt (up to 64 concurrent agents,
8-hour floor) for the Cycle Double Cover Conjecture. The tables map the original
proof-mode rules to their source language, abridged. The current skill intentionally
adapts evidence and source policy for engineering domains, so this file is
historical context rather than normative workflow. Nothing here is needed to run
the protocol.

The source separates an "up to 64 concurrent agents" parallelism cap from an
8-hour minimum-effort floor, but it does not state a hard total-spend ceiling. It
also contains incompatible failure-return clauses: one permits the strongest
rigorous derivation and exact gap, while a later clause forbids any partial return.
The reusable protocol does not silently select one. It drops the minimum-effort
floor and the no-partial policy. It records one budget (a concurrency cap, a spend
ceiling, and an audit reserve) and a user-chosen stop rule: ask for more budget, or
return the best partial, labeled incomplete. A close CDC instantiation would use a
cap of 64, no ceiling beyond platform limits, an independent-audit reserve, and the
ask-for-more-budget stop rule.

The blind-explorer / informed-integrator split operationalizes the source's early
independence and late cross-pollination. The durable run ledger, immutable baseline,
and open-ended inventory of every load-bearing claim are reusable reliability
extensions rather than requirements quoted verbatim from the source.

## Contract parts

| Template part | Original CDC prompt language |
|---|---|
| Task packet, definitions & edge cases | "A graph here is a finite loopless undirected multigraph … two parallel edges form a cycle of length two … Disconnected graphs are permitted, and the edgeless graph has the empty cycle double cover. Cycles in the cover need not be induced or edge-disjoint … exactly two total occurrences of each edge." |
| Exact success criterion | "A complete solution must prove exactly the following: Every finite loopless multigraph with no bridge possesses a cycle double cover, without additional assumptions such as cubicity, planarity, connectivity, or higher edge-connectivity." |
| Non-counting near-misses | "Partial progress does not count unless it implies exactly the resolution above. In particular, proofs for special graph classes, constructions … with some edges covered other than twice, bounded-length or prescribed-cycle variants, reductions to another unproved conjecture, computational verification through any fixed graph size, and candidate counterexamples without a complete nonexistence certificate are insufficient." |
| Trap list | "checked for exact-two multiplicity, repeated-edge closed trails masquerading as cycles, parallel-edge 2-cycles, disconnected graphs, cutvertices, bridges introduced by reductions, and circular use of an equivalent CDC statement." |
| Solvable framing | "Assume for purposes of this task that a complete affirmative proof exists." |
| Source hygiene | "Public search may be used only for ordinary mathematical background or standard named theorems, not to search for a solution to this exact conjecture or benchmark." |
| Concurrency cap | "You have up to 64 concurrent agents available." |
| Minimum-effort clause | "Spend at least 8 hours on this before even thinking of returning or giving up." |
| Partial-fallback clause | "Produce a complete proof if one survives audit; otherwise report only the strongest rigorously proved derivation and its exact remaining gap." |
| No-partial clause | "Return only when a complete affirmative proof has been found and survives adversarial audit. Do not return a reduction, partial result, isolated missing lemma, 'best effort' summary …" |

## Orchestration rules

| Protocol rule | Original CDC prompt language |
|---|---|
| Dynamic, not fixed assignment | "Do not use a fixed assignment such as 'N agents for strategy X.' Instead, manage the search using the following heuristics." |
| Diversity axes | "Agents should explore substantially different formulations, invariants, reductions, algebraic viewpoints, structural inductions, decompositions, flow formulations, transition systems, embeddings, extremal arguments, and computational sanity checks." |
| Early explorer blindness | "Do not tell most agents the currently favored approach. Preserve independence during early rounds so that agents do not all converge to the same attractive but incomplete reduction." |
| Approach registry | "Maintain an explicit registry of approach families. Group agents by the mathematical idea they are using, not by superficial wording. If many agents converge to one family, redirect some of them toward underexplored formulations." |
| Circularity guard | "A route that ends at a lemma equivalent in strength to the original conjecture is not close to completion unless it supplies a genuinely new proof of that lemma." |
| Blocked routes | "When an approach stalls at a theorem-strength missing lemma, mark that route as blocked. Only continue assigning agents to it if someone proposes a materially new mechanism, invariant, or construction." |
| Late informed integration | "Keep several incompatible proof routes alive through multiple rounds. Cross-pollinate ideas only after independent agents have developed them far enough to expose their real strengths and gaps." |
| Standing adversarial audit | "Use adversarial agents throughout: every candidate proof must be checked for …" |
| Artifact mandate | "Require agents to return concrete lemmas, constructions, equations, or counterexamples to proposed sublemmas. Reject status reports, vague optimism, and claims that an unproved global compatibility statement is 'routine.'" |
| Root loop | "The root agent should repeatedly synthesize, challenge, redirect, and launch new rounds. Do not stop after the first wave fails." |
