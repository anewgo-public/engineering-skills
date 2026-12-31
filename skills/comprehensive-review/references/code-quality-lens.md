<!-- Origin: Adapted from pstack's interrogate/references/code-quality-review.md (https://github.com/cursor/plugins/tree/main/pstack, MIT License, Copyright (c) 2026 Lauren Tan; full notice in ../THIRD_PARTY_NOTICES.md), through pstack-distilled. It replaces the external thermo-nuclear-code-quality-review dependency. -->

# Code quality lens

Look for simpler designs that preserve behavior. Show what complexity the change introduces and how a specific alternative removes it.

## Checks

- Follow the main path and its exceptions. Can one representation remove several branches, flags, or special cases?
- Trace ownership. Look for business rules split across unrelated modules or copied from an existing helper.
- Check whether wrappers clarify a boundary or hide a conversion, an unsafe cast, or a silent fallback.
- Examine growth in large files. Identify responsibilities that now change together or must stay consistent.
  Use a project size limit only where the project defines one.
- Check ordering and atomicity. Identify actual dependencies before proposing concurrent work.
- For a proposed simplification, verify error behavior, callers, tests, and compatibility obligations.

## Ranking

Use P2 for a concrete maintenance cost such as duplicate rules that must stay in sync.
Use P3 for optional improvements. File size or a single caller alone does not establish a defect.
For P0 or P1, show the failure path and rank its impact using the review packet.
