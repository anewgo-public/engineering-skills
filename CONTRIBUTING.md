# Contributing

Thank you for helping grow this skill catalog. Contributions are usually new skills, improvements to existing `SKILL.md` files, or reference material under `skills/<name>/`.

For how to install and invoke skills in your own harness, see [README.md](README.md).

## Branch policy

All changes land on **`main` through pull requests only**. Direct pushes to `main` are blocked by a GitHub branch ruleset.

**Workflow**

1. Sync with `main`: `git checkout main && git pull`
2. Create a branch: `git checkout -b add-skill-foo` (or `fix-…`, `docs-…`)
3. Commit on that branch and push: `git push -u origin HEAD`
4. Open a PR against `main` and address review feedback
5. Merge via GitHub after the PR is approved (when required) and checks pass

Do not commit directly on `main` locally and push — the remote will reject it. Maintainers merge through the PR UI (squash or merge commit per repo settings), not by pushing to `main`.

If you need a hotfix and cannot open a PR, ask a repo admin; bypass is limited on purpose.

## What belongs in this repo

**Good fits**

- Reusable agent workflows (tracing, teaching, review checklists, domain-specific search playbooks)
- Instructions the agent cannot infer reliably from code alone
- Optional `references/`, `examples/`, or `scripts/` that the skill points to when needed

**Poor fits**

- One-off prompts tied to a single ticket or branch
- Large dumps of generated code or secrets
- Skills that only duplicate generic coding advice with no team- or domain-specific value

Keep skills **focused**. One skill, one job. Split broad workflows into separate skills rather than one megaskill.

## Adding or updating a skill

### 1. Create the directory

```text
skills/<skill-name>/
├── SKILL.md              # Required
├── references/           # Optional — deep docs, loaded on demand
├── examples.md           # Optional
└── scripts/              # Optional — helpers the skill may call
```

Use **lowercase letters, numbers, and hyphens** for `<skill-name>`. It must match the `name` field in frontmatter.

### 2. Write `SKILL.md`

Every skill needs YAML frontmatter and a markdown body:

```markdown
---
name: your-skill-name
description: >-
  What the skill does (third person). Include trigger phrases so the agent
  knows WHEN to use it — file types, user phrases, repo names, etc.
---

# Your Skill Title

## Overview
...
```

**Frontmatter rules**

| Field | Rules |
|-------|--------|
| `name` | Max 64 chars; lowercase, hyphens only; must match folder name |
| `description` | Non-empty; max ~1024 chars; **third person**; state both **what** it does and **when** to use it |

**Description tips** (critical for discovery)

- Write in third person: “Traces GraphQL contracts…” not “I can trace…”
- Include concrete trigger terms (tools, repos, user phrases like “what breaks if I change this”)
- Prefer specific over vague: “PDF forms and extraction” beats “helps with documents”

**Body tips**

- Assume the agent is capable; only add context it would not already have
- Use step-by-step workflows, guardrails, and example outputs
- Keep `SKILL.md` under ~500 lines; move long tables and recipes to `references/`
- Link supporting files from the body so the agent knows when to open them

### 3. Update the catalog

Add or update the skill's entry in the [README catalog](README.md#skills-catalog).
For a new skill, link the entry from the goal table.
Follow the [research-codebase example](README.md#research-codebase) without separate labels for each part.

1. Summarize the skill in one sentence.
2. List the triggers as bullet points.
3. Show at least one example prompt as a blockquote.
4. Describe what the agent does and returns.
5. Link any references or scripts.

### 4. Open a pull request

Follow the [branch policy](#branch-policy) above. In short:

1. Branch from `main` with a descriptive name (e.g. `add-skill-foo`, `fix-research-codebase-citations`).
2. Use a Conventional Commits title and commit summary, for example `feat(research-codebase): add search recipe`, `fix(pr-review-toolkit): preserve requested review scope`, or `docs(contributing): clarify skill validation`.
3. Limit the PR to one skill or one logical change when possible.
4. In the PR description, note:
   - What problem the skill solves
   - Example user prompts that should trigger it
   - How you validated it (see below)

## Skill design guidelines

### Model portability

State the result, the decisions the agent can make, and how to verify completion.
Keep fixed steps for real dependencies, such as validating against the original plan or reserving audit capacity.
Use a short example that changes a decision. Avoid fixed model IDs, effort levels, and assumptions about available tools.
Identify the fallback or reporting limit when an essential capability is missing.

When testing a model change, compare behavior on the same inputs. Consult the relevant provider guidance for
[GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/prompt-engineering),
[Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6),
[Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2),
and [Gemini prompting](https://ai.google.dev/gemini-api/docs/prompting-strategies) for
[Gemini Neon](https://docs.cloud.google.com/gemini/platform/models/gemini/4-neon).
Record the client and model actually exercised. Reading a guide does not establish runtime compatibility.

### Workflows

- Start with **when** the skill applies, then **what** to do step by step.
- End with **output shape** (what the user should get) and **guardrails** (what not to do).
- Include at least one **concrete example** (user message + abbreviated ideal response).

### Progressive disclosure

Put always-needed steps in `SKILL.md`. Put lookup tables, search recipes, and long repo maps in `references/` and link them from a short section in `SKILL.md`.

### Scripts

If you add scripts under `scripts/`:

- Prefer small, deterministic helpers (validation, path discovery).
- Document inputs, outputs, and when the agent should run them.
- Do not rely on machine-specific absolute paths.

### Dependencies and secrets

- Do not commit API keys, tokens, or `.env` files.
- Document required env vars or external tools in the skill body, not in committed secrets.

## Testing your skill

Before opening a PR, try the skill in a real agent session:

1. **Link it** into your harness (same paths as [README.md](README.md#using-skills-in-your-coding-harness)):

   ```bash
   ln -s "$(pwd)/skills/<skill-name>" ~/.claude/skills/<skill-name>
   ```

   For Codex or Gemini CLI, use `~/.agents/skills/` for personal skills or `.agents/skills/` in the project.
   See the [catalog installation instructions](README.md#easy-install) for companion skills.

2. **Trigger it** with phrasing from your `description` and from the README catalog examples.
3. **Confirm** the agent follows the workflow, cites real paths when relevant, and respects guardrails.
4. **Check nearby requests.** Compare a positive example with a request that should select another skill or no skill.
5. **Exercise a failure case** when the workflow has significant side effects or an important fallback.
   Use a disposable fixture. Check the actual output and changed files, including any untracked files.
6. **Iterate** on the smallest instruction that explains an observed failure. Repeat the example in a fresh context.

If the skill requires a specific monorepo layout, name it in the description and the catalog's trigger bullets.

## Changing an existing skill

- **Behavior change** — update `SKILL.md` and the matching README catalog section.
- **Reference-only change** — update `references/`; touch README only if user-facing “how to use” changes.
- **Breaking renames** — rename the folder and `name` in frontmatter together; update README and call out the rename in the PR.

## Style and consistency

- Match the tone and structure of existing skills (`research-codebase`, `learn-quiz`).
- Use `rg`, concrete repo paths, and verification steps where the skill is code-oriented.
- Use checklists and staged flows where the skill is process-oriented (teaching, review).
- American English in docs unless the skill is locale-specific.

## Repository layout

See [Repository layout in README.md](README.md#repository-layout) for the canonical tree. The skill-folder shape is shown in [Create the directory](#1-create-the-directory) above.

## Questions

If you are unsure whether an idea fits as a skill, open an issue with the workflow you want and a few example user prompts. We can decide whether it belongs here or in a project-local `.claude/skills/` copy instead.
