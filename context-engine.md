# Context Engine

`atlas context` and MCP `get_context` build bounded graph-aware context around symbol, file, or change-set.

Purpose: answer useful structural question fast without whole-repo file scans.

## Entry Points

CLI:

```bash
atlas context "AuthService"
atlas context "who calls handle_request"
atlas context --file src/auth.rs
atlas context --files src/auth.rs src/session.rs --intent review
```

MCP:

- `get_context`
- `get_review_context`
- `get_minimal_context`

## Intent Model

Supported intents:

- `symbol`
- `file`
- `review`
- `impact`
- `usage_lookup`
- `refactor_safety`
- `dead_code_check`
- `rename_preview`
- `dependency_removal`

Intent can be explicit or inferred from free text.

Keyword-trigger examples:

- `review context`, `code review`, `what changed` -> `review`
- `what breaks`, `impact of`, `breaking change` -> `impact_analysis`
- `safe to refactor`, `safe to remove` -> `refactor_safety`
- `dead code`, `unused` -> `dead_code_check`
- `rename` -> `rename_preview`
- `who calls`, `used by`, `find usages` -> `usage_lookup`
- `show file`, `symbols in`, `what is in` -> `file`

Default when no phrase matches: `symbol`

## Target Resolution

Resolution order:

1. quoted string
2. file-path-like token
3. qualified name like `a::b::c`
4. dotted method/class token
5. CamelCase identifier
6. snake_case identifier
7. whole trimmed query as symbol fallback

Exact resolution order against store:

1. qualified name exact lookup
2. exact symbol-name lookup
3. exact file-path lookup
4. fallback FTS search capped to small candidate set

Possible outcomes:

- exact node
- exact file
- ambiguous candidates
- not found

## What Gets Returned

Context result can include:

- selected nodes
- selected edges
- selected files
- truncation metadata
- ambiguity metadata

Selection reasons include direct target and structural reasons like caller, callee, importee, containment sibling.

Default caps:

- max nodes: `100`
- max edges: `100`
- max files: `20`
- depth: `2`

CLI flags override:

- `--max-nodes`
- `--max-edges`
- `--max-files`
- `--depth`
- `--code-spans`
- `--tests`
- `--imports`
- `--neighbors`

## Symbol Context

For symbol-focused request, engine can gather:

- direct target
- callers
- callees
- import neighbors
- containment siblings
- test neighbors

Hop expansion:

- hop 1 always collect core structural neighbors
- deeper hops expand from prior frontier up to requested depth

Why bounded:

- predictable latency
- predictable token use
- still enough graph around target to answer review/debug/refactor questions

## File and Review Context

File intent:

- return nodes from file
- rank/trim result
- optional code spans

Review intent:

- use changed file set as seeds
- gather changed symbols
- impacted neighbors
- critical edges
- risk summary

Compact review path:

- `atlas context --files ... --intent review`
- MCP `get_review_context`
- MCP `get_minimal_context`

## Ambiguity Handling

If symbol name match multiple nodes, result carries:

```json
{
  "query": "helper",
  "candidates": [
    "src/lib.rs::fn::helper",
    "src/util.rs::fn::helper"
  ],
  "resolved": false
}
```

Use qualified name or file-scoped query next.

## JSON Contract

CLI `--json` example:

```json
{
  "schema_version": "atlas_cli.v1",
  "command": "context",
  "data": {
    "intent": "symbol",
    "request": {
      "intent": "symbol",
      "target": { "kind": "symbol_name", "name": "AuthService" }
    },
    "nodes": [],
    "edges": [],
    "files": [],
    "truncation": {
      "truncated": false,
      "nodes_dropped": 0,
      "edges_dropped": 0,
      "files_dropped": 0
    },
    "ambiguity": null
  }
}
```

If ambiguous:

- `ambiguity` filled
- `nodes` may be empty

If not found:

- `nodes` empty
- `ambiguity` null

## Good Query Patterns

Use explicit symbol:

```bash
atlas context "src/lib.rs::fn::compute_score"
```

Use natural language for usage:

```bash
atlas context "who calls compute_score"
```

Use file-targeted review:

```bash
atlas context --file packages/atlas-cli/src/commands.rs
```

Use change-set review:

```bash
atlas context --files packages/atlas-cli/src/install.rs --intent review
```

## When To Use Which Tool

Use `atlas query` when:

- keyword search enough
- broad discovery first

Use `atlas context` when:

- need bounded structural neighbors
- need file/review/usage semantics
- ambiguity and truncation metadata matter

Use `atlas review-context` or MCP `get_review_context` when:

- changed file set already known
- review bundle needed directly

Use MCP `get_minimal_context` when:

- changed file set should be auto-detected from git
- lower-token review bundle is enough

Use `atlas explain-change` when:

- need risk summary
- need deterministic change classification and test gaps

Use `atlas context` or MCP `get_context` when:

- one tool should handle symbol, file, review, or impact intent
- ambiguity and truncation metadata matter
