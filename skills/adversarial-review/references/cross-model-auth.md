# Cross-model CLI setup

Use this path only for an authorized external review. A managed reviewer in the current harness may already satisfy the request.
Confirm the destination, effective model family, data permissions, and cost limits before sending material.
Use a trusted configuration with read-only access and no side-effecting hooks, integrations, or extra delegates.
If those limits cannot be enforced, use the fallback in the skill.

## Check the available client

Use `command -v codex` and `codex exec --help`, or `command -v claude` and `claude --help`.
Check the installed flags. Skip missing or incompatible clients.
Avoid a separate paid test prompt. The actual review is the authentication check.

- [Codex non-interactive mode](https://developers.openai.com/codex/noninteractive) can use saved CLI authentication.
  For automation, a secret manager can supply `CODEX_API_KEY` to the reviewer process only.
- [Claude Code authentication](https://code.claude.com/docs/en/authentication) depends on the configured provider and execution environment.
  Automation options include `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` or `ANTHROPIC_API_KEY`.
  See the [CLI reference](https://code.claude.com/docs/en/cli-reference) for tool restrictions.

Use existing credentials. Do not request tokens in chat, expose environment values, change login state, or edit profiles.
If authentication fails, record the client and sanitized reason.

## Run one lens

Prepare a private temporary directory outside the project, for example
`REVIEW_DIR=$(mktemp -d)`. Stop if creation fails. Store a redacted prompt in `skeptic.txt` there.
Use distinct filenames for each assigned lens. Keep the prompt out of shell arguments.
Use the requested model selection when supported. The examples use configured defaults.

Run Codex in a trusted Git workspace. With `--sandbox read-only`, Codex can still read `.env` and untracked files
even if you redact the prompt. If the checkout contains restricted data, isolate the review so Codex can read only approved files.
Changing directories alone does not restrict reads. If you cannot isolate restricted files, use the fallback in the skill.
Check external tools separately. The shell sandbox does not restrict them.

```sh
codex exec --sandbox read-only --ephemeral \
  -o "$REVIEW_DIR/skeptic.md" - \
  < "$REVIEW_DIR/skeptic.txt" > "$REVIEW_DIR/skeptic.stdout" 2> "$REVIEW_DIR/skeptic.err"
```

For Claude Code, `--tools ""` disables built-in file access. Keep MCP tools disabled too.
Supply the full evidence on stdin. Include relevant unchanged callers and type definitions in `<evidence>`
alongside the redacted diff or plan.

```sh
claude -p --tools "" --disallowedTools "mcp__*" --no-session-persistence \
  < "$REVIEW_DIR/skeptic.txt" > "$REVIEW_DIR/skeptic.md" 2> "$REVIEW_DIR/skeptic.err"
```

Capture the exit status for each process. Limit runtime to the available budget.
Check final answers separately from diagnostics. Do not repeat failed launches with expanded privileges.
Keep only the requested report and dispose of temporary review material according to workspace policy.
