# MCP Agent Ergonomics

Goal: make Atlas MCP calls easier for LLM agents to construct correctly on first try.

Runtime docs are canonical:

- call `tool_list` for live inventory
- call `tool_help` for one tool's exact current `input_contract`
- use `man` only when caller already uses `namespace` + `tool_name`

## Core rules

1. Use discriminated objects like `target.kind`, `selector.kind`, `change_source.kind`, and `repo_scope.kind`.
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
  }
}
```

File target:

```json
{
  "target": {
    "kind": "file",
    "file": "src/lib.rs"
  }
}
```

Changed-files target:

```json
{
  "target": {
    "kind": "files",
    "files": ["src/lib.rs"]
  }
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
  }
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
  }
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
  }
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
  }
}
```

Line selector:

```json
{
  "file": "README.md",
  "selector": {
    "kind": "line",
    "line": 42
  }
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
  }
}
```

Staged diff:

```json
{
  "change_source": {
    "kind": "staged"
  }
}
```

Working-tree diff:

```json
{
  "change_source": {
    "kind": "working_tree"
  }
}
```

Explicit-files diff:

```json
{
  "change_source": {
    "kind": "files",
    "files": ["src/lib.rs"]
  }
}
```

### Graph build and update

Full build for missing, corrupt, or deliberately rebuilt graph:

```json
{}
```

Call `build_graph` with this empty object.

Incremental update from working-tree edits:

```json
{
  "change_source": {
    "kind": "working_tree"
  }
}
```

Call `update_graph` with this direct `change_source` object. Do not send `operation` to either tool.

### Multi-repo scope

Current repo:

```json
{
  "repo_scope": {
    "kind": "current"
  }
}
```

One registered repo:

```json
{
  "repo_scope": {
    "kind": "repo_id",
    "repo_id": "primary"
  }
}
```

All enabled repos:

```json
{
  "repo_scope": {
    "kind": "all"
  }
}
```

### `batch_query_graph`

```json
{
  "items": [
    { "text": "compute" },
    { "text": "handle_request", "include_files": true }
  ]
}
```

## Failure model

Atlas now fails closed on removed ambiguous shapes. If agent sends removed fields, expect `result.isError = true` with:

- `structuredContent.code = "invalid_input"`
- stable rejection message
- `retry_guidance`
- structured `details.retry_example`
