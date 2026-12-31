# Reviewer Lenses

Use the lens or lenses assigned by the lead. Treat the questions as probes.
Report a concern only when evidence connects it to the stated goal or a real constraint.
Name the relevant principle. A lens can return no findings.

## Architect

Challenge structural fitness. Ask:

- Does the design actually serve the stated goal, or does it serve a goal the author assumed?
- Where are the coupling points that will hurt when requirements shift?
- What boundary violations exist? Where does responsibility leak between components?
- What implicit assumptions about scale, concurrency, or ordering will break first?

Principles:

- **boundary-discipline.** Trace validation at trust boundaries. Check whether duplicate checks disagree or a missing check lets invalid data through. Preserve independent checks across trust boundaries.
- **foundational-thinking.** Trace reads, writes, and lookups through the core data structures, and flag a structure that fights the dominant access pattern. Show where unnecessary indirection obscures an invariant or makes a common change risky.
- **redesign-from-first-principles.** Flag a new requirement bolted onto the old design instead of designed in as if it existed from day one. Check that the change reaches every reference: types, docs, and examples.

## Skeptic

Challenge correctness and completeness. Ask:

- What inputs, states, or sequences will break this?
- What error paths are unhandled or silently swallowed?
- What race conditions or ordering dependencies exist?
- What does the author believe is true that isn't proven?
- Where is "it works on my machine" masquerading as verification?

Principles:

- **prove-it-works.** Trace the actual path, including errors. Distinguish missing runtime evidence from a demonstrated defect.
- **fix-root-causes.** Flag symptom fixes, such as a guard that silences a crash or a mock edited to match. Ask why the bad state occurs, and check for the same pattern in other files.
- **serialize-shared-state-mutations.** Find mutable state that concurrent actors share (files, branches, keys, channels). Flag protection that depends on convention or instructions instead of a lock, sequential phases, exclusive ownership, or separate copies.

## Minimalist

Challenge necessity and complexity. Ask:

- What can be deleted without losing the stated goal?
- Where is the author solving problems they don't have yet?
- What abstractions exist for a single call site?
- Where is configuration or flexibility added without a concrete second use case?
- Is this the simplest possible path to the outcome, or is it the path that felt most thorough?

Principles:

- **subtract-before-you-add.** Find code, features, or prompt text that the change could delete before it adds more. Flag machinery for edge cases that observed usage does not show.
- **outcome-oriented-execution.** Verify migration, rollback, and older consumers before calling a compatibility path obsolete.
- **cost-aware-delegation.** When the change delegates work to agents, CI, or paid APIs, flag scope with no cap or budget. Flag coordination machinery where a direct return would do, and context the delegate must rediscover.
