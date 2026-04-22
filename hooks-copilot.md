# Atlas Hooks — GitHub Copilot

`atlas install --platform copilot` (or `atlas install --platform all`) writes three hook assets that wire Atlas lifecycle signals into every Copilot agent session in your repo.

## Files written

| File | Purpose |
| ---- | ------- |
| `.atlas/hooks/lib/` | Shared hook support directory reserved for reusable runner helpers and future split scripts. |
| `.atlas/hooks/atlas-hook` | Shared hook runner (POSIX shell). Receives one event arg, reads JSON from stdin, dispatches `atlas` CLI commands. |
| `.github/hooks/atlas-copilot.json` | Copilot hook config. Maps VS Code PascalCase and cloud agent camelCase events to the runner. |

## Hook events wired

### VS Code (PascalCase)

| Event | Atlas action |
| ----- | ------------ |
| `SessionStart` | `atlas hook session-start` loads pending resume snapshot and context hints |
| `UserPromptSubmit` | `atlas hook user-prompt` classifies prompt intent and looks up saved context |
| `PreToolUse` | `atlas hook pre-tool-use` records audit event |
| `PostToolUse` | `atlas hook post-tool-use` records tool result and runs graph refresh after file edits |
| `PreCompact` | `atlas hook pre-compact` builds resume snapshot and persists handoff hints |
| `SubagentStart` | `atlas hook subagent-start` records lifecycle event |
| `SubagentStop` | `atlas hook subagent-stop` records lifecycle event |
| `Stop` | `atlas hook stop` persists handoff and resume hints |

### Cloud agent / CLI (camelCase)

| Event | Atlas action |
| ----- | ------------ |
| `sessionStart` | `atlas hook session-start` loads pending resume snapshot and context hints |
| `userPromptSubmitted` | `atlas hook user-prompt` classifies prompt intent and looks up saved context |
| `preToolUse` | `atlas hook pre-tool-use` records audit event |
| `postToolUse` | `atlas hook post-tool-use` records tool result and runs graph refresh after file edits |
| `sessionEnd` | `atlas hook session-end` persists handoff and resume hints |
| `errorOccurred` | `atlas hook error` records retrievable error payload |

## Idempotency

If `.github/hooks/atlas-copilot.json` already contains the string `atlas-hook`, the file is left untouched. Run `atlas install --platform copilot --dry-run` to preview what would be written without touching anything.

## Manual setup

If you prefer not to use `atlas install`, copy or generate the file from:

```
packages/atlas-cli/tests/fixtures/hooks/copilot/atlas-copilot.json
```

and place it at `.github/hooks/atlas-copilot.json` in your repo root. Also create `.atlas/hooks/lib/`, then copy `.atlas/hooks/atlas-hook` (make it executable with `chmod +x`).

## How the runner works

```
.atlas/hooks/atlas-hook <event>
```

1. Reads up to 64 KiB of JSON from stdin (the agent payload).
2. Resolves the repo root as two directories above the script (`atlas/hooks/ → repo`).
3. Dispatches to `atlas --repo <root> hook <normalized-event>`.
4. Hidden hook command owns lifecycle restore, prompt routing, resume/handoff persistence, and post-tool graph refresh.
5. All failures are non-blocking (`|| true`). If `atlas` is not on `PATH`, the runner exits 0 immediately.

## See also

- [hooks-claude](hooks-claude.md)
- [hooks-codex](hooks-codex.md)
- [CLI Reference — install](cli-reference.md)
