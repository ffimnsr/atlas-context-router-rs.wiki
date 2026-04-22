# MCP Reference

Atlas expose stdio MCP server from:

```bash
atlas serve
```

Transport style: JSON-RPC 2.0 / MCP over stdio.

Goal: give agents graph-aware context before file-scanning.

## Install Targets

- GitHub Copilot: `.vscode/mcp.json`
- Claude Code: `.mcp.json`
- Codex CLI: `.codex/config.toml`

Setup details: [setup-and-installation](setup-and-installation)

## Tool List

| Tool | Purpose |
|------|---------|
| `list_graph_stats` | node/edge counts and language breakdown |
| `query_graph` | full-text graph search |
| `batch_query_graph` | run up to 20 query_graph searches in one call |
| `search_files` | file-path discovery by glob pattern outside graph lookup |
| `search_content` | content search by literal string or regex outside graph lookup |
| `search_templates` | template file discovery by engine kind or extension |
| `search_text_assets` | SQL, config, env, and prompt file discovery |
| `status` | compact graph health summary with machine-readable failure state |
| `doctor` | full repo health checks: git, config, DB, build, and retrieval index |
| `db_check` | SQLite integrity plus orphan-node and dangling-edge scan |
| `debug_graph` | graph internals: node and edge breakdowns plus anomalies |
| `explain_query` | explain how query_graph resolves and executes a request |
| `resolve_symbol` | resolve symbol name or QN alias to canonical qualified_name |
| `analyze_safety` | refactor-safety analysis with callers, fan-out, and test adjacency |
| `analyze_remove` | removal-impact analysis with bounded evidence |
| `analyze_dead_code` | dead-code candidate detection with certainty tiers and blockers |
| `analyze_dependency` | dependency-removal validation for a symbol |
| `get_impact_radius` | changed-file impact traversal |
| `get_review_context` | review bundle with neighbors and risk |
| `detect_changes` | git diff file list with node counts |
| `build_or_update_graph` | full build or incremental update |
| `traverse_graph` | reachability walk from qualified name |
| `get_minimal_context` | compact change review bundle |
| `explain_change` | advanced deterministic impact analysis |
| `get_context` | general context engine for symbol/file/review/impact |
| `get_session_status` | current session identity and resume availability |
| `resume_session` | fetch and optionally consume resume snapshot |
| `search_saved_context` | search saved artifacts with BM25 + trigram fallback |
| `save_context_artifact` | persist large outputs for later retrieval |
| `get_context_stats` | session and content-store stats |
| `purge_saved_context` | remove saved artifacts by session or age |
| `symbol_neighbors` | immediate callers, callees, tests, and nearby nodes |
| `cross_file_links` | files linked to a file by shared symbol references |
| `concept_clusters` | related file groups around seed files |
| `resolve_symbol` | resolve symbol name or QN to canonical qualified_name |

## Output Format

Every tool accept optional `output_format`.

Valid values:

- `json`
- `toon`

Defaults:

- `get_impact_radius`: `toon`
- `get_review_context`: `toon`
- `explain_change`: `toon`
- `get_context`: `toon`
- everything else: `json`

Resolution order:

1. explicit `arguments.output_format`
2. env `ATLAS_MCP_OUTPUT_FORMAT`
3. tool default

TOON notes:

- deterministic key sorting before encode
- round-trip validation required
- fallback to JSON if TOON invalid, empty, or non-round-trippable

## Tool Schemas

### `list_graph_stats`

Args:

```json
{
  "output_format": "json|toon"
}
```

Return: graph stats like file count, node count, edge count, languages.

### `query_graph`

Args:

```json
{
  "text": "query text",
  "kind": "function",
  "language": "rust",
  "limit": 20,
  "output_format": "json|toon"
}
```

Use when:

- find symbols by keyword
- restrict by node kind or language
- get compact ranked result list

### `get_impact_radius`

Args:

```json
{
  "files": ["src/lib.rs"],
  "max_depth": 5,
  "max_nodes": 200,
  "output_format": "json|toon"
}
```

Use when:

- changed file set known
- need impacted nodes/files quickly

### `get_review_context`

Args:

```json
{
  "files": ["src/lib.rs"],
  "max_depth": 3,
  "max_nodes": 200,
  "output_format": "json|toon"
}
```

Return: changed symbols, impacted neighbors, critical edges, risk summary.

### `detect_changes`

Args:

```json
{
  "base": "origin/main",
  "staged": false,
  "output_format": "json|toon"
}
```

Use when:

- agent need changed file list without manual git shelling
- review path start

### `build_or_update_graph`

Args:

```json
{
  "mode": "build|update",
  "base": "origin/main",
  "staged": false,
  "files": ["src/lib.rs"],
  "output_format": "json|toon"
}
```

Rules:

- `mode = "build"` for full scan
- `mode = "update"` for diff-based incremental work

### `traverse_graph`

Args:

```json
{
  "from_qn": "src/lib.rs::fn::my_func",
  "max_depth": 3,
  "max_nodes": 100,
  "output_format": "json|toon"
}
```

Use when:

- exact qualified name known
- need callers/callees/reachable neighbors

### `get_minimal_context`

Args:

```json
{
  "base": "origin/main",
  "staged": false,
  "max_depth": 2,
  "max_nodes": 50,
  "output_format": "json|toon"
}
```

Use when:

- agent need lower-token review bundle
- change set should be auto-detected from git

### `explain_change`

Args:

```json
{
  "files": ["src/lib.rs"],
  "base": "origin/main",
  "staged": false,
  "max_depth": 5,
  "max_nodes": 200,
  "output_format": "json|toon"
}
```

Return highlights:

- risk level
- change kind breakdown: `api_change`, `signature_change`, `internal_change`
- boundary violations
- affected tests and uncovered symbols

### `get_context`

Args:

```json
{
  "query": "who calls handle_request",
  "file": "src/auth.rs",
  "files": ["src/auth.rs", "src/session.rs"],
  "intent": "symbol|file|review|impact|usage_lookup|refactor_safety|dead_code_check|rename_preview|dependency_removal",
  "max_nodes": 100,
  "max_edges": 100,
  "max_depth": 2,
  "output_format": "json|toon"
}
```

Use when:

- one tool should handle symbol/file/change context
- agent want bounded result with ambiguity metadata

### `get_session_status`

Args:

```json
{
  "session_id": "optional-session-id",
  "output_format": "json|toon"
}
```

Use when:

- need current session id and event count
- need to know whether resume snapshot already exists

### `resume_session`

Args:

```json
{
  "session_id": "optional-session-id",
  "mark_consumed": true,
  "output_format": "json|toon"
}
```

Use when:

- agent restart need prior session summary
- tool should consume snapshot after reading by default

### `search_saved_context`

Args:

```json
{
  "query": "router bug",
  "session_id": "optional-session-id",
  "source_type": "review_context",
  "limit": 10,
  "output_format": "json|toon"
}
```

Use when:

- prior large outputs may contain needed detail
- want retrieval over stored artifacts instead of rerunning expensive tools

### `save_context_artifact`

Args:

```json
{
  "content": "large output payload",
  "label": "review bundle",
  "source_type": "review_context",
  "session_id": "optional-session-id",
  "content_type": "text/markdown",
  "output_format": "json|toon"
}
```

Use when:

- output too large to keep inline in chat history
- want stable source id for later retrieval/search

### `get_context_stats`

Args:

```json
{
  "session_id": "optional-session-id",
  "output_format": "json|toon"
}
```

Return: event counts, saved-source counts, chunk counts, and DB paths.

### `purge_saved_context`

Args:

```json
{
  "session_id": "optional-session-id",
  "keep_days": 30,
  "purge_bridge_files": false,
  "output_format": "json|toon"
}
```

Use when:

- clean one session completely
- apply age-based cleanup to stored artifacts

### `symbol_neighbors`

Args:

```json
{
  "qname": "src/lib.rs::fn::my_func",
  "limit": 10,
  "output_format": "json|toon"
}
```

Use when:

- exact symbol qualified name already known
- need local neighborhood faster than full traversal

### `cross_file_links`

Args:

```json
{
  "file": "src/auth.rs",
  "limit": 20,
  "output_format": "json|toon"
}
```

Use when:

- need files that reference symbols defined in one file
- want coupling view ordered by shared reference strength

### `concept_clusters`

Args:

```json
{
  "files": ["src/auth.rs", "src/session.rs"],
  "limit": 10,
  "output_format": "json|toon"
}
```

Use when:

- need groups of related files around seed files
- want coupling-based file clusters for review or refactor planning

More: [context-engine](context-engine)

### `resolve_symbol`

Resolve a symbol name or qualified name to its canonical `qualified_name`.

Args:

```json
{
  "name": "handle_request",
  "kind": "fn",
  "file": "src/",
  "language": "rust",
  "limit": 10,
  "output_format": "json|toon"
}
```

- `name` (required): symbol name, partial name, or full qualified name
- `kind`: optional kind filter; accepts aliases (see table below)
- `file`: optional file-path substring filter
- `language`: optional language filter
- `limit`: max matches returned (default 10)

**QN fast-path**: if `name` contains `::`, the tool performs an exact
qualified-name lookup (with alias normalisation) before falling back to
full-text search.  Pass the result `qualified_name` to `symbol_neighbors`
or `traverse_graph` for graph traversal.

Use when:

- converting a human-readable symbol name to its exact `qualified_name`
- resolving a qualified name that may use a non-canonical kind token
- agent cannot copy a qualified name from a prior `query_graph` result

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

`resolve_symbol` and `resolve_target` accept these non-canonical aliases and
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

- `atlas_output_format`
- `atlas_requested_output_format`
- fallback reason when TOON request fall back to JSON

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
    "max_depth": 2,
    "max_nodes": 50,
    "output_format": "toon"
  }
}
```

Inspect symbol usage:

```json
{
  "name": "get_context",
  "arguments": {
    "query": "who calls handle_request",
    "intent": "usage_lookup",
    "output_format": "json"
  }
}
```
