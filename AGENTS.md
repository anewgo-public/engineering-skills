# Agent instructions — Coding Harness

This repository is a **catalog of Agent Skills** — markdown workflows under `skills/<name>/` that teach agents specialized tasks. Most changes are instructions, references, and catalog docs — not application code.

When creating commits or pull requests for this repository, follow Conventional Commits 1.0.0 for commit summaries and PR titles.

When reviewing a PR, branch, or working-tree diff here, treat **skill quality and agent behavior** as the product. Read [CONTRIBUTING.md](CONTRIBUTING.md) for authoring rules; this file covers how to review changes effectively.

## Review stance

- Report **high-confidence** issues that would cause wrong agent behavior, broken discovery, or user confusion.
- Prefer fewer, stronger findings over broad editorial commentary.
- Separate **defects** (must fix) from **suggestions** (optional polish).
- If nothing material is wrong, say so clearly and note any limits (e.g. skill not exercised in a live session).
- Do **not** make edits unless the user asks you to fix findings.

## What to review by change type

### New or updated skill (`skills/<name>/`)

| Area | What to check |
|------|----------------|
| **Frontmatter** | `name` matches folder name; lowercase + hyphens only; `description` is third person, states **what** and **when**, and includes concrete trigger phrases. |
| **Discovery** | Would an agent pick this up from the description alone? Vague descriptions ("helps with documents") are a defect. |
| **Workflow** | Clear steps: when it applies → what to do → output shape → guardrails (what **not** to do). |
| **Scope** | One skill, one job. Megaskills that mix unrelated workflows should be split. |
| **Progressive disclosure** | See [Size and structure](#size-and-structure) — `SKILL.md` is the routing layer; detail belongs in `references/` with explicit “read when” links. |
| **Examples** | At least one concrete user prompt + abbreviated ideal response or output shape. |
| **Dependencies** | Required tools, env vars, repo layouts, or external CLIs documented in the body — not committed as secrets. |
| **Scripts** | If `scripts/` exists: inputs/outputs documented, paths portable, behavior deterministic. |
| **Consistency** | Tone and structure match existing skills (`learn-quiz`, `research-codebase`, `create-plan`). |

### README catalog (`README.md`)

Check the [README catalog](README.md#skills-catalog) for each new skill or change to user-facing behavior or triggers.
Flag missing or outdated entries. Use the [catalog format](CONTRIBUTING.md#3-update-the-catalog) to check the summary,
trigger bullets, example prompt, expected behavior, and any links to references or scripts.

### Size and structure

Length limits reflect **progressive disclosure** — what loads into context, and when. Per the [Agent Skills spec](https://agentskills.io/specification): frontmatter is always visible; the full `SKILL.md` loads on activation; `references/` and `scripts/` load only when the skill directs the agent to them.

| File | Guideline | Review action |
|------|-----------|---------------|
| **`description` (frontmatter)** | ≤ ~1024 chars; specific triggers, not padded synonyms | Flag vague or bloated descriptions that hurt discovery |
| **`SKILL.md`** | < 500 lines and < ~5,000 tokens | **> 500 lines** → suggest splitting into `references/` before merge |
| **`references/*.md`** | As long as needed | **> ~100 lines** without a table of contents → suggest adding one |
| **Reference depth** | One level from `SKILL.md` | Flag chains like `SKILL.md → A.md → B.md` — link `B` directly from `SKILL.md` |

When reviewing length, ask whether every section **must** load on activation. Workflow steps, guardrails, and “read X when Y” routing belong in `SKILL.md`. Lookup tables, API details, search recipes, and long examples belong in `references/`.

A long `SKILL.md` is not automatically wrong if it is dense, essential workflow — but default to splitting when the file crosses 500 lines or mixes “always needed” steps with on-demand reference material.

### Reference-only changes (`references/`, `scripts/`, etc.)

- Accuracy and alignment with the parent `SKILL.md` workflow.
- README touch only required if "how to use" or triggers change.
- Watch for stale wikilinks, broken relative paths, or tables that contradict the main skill.

### Plugin / marketplace metadata (`.claude-plugin/`)

- `plugin.json` description reflects the current skill set.
- `marketplace.json` entries point at valid plugin sources, and plugin/README descriptions
  mention user-facing new skills where appropriate.

### Docs-only (`HOWTO.md`, `CONTRIBUTING.md`)

- Consistency with actual install paths and repo layout in [README.md](README.md).

## High-confidence defect patterns

These are worth blocking or calling out:

1. **`name` / folder mismatch** — breaks symlinks and skill discovery.
2. **Missing or weak `description`** — agent will not trigger the skill when users expect it to.
3. **Undocumented guardrails** — skill tells the agent to edit code, spawn subprocesses, or use secrets without saying when to stop or what auth is required.
4. **Secrets or machine-specific paths** in committed files.
5. **Broken progressive disclosure** — critical steps only in `references/` but never linked from `SKILL.md`, or `SKILL.md` over 500 lines that should be split.
6. **README drift** — catalog promises behavior the skill no longer implements.
7. **Over-broad scope** — skill duplicates generic coding advice with no team- or domain-specific value ([CONTRIBUTING.md](CONTRIBUTING.md) poor-fit criteria).
8. **Contradictory instructions** — e.g. "do not edit" in one section and "fix issues inline" in another without scope.

## What usually does *not* need review

- Prose style preferences that do not change agent behavior.
- Line-level markdown formatting unless it breaks rendering or frontmatter parsing.
- Absence of unit tests — skills are validated by **live agent sessions**, not test suites (unless the PR adds `scripts/` with testable logic).
- Exhaustive coverage of every edge case in `references/` — depth is good if linked and accurate.

## Validation evidence

Ask whether the author exercised the skill before merge. Strong PRs note:

- How the skill was linked into a harness (`~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex or Gemini CLI)
- Example prompts that **did** trigger it
- Example prompts that should **not** trigger it (if ambiguous)
- Whether the agent followed steps, cited real paths, and respected guardrails

If the PR changes triggers or workflow, flag missing validation as a review gap — not always a blocker for small typo fixes.

## Choosing a review approach

| Situation | Approach |
|-----------|----------|
| Standard PR / pre-merge review | Use `pr-review-toolkit` — apply the **comments** lens heavily for skill prose; **code** lens for scripts; skip **tests** unless scripts or executable helpers changed. |
| Large skill addition or rewrite (200+ lines, many files) | Consider `adversarial-review` for Skeptic / Architect / Minimalist pressure on scope and complexity. |
| Quick doc or reference tweak | Read the diff; confirm links and consistency with parent `SKILL.md`. |

## Review output format

Findings first, ranked with the P0 to P3 scale that `pr-review-toolkit` and `comprehensive-review` use. In this repo:

- `P0` or `P1`: wrong behavior, broken discovery, secrets, or catalog/skill mismatch.
- `P1` or `P2`: unclear workflow, missing guardrails, missing README update, or weak triggers.
- `P3`: optional clarity, structure, or example improvements.

For each finding: file path, what is wrong, why it matters for agent behavior, and a concrete fix when obvious.

If there are no P0 or P1 findings, state that the change looks ready to merge, subject to author validation notes and any unrun live-session checks.
