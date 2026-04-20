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
- Codex CLI: `~/.codex/config.toml`

Setup details: [setup-and-installation](setup-and-installation)

## Tool List

| Tool | Purpose |
|------|---------|
| `list_graph_stats` | node/edge counts and language breakdown |
| `query_graph` | full-text graph search |
| `get_impact_radius` | changed-file impact traversal |
| `get_review_context` | review bundle with neighbors and risk |
| `detect_changes` | git diff file list with node counts |
| `build_or_update_graph` | full build or incremental update |
| `traverse_graph` | reachability walk from qualified name |
| `get_minimal_context` | compact change review bundle |
| `explain_change` | advanced deterministic impact analysis |
| `get_context` | general context engine for symbol/file/review/impact |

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

More: [context-engine](context-engine)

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
