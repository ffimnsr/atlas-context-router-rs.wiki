# Context Telemetry

Atlas context payloads are structured JSON metadata, not retrieved prose. The
telemetry contract reports what a build requested and what it emitted without
changing default output.

## Enabling telemetry

- CLI: `atlas context <target> --json --telemetry`
- CLI: `atlas review-context --json --telemetry`
- MCP: `get_context` and `get_review_context` accept `include_telemetry: true`

`ContextRequest::include_telemetry` defaults to `false`. When disabled the
`telemetry` field is absent, so default output stays byte-identical.

## Payload shape

`ContextResult::telemetry` is a `ContextTelemetry` object:

| Field | Meaning |
| --- | --- |
| `intent` | Request intent (`symbol`, `file`, `review`, ...). |
| `requested_nodes` / `emitted_nodes` | Selected node count before and after payload trimming. |
| `requested_edges` / `emitted_edges` | Selected edge count before and after payload trimming. |
| `requested_files` / `emitted_files` | Selected file count before and after payload trimming. |
| `requested_saved_sources` / `emitted_saved_sources` | Saved-context source count before and after payload trimming. |
| `requested_content_assets` / `emitted_content_assets` | Content asset count before and after payload trimming. |
| `requested_overviews` / `emitted_overviews` | Overview record count before and after payload trimming. |
| `requested_bytes` / `emitted_bytes` | Serialized payload size before and after trimming. |
| `requested_tokens` / `emitted_tokens` | Estimated token count before and after trimming. |
| `budget_hit` | Whether a selection, payload byte, or token budget trimmed the result. |
| `budget_name` | The budget that bound the result, when known. |
| `duration_ms` | End-to-end `ContextEngine::build` duration. |
| `outcome` | One of `ok`, `empty`, `ambiguous`, `budget_exhausted`, `error`. |

Outcome classification runs at the `ContextEngine::build` boundary:

- `ambiguous`: target resolution returns ranked candidates.
- `empty`: no graph, file, content, saved-context, or overview item was emitted.
- `budget_exhausted`: a budget dropped emitted items.
- `ok`: at least one item was emitted and no budget trimmed the result.
- `error`: the build failed before producing a result (metrics only).

## Process metrics

Every build records the same measurements, even when telemetry is not requested:

| Family | Labels |
| --- | --- |
| `context_builds` | `"{intent}:{outcome}"` |
| `context_duration_ms` | intent |
| `context_payload_bytes` | intent |
| `context_payload_tokens` | intent |

`get_metrics` exposes the in-process snapshot as `context_builds`,
`context_duration_ms`, `context_payload_bytes`, and `context_payload_tokens`.

## Metadata slimming

Ranking evidence is opt-in: `--include-ranking-evidence` on the CLI and
`include_ranking_evidence: true` on MCP tools. `selection_reason` and
`relevance_score` remain on every item, node identity fields remain on graph
items, and `source_id` remains on content and saved-context items.

When every emitted node, file, and saved-context source shares the same
provenance, Atlas hoists it to `ContextResult::repo_provenance` and clears the
per-item copies. Multi-repo or mixed-provenance results keep per-item
provenance unchanged.

## Fixed benchmark corpus

`packages/atlas-review/benches/context_bench.rs` emits telemetry JSON for a fixed
corpus before running latency benches. The corpus covers:

- `symbol`
- `file`
- `review`
- `change_set`
- `oversized_context`
- `provenance_sensitive`

Each row reports both default output and `with_ranking_evidence` output so token
reduction and evidence retention stay comparable across schema changes.
