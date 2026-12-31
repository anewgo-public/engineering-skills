---
name: research-codebase
description: >-
  Maps current code paths with source citations for requests such as
  "research the codebase", "document how this works", or "trace the event flow".
  Focuses on current behavior before planning or changing code.
---

# Research the codebase

Answer the user's question about the current system. Keep proposals, fixes, and critique separate and include them only if requested.
If the topic is missing, ask for it.

## Trace the behavior

- Start with the named files and relevant constraints. Follow the path from the entry point through callers, branches, and side effects.
  Check configuration and tests where they change the answer. For a broad question, split by independent paths.
- Verify important claims in the requested revision or working tree and cite `file:line`.
  Distinguish static evidence, observed behavior, and inference. Name gaps such as missing services or inaccessible dependencies.
- When prior decisions matter, search relevant `thoughts/` records if present.
  Use [the directory layout](references/thoughts-layout.md) to normalize `searchable/` paths.
  Date historical claims and check them against live code. Use external research only when requested. Link sources used.
- Stop when the requested path and relevant alternatives are accounted for, or state where the evidence ends.
  Omit credentials and private payloads from examples.

## Deliver

Honor the requested destination and format. For a direct question, cite the key paths inline.
Save a report for a requested write-up or an explicit `research-codebase` invocation unless the user asks for chat only.
For a research document, use the project convention or `thoughts/shared/research/`.
Consult [the research template](references/research-template.md) for filenames and metadata.
Record the actual revision and local changes. Omit unavailable metadata.

Link to an exact GitHub commit only when the remote, published revision, and cited lines match.
Keep local citations for modified or untracked files. Summarize the answer and give the saved path.
For follow-up research on a saved report, append a dated section to that report and update its metadata unless the user requests chat only.

> "Research how sessions resume. Just answer here."

"`resume()` in `src/session.ts:42` reads the cookie. `loadSession()` in `src/store.ts:18` checks expiry before returning the user.
I could verify the local store only."
