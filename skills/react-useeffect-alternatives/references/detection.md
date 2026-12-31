# Detection and verification

Search only directories in scope. Adjust the example path `src` to match the project.
Use `rg` or an equivalent source search. For ripgrep, `-tts` covers TypeScript and TSX, and `-tjs` covers JavaScript and JSX.

## Finding candidates

```bash
# Direct calls and imports, including aliases to trace
rg -tts -tjs -n '\buse(Layout)?Effect\b' src

# Possible setters in short Effect bodies
rg -tts -tjs -U -n 'use(Layout)?Effect\(\(\) => \{[^}]*set[A-Z]' src

# Request sites and surrounding context
rg -tts -tjs -n -B 6 '\b(fetch\(|axios\.|useSWR\(|\.query\()' src

# Suppressed lint diagnostics
rg -n 'eslint-disable.*(exhaustive-deps|set-state-in-effect|react-hooks)' src

# Subscriptions, timers and observers
rg -tts -tjs -n -A 5 '(addEventListener|setInterval|new (Resize|Intersection|Mutation)Observer|\.subscribe\()' src
```

Search hits are leads. Trace aliases, wrappers, and custom Hooks. A match can be an import or a comment.
The multiline setter pattern stops at a closing brace, misses nested blocks, and also matches `setInterval` and `setTimeout`.
Avoid broad multiline expressions that can span several Effects. Count inspected Effects, not matching lines.

## Lint configuration

Check the package version, preset, and effective configuration.

```bash
rg -n --hidden -g 'package.json' -g 'eslint.config.*' -g '.eslintrc*' 'react-hooks'
```

| Rule | What to check |
|---|---|
| `react-hooks/exhaustive-deps` | Reactive values referenced by the Effect |
| `react-hooks/set-state-in-effect` | Synchronous updates that create avoidable render passes |
| `react-hooks/set-state-in-render` | Unconditional updates during render |
| `react-hooks/rules-of-hooks` | Conditional or nested Hook calls |

Run the configured linter without autofix when appropriate. Report actual violations and their impact.
Do not infer a lint failure from the plugin version alone.

## Verifying a replacement

Distinguish code inspection from runtime evidence. For an applied change, run relevant project type checks, lint, and component tests.

- **Derived state.** Check each JSX consumer, including first render, prop changes, and local edits.
- **Identity reset.** Verify focus, scroll, uncontrolled inputs, open dialogs, and active animations.
- **Server move.** Check client-only context, hydration, and cache isolation between users.
- **Fetch.** Test rapid identifier changes with responses reversed. Check loading, failure, cancellation, and retries.
  Assert which data the user sees. A request count alone can include legitimate retries or development checks.
- **Retained Effect.** In development with root Strict Mode, exercise setup, cleanup, and setup again.
  Verify that only the intended resources remain active, then unmount and check teardown.
  A second setup alone does not imply a leak.
