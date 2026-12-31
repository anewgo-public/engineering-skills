# Research document template

Default to `thoughts/shared/research/YYYY-MM-DD-ENG-XXXX-description.md`.
Use the actual ticket ID or omit it, as in `2026-05-12-session-resumption.md`.
Adapt the layout to the project. Use real values and omit unavailable fields.
Mark incomplete coverage in the summary.

```markdown
---
date: <ISO timestamp with timezone>
researcher: <author>
git_commit: <full revision>
branch: <branch>
repository: <repository>
topic: "<research question>"
tags: [research, codebase]
status: <complete or partial>
last_updated: <YYYY-MM-DD>
last_updated_by: <author>
---

# [Research question]

## Summary
[Answer, scope, and relevant local changes relative to the recorded commit.]

## How it works
[Trace the request or data. Cite the source at each transition.]
[Show a diagram when it clarifies branches, service boundaries, or ownership.]

## Historical context
[Relevant dated decisions and how they compare with current code.]

## Open questions
[Unverified behavior and missing evidence.]
```

For a published GitHub revision, link each matching location as
`[path:line](https://github.com/OWNER/REPO/blob/SHA/path#L42)`.
Keep local paths when lines differ. Exclude credentials from remote URLs.

For an appended follow-up, preserve the original snapshot.
Record the new question, timestamp, revision, and evidence under `## Follow-up Research [timestamp]`.
Update `last_updated`, `last_updated_by`, and `last_updated_note` where the report uses frontmatter.
