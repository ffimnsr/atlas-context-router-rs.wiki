# Memory Architecture

Atlas keeps continuity memory in separate layers so no layer silently changes
the meaning of another.

| Layer | Storage | Purpose |
|-------|---------|---------|
| Session ledger and resume snapshots | `.atlas/session.db` | Events, identity, compact resume state |
| Shared memory records | `.atlas/session.db` | Reusable facts and preferences with scope, importance, decay, and supersession |
| Memory embeddings (opt-in) | `.atlas/session.db` | One dense vector per memory row for semantic recall; never required |
| Feedback records | `.atlas/session.db` | Deterministic correction memory for analysis predictions |
| Memoir concept graph | `.atlas/session.db` | Semantic concepts and controlled relations |
| Experience edges | `.atlas/session.db` | Query-conditioned retrieval shortcuts bound to commit and file hashes |
| Overview memory | `.atlas/session.db` + routed bodies in `.atlas/context.db` | Evidence-linked code documentation for project/package/module/file/symbol/function/method subjects |
| Code graph | `.atlas/worldtree.db` | Parsed nodes, edges, files, history, and derived analytics |
| Saved artifacts | `.atlas/context.db` | Chunked raw payloads referenced by `source_id` |

## Database ownership

- `worldtree.db` owns code truth only: parsed nodes, edges, files, and derived
  analytics. No memory body, feedback text, memoir concept, overview record, or
  experience edge is ever written there.
- `context.db` owns large raw payloads. Memory bodies that overflow
  consolidation budgets and saved artifacts live here and are referenced by
  `source_id`.
- `session.db` owns every continuity surface listed above. Memory recall,
  memoir traversal, overview lookup, feedback search, and experience activation
  all read this database.

## Importance, decay, and pruning

Importance is `critical`, `high`, `normal`, or `low`. Recall scores rank
`critical` first, and `critical` never decays or auto-prunes while
`memory.decay.critical_never_prune` is true (the default).

`[memory.decay]` sets retention windows per importance (`low_days`,
`normal_days`, `high_days`). `atlas memory decay` recomputes scores,
`atlas memory stale` lists rows past their window, and `atlas memory prune`
deletes them. Every command supports `--dry-run`; pruning requires
`--allow-critical` before any critical row can be removed, and supersession
chains are preserved.

## Scope and visibility

| Scope | Visibility |
|-------|------------|
| `global` | Every repo and every frontend |
| `project` | Every frontend in the same repo |
| `session` | Only the same derived session id |
| `frontend` | Only the same repo plus the same frontend identity |

`atlas memory recall/cross-session` surfaces never widen a private scope
implicitly. `--shared` narrows recall to `project` + `global`. The MCP viewer is
the derived `mcp` session, so it never sees another frontend's `frontend`-scoped
rows. Superseded rows are hidden by default everywhere.

## Recall ranking

Recall is lexical-first and deterministic:

1. `memories_fts` (FTS5) matches query tokens anywhere in topic, title, or body,
   so multi-word queries do not require adjacency. AND is tried first, OR only
   when the strict form returns no rows.
2. The exact-topic tier stays above every other tier.
3. `S_origin` combines the lexical tier, normalized BM25, importance, scope
   visibility, and source-backed evidence.
4. `S_time` is `1.0` inside `[memory.recall].freshness_window_days`, then
   `1 / (1 + age_days / 30)`.
5. `S_busi` maps importance to `1.0 / 0.75 / 0.5 / 0.25`.
6. The composite is
   `(1 - weight_time - weight_business) * S_origin + weight_time * S_time + weight_business * S_busi`,
   clamped to `0..=1`.

A bounded auxiliary path fills the remaining quota (default 25%) from memoir
concepts and relations. Each path ranks independently; raw scores are never
pooled. Recall JSON reports `origin_score`, `time_score`, `importance_score`,
and `recall_path` per hit.

### Optional semantic recall (ICM-E2)

Embeddings are opt-in and never required:

```toml
[memory.embedding]
enabled = true
provider = "search"        # reuses [search.embedding]
model = "nomic-embed-text"
dimension = 768

[memory.search]
hybrid_weight_fts = 0.7
hybrid_weight_vector = 0.3
min_vector_similarity = 0.30
```

- `atlas memory embed` computes and stores vectors for memories that lack one;
  `--dry-run` lists the pending rows without calling the provider.
- `atlas memory recall <query> --hybrid` (and MCP `memory_recall` with
  `hybrid: true`) fuses both rankings with reciprocal-rank fusion.
- Lexical tiers always outrank vector-only hits, and vector-only hits are
  appended after every lexical tier. Hits carry `vector_score` and
  `hybrid_score` so the ranking is explainable.
- Vector storage rejects dimension and model drift, so a config change cannot
  reinterpret a stale vector. `atlas db check` reports orphaned embedding rows.

## Feedback integration

`atlas feedback record` stores deterministic corrections. A record where
`predicted != actual` is false-positive evidence used by feedback-adjusted
analysis confidence. Feedback is recallable through `atlas feedback search` and
feeds wake-up packs as bounded summaries, never as raw history.

## Memoir separation

Memoir is a semantic layer, not code truth and not a generic memory record.
Concepts, relations, and graph scope live in dedicated tables. Relation types
are a fixed vocabulary; unknown types are rejected, and missing endpoints are
only created with explicit `create_missing` opt-in. Recall may read memoir to
fill its auxiliary quota but never creates concepts during recall.

## Overview memory separation

- Overview memory is **not** a generic memory record. It is tied to canonical
  code subjects, commit SHA, graph freshness, and qualified names.
- Overview memory is **not** a memoir concept. Memoir captures semantic
  relations; overview records describe code subjects and their evidence.
- Overview memory is **not** a graph fact. It never merges into `nodes` or
  `edges`, and it never overrides graph evidence in risk, impact, dead-code, or
  refactor analysis.
- Overview bodies never land in `worldtree.db`. Oversized bodies are routed to
  the content store and referenced by `source_id`.

## Wake-up behavior

`atlas wake-up` and MCP `wake_up` build one bounded pack: current focus, recent
decisions, critical memories, recent feedback, active memoir concepts, changed
files, recent classified runtime failures, graph readiness, and retrieval
hints. Every list is capped by `[memory.wake_up]`. Large payloads are
referenced by `source_id` only — artifacts are never inlined, and raw command
history is never replayed. Runtime failures are sourced from resume
`unresolved_errors` filtered to `severity = error`, sorted by `at` then rule id,
and deduplicated. Generation failures are non-blocking for session start.

## Browsing and inspection

`atlas memory tui` is a read-only browser over memories, topics, feedback,
memoir concepts, overview records, health findings, and saved artifacts. It
supports `--topic`, `--scope`, `--importance`, `--frontend`, and overview filters
(`--subject-kind`, `--freshness`, `--package`, `--module`, `--file`,
`--source-kind`, `--newer-than`, `--older-than`). The first version mutates
nothing; `--json` emits the same bounded model for non-interactive use.

## CLI and MCP mapping

| Capability | CLI | MCP |
|------------|-----|-----|
| Store memory | `atlas memory store` | `memory_store` |
| Recall memory | `atlas memory recall [--hybrid]` | `memory_recall` (`hybrid`) |
| Embed memories | `atlas memory embed` | — |
| Browse memory | `atlas memory tui` | — |
| Operator history | `atlas memory ops` | `memory_ops` |
| Health | `atlas memory health` | — (via `db check` findings) |
| Feedback | `atlas feedback record/search/stats` | `feedback_record` / `feedback_search` |
| Memoir | `atlas memoir create/add-concept/link/inspect` | `memoir_create` / `memoir_add_concept` / `memoir_link` |
| Overview | `atlas overview show/search/list/...` | `overview_show` / `overview_search` / `overview_ingest` / `overview_refresh_plan` / `overview_export` |
| Wake-up | `atlas wake-up` | `wake_up` |
| Artifacts | — (routed by tools) | `save_context_artifact` / `read_saved_context` |

## Coverage fixtures

`tests/cli_quality_gates/core/memory_fixtures.rs` seeds the reusable corpus for
this layer: a critical decision memory, a low-priority stale memory, dead-code
false-positive feedback, a memoir dependency graph, an overview record, a saved
artifact referenced by `source_id`, and a frontend-private memory. Golden JSON
snapshots under `tests/golden/` cover `memory store/recall/health`,
`feedback record/search`, `memoir inspect`, `overview show/search`, and
`wake-up`.

## Release gate: `ICM Memory Layer Complete`

Required evidence:

- CLI and MCP memory store/recall parity, including validation failures
- importance and decay policies enforced in storage and CLI
- feedback-adjusted analysis coverage
- memoir typed relations and fixed vocabulary
- overview memory export/ingest/context parity
- wake-up packs without raw large content
- health audit coverage in `atlas db check`
- shared/private visibility rules proven by fixtures
- complete documentation (this page) and committed JSON snapshots

## Staleness

Overview records carry explicit freshness states. A stale record is surfaced
only when the caller explicitly allows stale overviews, and it always carries a
stale reason. `atlas overview stale`, `atlas overview refresh-plan`, and
`atlas db check` make stale or orphaned records detectable.

## Related docs

- [Overview Memory](overview-memory)
- [Retrieval evaluation](retrieval-evaluation)
- [Session and memory fallback](session-memory-fallback)
- [Context engine](context-engine)
- [MCP reference](mcp-reference)
