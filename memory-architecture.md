# Memory Architecture

Atlas keeps continuity memory in separate layers so no layer silently changes
the meaning of another.

| Layer | Storage | Purpose |
|-------|---------|---------|
| Session ledger and resume snapshots | `.atlas/session.db` | Events, identity, compact resume state |
| Shared memory records | `.atlas/session.db` | Reusable facts and preferences with scope, importance, decay, and supersession |
| Feedback records | `.atlas/session.db` | Deterministic correction memory for analysis predictions |
| Memoir concept graph | `.atlas/session.db` | Semantic concepts and controlled relations |
| Overview memory | `.atlas/session.db` + routed bodies in `.atlas/context.db` | Evidence-linked code documentation for project/package/module/file/symbol/function/method subjects |
| Code graph | `.atlas/worldtree.db` | Parsed nodes, edges, files, history, and derived analytics |
| Saved artifacts | `.atlas/context.db` | Chunked raw payloads referenced by `source_id` |

## Boundaries

- Overview memory is **not** a generic memory record. It is tied to canonical
  code subjects, commit SHA, graph freshness, and qualified names.
- Overview memory is **not** a memoir concept. Memoir captures semantic
  relations; overview records describe code subjects and their evidence.
- Overview memory is **not** a graph fact. It never merges into `nodes` or
  `edges`, and it never overrides graph evidence in risk, impact, dead-code, or
  refactor analysis.
- Overview bodies never land in `worldtree.db`. Oversized bodies are routed to
  the content store and referenced by `source_id`.

## Staleness

Overview records carry explicit freshness states. A stale record is surfaced
only when the caller explicitly allows stale overviews, and it always carries a
stale reason. `atlas overview stale`, `atlas overview refresh-plan`, and
`atlas db check` make stale or orphaned records detectable.

## Related docs

- [Overview Memory](overview-memory)
- [Session and memory fallback](session-memory-fallback)
- [Context engine](context-engine)
- [MCP reference](mcp-reference)
