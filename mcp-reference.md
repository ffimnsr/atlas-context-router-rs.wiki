# MCP Reference

Atlas expose MCP through:

```bash
atlas serve
```

Transport style: JSON-RPC 2.0 / MCP over stdio at client edge.

Linux singleton behavior:

- `atlas serve` is still the client-facing stdio entrypoint used by Copilot, Claude, and Codex configs
- broker attaches to one live backend daemon per canonical repo root plus DB path when available
- broker starts daemon under lock when no healthy backend exists
- backend listens on repo-local Unix socket under `.atlas/mcp/<instance-id>/mcp.sock`
- stale pid/socket/metadata state is cleaned on next attach attempt before respawn

Client config surface stays unchanged:

- `type = "stdio"`
- `command = "atlas"`
- `args = ["--repo", ..., "--db", ..., "serve"]`

Goal: give agents graph-aware context before file-scanning.

Contract and compatibility policy: [mcp-tool-contracts](mcp-tool-contracts)

Agent-focused input-shape guide: [mcp-agent-ergonomics](mcp-agent-ergonomics)

## Install Targets

- GitHub Copilot: `.vscode/mcp.json`
- Claude Code: `.mcp.json`
- Codex CLI: `.codex/config.toml`

Setup details: [setup-and-installation](setup-and-installation)

## Tool List

| Tool | Description |
|------|-------------|
| `list_communities` | Persisted Louvain communities with member counts; optional capped node list |
| `list_flows` | User-curated named flows with ordered members; filter by name or node_qn |
| `list_graph_stats` | Node/edge counts and language breakdown |
| `list_symbols` | Paginated symbol inventory with kind/language/subpath filters and total counts |
| `tool_list` | Compact runtime inventory of visible exported MCP tools |
| `tool_search` | Search visible exported MCP tools by name/title/description with explicit score factors and typo-tolerant fuzzy name matching |
| `tool_help` | Runtime manual for one visible exported MCP tool by exact name |
| `man` | Namespace-aware manual alias for exported MCP tools |
| `ask_graph` | Natural-language question → deterministic, token-budgeted subgraph with seeds, nodes, edges, and provenance evidence |
| `query_graph` | Keyword search with optional `regex` SQL-UDF filter; returns compact symbol list |
| `batch_query_graph` | Run up to 20 `query_graph` searches in one round-trip; canonical input is top-level `items` array |
| `search_files` | File-path discovery for config, templates, SQL, Markdown, and other non-code assets |
| `search_content` | Literal or regex content search outside graph-symbol lookup |
| `read_file_excerpt` | Repo-scoped file excerpt reads with `selector.kind=range|ranges|context` |
| `get_docs_section` | Markdown section lookup with `selector.kind=heading|line` |
| `read_file_around_match` | Grouped snippets around literal or regex matches in one file |
| `search_templates` | Discover HTML, Jinja, Handlebars, Tera, and related template files |
| `search_text_assets` | Discover SQL, config, env, and prompt files |
| `broker_status` | Lightweight broker liveness probe: PID, uptime, version |
| `get_metrics` | In-process build/parser/query/MCP counters and histograms |
| `status` | Compact graph health summary with machine-readable failure state |
| `doctor` | Full repo health checks: git, config, DB, build, and retrieval index |
| `db_check` | SQLite integrity plus orphan-node and dangling-edge scan |
| `debug_graph` | Graph internals: node/edge kinds, top files, and anomalies |
| `embed_chunks` | Generate and store embeddings for pending retrieval chunks |
| `explain_query` | Explain how `query_graph` will tokenize and execute a request |
| `resolve_symbol` | Resolve a symbol or QN alias to canonical `qualified_name` |
| `analyze_architecture` | Deterministic architecture report with cycles, layers, and coupling hotspots |
| `analyze_metrics` | Deterministic metrics report with outliers and complexity hotspots |
| `assess_risk` | Deterministic risk assessment for one symbol with factor evidence |
| `analyze_patterns` | Deterministic pattern detection for repeated chains and isolated structures |
| `analyze_safety` | Refactor-safety analysis with callers, fan-out, and test adjacency |
| `analyze_remove` | Removal-impact analysis with bounded evidence |
| `analyze_dead_code` | Dead-code candidate detection with certainty tiers and blockers |
| `analyze_dependency` | Dependency-removal validation for a symbol |
| `find_large_functions` | Deterministic large/complex function discovery with thresholds and ranked evidence |
| `find_complex_functions` | Deterministic complex-function discovery with complexity thresholds |
| `find_similar_functions` | Similar callable discovery with score breakdown |
| `find_duplicates` | Near-duplicate callable detection |
| `infer_modules` | Explainable module inference from paths and graph |
| `label_components` | Rule-based Atlas component labeling |
| `get_impact_radius` | Graph traversal from changed files |
| `get_review_context` | Review bundle: symbols, neighbors, risk summary |
| `get_context` | General context engine with `target.kind=query|file|files` |
| `detect_changes` | Git diff → changed-file list with canonical `change_source.kind` selectors |
| `build_graph` | Full graph build; call with `{}` when graph is missing, corrupt, or needs full reindex |
| `update_graph` | Incremental graph update with direct `change_source` selector |
| `postprocess_graph` | Refresh derived graph analytics after build/update without reparsing |
| `traverse_graph` | Bi-directional graph traversal from a qualified name |
| `trace_calls` | Directional call-chain trace with optional shortest-path search (`direction`, `edge_kinds`, `to`) |
| `get_minimal_context` | Auto-detect changes and return compact impact bundle |
| `explain_change` | Advanced impact: risk, change kinds, boundary/test gaps |
| `get_session_status` | Current session identity, event count, and resume state |
| `record_session_event` | Hook-equivalent MCP fallback capture for session/prompt/tool/stop events |
| `wake_up` | Bounded session-start recall: focus, decisions, memories, readiness |
| `repo_registry` | Persisted multi-repo registry inventory, relationships, trust, and warnings |
| `compact_session` | Compact session event ledger: merge, decay, dedup, promote |
| `resume_session` | Retrieve and consume current session snapshot |
| `search_saved_context` | Search saved artifacts from prior tool outputs |
| `search_decisions` | Search persisted decision memory for prior conclusions |
| `read_saved_context` | Retrieve full artifact content by source_id with optional paging |
| `save_context_artifact` | Store large context payloads for later retrieval |
| `get_context_stats` | Session/content-store stats and DB paths |
| `purge_saved_context` | Delete saved artifacts by session or age |
| `cross_session_search` | CM11: search saved context across all sessions for this repo |
| `get_global_memory` | CM11: frequent symbols/files/workflows and related past sessions |
| `memory_store` | ICM-A: store a memory record through the shared memory service |
| `memory_link` | M1: add a directed memory-map link between two memories |
| `memory_ops` | VM1: show the bounded typed-operator history for one memory row |
| `memory_recall` | ICM-A: recall memories with visibility rules and retrieval hints |
| `experience_inspect` | VR4: inspect query-conditioned experience edges for one atlas:// URI |
| `feedback_record` | ICM-C: record a correction when an analysis prediction was wrong |
| `memoir_create` | ICM-F: create a memoir concept graph in the separate knowledge layer |
| `memoir_add_concept` | ICM-F: add a concept to an existing memoir graph |
| `memoir_link` | ICM-F: link concepts with a controlled relation type |
| `memoir_inspect` | ICM-F: bounded concept inspection with direction and evidence ids |
| `memoir_delete` | ICM-F: delete a memoir graph, its concepts, and relations |
| `overview_export` | ICM-G: export bounded overview analysis packets with subject ids and freshness |
| `overview_ingest` | ICM-G: ingest external overview analysis with packet and subject validation |
| `overview_search` | ICM-G: search overview memory with FTS and explicit ranking evidence |
| `overview_show` | ICM-G: show one overview record with ambiguity handling |
| `overview_refresh_plan` | ICM-G: read-only freshness refresh planning for changed subjects |
| `symbol_neighbors` | Immediate callers, callees, tests, and nearby graph nodes |
| `cross_file_links` | Files semantically linked to a file by shared symbol references |
| `concept_clusters` | Related file groups around seed files by coupling density |

## Search Tool Selection

1. `query_graph`: use for symbol names, exact qualified names, and limited intent phrases. Supported `text` grammar: `compute`, `src/service.rs::fn::compute`, `who calls <symbol>`, `what breaks <symbol>`, `tests for <symbol>`. Natural-language-only descriptions without concrete identifiers are rejected.
2. `search_files`: use when filename, extension, or path pattern is known but content is not.
3. `search_content`: use for literal or regex text such as error strings, comments, config keys, SQL fragments, and embedded constants. Set `rich_snippets=true` only when grouped before/match/after context is worth larger payload.
4. `read_file_excerpt`: use when file path is already known and exact excerpt lines matter more than content search.
5. `get_docs_section`: use when a Markdown heading path or line should resolve to a stable section unit.
6. `read_file_around_match`: use when file path is known and you need grouped context around matched lines.
7. `search_templates`: use when looking for template files by engine or extension.
8. `search_text_assets`: use for SQL, config, env, and prompt files outside graph-symbol lookup.

## Manual Surface

Discover and inspect runtime MCP docs. Runtime `tool_list` / `tool_help` output is canonical for exact current arguments and `input_contract` details. JSON `structuredContent` is source of truth for machine reads:

```json
{"name":"tool_list","arguments":{}}
{"name":"tool_search","arguments":{"query":"context"}}
{"name":"tool_help","arguments":{"name":"query_graph"}}
```

Read same docs through MCP resources:

```json
{"method":"resources/read","params":{"uri":"atlas://docs/index"}}
{"method":"resources/read","params":{"uri":"atlas://tool-docs/query_graph"}}
{"method":"resources/read","params":{"uri":"atlas://prompt-docs/review_change"}}
```

CLI/manual alias:

```bash
atlas man mcp query_graph
```

Namespace-aware MCP alias:

```json
{"name":"man","arguments":{"namespace":"mcp","tool_name":"query_graph"}}
```

## Result Contract

Atlas MCP is JSON-only.

- `structuredContent` is canonical machine-readable payload
- `content` is concise display text only
- stable-object tools advertise `outputSchema` through rmcp-backed `rmcp::model::Tool` descriptors
- text-only tools omit `outputSchema`
- clients should not send legacy format-selector arguments

## Error Classification

Atlas split MCP failures into two classes:

1. **Protocol errors**: request never reached valid tool execution.
   - response shape: JSON-RPC top-level `error`
   - common causes: malformed JSON-RPC envelope, missing `tools/call` params object, non-object `arguments`, unknown tool name, unsupported MCP method
2. **Tool execution errors**: request reached valid tool dispatch, but tool failed on business/domain/runtime conditions.
   - response shape: successful JSON-RPC response with `result.isError = true`
   - common causes: missing file, invalid repo-relative path, stale graph/readiness block, symbol not found, timeout after dispatch, dependency failure, invalid regex inside tool handler

Rule of thumb:

- fail **before dispatch** => JSON-RPC `error`
- fail **after dispatch** => tool `result.isError`

### `tools/call` boundary

Canonical `tools/call` split:

- JSON-RPC `error`
  - missing params object
  - params not object
  - missing `name`
  - unknown tool name
  - `arguments` present but not object
- `result.isError = true`
  - tool argument validation that happens inside handler
  - graph readiness blocks
  - file/symbol lookup misses
  - dependency/service failures
  - timeouts after tool dispatch started

Client guidance:

- Do not parse free text to classify failures.
- For JSON-RPC `error`, use `error.data.atlas_error_code`.
- For tool execution errors, use `result.structuredContent.code`.
- `content[0].text` is for display only; `structuredContent` is canonical machine-readable contract.

## Response Metadata

Atlas tools may attach compact JSON metadata outside `content`.

Metadata rules:

- `structuredContent` stays canonical for machine reads
- `atlas_provenance` is emitted on exported Atlas tool results
- graph/context/review tools may add `atlas_freshness` when working-tree edits can make graph-backed facts stale
- some change-driven tools also emit `atlas_change_source` to echo normalized file/base selection

Current metadata fields:

- `atlas_provenance`: repo and index provenance for result trust
- `atlas_change_source`: resolved change-source object after normalization
- `atlas_freshness`: working-tree staleness warning for graph-backed results

## Legacy Client Migration Note

If your client still assumes old flat fields or hand-maintained examples:

- use `result.structuredContent` for machine reads
- treat top-level metadata fields as optional but stable when present
- prefer discriminated objects such as `change_source.kind`, `target.kind`, and `repo_scope.kind`
- use runtime docs from `tool_list`, `tool_help`, and `atlas://tool-docs/{name}` instead of copying stale schema snippets

## Tool Schemas

Atlas no longer documents hand-copied per-tool JSON fragments here.

Use runtime registry/docs instead:

- `tool_list`: exported tool inventory with rmcp-backed `inputSchema`, `outputSchema`, title, and description fields
- `tool_help`: authoritative per-tool manual with `input_contract`, usage guidance, examples, and metadata fields
- `atlas://tool-docs/{name}`: same manual surface through MCP resources
- `MCP_TOOLS.md`: generated registry snapshot derived from rmcp-backed `rmcp::model::Tool` descriptors

Schema guidance:

- stable-object tools advertise `outputSchema`; consume `structuredContent`
- text-only tools omit `outputSchema`; consume `content`
- do not send legacy format-selector arguments
- when exact accepted shapes matter, trust live registry/manual output over this wiki page

## Canonical Qualified-Name Tokens

Every node in the graph has a `qualified_name` (QN) with the structure:

```
<file_path>::<kind_token>::<symbol_name>
```

Examples:

| Language | QN example |
|----------|-----------|
| Rust (function) | `src/lib.rs::fn::my_func` |
| Rust (method) | `src/lib.rs::method::MyStruct.my_method` |
| Rust (test) | `src/lib.rs::test::tests::my_test` |
| Rust (const) | `src/lib.rs::const::MY_CONST` |
| Rust (struct) | `src/lib.rs::struct::MyStruct` |
| Rust (enum) | `src/lib.rs::enum::MyEnum` |
| Rust (trait) | `src/lib.rs::trait::MyTrait` |
| Rust (module) | `src/lib.rs::module::my_mod` |
| Go (function) | `internal/pkg/file.go::fn::MyFunc` |
| Go (method) | `internal/pkg/file.go::method::T.Method` |
| Go (struct) | `internal/pkg/file.go::struct::MyStruct` |
| Go (interface) | `internal/pkg/file.go::interface::MyIface` |
| Python (function) | `src/mod.py::fn::my_func` |
| Python (class) | `src/mod.py::class::MyClass` |
| Java (method) | `src/Cls.java::method::Cls.method` |

### Kind-token aliases

`resolve_symbol` accepts these non-canonical aliases and
normalise them before lookup:

| User input | Canonical token |
|-----------|----------------|
| `function` | `fn` |
| `func` | `fn` |
| `meth` | `method` |
| `constant` | `const` |

All other tokens (e.g. `struct`, `enum`, `trait`, `module`, `test`,
`import`, `class`, `interface`, `package`, `namespace`) are already canonical
and do not need normalisation.

**Wrong**: `src/lib.rs::function::foo`  →  **Correct**: `src/lib.rs::fn::foo`

If a QN lookup fails even after alias normalisation, `resolve_symbol` returns
`resolved: false` with close symbol suggestions from the full-text index.


## Response Envelope

Tool results return MCP content payload with Atlas metadata.

Important response metadata:

- `atlas_provenance`
- `atlas_change_source` when a tool normalizes file/base selectors
- `atlas_freshness` when graph-backed facts may lag working-tree edits

## Recommended Agent Workflow

Graph-first flow:

1. `detect_changes`
2. `get_minimal_context` or `get_review_context`
3. `get_impact_radius` or `explain_change`
4. `query_graph` / `get_context`
5. fall back to file search only when graph missing needed fact

Why:

- lower token cost
- structural callers/callees/tests info
- deterministic impact and review signals

## Example Calls

Review current worktree:

```json
{
  "name": "get_minimal_context",
  "arguments": {
    "change_source": { "kind": "working_tree" }
  }
}
```

Inspect symbol usage:

```json
{
  "name": "get_context",
  "arguments": {
    "target": { "kind": "query", "query": "handle_request" },
    "intent": "usage_lookup"
  }
}
```

## Prompt Templates

The MCP server also exposes prompt templates for external LLM clients that
support `prompts/list` and `prompts/get`:

| Prompt | Purpose |
|------|-------------|
| `review_change` | Guide review flow through `detect_changes`, `get_minimal_context`, `get_review_context`, `explain_change`, and `get_impact_radius` |
| `inspect_symbol` | Guide symbol lookup through `query_graph`, `symbol_neighbors`, `get_context`, and `traverse_graph` |
| `plan_refactor` | Guide refactor planning through context, impact, coupling, and safety checks |
| `resume_prior_session` | Guide continuity recovery through session status, resume snapshot, and saved-context retrieval |

These prompts are guidance only. Atlas still keeps graph, context, impact, and
continuity logic in tools rather than hard-coding behavior into prompt text.

Output defaults:

- stable-object MCP tools return authoritative `structuredContent`; `content`
  is display text
- use `tool_help` for exact current input and output contracts
- do not pass legacy format-selector arguments; JSON is implicit

Resource docs surface:

- `resources/read { uri: "atlas://docs/index" }` returns the Atlas docs index
  with discovery flow plus per-tool and per-prompt docs links
- `resources/read { uri: "atlas://tool-docs/{name}" }` returns generated
  Markdown docs with examples and usage for one tool
- `resources/read { uri: "atlas://prompt-docs/{name}" }` returns generated
  Markdown docs and the default body for one prompt
- `resources/templates/list` exposes `atlas://tool-docs/{name}`,
  `atlas://prompt-docs/{name}`, and `atlas://docs/{file}#{heading}` templates
