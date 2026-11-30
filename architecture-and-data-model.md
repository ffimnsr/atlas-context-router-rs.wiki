# Architecture and Data Model

This page explain crate layout, pipeline, graph schema, important defaults.

## System Shape

High-level path:

1. detect repo root and tracked files
2. filter ignored / binary / oversized / unsupported files
3. parse files into graph nodes and edges
4. persist file-scoped graph slices in SQLite
5. answer search, impact, review, context, refactor queries
6. expose same graph through CLI and MCP

Core repo focus rule:

- repo scan
- parse
- persist graph
- update incrementally
- search/traverse
- build review context

Optional features must not delay that chain.

## Crate Map

### `atlas-cli`

Owns:

- clap command surface
- JSON envelope output
- install flow
- command orchestration

### `atlas-core`

Owns shared model:

- `Node`
- `Edge`
- `GraphStats`
- `ImpactResult`
- `ReviewContext`
- `ContextRequest`
- `ContextResult`
- flow/community/refactor/reasoning types

### `atlas-repo`

Owns:

- repo root detection
- git diff integration
- tracked file collection
- `.atlasignore`
- package/workspace ownership discovery

Ignore behavior:

- skip large files over default `10 MiB`
- skip binary files
- skip symlinks
- skip default ignore dirs like `.git`, `node_modules`, `target`, `.venv`

### `atlas-parser`

Owns:

- parser registry
- per-language handlers
- tree cache

Current language handlers:

- Rust
- Go
- Python
- JavaScript
- TypeScript
- JSON
- TOML

### `atlas-store-sqlite`

Owns:

- migrations
- graph persistence
- search/index queries
- flow/community tables
- retrieval chunk storage for embeddings

### `atlas-engine`

Owns shared pipeline:

- `build_graph`
- `update_graph`
- config
- language policy
- owner graph wiring

### `atlas-search`

Owns:

- FTS query building
- fuzzy boost
- ranking boosts
- optional hybrid vector merge via RRF

### `atlas-review`

Owns:

- review context assembly
- query parser
- context engine

### `atlas-impact`

Owns:

- weighted impact scoring
- change classification
- boundary detection
- test impact
- risk level

### `atlas-mcp`

Owns:

- stdio server
- MCP tool schemas
- tool dispatch
- TOON/JSON rendering

### `atlas-refactor`

Owns:

- deterministic syntax-aware transforms
- patch generation
- extract candidates
- graph validation around edits

### `atlas-reasoning`

Owns:

- evidence-backed structural reasoning
- confidence-tiered answers

## Graph Model

### Node Kinds

- `file`
- `package`
- `module`
- `import`
- `class`
- `interface`
- `struct`
- `enum`
- `function`
- `method`
- `variable`
- `constant`
- `trait`
- `test`

### Edge Kinds

- `contains`
- `imports`
- `calls`
- `defines`
- `implements`
- `extends`
- `tests`
- `references`
- `tested_by`

### `Node`

Important fields:

- `id`
- `kind`
- `name`
- `qualified_name`
- `file_path`
- `line_start`
- `line_end`
- `language`
- `parent_name`
- `params`
- `return_type`
- `modifiers`
- `is_test`
- `file_hash`
- `extra_json`

Embedding chunk text derived from node as:

```text
{kind} {name}[({params})][ -> {return_type}]  [{qualified_name}]
```

### `Edge`

Important fields:

- `kind`
- `source_qn`
- `target_qn`
- `file_path`
- `line`
- `confidence`
- `confidence_tier`
- `extra_json`

## Storage

DB path:

```text
.atlas/worldtree.db
```

Migration highlights:

- initial schema
- flow/community tables
- retrieval chunks
- fixed flow membership / community join model
- file ownership metadata

Extra persisted concepts:

- package owners
- flows
- communities
- retrieval chunks with optional embeddings

## Storage and Continuity Model

Code graph facts stay in `.atlas/worldtree.db`. Durable continuity records are
Markdown truth files under `.atlas/`:

- committed: `memories/`, `decisions/`, `feedback/`, `memoir/`, `overview/`,
  `artifacts/`;
- local-only: `sessions/`, `tasks/`, `experience/`.

Tracking is governed by `.atlas/.gitignore`, written idempotently by
`atlas init` and `atlas install`; the root `.gitignore` needs no `.atlas`
rules.

`session.db` and `context.db` are derived, rebuildable indexes. Recall and
decay keep access bookkeeping in a derived index and never rewrite memory
files. `atlas migrate markdown` exports legacy rows with round-trip
verification, and `atlas index rebuild` regenerates artifact chunk indexes
from `.atlas/artifacts/**`.

## Search Model

Base path:

- SQLite FTS5 keyword search

Optional path:

- hybrid FTS + vector
- reciprocal rank fusion merge

Relevant search knobs:

- `top_k_fts`
- `top_k_vector`
- `rrf_k`
- `hybrid_enabled`

Hybrid only active when embedding backend configured.

## Context and Review Model

Key structs:

- `ReviewContext`
- `ChangedSymbolSummary`
- `ReviewImpactOverview`
- `RiskSummary`
- `ContextRequest`
- `ContextResult`

Risk summary tracks:

- changed symbol count
- public API changes
- test adjacency
- affected test count
- uncovered changed symbols
- large function touched
- cross module impact
- cross package impact

## Flows and Communities

Design:

- flow = ordered path metadata
- community = unordered cluster metadata

Important design decision:

- these are metadata over existing graph nodes
- not new core graph edge semantics
- not runtime tracing requirement

## Compatibility and Scope Decisions

Preserved behavior:

- qualified-name semantics
- incremental build/update flow
- SQLite-first persistence
- impact radius seeded from changed files
- review/query usefulness

Allowed redesign:

- split giant concerns into crates/modules
- use repo-relative paths internally where practical
- remove deprecated compatibility shims unless task require them

See also: [rules-and-decisions](rules-and-decisions)
