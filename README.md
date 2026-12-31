# Engineering Skills

A catalog of [Agent Skills](https://agentskills.io/home) for coding assistants, used by engineers and agents at Anewgo.
Each folder under `skills/` contains a `SKILL.md` entry point and any task-specific references.
Use the [skills catalog](#skills-catalog) to match a request to a workflow.

## Using skills in your coding harness

### Easy install

Use one installation method per client to avoid duplicate skill names.
If your existing catalog link already exposes all 12 skills, keep it.

For a new personal install, run this from the root of the checkout.
The loop links each skill directory and leaves existing entries alone.
Choose the destination for your client.

```bash
# Codex or Gemini CLI
dest="$HOME/.agents/skills"
# For Claude Code use this destination instead
# dest="$HOME/.claude/skills"

mkdir -p "$dest"
for skill in "$PWD"/skills/*/SKILL.md; do
  source_dir=${skill%/SKILL.md}
  target="$dest/${source_dir##*/}"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf 'Already exists: %s\n' "$target"
    continue
  fi
  ln -s "$source_dir" "$target"
done
```

Start a fresh session and check that the client lists the expected skills.
For client-specific discovery rules see [Codex](https://developers.openai.com/codex/skills),
[Claude Code](https://code.claude.com/docs/en/skills), and [Gemini CLI](https://geminicli.com/docs/cli/skills/).

### Install a specific skill

Link a single directory from the checkout root. Adjust `dest` for your client.
For a project install use the project's `.agents/skills/` or `.claude/skills/` directory.
Keep machine-specific absolute links out of version control.

```bash
dest="$HOME/.agents/skills"
mkdir -p "$dest"
target="$dest/research-codebase"
if [ ! -e "$target" ] && [ ! -L "$target" ]; then
  ln -s "$PWD/skills/research-codebase" "$target"
fi
```

Include `create-plan` with `iterate-plan`. For the full `comprehensive-review` workflow,
include `pr-review-toolkit`, `adversarial-review`, and `deslop-writing`.

### How to invoke a skill

Ask for the task in plain language or name the skill.
For example, use `$create-plan` in Codex, `/create-plan` for a personal Claude Code skill,
or `/coding-harness:create-plan` for the Claude plugin.

Give the target, desired result, and any limits. For example, “Review tests only on PR #123. Keep the results in chat.”
Each `SKILL.md` defines when to load its references. The workflows use the configured model and available tools.
Model choice, delegation, permission to edit, and permission to share code with another provider are separate decisions.

### Adding a new skill

See [CONTRIBUTING.md](CONTRIBUTING.md) for authoring, catalog, and validation requirements.

---

## Skills catalog

| Goal | Skill |
|---|---|
| Map current code | [research-codebase](#research-codebase) |
| Write or change a plan | [create-plan](#create-plan) · [iterate-plan](#iterate-plan) |
| Execute or verify a plan | [implement-plan](#implement-plan) · [validate-plan](#validate-plan) |
| Review a change | [pr-review-toolkit](#pr-review-toolkit) · [comprehensive-review](#comprehensive-review) · [adversarial-review](#adversarial-review) |
| Investigate a persistent problem | [hard-problem](#hard-problem) |
| Check React Effects | [react-useeffect-alternatives](#react-useeffect-alternatives) |
| Practice or edit | [learn-quiz](#learn-quiz) · [deslop-writing](#deslop-writing) |

### `comprehensive-review`

Combines five independent, read-only reviews of one snapshot into a ranked PR comment.

- Use it for a full or multi-agent review of a PR, branch, or local change.
- Choose it when you need code quality, focused checks, adversarial challenge, contract evidence, and intent assessed together.

> Run a comprehensive review of PR #415. The UI is available at `http://localhost:3000`. Keep the report in chat.

The agent uses fresh contexts, in batches if needed. It verifies disputed findings against the code.
The report ranks findings P0 to P3 and states whether coverage was complete, partial, or blocked.
The agent lists dismissed findings outside the comment. It does not post to the PR.
If only sequential review is available, the agent checks whether that meets your needs.

The review uses `pr-review-toolkit`, the [adversarial lenses](skills/adversarial-review/references/reviewer-lenses.md),
and `deslop-writing` for the final prose. The agent checks project, personal, and plugin installations
before reporting a missing companion file.
The [code quality lens](skills/comprehensive-review/references/code-quality-lens.md) includes material adapted from pstack
under the [MIT license](skills/comprehensive-review/THIRD_PARTY_NOTICES.md).

### `create-plan`

Writes or revises an implementation plan grounded in current code, callers, and tests.

- Use it to turn a ticket into phases with measurable success criteria.
- Use it to change a plan in place, including dependencies and scope exclusions.

> Plan rate limiting for the login route. Include rollout and rollback.
>
> Update `thoughts/shared/plans/login.md` to split Phase 2 into migration and backfill.

The agent separates automated checks from manual scenarios and flags conflicts before edits.
It identifies assumptions and blocking decisions. It follows your requested format, including chat only.
The default location for a saved plan is `thoughts/shared/plans/`.

[Plan template and naming](skills/create-plan/references/plan-template.md)

### `deslop-writing`

Revises, drafts, or reviews prose for clarity and a natural voice, using ASD-STE100 as a guide.

- Use it to remove filler or formulaic language while preserving facts and qualifications.
- Ask for a review or score when you want feedback without a rewrite.

> Deslop this abstract. Preserve every citation and uncertainty estimate.
>
> Review the release notes for formulaic phrasing. Leave the file alone.

The agent checks directness, clarity, rhythm, trust, authenticity, and density.
It can quote problems and suggest local fixes or deliver revised text. Style alone cannot establish authorship.

[Word choice](skills/deslop-writing/references/phrases.md) ·
[Sentence patterns](skills/deslop-writing/references/structures.md) ·
[Worked examples](skills/deslop-writing/references/examples.md) ·
[Standalone use and attribution](skills/deslop-writing/README.md)

### `hard-problem`

Coordinates a budgeted search with independent approaches, a resumable ledger, and an adversarial audit.

- Use it after repeated attempts fail on a reproducible engineering question or a difficult proof.
- Choose it when a partial result must be kept distinct from a complete solution.

> hard-problem — Three fixes failed to stop duplicate charges. I need a deterministic repro and a patch.
> Cap concurrency at 4 and total worker turns at 24. Reserve 4 turns for audit. Return a partial if needed.

The agent confirms a completion contract before launch. Blind explorers return checkable artifacts.
The agent records gaps before sharing selected results with integrators.
Auditors check every requirement and independently challenge the candidate.
On resume, the agent reconciles active work and spend before assigning more.
It stops on verified success or follows the approved budget and stop rule.
Writable experiments require isolated copies and authorization.

[Contract and example](skills/hard-problem/references/contract-template.md) ·
[Run ledger](skills/hard-problem/references/run-ledger-template.md) ·
[Protocol origins](skills/hard-problem/references/provenance.md)

### `implement-plan`

Implements and checks the requested phases of an approved plan.

- Use it to start a phase or execute the whole plan.
- Use it to resume work after a partial implementation.

> Implement Phase 2 in `thoughts/shared/plans/login.md`. Stop before Phase 3.

The agent compares prior progress with the current checkout and preserves existing changes.
It runs applicable checks, records verified work, and keeps blocked criteria open.
For the full plan it continues until completion or a required gate. It preserves the acceptance criteria.

### `iterate-plan`

Keeps the legacy `iterate-plan` command available through `create-plan`.

- Use it for existing scripts, prompts, or habits that call the alias.
- Use `create-plan` directly for ordinary plan revisions.

> iterate-plan rollout.md — add a rollback step.

The alias calls [Revise an existing plan](skills/create-plan/SKILL.md#revise-an-existing-plan).
Install `create-plan` with it.

### `learn-quiz`

Teaches the reasoning behind a change or plan through an interactive debrief.

- Use it to practice explaining the problem, solution, and downstream impact.
- Ask for a short quiz, a particular level of explanation, or a resumable session.

> Quiz me on the retry fix. Ask one question at a time and keep it in chat.

The agent waits for each response, teaches what you missed, and records demonstrated understanding.
A full debrief includes a revert scenario. You can stop with open items.
Saved checklists default to `thoughts/learn-quiz/<session-topic>.md`.

### `pr-review-toolkit`

Reviews a diff for actionable defects and reports findings by severity with source locations.

- Use it for a routine PR, branch, or working-tree review.
- Request a specific lens for code, tests, errors, comments, types, or simplification.

> Review tests and error handling only on PR #123.
>
> Review all my local changes, including untracked files.

The agent checks the actual target and affected callers. It separates verified defects from open questions and optional improvements.
It reports checks run and residual risks. Request fixes separately or include them in the original scope.

### `adversarial-review`

Challenges a change or plan through the Skeptic, Architect, and Minimalist lenses and gives a verdict.

- Use it to test assumptions, design boundaries, and whether the proposed complexity is necessary.
- Request cross-model review when you want an independent challenge from another model family.

> Adversarial review of this branch against main. Stay in this harness.
>
> Review this plan with a different model family. Mark the review incomplete if that is unavailable.

The agent selects one to three lenses and verifies the findings.
An authorized cross-model route is preferred. If none succeeds, the agent labels the same-harness fallback or self-review.
A partially successful cross-model review remains `INCOMPLETE`. A required model or lens cannot be silently omitted.
The other verdicts are `PASS`, `CONTESTED`, and `REJECT`. One verified blocker is enough for rejection.

[CLI setup and credentials](skills/adversarial-review/references/cross-model-auth.md) ·
[Lenses](skills/adversarial-review/references/reviewer-lenses.md) ·
[Reviewer brief](skills/adversarial-review/references/reviewer-prompt.md) ·
[Verdict rules](skills/adversarial-review/references/verdict-format.md)

### `react-useeffect-alternatives`

Checks whether React Effects own external work and proposes or implements suitable alternatives.

- Use it to decide whether a new Effect is needed or to audit `useEffect` and `useLayoutEffect`.
- Use it for dependency warnings, stale fetches, state resets, or repeated subscriptions.

> Audit `src/components/HomeFilters.tsx`. Explain why changing the label reconnects the subscription.

The agent checks the installed React version and follows callers and state ownership.
It gives each Effect one verdict, `KEEP`, `REPLACE`, or `RESTRUCTURE`.
Mixed Effects can retain their subscription while derived state moves to render.
An audit leaves code unchanged. Ask for a fix to apply and verify the change.

[Replacement examples](skills/react-useeffect-alternatives/references/replacements.md) ·
[Review checklist](skills/react-useeffect-alternatives/references/review-checklist.md) ·
[Detection and verification](skills/react-useeffect-alternatives/references/detection.md)

### `research-codebase`

Documents how the current code works with citations to actual paths and lines.

- Use it for a technical reference, an onboarding question, or an end-to-end map.
- Ask for an answer in chat or a saved research document.

> Document how session resumption works from the request to storage.
>
> Trace the event pipeline and cite the source files here. No file edits.

The agent verifies current behavior, distinguishes history from live evidence, and identifies missing links.
An explicit `research-codebase` invocation saves a report unless you request a chat-only answer.
Saved reports default to `thoughts/shared/research/`. Follow-up research can extend the same report.
GitHub permalinks are used only for matching published code.

[Research template](skills/research-codebase/references/research-template.md) ·
[Directory layout and path normalization](skills/research-codebase/references/thoughts-layout.md)

### `validate-plan`

Checks completed or in-progress work against the original plan and reports deviations without changing the project.

- Use it after implementation to verify phases and success criteria.
- Include the base revision and any local work you want checked.

> Validate `thoughts/shared/plans/login.md` against main. Include my unstaged changes.

The agent compares the plan at the base revision or its first commit with later revisions.
It identifies approved changes and checks the implemented behavior independently of checkboxes.
It runs applicable authorized checks and reports evidence, gaps, and any limits on independence.
Each phase is complete, partial, missing, or unverified.

---

## Repository layout

```
engineering-skills/
├── README.md                 # Skill catalog and install notes (this file)
├── CONTRIBUTING.md           # How to add or change skills
├── HOWTO.md                  # Worked end-to-end workflow examples
├── LICENSE                   # MIT license
├── THIRD_PARTY_NOTICES.md    # Upstream sources and licenses
├── LICENSES/                 # Full text of other licenses
├── AGENTS.md                 # Review guidance for agents (CLAUDE.md is an include shim)
├── .claude-plugin/           # Plugin and marketplace metadata
└── skills/                   # One folder per skill — the catalog above is the full list
    ├── adversarial-review/
    │   ├── SKILL.md          # Always present: frontmatter (name, description) + workflow
    │   └── references/       # Optional: on-demand detail, linked from SKILL.md
    ├── comprehensive-review/
    │   ├── SKILL.md
    │   └── references/
    ├── create-plan/
    │   ├── SKILL.md
    │   └── references/
    ├── deslop-writing/
    │   ├── SKILL.md
    │   ├── README.md
    │   └── references/
    ├── hard-problem/
    │   ├── SKILL.md
    │   └── references/
    ├── implement-plan/
    │   └── SKILL.md
    ├── iterate-plan/
    │   └── SKILL.md
    ├── learn-quiz/
    │   └── SKILL.md
    ├── pr-review-toolkit/
    │   └── SKILL.md
    ├── react-useeffect-alternatives/
    │   ├── SKILL.md
    │   └── references/
    ├── research-codebase/
    │   ├── SKILL.md
    │   └── references/
    └── validate-plan/
        └── SKILL.md
```

## Origins and credits

Many of these skills started from work that other people shared. We have since rewritten and adapted them.

| Skill | Origin |
|---|---|
| `research-codebase`, `create-plan`, `iterate-plan`, `implement-plan`, `validate-plan` | [HumanLayer's Claude Code commands](https://github.com/humanlayer/humanlayer/tree/99abe673498cf8bdcd5f989aebe9406a27185b3b/.claude/commands) (Apache-2.0) |
| `pr-review-toolkit` | [pr-review-toolkit](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit) by Anthropic (Apache-2.0) |
| `adversarial-review` | [adversarial-review in noodle](https://github.com/poteto/noodle/tree/main/.agents/skills/adversarial-review) by Lauren Tan (MIT) |
| `comprehensive-review` | The code quality lens comes from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT) |
| `deslop-writing` | [skill-deslop](https://github.com/stephenturner/skill-deslop) by Stephen Turner (MIT), which draws on [stop-slop](https://github.com/hardikpandya/stop-slop) by Hardik Pandya (MIT) and [tropes.fyi](https://tropes.fyi) by Ossama Hassanein (CC BY 4.0) |
| `learn-quiz` | The "Learn Quiz" prompt by Suzanne at Anthropic, [shared by @trq212](https://x.com/trq212/status/2061545633560010826) |
| `hard-problem` | A multi-agent prompt for the Cycle Double Cover Conjecture. See [protocol origins](skills/hard-problem/references/provenance.md) |

## License

[MIT](LICENSE), except where a notice states otherwise. Adapted material keeps its upstream license.
See the [third-party notices](THIRD_PARTY_NOTICES.md).
