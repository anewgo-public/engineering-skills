# Thoughts Directory Layout

Use this reference when searching or reporting files in `thoughts/`.

## Directory Layout

```text
thoughts/
├── shared/          # Team-shared documents
│   ├── research/    # Research documents
│   ├── plans/       # Implementation plans
│   ├── tickets/     # Ticket documentation
│   └── prs/         # PR descriptions
├── <username>/      # Personal thoughts (one dir per user)
│   ├── tickets/
│   └── notes/
├── global/          # Cross-repository thoughts
└── searchable/      # Read-only search directory containing hard links
```

## Search Behavior

- Search `thoughts/shared/`, user-specific directories, and `thoughts/global/`.
- You may search through `thoughts/searchable/`, but never report those paths directly.
- Preserve the directory structure when reporting results.

## Path Normalization

If a hit appears under `thoughts/searchable/`, remove only the `searchable/` path segment before reporting it.

Examples:
- `thoughts/searchable/shared/research/api.md` -> `thoughts/shared/research/api.md`
- `thoughts/searchable/<username>/tickets/eng_123.md` -> `thoughts/<username>/tickets/eng_123.md`
- `thoughts/searchable/global/patterns.md` -> `thoughts/global/patterns.md`

Do not rewrite any other path segment.
