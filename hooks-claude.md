# Atlas Hooks — Claude Code

`atlas install --platform claude` (or `atlas install --platform all`) writes three hook assets that wire Atlas lifecycle signals into every Claude Code session in your repo.

Native hooks and the MCP fallback surface (`record_session_event` / `wake_up` for hookless hosts) share one event service: both paths use the same event policy, redaction, storage routing, lifecycle actions, graph refresh, and review refresh, so behavior never drifts between hosts with and without hook support. See [Session Memory Fallback for Hookless Hosts](session-memory-fallback.md).

## Files written

| File | Purpose |
| ---- | ------- |
| `.atlas/hooks/lib/` | Shared hook support directory reserved for reusable runner helpers and future split scripts. |
| `.atlas/hooks/atlas-hook` | Shared hook runner (POSIX shell). Receives one event arg, reads JSON from stdin, dispatches `atlas` CLI commands. |
| `.claude/settings.json` | Claude Code hook config. Adds atlas hooks to the `hooks` object; existing keys are preserved. |

## Hook events wired

| Event | Matcher | Atlas action |
| ----- | ------- | ------------ |
| `SessionStart` | — | `atlas hook session-start` loads pending resume snapshot and context hints |
| `UserPromptSubmit` | — | `atlas hook user-prompt` classifies prompt intent and looks up saved context |
| `PreToolUse` | `Bash\|Edit\|Write\|MultiEdit` | `atlas hook pre-tool-use` records audit event |
| `PermissionRequest` | — | `atlas hook permission-request` records approval request |
| `PermissionDenied` | — | `atlas hook permission-denied` records denied action |
| `PostToolUse` | `Edit\|Write\|MultiEdit\|Bash` | `atlas hook post-tool-use` records tool result and runs graph refresh after file edits |
| `PostToolUseFailure` | — | `atlas hook tool-failure` records retrievable failure payload |
| `PreCompact` | — | `atlas hook pre-compact` builds resume snapshot and persists handoff hints |
| `PostCompact` | — | `atlas hook post-compact` verifies restore state |
| `Stop` | — | `atlas hook stop` persists handoff and resume hints |
| `StopFailure` | — | `atlas hook stop-failure` records retrievable failure payload |
| `SessionEnd` | — | `atlas hook session-end` persists handoff and resume hints |

## Idempotency

If `.claude/settings.json` already contains the string `atlas-hook`, the file is left untouched. Run `atlas install --platform claude --dry-run` to preview what would be written without touching anything.

## Merging with existing settings

Atlas merges only the `hooks` key into your existing `.claude/settings.json`. All other top-level keys (`model`, `permissions`, etc.) are preserved. Existing hook entries for events that Atlas also wires will be replaced with atlas entries.

## Manual setup

If you prefer not to use `atlas install`, copy the reference fixture:

```
packages/atlas-cli/tests/fixtures/hooks/claude/settings.json
```

Merge the `hooks` object into your `.claude/settings.json`. Also create `.atlas/hooks/lib/`, then install `.atlas/hooks/atlas-hook` (make it executable with `chmod +x`).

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
- [hooks-codex](hooks-codex.md)
- [CLI Reference — install](cli-reference.md)
