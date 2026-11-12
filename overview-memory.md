# Overview Memory

Overview memory is evidence-linked code documentation for projects, packages,
modules, files, symbols, functions, and methods. It is a separate knowledge
layer from the code graph and from generic memories, feedback records, and
memoir concepts.

## Storage ownership

- Overview records live in the continuity-owned **session database**
  (`.atlas/session.db`), never in `worldtree.db`.
- Overview bodies are never graph facts and never merge into graph `nodes` or
  `edges`.
- Large description bodies are routed through the content store
  (`.atlas/context.db`); the overview row keeps a bounded preview plus
  `source_id`.
- Table family:
  - `overview_records` — active and superseded overview records.
  - `overview_record_fts` — full-text index for baseline search with no
    embeddings or model provider.
  - `overview_packets` — bounded packet metadata used to validate ingest.

## Subject identity

`OverviewSubjectKind` is exactly `project`, `package`, `module`, `file`,
`symbol`, `function`, or `method`.

Required subject fields:

| Kind | Required identity |
|------|-------------------|
| `project` | `repo_root`, `commit_sha` |
| `package` | `package_name` |
| `module` | `module_path` |
| `file` | `canonical_file_path` |
| `symbol` / `function` / `method` | `qualified_name`, `canonical_file_path`, `line_start`, `line_end` |

Every file path is canonicalized through `atlas_repo::CanonicalRepoPath`
before hashing, persistence, dedupe, or lookup. `./src/lib.rs` and
`src/lib.rs` therefore resolve to the same `subject_id`.

`subject_id` is a versioned hash over `repo_root`, subject kind, canonical
subject fields, and `schema_version = 1`.

## Freshness states

- `fresh` — subject resolves and the stored commit matches the current HEAD.
- `possibly_stale` — subject still resolves but the commit differs, or the
  stored line span no longer overlaps the graph node.
- `stale` — a direct file change, content-hash change, or dependent change was
  detected.
- `orphaned` — the canonical path or qualified name no longer resolves.
- `unverified` — manual or imported record without a packet id.

Stale records are never emitted as fresh context. Context inclusion requires
an explicit stale request; otherwise the record is excluded.

## External analyzer contract

Atlas never runs a model provider, prompt runner, or hidden network call in
this track. The handoff is packet generation plus a documented command
contract:

1. `atlas overview export --scope functions --json`
2. An external analyzer or human reads the bounded JSON packet.
3. The analyzer emits an `OverviewAnalysisInput` JSON document:
   - `schema_version` must equal `1`.
   - `subject` must carry the same canonical identity.
   - `summary` is required; `description` or one non-empty detail array is
     required.
   - `confidence` must be `0.0..=1.0`.
   - Unknown top-level fields are rejected; use `metadata` for extra data.
   - Echo `packet_id` and `evidence_ids` to let Atlas validate the packet.
4. `atlas overview ingest analysis.json` or `atlas overview ingest -`.

Ingest re-validates the canonical path, qualified name, line-span overlap,
commit SHA, redaction policy, and body budget before persisting.

## JSON schemas

Export packet (`OverviewAnalysisPacket`) key fields:

```json
{
  "schema_version": 1,
  "packet_id": "sha256",
  "repo_root": "/repo",
  "commit_sha": "abc123",
  "graph": {
    "graph_db_path": "/repo/.atlas/worldtree.db",
    "graph_state": "built",
    "last_indexed_at": "2026-01-01T00:00:00Z",
    "last_indexed_ref": "abc123",
    "indexed_file_count": 42
  },
  "freshness": { "state": "fresh", "stale_reason": null, "safe_to_answer": true },
  "subject": { "kind": "function", "repo_root": "/repo", "commit_sha": "abc123" },
  "subject_id": "sha256",
  "evidence": { "node_count": 1, "edge_count": 2, "symbols": [], "files": [] },
  "evidence_ids": ["node:12", "edge:44"],
  "safe_to_answer": true,
  "budget": { "max_tokens": 2048, "budget_hit": false, "omitted_bytes": 0 }
}
```

Ingest input (`OverviewAnalysisInput`) key fields:

```json
{
  "schema_version": 1,
  "packet_id": "sha256",
  "evidence_ids": ["node:12"],
  "subject": { "kind": "function", "repo_root": "/repo", "commit_sha": "abc123" },
  "title": "compute",
  "summary": "computes values",
  "description": "bounded body",
  "responsibilities": ["..."],
  "flow": [],
  "inputs": [],
  "outputs": [],
  "invariants": [],
  "gotchas": [],
  "examples": [],
  "tags": ["parser"],
  "confidence": 0.8,
  "source_kind": "external_llm",
  "analyzer_name": "external-tool",
  "analyzer_version": "1",
  "source_ids": [],
  "metadata": {}
}
```

## Context integration

`atlas context`, `atlas review-context`, MCP `get_context`, and MCP
`get_review_context` accept:

- `include_overviews`
- `overview_limit`
- `overview_freshness`
- `overview_subject_kinds`
- `overview_max_bytes`
- `include_stale_overviews` (CLI/MCP review shorthand)

Selection reasons are `same_symbol`, `same_file`, `containing_module`,
`package_summary`, `project_summary`, and `changed_dependency`. Overview
payloads are preview-only and expose `source_id` for full body retrieval.

Overview text never overrides graph facts in risk, impact, dead-code, or
refactor analysis.

## Hook behavior

`[overview]` config controls optional automation:

```toml
[overview]
enabled = true
auto_export_on_commit = false
auto_mark_stale_on_commit = true
external_analyzer_command = ""
ingest_after_external_command = false
max_subjects_per_run = 50
max_packet_bytes = 1048576
```

Hook integration is best-effort and non-blocking. A failing overview step never
fails the git/host flow. `atlas overview run-external --dry-run` prints exact
invocations; `--apply` executes the configured command, requires JSON output,
and reports per-subject success and failure.

## CLI and MCP parity

| CLI | MCP |
|-----|-----|
| `atlas overview export` | `overview_export` |
| `atlas overview ingest` | `overview_ingest` |
| `atlas overview search` | `overview_search` |
| `atlas overview show` | `overview_show` |
| `atlas overview refresh-plan` | `overview_refresh_plan` |

CLI and MCP share `atlas_review::overview`, so record shapes, defaults,
validation failures, and freshness states match.

## Schema evolution

The first stable schema is `schema_version = 1`. Later breaking changes must
ship a migration or an explicit import rejection. No compatibility shims exist
before that first stable schema.

## Release gate

`ICM Overview Memory Complete` requires:

- storage schema and FTS
- export/ingest contracts
- freshness planner
- CLI read surfaces
- context integration
- MCP parity
- hook/manual trigger path
- docs, fixtures, and JSON snapshots
- no overview body writes to `worldtree.db`
- no built-in LLM provider
- no stale overview emitted as fresh
- no path-derived identity without `CanonicalRepoPath`
