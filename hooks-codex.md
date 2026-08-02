# Atlas Hooks — OpenAI Codex CLI

`atlas install --platform codex` (or `atlas install --platform all`) writes three hook assets that wire Atlas lifecycle signals into every Codex CLI session in your repo.

Native hooks and the MCP fallback surface (`record_session_event` / `wake_up` for hookless hosts) share one event service: both paths use the same event policy, redaction, storage routing, lifecycle actions, graph refresh, and review refresh, so behavior never drifts between hosts with and without hook support. See [Session Memory Fallback for Hookless Hosts](session-memory-fallback.md).

## Files written

| File | Purpose |
| ---- | ------- |
| `.atlas/hooks/lib/` | Shared hook support directory reserved for reusable runner helpers and future split scripts. |
| `.atlas/hooks/atlas-hook` | Shared hook runner (POSIX shell). Receives one event arg, reads JSON from stdin, dispatches `atlas` CLI commands. |
| `.codex/hooks.json` | Codex hook config. Maps session and tool events to the runner. |

## Hook events wired

| Event | Matcher | Atlas action |
| ----- | ------- | ------------ |
| `SessionStart` | `startup\|resume` | `atlas hook session-start` loads pending resume snapshot and context hints |
| `UserPromptSubmit` | — | `atlas hook user-prompt` classifies prompt intent and looks up saved context |
| `PreToolUse` | `Bash` | `atlas hook pre-tool-use` records audit event |
| `PermissionRequest` | `Bash` | `atlas hook permission-request` records approval request |
| `PostToolUse` | `Bash` | `atlas hook post-tool-use` records tool result and runs graph refresh after file edits |
| `Stop` | — | `atlas hook stop` persists handoff and resume hints |

## Idempotency

If `.codex/hooks.json` already contains the string `atlas-hook`, the file is left untouched. Run `atlas install --platform codex --dry-run` to preview what would be written without touching anything.

## Auto-detection

When `atlas install --platform all` is used, atlas will install Codex hooks only when a `.codex/` directory already exists in the repo root. This avoids creating `.codex/hooks.json` in repos that don't use Codex.

## Manual setup

If you prefer not to use `atlas install`, copy the reference fixture:

```
packages/atlas-cli/tests/fixtures/hooks/codex/hooks.json
```

Place it at `.codex/hooks.json` in your repo root. Also create `.atlas/hooks/lib/`, then install `.atlas/hooks/atlas-hook` (make it executable with `chmod +x`).

## How the runner works

```
.atlas/hooks/atlas-hook <event>
```

1. Reads up to 64 KiB of JSON from stdin (the agent payload).
2. Resolves the repo root as two directories above the script (`.atlas/hooks/ → repo`).
3. Dispatches to `atlas --repo <root> hook <normalized-event>`.
4. Hidden hook command owns lifecycle restore, prompt routing, resume/handoff persistence, and post-tool graph refresh.
5. All failures are non-blocking (`|| true`). If `atlas` is not on `PATH`, the runner exits 0 immediately.

## See also

- [hooks-copilot](hooks-copilot.md)
- [hooks-claude](hooks-claude.md)
- [CLI Reference — install](cli-reference.md)
