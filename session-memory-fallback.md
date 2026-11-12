# Session Memory Fallback for Hookless Hosts

Native Atlas hooks capture session events automatically on hosts that support
LLM hooks (Claude Code, Codex, GitHub Copilot). Hosts without hook support —
Zed, Cursor, Cline, VS Code Copilot Chat, JetBrains AI, and similar MCP-capable
editors — get the same continuity through an instruction-driven MCP fallback:

1. `atlas install` writes the managed instruction block (`AGENTS.md` /
   `CLAUDE.md`) that tells the agent which MCP tools to call and when.
2. The agent calls Atlas MCP tools at session start, after tool use, and at
   session end.
3. Native hooks and the MCP fallback route through **one shared event service**
   (`packages/atlas-agent-events`), so event semantics, redaction, storage
   routing, lifecycle actions, graph freshness, and review refresh never drift
   between the two surfaces.

Never write any Atlas database directly. Only call Atlas MCP tools or Atlas CLI
commands; the fallback is best-effort and non-blocking.

## Session start — recall before work

- Call `wake_up` at session start before substantive work. It returns a bounded
  context pack: `current_focus`, `recent_decisions`, `critical_memories`,
  `recent_feedback`, `active_memoir_concepts`, `changed_files`,
  `recent_runtime_failures`, `graph_readiness`, and `retrieval_hints`, plus a
  `warnings` list. Large saved artifacts are referenced by `source_id` only —
  never inline bodies.
- If `wake_up` is unavailable in your MCP client, call `resume_session` instead.
- Then call `search_decisions` with the task topic for prior conclusions, and
  `search_saved_context` for prior artifacts relevant to the task.
- Call `get_global_memory` when you need repo-level cross-session context:
  frequent symbols, frequent files, recurring workflow patterns, and related
  past sessions.

## Capture — mandatory triggers

Call `record_session_event` with the canonical event name when any of these
happens:

| Trigger | Event | Payload hints |
| ------- | ----- | ------------- |
| User gives a substantial task | `event: "user-prompt"` | `payload.prompt` |
| A tool call creates, edits, deletes, renames, or generates files | `event: "post-tool-use"` | `tool_name`, `changed_files` (repo-relative paths) |
| Exact changed files known, originating tool payload not | `event: "file-changed"` | `changed_files` |
| Error resolved | `event: "tool-failure"` (or `event: "error"`) | error summary; then save the fix |

Hook metadata may include a deterministic `classification` object for bounded
runtime output. It records `kind`, `severity`, `rule_id`, and matched field
names only; raw command output is never persisted there. `resume_session`
surfaces classified failures in `unresolved_errors`, optional classification on
`recent_commands`, and at most five `recent_build_test_summaries`.
`wake_up` exposes error-severity entries as bounded
`recent_runtime_failures`.
| Context compression is imminent or detected | `event: "pre-compact"` | call `compact_session` first |
| Major work completed before the final response | `event: "stop"` (or `event: "session-end"`) | concise handoff summary |

`record_session_event` accepts the same event names and aliases as native
hooks, including `session-start`, `user-prompt`, `pre-tool-use`,
`post-tool-use`, `pre-compact`, `post-compact`, `stop`, `session-end`,
`permission-request`, `permission-denied`, `tool-failure`, `stop-failure`,
`error`, `elicitation`, `elicitation-result`, `instructions-loaded`,
`notification`, `subagent-start`, `subagent-stop`, `task-created`,
`task-completed`, `config-change`, `cwd-changed`, `file-changed`,
`worktree-create`, and `worktree-remove`, plus PascalCase hook aliases such as
`SessionStart` and `PostToolUse`.

## Artifacts — `save_context_artifact`

Save compact summaries, never raw transcripts, with a `source_type` label:

| Source type | When |
| ----------- | ---- |
| `error_resolved` | Fix for a resolved error |
| `decision` | Architecture/design decision; link symbols/files/source ids when possible |
| `preference` | User preference discovered during work |
| `review` / `investigation` / `handoff` | Major review, investigation, or handoff summary |

Small artifacts are returned inline; medium and large artifacts are indexed and
referenced by `source_id`. Retrieve full content later with `read_saved_context`
using that `source_id`.

## Recall — searching memory

- `search_decisions` — lexical search over persisted decision memory; rank exact
  topic matches above broad matches; pass `session_id` to restrict scope.
- `search_saved_context` — BM25 + trigram search over saved artifacts in current session scope.
- `cross_session_search` — search saved artifacts across all sessions for current repo.
- `get_global_memory` — cross-session repo memory: frequent symbols, files,
  workflow patterns, and relevant past sessions.
- `memory_recall` — shared memory recall with visibility rules (project/global
  shared via `shared: true`; session- and frontend-scoped memories are only
  visible to their owner). Ranked by exact topic match first.
- `memory_store` — persist a memory with `topic`, `importance`, `scope`,
  `frontend`, and `source_id`; defaults are `normal` importance and `project`
  scope, matching the CLI exactly.

## Compaction

- Call `compact_session` when context compression is imminent or detected; it
  merges repeated actions, decays stale low-value events, deduplicates
  reasoning outputs, and promotes high-value events.
- Record `event: "pre-compact"` through `record_session_event` first so the
  resume snapshot is built before compression.

## Do NOT store

Trivial logs, raw secrets or credentials, duplicate facts, raw unbounded
transcripts, or facts already present in repository instruction files. Prefer
compact summaries and `source_id` references.

## Native hooks vs MCP fallback

| surface | works_with | automatic | token_cost | best_for |
| ------- | ---------- | --------- | ---------- | -------- |
| native `atlas hook` (installed via `atlas install`) | Claude Code, Codex, GitHub Copilot | yes — zero agent effort | low (one background call per event) | hosts with LLM hook support; hands-off continuity |
| MCP fallback (`wake_up` + `record_session_event` + instruction block) | any MCP-capable host: Zed, Cursor, Cline, VS Code Copilot Chat, JetBrains AI, others | no — agent follows the installed instruction block | low–medium (one tool call per trigger) | hookless hosts; universal compatibility |
| instruction block alone (`AGENTS.md` / `CLAUDE.md`) | any host that reads repository instructions | no | none | hosts without MCP or hooks |
| CLI (`atlas hook`, `atlas session resume`, `atlas session compact`) | shell scripts and manual workflows | no | none | debugging, CI, and scripted flows |

Both capture paths record the same events into the same `session.db` /
`context.db` storage and execute the same lifecycle, prompt-routing, graph
refresh, and review-refresh actions.

## See also

- [Claude Hooks](hooks-claude.md)
- [Codex Hooks](hooks-codex.md)
- [MCP Reference](mcp-reference.md)
- [Setup and Installation](setup-and-installation.md)
