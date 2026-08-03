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
| `list_graph_stats` | Node/edge counts and language breakdown |
| `tool_list` | Compact runtime inventory of visible exported MCP tools |
| `tool_search` | Search visible exported MCP tools by name/title/description with explicit score factors and typo-tolerant fuzzy name matching |
| `tool_help` | Runtime manual for one visible exported MCP tool by exact name |
| `man` | Namespace-aware manual alias for exported MCP tools |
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
| `status` | Compact graph health summary with machine-readable failure state |
| `doctor` | Full repo health checks: git, config, DB, build, and retrieval index |
| `db_check` | SQLite integrity plus orphan-node and dangling-edge scan |
| `debug_graph` | Graph internals: node/edge kinds, top files, and anomalies |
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
| `build_or_update_graph` | Full scan or incremental graph update via `operation.kind` |
| `postprocess_graph` | Refresh derived graph analytics after build/update without reparsing |
| `traverse_graph` | Bi-directional graph traversal from a qualified name |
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
| `memory_recall` | ICM-A: recall memories with visibility rules and retrieval hints |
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

Discover and inspect runtime MCP docs. Runtime `tool_list` / `tool_help` output is canonical for exact current arguments and `input_contract` details:

```json
{"name":"tool_list","arguments":{"output_format":"json"}}
{"name":"tool_search","arguments":{"query":"context","output_format":"json"}}
{"name":"tool_help","arguments":{"name":"query_graph","output_format":"json"}}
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
{"name":"man","arguments":{"namespace":"mcp","tool_name":"query_graph","output_format":"json"}}
```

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
- insight tools return compact `toon` by default; pass `verbose=true` for full report bodies
- everything else: `json`

Resolution order:

1. explicit `arguments.output_format`
2. env `ATLAS_MCP_OUTPUT_FORMAT`
3. tool default

TOON notes:

- deterministic key sorting before encode
- round-trip validation required
- fallback to JSON if TOON invalid, empty, or non-round-trippable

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

Atlas tools may attach compact top-level metadata fields outside `content`.

Contract rules:

- top-level metadata keys are reserved under `atlas_*`
- metadata fields stay outside `content[0].text` so JSON and TOON body shape stay compact
- `atlas_provenance` is emitted on every exported MCP tool response
- tool-specific metadata is optional and should be ignored when absent
- agents should treat mismatched `repo_root`, unexpected `db_path`, or stale warnings as trust downgrades, not as hard proof that payload is wrong

Common fields:

- `atlas_output_format`: actual rendered body format
- `atlas_requested_output_format`: requested body format before fallback
- `atlas_fallback_reason`: present only if TOON fallback to JSON happened
- `atlas_provenance`: repo and index provenance for result trust

### `atlas_provenance`

Shape:

```json
{
  "repo_root": "/repo/root",
  "db_path": "/repo/root/.atlas/worldtree.db",
  "indexed_file_count": 161,
  "last_indexed_at": "2026-04-22 05:16:34"
}
```

Use it to decide whether result came from expected repo and index.

Agent trust workflow:

1. Compare `atlas_provenance.repo_root` with expected workspace root.
2. Compare `atlas_provenance.db_path` with expected Atlas DB for that repo.
3. If either mismatches, treat session as misconfigured and call `status` or `doctor` before trusting graph-backed results.
4. If `atlas_freshness.stale` is `true`, treat result as potentially outdated until `build_or_update_graph` runs.
5. If both provenance and freshness look clean, normal graph-backed trust rules apply.

### `atlas_change_source`

Present on change-set tools that resolve files from git diff or explicit input:

- `detect_changes`
- `get_impact_radius`
- `get_review_context`

Shape:

```json
{
  "kind": "files|base|staged|working_tree",
  "resolved_files": ["src/service.rs"],
  "deleted_files": [],
  "base": "origin/main"
}
```

Notes:

- `resolved_files` is final non-deleted file set used by tool
- `deleted_files` keeps deleted paths from diff input for audit/debug
- omitted source still materializes explicitly as `kind = "working_tree"`

### `atlas_freshness`

Present only when Atlas detects pending graph-relevant working-tree changes that overlap files referenced by current result.

Current tools:

- `query_graph`
- `get_context`
- `get_review_context`
- `get_impact_radius`

Shape:

```json
{
  "stale": true,
  "changed_files": ["src/service.rs", "src/api.rs"],
  "stale_result_files": ["src/service.rs"],
  "warning": "Graph-backed answer may be stale: pending graph-relevant changes affect src/service.rs.",
  "suggested_recovery": [
    "run build_or_update_graph to refresh the graph",
    "run detect_changes to inspect pending graph-relevant files"
  ]
}
```

Emission rules:

- no field when repo clean for graph-relevant files
- no field when pending changes do not overlap files used by result
- no field for non-code zero-node changes like `.gitignore` unless Atlas already has graph facts tied to that path
- comparison uses working-tree changes only; warning means graph-backed answer may lag current edits

Interpretation:

- `changed_files`: all pending graph-relevant changed paths Atlas considered
- `stale_result_files`: subset of result-related files that overlap pending changes
- `warning`: compact human-readable summary for agent/UI display
- `suggested_recovery`: deterministic next actions; first choice usually `build_or_update_graph`

Session trust guidance:

- clean `atlas_provenance` plus absent `atlas_freshness` means repo/db pairing looks consistent for current result
- present `atlas_freshness` means repo and DB may match, but index may lag working tree edits
- `status` is quickest confirmation when repo/db pairing looks wrong or build state is unclear
- `doctor` is preferred when session may be pointed at wrong repo, wrong DB, broken schema, or missing retrieval index

## Legacy Client Migration Note

Older clients may have parsed compact text blobs or legacy uppercase `Text` wrappers at MCP boundary.

Current contract:

- JSON-RPC protocol failures use top-level `error`
- tool execution failures use `result.isError = true`
- human-readable text lives in `result.content[0].text`
- machine-readable fields live in `result.structuredContent`
- legacy uppercase `Text` wrapper shape is no longer emitted at MCP server boundary

If UI wants alternate presentation, keep adapter logic client-side. Do not depend on server-side legacy wrapper recreation.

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

Response metadata:

- `atlas_result_kind = "symbol_search"`
- `atlas_query_mode` explains FTS / regex / semantic path
- `atlas_freshness` appears when result symbols live in files with pending graph-relevant changes

### `get_impact_radius`

Args:

```json
{
  "change_source": {
    "kind": "files",
    "files": ["src/lib.rs"]
  },
  "max_depth": 5,
  "max_nodes": 200,
  "output_format": "json|toon"
}
```

Use when:

- changed file set known
- need impacted nodes/files quickly

Response metadata:

- `atlas_change_source` reports resolved file set and source mode
- `atlas_freshness` appears when resolved files still have pending graph-relevant edits

### `get_review_context`

Args:

```json
{
  "change_source": {
    "kind": "files",
    "files": ["src/lib.rs"]
  },
  "max_depth": 3,
  "max_nodes": 200,
  "output_format": "json|toon"
}
```

Return: changed symbols, impacted neighbors, critical edges, risk summary.

Response metadata:

- `atlas_change_source` reports resolved file set and source mode
- `atlas_freshness` appears when review result overlaps pending graph-relevant edits

### `detect_changes`

Args:

```json
{
  "change_source": {
    "kind": "base",
    "base": "origin/main"
  },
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
  "operation": {
    "kind": "build"
  },
  "output_format": "json|toon"
}
```

Or incremental update:

```json
{
  "operation": {
    "kind": "update",
    "change_source": {
      "kind": "base",
      "base": "origin/main"
    }
  },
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
  "max_files": 20,
  "max_depth": 2,
  "code_spans": false,
  "tests": false,
  "imports": true,
  "neighbors": false,
  "semantic": false,
  "output_format": "json|toon"
}
```

Use when:

- one tool should handle symbol/file/change context
- agent want bounded result with ambiguity metadata

#### Detail controls and token-use tradeoffs

| Arg | Default | Token impact | When to enable |
|-----|---------|-------------|----------------|
| `max_files` | none | Reduces file list size. Large change-sets can produce dozens of files; cap to limit response size. | Any time the file section is large |
| `max_nodes` | 100 | Hard cap on graph nodes returned. Lower values produce faster, smaller responses. | Token-constrained situations |
| `max_edges` | 100 | Hard cap on graph edges. Reducing keeps call/import graph section compact. | When edge list dominates payload |
| `max_depth` | 2 | Deeper traversal finds more transitive neighbours but expands the node set exponentially. | Refactor-safety and full-impact analysis |
| `code_spans` | `false` | Adds `line_ranges` to each selected file entry. Useful for pinpointing exact edit coordinates but adds one range pair per file per node. Enable only when precise line numbers matter. | Targeted edits, patch generation |
| `tests` | `false` | Includes test nodes and test-edge traversal. Roughly doubles node count for well-tested code. Enable when reviewing test coverage or debugging test failures. | Coverage reviews, test-targeted fixes |
| `imports` | `true` | Import edges and importer/importee nodes. Disable to cut noise when only call edges matter (e.g. pure impact traversal). | Disable for tight call-graph slices |
| `neighbors` | `false` | Adds containment-sibling nodes — other symbols declared in the same parent scope. Useful for understanding a type's full API surface. | Type-level refactoring, API review |
| `semantic` | `false` | Before building context, runs graph-aware semantic search to resolve the best matching qualified name. Costs one extra search query but improves recall for approximate or short symbol names. | When symbol name is ambiguous or partial |

Response metadata:

- `atlas_context_files` — file paths used to assess freshness
- `atlas_freshness` — appears when context touches files with pending graph-relevant edits
- `atlas_detail_controls` — echoes every applied toggle and limit plus `omitted_sections` listing disabled sections; lets agents audit what was included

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

Returns stable object `structuredContent` with `query`, preview `matches`, `summary`, `truncated`, and `warnings`.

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
