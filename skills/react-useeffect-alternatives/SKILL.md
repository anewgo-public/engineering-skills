---
name: react-useeffect-alternatives
description: >-
  Audits or replaces React useEffect and useLayoutEffect code. Use for
  "do I need this Effect?", Effect-driven render loops, stale fetches, or
  dependency warnings in React or Next.js.
---

# React Effect alternatives

Identify what must stay synchronized when the component commits.
Separate independent responsibilities inside one Effect before choosing a replacement.
Keep real external work, including writes, subscriptions, and cleanup.

## Scope and mode

- **Author or fix.** Implement the requested behavior with the project's existing APIs.
  Explain the choice briefly. Avoid unrelated refactors and new dependencies.
- **Audit or explain.** Inspect the supplied snippet, files, or diff and propose changes only.
  For a local audit without a narrower target, include staged, unstaged, and untracked changes.
  Use [detection and verification](references/detection.md) for wider searches or lint checks.
  Trace state ownership, callers, and JSX consumers before recommending a change. Identify missing context.

Check the installed React, framework, and lint versions.
`useSyncExternalStore` is built into React 18+, callback ref cleanup requires React 19+,
and stable `useEffectEvent` requires React 19.2+. Use available equivalents on earlier versions.

## Choose by responsibility

Open the linked example only for the matching decision.

| What drives the work? | Approach |
|---|---|
| Pure calculation from props or state | [Derive during render](references/replacements.md#1-derive-during-render). Memoize expensive work only when useful. |
| A specific click, submit, or other interaction | [Event handler or action](references/replacements.md#2-event-handlers). Preserve pending and failure behavior. |
| Route data or remote state | [Existing loader or cache](references/replacements.md#3-load-data-outside-client-effects). A client fetch Effect may be appropriate. Guard against stale results. |
| Change of identity | [Derive or reset](references/replacements.md#4-reset-state-without-an-effect). A new `key` discards focus, inputs, and all subtree state. |
| Duplicate React state | [One source of truth](references/replacements.md#5-one-source-of-truth). Distinguish controlled values, defaults, and editable drafts. |
| External snapshot used in render | [Store binding or useSyncExternalStore](references/replacements.md#6-usesyncexternalstore-for-external-stores). Verify the hydration snapshot. |
| DOM node attachment | [Callback ref](references/replacements.md#7-callback-refs-for-dom-node-lifetime). Check detach behavior. |
| Connection, timer, observer, browser storage write, or imperative widget | [Keep synchronization](references/replacements.md#8-keep-effects-for-real-external-synchronization). Use layout timing only where pre-paint work matters. |
| Application startup | [Client initialization](references/replacements.md#9-initialize-once-per-app-load). Never share per-user state across server requests. |

For retained Effects use the [review checklist](references/review-checklist.md) when checking dependencies or lifecycle behavior.
Keep reactive inputs that must restart synchronization. Never suppress lint or use `useEffectEvent` to hide them.
Check cleanup on dependency changes and unmount, and setup after cleanup.
Before a server move, verify client-only context, authorization, and cache isolation.

## Report or verify

Give each original Effect one verdict. For a mixed Effect, explain each responsibility under that verdict.

- `KEEP` when the Effect still owns an external process. Identify any local cleanup, dependency, or extraction fix.
- `REPLACE` when a local alternative removes the Effect completely.
- `RESTRUCTURE` when the necessary fix changes ownership, the public API, or a data boundary.

For an audit, give counts, then findings by impact with locations, rationale, and a concrete change.
For a fix, run relevant project checks and exercise affected transitions where possible.
Distinguish observed behavior from static predictions. State checks that remain open.

> "Do I need this Effect? It sets `fullName` whenever `firstName` or `lastName` changes."

"REPLACE if the name is read-only. Calculate `const fullName = firstName + ' ' + lastName` during render.
Remove the Effect and the redundant state. If users can edit the name independently, first check how drafts reset."
