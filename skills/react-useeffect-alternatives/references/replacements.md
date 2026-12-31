# Replacements

Open the example that matches the Effect's responsibility.

- [1. Derive during render](#1-derive-during-render)
- [2. Event handlers](#2-event-handlers)
- [3. Load data outside client Effects](#3-load-data-outside-client-effects)
- [4. Reset state without an Effect](#4-reset-state-without-an-effect)
- [5. One source of truth](#5-one-source-of-truth)
- [6. `useSyncExternalStore` for external stores](#6-usesyncexternalstore-for-external-stores)
- [7. Callback refs for DOM-node lifetime](#7-callback-refs-for-dom-node-lifetime)
- [8. Keep Effects for real external synchronization](#8-keep-effects-for-real-external-synchronization)
- [9. Initialize once per app load](#9-initialize-once-per-app-load)

---

## 1. Derive during render

Do not store a value in state when it can be calculated from existing props or state.

**Avoid**

```tsx
const [visibleHomes, setVisibleHomes] = useState<Home[]>([]);

useEffect(() => {
  setVisibleHomes(
    homes.filter((home) => home.bedrooms >= minimumBedrooms),
  );
}, [homes, minimumBedrooms]);
```

**Prefer**

```tsx
const visibleHomes = homes.filter(
  (home) => home.bedrooms >= minimumBedrooms,
);
```

Delete the `useState` along with the Effect. Leaving the state in place is what forces the Effect back.

For an expensive calculation, use `useMemo` only when measurement shows caching helps:

```tsx
const visibleHomes = useMemo(
  () => homes.filter((home) => expensiveMatch(home, filters)),
  [homes, filters],
);
```

`useMemo` is for pure calculations — never network requests, subscriptions, analytics, or DOM mutation. If React Compiler is enabled, let it memoize pure work and keep manual `useMemo` for cases where measurement still shows a need.

---

## 2. Event handlers

When an operation happens because a user clicked, selected, submitted, or typed, perform it where that interaction occurs.

**Avoid**

```tsx
const [shouldSave, setShouldSave] = useState(false);

useEffect(() => {
  if (!shouldSave) return;

  saveDraft(draft).finally(() => {
    setShouldSave(false);
  });
}, [shouldSave, draft]);

return <button onClick={() => setShouldSave(true)}>Save</button>;
```

**Prefer**

```tsx
const [saving, setSaving] = useState(false);

async function handleSave() {
  if (saving) return;
  setSaving(true);
  try {
    await saveDraft(draft);
  } catch (error) {
    reportSaveError(error);
  } finally {
    setSaving(false);
  }
}

return <button disabled={saving} onClick={handleSave}>Save</button>;
```

Keep the pending state for the UI. Use the project’s error display in `reportSaveError`. Preserve the existing submission policy.

This applies to form submissions, API mutations, notifications caused by an interaction, click analytics, downloads, navigation after an action, and coordinated state changes caused by one event.

In Next.js, prefer form actions, Server Actions, and `useActionState` over state flags that an Effect watches.

---

## 3. Load data outside client Effects

Initial route data should normally be loaded by the framework, not after hydration in a client Effect.

**Avoid as the default**

```tsx
function CommunityPage({ communityId }: { communityId: string }) {
  const [community, setCommunity] = useState<Community | null>(null);

  useEffect(() => {
    fetch(`/api/communities/${communityId}`)
      .then((response) => response.json())
      .then(setCommunity);
  }, [communityId]);

  // ...
}
```

**Next.js App Router example for versions with asynchronous route parameters**

```tsx
export default async function CommunityPage({
  params,
}: {
  params: Promise<{ communityId: string }>;
}) {
  const { communityId } = await params;
  const community = await getCommunity(communityId);

  return <CommunityView community={community} />;
}
```

This puts data in the initial server response, removes the hydration-dependent request waterfall, cuts client loading-state code, and works with streaming and caching.

Before proposing this, confirm the component does not need client-only context for the fetch, and that the route's caching does not make user-specific data unsafe to render on the server.

For data refreshed or polled in the browser, use the existing query layer where available. Include every input that partitions the cache in the key.

```tsx
const inventoryQuery = useQuery({
  queryKey: ["inventory", communityId],
  queryFn: ({ signal }) =>
    fetch(`/api/inventory/${communityId}`, { signal }).then((response) => {
      if (!response.ok) {
        throw new Error("Unable to load inventory");
      }

      return response.json() as Promise<Home[]>;
    }),
});
```

Check retry, refetch, and caching defaults before moving the request. Scope the cache to the current user or tenant where necessary.

**If a fetch Effect must remain**, treat race conditions as part of the contract:

```tsx
useEffect(() => {
  let active = true;
  const controller = new AbortController();

  fetch(`/api/inventory/${communityId}`, { signal: controller.signal })
    .then((response) => {
      if (!response.ok) {
        throw new Error("Unable to load inventory");
      }

      return response.json() as Promise<Home[]>;
    })
    .then((homes) => {
      if (active) setInventory(homes);
    })
    .catch((error: unknown) => {
      if (active) reportInventoryError(error);
    });

  return () => {
    active = false;
    controller.abort();
  };
}, [communityId]);
```

Use the project's error and loading state. The guard prevents late writes after cleanup even if cancellation arrives too late.
If old results must disappear immediately on an ID change, associate results with their request key and render only matching data.

---

## 4. Reset state without an Effect

Preferred order when props change and local state must change with them:

1. Derive the value during render so no reset is needed.
2. Remount with a `key` when the whole subtree represents a new entity.
3. Adjust only the affected state during render.
4. If an external system also needs a reset, isolate that synchronization.

### Reset all local state with identity

**Avoid**

```tsx
function PlanEditor({ planId }: { planId: string }) {
  const [selectedElevation, setSelectedElevation] = useState<string | null>(
    null,
  );

  useEffect(() => {
    setSelectedElevation(null);
  }, [planId]);

  // ...
}
```

**Prefer**

```tsx
function PlanPage({ planId }: { planId: string }) {
  return <PlanEditor key={planId} planId={planId} />;
}
```

A changed key tells React this is a new component instance with fresh local state. It also throws away scroll position, focus, uncontrolled input values, and in-flight animations in that subtree — verify none of those matter before recommending it.

### Derive instead of resetting

```tsx
function ElevationPicker({ elevations }: { elevations: Elevation[] }) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const selectedElevation =
    elevations.find((elevation) => elevation.id === selectedId) ?? null;

  // ...
}
```

Storing an ID and deriving the object avoids clearing state when the list changes.

### Adjust some state during render

When only part of local state must change with a prop, and deriving or remounting is not enough, update that state during render. An Effect here paints stale UI first, then re-renders.

```tsx
function PlanEditor({ planId }: { planId: string }) {
  const [selectedElevation, setSelectedElevation] = useState<string | null>(
    null,
  );
  const [draftNotes, setDraftNotes] = useState("");
  const [prevPlanId, setPrevPlanId] = useState(planId);

  if (planId !== prevPlanId) {
    setPrevPlanId(planId);
    setSelectedElevation(null);
    // draftNotes intentionally survives the plan change
  }

  // ...
}
```

Constraints: update only state belonging to this component, guard with a previous-value comparison so the update cannot loop, and prefer deriving or a `key` whenever either removes the need for this pattern.

---

## 5. One source of truth

Effects are often used to keep two copies of the same information synchronized. Remove the duplicate instead.

**Avoid**

```tsx
const [localSelectedId, setLocalSelectedId] = useState(selectedId);

useEffect(() => {
  setLocalSelectedId(selectedId);
}, [selectedId]);

useEffect(() => {
  onSelectedChange(localSelectedId);
}, [localSelectedId, onSelectedChange]);
```

**Prefer**

```tsx
function SelectorField({
  selectedId,
  onSelectedChange,
}: {
  selectedId: string;
  onSelectedChange: (id: string) => void;
}) {
  return <Selector value={selectedId} onChange={onSelectedChange} />;
}
```

Strategies, roughly in order of preference:

- Lift state to the closest common parent.
- Use a controlled component.
- Derive secondary values during render.
- Store state in the URL when it represents navigation or a shareable filter.
- Use `useReducer` when several values change as one transition.

When two values must always agree, one of them is redundant.

Removing a prop-mirroring Effect can change the public API. If callers depend on the prop as a starting value only, make that explicit with a `defaultValue`-style API instead of silently switching to controlled.

---

## 6. `useSyncExternalStore` for external stores

Use it when React must render a snapshot owned outside React and re-render when that snapshot changes.

Typical cases: browser online status, `matchMedia`, custom global stores, external state containers, and cross-tab `storage` subscriptions whose current value is rendered.

```tsx
import { useSyncExternalStore } from "react";

function subscribe(callback: () => void) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);

  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function getSnapshot() {
  return navigator.onLine;
}

export function useOnlineStatus() {
  return useSyncExternalStore(subscribe, getSnapshot, () => true);
}
```

For SSR, `getServerSnapshot` must return the same initial data on the server and during client hydration.
The live `getSnapshot` may differ afterward. Cache object snapshots so repeated reads of unchanged state return the same reference.
See [React's server rendering guidance](https://react.dev/reference/react/useSyncExternalStore#adding-support-for-server-rendering).

Wrap this in a domain-specific custom Hook rather than exposing subscription details across the app.

Direction matters: *reading* a live external snapshot for render is `useSyncExternalStore`. *Writing* React state out to `localStorage` after it changes stays an Effect.

---

## 7. Callback refs for DOM-node lifetime

When setup exists specifically because a DOM node was attached, a callback ref is more precise than an Effect.

In React 19, a callback ref may return a cleanup function. When it does, React calls that cleanup on detach and does not pass `null` into the callback. Keep the callback identity stable with `useCallback` — an unstable callback tears down and re-creates the subscription on every render.

```tsx
function ResizablePanel() {
  const attachPanel = useCallback((node: HTMLDivElement) => {
    const observer = new ResizeObserver(() => {
      console.log(node.getBoundingClientRect());
    });

    observer.observe(node);

    return () => {
      observer.disconnect();
    };
  }, []);

  return <div ref={attachPanel} />;
}
```

Use an Effect instead when synchronization depends on several reactive props or state values, not only on whether a node is attached.

---

## 8. Keep Effects for real external synchronization

An Effect is correct when the component owns the lifecycle of an external process.

```tsx
function ChatRoom({ roomId }: { roomId: string }) {
  useEffect(() => {
    const connection = createConnection(roomId);

    connection.connect();

    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return null;
}
```

A good Effect has:

- A clearly identifiable external system.
- Dependencies that describe when synchronization must change.
- Cleanup that releases acquired resources, when applicable.
- Idempotent behavior when React re-runs setup in development.
- No synchronous state update whose only purpose is to derive renderable data.

### `useEffectEvent` for non-reactive Effect logic

Stable in React 19.2, imported from `react`. Use it when an Effect must call logic that reads the latest props or state without that logic becoming a reason to restart synchronization.

```tsx
function ChatRoom({ roomId, muted }: { roomId: string; muted: boolean }) {
  const onConnected = useEffectEvent(() => {
    if (!muted) {
      showNotification(`Connected to ${roomId}`);
    }
  });

  useEffect(() => {
    const connection = createConnection(roomId);

    connection.on("connected", () => {
      onConnected();
    });
    connection.connect();

    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return null;
}
```

Rules:

- Call Effect Events only from Effects or other Effect Events.
- Never during render, from ordinary event handlers, or passed to children or other Hooks.
- Never in a dependency array. The identity is intentionally unstable.
- Never as a way to hide a reactive value that should restart synchronization. If `roomId` changes the connection, `roomId` stays in the deps.

---

## 9. Initialize once per app load

Check the required lifetime first. Per-tab startup, user login, route entry, and component mount can occur at different times.
For idempotent browser startup, prefer the framework's client entry point.

```tsx
if (typeof window !== "undefined") {
  initializeClientDiagnostics();
}
```

A module can run again after a hot reload or in a separate bundle. A module flag can also survive a user change.
Do not use this pattern for per-request authentication, tenant state, or a subscription that needs cleanup.
Keep resource ownership with the component when setup must repeat after teardown.
