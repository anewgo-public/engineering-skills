# deslop-writing

A skill for revising, drafting, and reviewing prose in a natural voice.

## What it does

The skill uses ASD-STE100 as a guide at about 80 percent compliance.
It removes filler and repetition while keeping the author's voice, facts, and qualifications.
For technical and scientific text, it retains domain terms and the strength of the evidence.
It reviews style without inferring who wrote the text.

## Installation

This skill ships in the [coding-harness](../../README.md) catalog. Link it the same
way as any other skill in this repo:

```bash
# Claude: personal, available in all projects
mkdir -p ~/.claude/skills
ln -s /path/to/coding-harness/skills/deslop-writing ~/.claude/skills/deslop-writing

# Codex or Gemini CLI
mkdir -p ~/.agents/skills
ln -s /path/to/coding-harness/skills/deslop-writing ~/.agents/skills/deslop-writing
```

To package it as a standalone `.skill` file for [customize/skills](https://claude.ai/customize/skills)
on the web or Claude Desktop:

```sh
cd /path/to/coding-harness/skills/deslop-writing
zip -r deslop-writing.skill SKILL.md references/
```

See the root [README](../../README.md#using-skills-in-your-coding-harness) for
project and catalog installation options.

## How to use it

Ask for a natural draft, a rewrite, or a review. A review leaves the source text intact.
For example, try one of these requests.

- "Review this draft using the deslop-writing checklist"
- "Score this text on the deslop-writing rubric"
- "Deslop this paragraph and preserve the uncertainty"
- "Rewrite this section in Simplified Technical English"
- "Cut this for simplicity and brevity, but keep the voice"

## Review dimensions

The skill uses the [six checks in SKILL.md](SKILL.md#check-the-result).

| Dimension | Check |
|---|---|
| Directness | Does the passage state the point early? |
| Clarity | Can the reader tell who does what and under which conditions? |
| Rhythm | Do sentences flow without forced fragments or repetition? |
| Trust | Are the claims supported and appropriately qualified? |
| Authenticity | Does the language fit this author and audience? |
| Density | Can anything be cut without losing meaning? |

A review quotes the specific issue and suggests a local fix.

## Skill structure

```
deslop-writing/
├── SKILL.md              # Delivery modes, editing guidance, review dimensions
├── README.md             # This file
├── THIRD_PARTY_NOTICES.md # Upstream licenses
└── references/
    ├── phrases.md        # Word choice and qualifiers
    ├── structures.md     # Sentence and paragraph patterns
    └── examples.md       # Before/after transformations
```

## Acknowledgments

This skill is adapted from **skill-deslop** by [Stephen Turner](https://github.com/stephenturner)
([github.com/stephenturner/skill-deslop](https://github.com/stephenturner/skill-deslop)),
renamed to `deslop-writing` for this catalog.

That project was built in part by combining and synthesizing material from two open sources:

- **AI writing tropes catalog** from [tropes.fyi](https://tropes.fyi/) by [Ossama Hassanein](https://ossama.is). Its patterns are merged into `references/phrases.md` and `references/structures.md`.
- **stop-slop** from [github.com/hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) by [Hardik Pandya](https://hvpandya.com). The phrase lists, structural patterns, before/after examples, and review dimensions draw from this project.

## License

MIT, except for material adapted from tropes.fyi, which is CC BY 4.0.
See [third-party notices](THIRD_PARTY_NOTICES.md) for the upstream licenses.
