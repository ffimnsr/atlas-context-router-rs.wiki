# MCP Tool Contracts

Purpose: define current agent-safe MCP input contracts after Part IX simplification landed.

Scope:

- exported MCP tools from `atlas_mcp::tool_list()`
- runtime manuals from `tool_help` / `man`
- generated docs in `MCP_TOOLS.md`
- enforcement tests in `packages/atlas-mcp/tests/mcp_input_shape_inventory.rs`

## Core Contract Rules

1. Use canonical discriminated objects for multi-shape inputs.
2. Do not send removed top-level legacy fields once a canonical object exists.
3. Treat `structuredContent` as machine-readable contract. Treat `content[0].text` as display text.
4. Treat runtime docs as source of truth for exact argument names, enum values, and minimal examples.

## Canonical Input Families

### target family

Use `target={ kind: 'query' | 'file' | 'files', ... }`.

Used by:

- `get_context`

Removed top-level legacy fields:

- `query`
- `file`
- `files`

Example:

```json
{
  "target": {
    "kind": "query",
    "query": "handle_request"
  }
}
```

### selector family

Use `selector={ kind: ... }` instead of parallel top-level selector fields.

Used by:

- `read_file_excerpt`
  - `selector.kind = 'range' | 'ranges' | 'context'`
- `get_docs_section`
  - `selector.kind = 'heading' | 'line'`

Removed top-level legacy fields:

- `read_file_excerpt`: `line_ranges`, `start_line`, `end_line`, `line`, `before`, `after`
- `get_docs_section`: `heading`, `line`

Examples:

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

```json
{
  "file": "README.md",
  "selector": {
    "kind": "heading",
    "heading": "document.install"
  }
}
```

### change_source family

Use `change_source={ kind: ... }`.

Used by:

- `detect_changes`
- `get_impact_radius`
- `get_review_context`
- `get_minimal_context`
- `explain_change`
- continuity/session surfaces that accept repo change selection

Accepted kinds depend on tool:

- common kinds: `'base' | 'staged' | 'working_tree'`
- tools that support explicit file lists also accept `'files'`

Removed top-level legacy fields:

- `mode`
- `files`
- `base`
- `staged`
- `working_tree`

Example:

```json
{
  "change_source": {
    "kind": "files",
    "files": ["src/lib.rs"]
  }
}
```

### graph refresh tools

Use `build_graph` for a missing, corrupt, or deliberately rebuilt graph. Call it with an empty object:

```json
{}
```

Use `update_graph` after edits. Provide `change_source` directly:

```json
{
  "change_source": {
    "kind": "working_tree"
  }
}
```

Do not send `operation` to either tool. For base or explicit-file updates, use the same direct `change_source` family described above.

### batch items family

Use top-level `items=[...]`.

Used by:

- `batch_query_graph`

Removed top-level legacy fields:

- `queries`
- `text`

Example:

```json
{
  "items": [
    { "text": "compute" },
    { "text": "handle_request", "include_files": true }
  ]
}
```

### repo_scope family

Use `repo_scope={ kind: 'current' | 'repo_id' | 'all', ... }`.

Used by multi-repo-capable tools such as:

- `query_graph`
- `batch_query_graph`
- `detect_changes`
- `get_impact_radius`
- `resolve_symbol`
- saved-context / cross-session search tools

Removed top-level legacy fields:

- `repo_id`
- `all_repos`

Examples:

```json
{
  "repo_scope": {
    "kind": "repo_id",
    "repo_id": "atlas-core"
  },
  "text": "compute"
}
```

```json
{
  "repo_scope": {
    "kind": "all"
  },
  "text": "compute"
}
```

## Descriptor Guidance and Annotations

Every exported tool descriptor carries agent guidance in `tools/list`:

- `title` and `description`
- `annotations.readOnlyHint`, `annotations.destructiveHint`, `annotations.idempotentHint`, and
  `annotations.openWorldHint` (all four are always present)
- `_meta.atlas:category`
- `_meta.atlas:resultContract` and `_meta.atlas:resultContractGuidance`
- `_meta.atlas:usageGuidance` — when to use the tool, what to prefer first, and whether the call
  changes Atlas state

State-changing tools set `readOnlyHint=false`: `build_graph`, `update_graph`, `postprocess_graph`,
`compact_session`, `record_session_event`, `wake_up`, `purge_saved_context`,
`save_context_artifact`, `memory_store`, `feedback_record`, `memoir_create`,
`memoir_add_concept`, `memoir_link`, `overview_ingest`, and `overview_refresh_plan` (when
`apply=true`). `purge_saved_context` and `compact_session` also set `destructiveHint=true`.

Every input property, including nested canonical objects such as `target`, `selector`,
`change_source`, and `repo_scope`, must carry a non-empty `description`.

## Rejection Rules

Calls fail closed when removed legacy fields appear.

Required error behavior:

- name offending fields
- name canonical family to use
- provide one valid retry example
- never silently pick one populated family over another

Representative rejection messages:

- `legacy get_context target fields are no longer supported`
- `legacy excerpt selector fields are no longer supported`
- `legacy docs section selector fields are no longer supported`
- `legacy change_source fields are no longer supported`
- `build_graph does not accept operation or change_source`
- `update_graph does not accept operation`
- `legacy batch_query_graph fields are no longer supported`
- `legacy repo scope fields are no longer supported`

## Enforcement

`MCP-ERG7` guardrails live in tests and runtime docs:

- `packages/atlas-mcp/tests/mcp_input_shape_inventory.rs`
  - rejects exported schemas that reintroduce known removed legacy fields
  - rejects hidden-precedence wording like `wins`, `takes precedence`, or `ignored when both`
- registry/output-schema tests
  - require stable object `structuredContent` contracts for agent-facing tools
- manual snapshots under `packages/atlas-mcp/tests/snapshots/manual_docs/`
  - keep runtime manual output aligned with canonical schemas
- generated docs
  - `MCP_TOOLS.md` and runtime `tool_help` / `man` must describe same contract families

## Agent Guidance

For symbol/relationship questions:

1. call `tool_list` if tool inventory unknown
2. call `tool_help` for exact current contract
3. send canonical discriminated objects only
4. parse `structuredContent` instead of scraping display text

For implementation details and before/after examples, see `wiki/mcp-agent-ergonomics.md`.
