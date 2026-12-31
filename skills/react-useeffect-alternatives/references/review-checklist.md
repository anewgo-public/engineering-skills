# Review checklist

Use the checks relevant to the synchronization contract. A search hit alone does not prove a defect.

## Distinguish triggers

| Pattern | Verify before proposing a change |
|---|---|
| State setter in an Effect | Is it pure derivation, a layout measurement, or a response from an external system? |
| Flag followed by a mutation | Does a single event cause it? Preserve retries, deduplication, pending state, and failure handling. |
| Prop copied into state | Check who owns edits. A draft initialized from a prop may intentionally diverge. |
| Parent callback after a state change | Check whether callers need initial, programmatic, or user-only notifications. Moving it to a handler changes which events fire. |
| Chained Effects | Collapse pure calculations. Preserve the order of external operations and any required cleanup. |
| Suppressed dependency warning | Identify the value that went stale. Changing the dependency list can introduce a loop if new objects or functions are created each render. |
| Fetch on identifier change | Test rapid changes, out-of-order success and error responses, cancellation, and stale data during loading. |

## Check a retained Effect

- Identify the system, desired state, and trigger. Separate unrelated work with different dependencies.
- Trace reactive reads in setup and cleanup. Check changing object and function identities before adding memoization.
  A connection's room ID is reactive even when a notification preference can be read by an Effect Event.
- Pair each acquired resource with cleanup. Remove the same listener, disconnect the right instance, and clear the correct timer.
  An idempotent write with no retained resource may need no cleanup.
- Check setup, cleanup, and setup again. A “ran once” ref can leave the remounted component disconnected.
- Check whether a write is caused by viewing the screen or by a specific interaction.
  An impression and a purchase have different triggers. Prevent duplicate irreversible actions at the appropriate boundary.
- Use `useLayoutEffect` for layout measurement or adjustment that must precede paint.
  Confirm the behavior when no DOM exists during server rendering.

## Boundaries

- `useMemo` caches a pure calculation. `useCallback` caches function identity. Neither owns resource lifetime.
- `useRef` stores a mutable value without causing a render. It cannot keep a rendered snapshot current.
- `useEffectEvent` handles events fired from Effects. Keep it out of dependencies and ordinary UI handlers.
- A custom Hook can own synchronization. Moving an Effect into one does not remove the Effect.
- Check the actual framework router and data layer. For a Next.js App Router server read,
  verify that the server has the required identity, the cache respects user boundaries,
  and a Client Component still owns any interaction or browser-only work.
