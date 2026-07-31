# MCP Tool Contracts

Purpose: define agent-safe MCP input-shape rules before per-tool simplification lands.

Scope:

- exported MCP tools from `atlas_mcp::tool_list()`
- current inventory snapshot: `packages/atlas-mcp/tests/snapshots/mcp_input_shape_inventory.json`
- compatibility window for legacy top-level selector fields

## Inventory Classes

Every exported tool currently falls into one or more of these classes:

- `single_shape`
  - tool accepts one straightforward object shape
  - example: `tool_help`, `status`, `read_saved_context`
- `selector_family`
  - tool exposes multiple top-level fields that select one semantic target or excerpt shape
  - examples:
    - `read_file_excerpt`: `line_ranges`, `start_line`, `end_line`, `line`, `before`, `after`
    - `get_docs_section`: `heading`, `line`
- `mode_family`
  - tool multiplexes distinct operation or change-source modes behind one top-level object
  - examples:
    - change-source tools: `mode`, `files`, `base`, `staged`, `working_tree`
    - `build_or_update_graph`: full-build versus incremental-update inputs mixed behind `mode`
- `scope_family`
  - tool chooses repo scope through `repo_id` or `all_repos`
  - examples: `query_graph`, `batch_query_graph`, `detect_changes`, `get_impact_radius`, `resolve_symbol`
- `legacy_precedence`
  - tool currently accepts overlapping top-level families and runtime picks one branch instead of rejecting conflict
  - examples:
    - `get_context`: current precedence `files > file > query`
    - `batch_query_graph`: legacy overlap still prioritizes `text`
- `text_only_result`
  - tool still returns text-only MCP content instead of stable object `structuredContent`
  - examples: `query_graph`, `batch_query_graph`, `search_saved_context`, `search_decisions`, `cross_session_search`

## Current High-Risk Shapes

These surfaces need simplification first because agents can populate more than one family by accident:

1. `get_context`
   - legacy target fields: `query`, `file`, `files`
   - problem: hidden precedence instead of fail-closed validation
2. `batch_query_graph`
   - fields: `text`, `queries`
   - problem: legacy overlap path still prefers tokenized `text`
3. change-source tools
   - fields: `mode`, `files`, `base`, `staged`, `working_tree`
   - tools: `detect_changes`, `get_impact_radius`, `get_review_context`, `get_minimal_context`, `explain_change`
   - problem: same semantic family repeated across tools with multiple top-level combinations
4. `read_file_excerpt`
   - fields: `line_ranges`, `start_line`, `end_line`, `line`, `before`, `after`
   - problem: selector family spread across parallel top-level fields
5. `get_docs_section`
   - fields: `heading`, `line`
   - problem: two selector paths with top-level conflict handling
6. multi-repo scope
   - fields: `repo_id`, `all_repos`
   - problem: one semantic axis represented by two top-level fields across several tools

## Compatibility Policy

This policy applies when new discriminated objects replace legacy top-level families.

### First release after each migration

Accept both:

- legacy top-level fields
- new discriminated object

But only when exactly one family is materially present.

Materially present means:

- non-empty string
- non-empty array
- boolean selector explicitly set to meaningful value for that family
- object with at least one required payload field populated

Wrapper-emitted absent-equivalent values like `null`, empty array, or zero may keep existing narrow compatibility only where current handlers already normalize them.

### Conflict rule

Fail closed when both legacy and new families are populated.

Required behavior:

- return tool execution error on shared `ToolErrorPayload` path
- include offending fields
- include accepted shapes
- include one retry example using new discriminated object

Never pick one populated family silently.

### Deprecation rule

When legacy shape is accepted:

- emit `warnings[]`, or
- emit `_meta.deprecated_input_fields`

Goal: client can detect that call succeeded through compatibility path instead of current canonical path.

### Silent-ignore ban

No compatibility path may silently ignore populated fields.

Rejected examples:

- populated `target` object plus populated legacy `query`
- populated `selector` object plus populated legacy `line`
- populated `repo_scope` object plus populated `all_repos`
- populated `change_source` object plus populated legacy `files`

## Accepted vs Rejected Shape Examples

### `get_context`

Accepted legacy during compatibility window:

```json
{
  "query": "handle_request",
  "output_format": "json"
}
```

Accepted new shape:

```json
{
  "target": {
    "kind": "query",
    "query": "handle_request"
  },
  "output_format": "json"
}
```

Rejected mixed shape:

```json
{
  "target": {
    "kind": "query",
    "query": "handle_request"
  },
  "file": "src/lib.rs",
  "output_format": "json"
}
```

Rejected conflicting legacy shape:

```json
{
  "query": "handle_request",
  "files": ["src/lib.rs"],
  "output_format": "json"
}
```

### `read_file_excerpt`

Accepted new selector:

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

Rejected mixed selector:

```json
{
  "file": "src/lib.rs",
  "selector": {
    "kind": "context",
    "line": 42,
    "before": 2,
    "after": 2
  },
  "start_line": 10,
  "end_line": 20,
  "output_format": "json"
}
```

### `get_docs_section`

Accepted new selector:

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

Rejected conflicting legacy selector:

```json
{
  "file": "README.md",
  "heading": "document.install",
  "line": 42,
  "output_format": "json"
}
```

### change-source tools

Accepted new shape:

```json
{
  "change_source": {
    "kind": "files",
    "files": ["src/lib.rs"]
  },
  "output_format": "json"
}
```

Accepted legacy compatibility shape:

```json
{
  "mode": "working_tree",
  "output_format": "json"
}
```

Rejected mixed shape:

```json
{
  "change_source": {
    "kind": "staged"
  },
  "staged": true,
  "output_format": "json"
}
```

Rejected conflicting legacy shape:

```json
{
  "files": ["src/lib.rs"],
  "base": "origin/main",
  "output_format": "json"
}
```

### `build_or_update_graph`

Accepted new build shape:

```json
{
  "operation": {
    "kind": "build"
  },
  "output_format": "json"
}
```

Accepted new update shape:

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

Accepted legacy compatibility shape:

```json
{
  "mode": "update",
  "base": "origin/main",
  "output_format": "json"
}
```

Rejected mixed shape:

```json
{
  "operation": {
    "kind": "build"
  },
  "mode": "build",
  "output_format": "json"
}
```

Rejected invalid update shape:

```json
{
  "operation": {
    "kind": "update"
  },
  "output_format": "json"
}
```

### repo scope

Accepted new scope:

```json
{
  "repo_scope": {
    "kind": "repo_id",
    "repo_id": "atlas-core"
  },
  "text": "compute",
  "output_format": "json"
}
```

Rejected mixed scope:

```json
{
  "repo_scope": {
    "kind": "all_repos"
  },
  "repo_id": "atlas-core",
  "output_format": "json"
}
```

## Enforcement

Phase `MCP-ERG1` adds three guardrails:

- deterministic inventory snapshot at `packages/atlas-mcp/tests/snapshots/mcp_input_shape_inventory.json`
- regression test scanning live exported descriptors from `atlas_mcp::tool_list()`
- wording guard that blocks new descriptor descriptions containing hidden-precedence phrases like `if both are given` or `wins`

Follow-on phases should update this document whenever a tool family moves from legacy top-level selectors to explicit discriminated objects.
