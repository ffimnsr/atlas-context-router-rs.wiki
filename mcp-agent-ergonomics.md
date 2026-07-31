# MCP Agent Ergonomics

Goal: make Atlas MCP calls easier for LLM agents to construct correctly on first try.

Runtime docs are canonical:

- call `tool_list` for live inventory
- call `tool_help` for one tool's exact current `input_contract`
- use `man` only when caller already uses `namespace` + `tool_name`

## Core rules

1. Use discriminated objects like `target.kind`, `selector.kind`, `change_source.kind`, `operation.kind`, and `repo_scope.kind`.
2. Do not send removed top-level legacy fields like `query`, `file`, `files`, `heading`, `line`, `repo_id`, `all_repos`, `mode`, `queries`, or `text` where canonical object fields already exist.
3. Treat `structuredContent` as machine-readable contract. Treat `content[0].text` as display text.
4. When runtime docs and static markdown disagree, trust runtime docs.

## Canonical call shapes

### `get_context`

Query target:

```json
{
  "target": {
    "kind": "query",
    "query": "compute"
  },
  "output_format": "json"
}
```

File target:

```json
{
  "target": {
    "kind": "file",
    "file": "src/lib.rs"
  },
  "output_format": "json"
}
```

Changed-files target:

```json
{
  "target": {
    "kind": "files",
    "files": ["src/lib.rs"]
  },
  "output_format": "json"
}
```

### `read_file_excerpt`

Range selector:

```json
{
  "file": "src/lib.rs",
  "selector": {
    "kind": "range",
    "start_line": 10,
    "end_line": 20
  },
  "output_format": "json"
}
```

Multi-range selector:

```json
{
  "file": "src/lib.rs",
  "selector": {
    "kind": "ranges",
    "line_ranges": [
      { "start_line": 10, "end_line": 20 }
    ]
  },
  "output_format": "json"
}
```

Line-context selector:

```json
{
  "file": "src/lib.rs",
  "selector": {
    "kind": "context",
    "line": 42,
    "before": 2,
    "after": 2
  },
  "output_format": "json"
}
```

### `get_docs_section`

Heading selector:

```json
{
  "file": "README.md",
  "selector": {
    "kind": "heading",
    "heading": "document.install"
  },
  "output_format": "json"
}
```

Line selector:

```json
{
  "file": "README.md",
  "selector": {
    "kind": "line",
    "line": 42
  },
  "output_format": "json"
}
```

### Change-source tools

Tools:

- `detect_changes`
- `get_impact_radius`
- `get_review_context`
- `get_minimal_context`
- `explain_change`

Base diff:

```json
{
  "change_source": {
    "kind": "base",
    "base": "origin/main"
  },
  "output_format": "json"
}
```

Staged diff:

```json
{
  "change_source": {
    "kind": "staged"
  },
  "output_format": "json"
}
```

Working-tree diff:

```json
{
  "change_source": {
    "kind": "working_tree"
  },
  "output_format": "json"
}
```

Explicit-files diff:

```json
{
  "change_source": {
    "kind": "files",
    "files": ["src/lib.rs"]
  },
  "output_format": "json"
}
```

### `build_or_update_graph`

Full build:

```json
{
  "operation": {
    "kind": "build"
  },
  "output_format": "json"
}
```

Incremental update:

```json
{
  "operation": {
    "kind": "update",
    "change_source": {
      "kind": "working_tree"
    }
  },
  "output_format": "json"
}
```

### Multi-repo scope

Current repo:

```json
{
  "repo_scope": {
    "kind": "current"
  },
  "output_format": "json"
}
```

One registered repo:

```json
{
  "repo_scope": {
    "kind": "repo_id",
    "repo_id": "primary"
  },
  "output_format": "json"
}
```

All enabled repos:

```json
{
  "repo_scope": {
    "kind": "all"
  },
  "output_format": "json"
}
```

### `batch_query_graph`

```json
{
  "items": [
    { "text": "compute" },
    { "text": "handle_request", "include_files": true }
  ],
  "output_format": "json"
}
```

## Failure model

Atlas now fails closed on removed ambiguous shapes. If agent sends removed fields, expect `result.isError = true` with:

- `structuredContent.code = "invalid_input"`
- stable rejection message
- `retry_guidance`
- structured `details.retry_example`
