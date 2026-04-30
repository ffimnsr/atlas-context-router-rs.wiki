# Ranking and Trimming Primitives

Patch D1 inventory. Goal: make ranking, scoring, sorting, truncation, and trimming owners explicit before Patch D2/D3 route more surfaces through shared primitives.

## Shared Primitive Inventory

| Path | Current owner | Current primitive | Classification | Notes |
| --- | --- | --- | --- | --- |
| CLI `atlas query` | `packages/atlas-cli/src/commands/query.rs::run_query` | `packages/atlas-search/src/lib.rs::search` -> `apply_ranking_boosts`, `graph_expand`, `maybe_exclude_file_nodes` | domain adapter around shared primitive | Thin CLI wrapper. Ranking lives in `atlas-search`; CLI only prints or serializes result order. |
| MCP `query_graph` | `packages/atlas-mcp/src/tools/graph.rs::tool_query_graph` | `packages/atlas-search/src/lib.rs::execute_query` | domain adapter around shared primitive | MCP now delegates execution to same query primitive as CLI `atlas query`; wrapper only shapes MCP payload metadata. |
| MCP `batch_query_graph` | `packages/atlas-mcp/src/tools/graph.rs::tool_batch_query_graph` | `packages/atlas-search/src/lib.rs::execute_query` | domain adapter around shared primitive | Batch path now routes every query through same graph-search primitive as single-query CLI/MCP execution. |
| CLI `atlas explain-query` | `packages/atlas-cli/src/commands/query.rs::run_explain_query` | `packages/atlas-search/src/lib.rs::search` | domain adapter around shared primitive | Uses shared query primitive, then formats explanation payload. |
| MCP `explain_query` | `packages/atlas-mcp/src/tools/graph.rs::tool_explain_query` | `packages/atlas-search/src/lib.rs::explain_query` | domain adapter around shared primitive | Explain path now uses same mode-selection and execution helper as CLI/MCP query execution. |
| `get_context` | `packages/atlas-mcp/src/tools/context_ops.rs::tool_get_context` | `packages/atlas-review/src/context/mod.rs::ContextEngine::build` -> `rank_context`, `trim_context` | domain adapter around shared primitive | Thin request parser over context engine. Saved-context merge comes from shared context adapter below. |
| `get_minimal_context` | `packages/atlas-mcp/src/tools/context_ops.rs::tool_get_minimal_context` | `Store::impact_radius` plus `crate::context::package_impact` | domain adapter around shared primitive | Uses shared impact traversal; output is intentionally smaller than full context. |
| `get_review_context` | `packages/atlas-mcp/src/tools/context_ops.rs::tool_get_review_context` | `ContextEngine::build` -> `rank_context`, `trim_context`, workflow summary | domain adapter around shared primitive | Thin MCP wrapper over review intent in context engine. |
| CLI `atlas review-context --json` | `packages/atlas-cli/src/commands/changes.rs::run_review_context` | `ContextEngine::build` | domain adapter around shared primitive | JSON path already uses context engine. |
| CLI `atlas review-context` text output | `packages/atlas-cli/src/commands/changes.rs::run_review_context` | `ContextEngine::build` plus presentation-only text formatting | domain adapter around shared primitive | Text path now renders directly from context-engine output; text-only formatting does not rerun separate review assembly. |
| CLI `atlas review-context --format markdown` | `packages/atlas-cli/src/commands/changes.rs::run_review_context` | `ContextEngine::build` plus presentation-only markdown formatting | domain adapter around shared primitive | Markdown path keeps same bounded review context and only changes reviewer-facing rendering for PR comments. |
| `explain_change` | `packages/atlas-review/src/explain_change.rs::build_explain_change_summary` | shared explain-change summary over `Store::impact_radius` -> `atlas_impact::analyze` -> `ContextEngine::build` | domain adapter around shared primitive | CLI and MCP now share one summary builder; wrappers only choose diff inputs and transport shape. |
| CLI `atlas impact` | `packages/atlas-cli/src/commands/changes.rs::run_impact` | `Store::impact_radius` -> `atlas_impact::analyze` | domain adapter around shared primitive | Text output uses presentation-only `.take(...)` for readability. |
| `get_impact_radius` | `packages/atlas-mcp/src/tools/context_ops.rs::tool_get_impact_radius` | `Store::impact_radius` -> `crate::context::package_impact` | domain adapter around shared primitive | Thin wrapper over shared impact traversal. |
| `analyze_safety` | `packages/atlas-mcp/src/tools/analysis.rs::tool_analyze_safety` and `packages/atlas-cli/src/commands/reasoning.rs` | `packages/atlas-reasoning/src/ranking.rs::sort_refactor_safety_result` over `ReasoningEngine::score_refactor_safety` | domain adapter around shared primitive | CLI and MCP now normalize evidence ordering through shared reasoning primitive before transport formatting. |
| `analyze_remove` | `packages/atlas-mcp/src/tools/analysis.rs::tool_analyze_remove` and `packages/atlas-cli/src/commands/reasoning.rs` | `packages/atlas-reasoning/src/ranking.rs::sort_removal_result` over `ReasoningEngine::analyze_removal` | domain adapter around shared primitive | Shared reasoning primitive now owns impact ordering; CLI and MCP only choose preview size and transport shape. |
| `analyze_dead_code` | `packages/atlas-mcp/src/tools/analysis.rs::tool_analyze_dead_code` and `packages/atlas-cli/src/commands/reasoning.rs` | `packages/atlas-reasoning/src/ranking.rs::sort_dead_code_candidates` over `ReasoningEngine::detect_dead_code` | domain adapter around shared primitive | Shared reasoning primitive now owns candidate ordering; MCP summary/preview caps remain transport-only. |
| `analyze_dependency` | `packages/atlas-mcp/src/tools/analysis.rs::tool_analyze_dependency` and `packages/atlas-cli/src/commands/reasoning.rs` | `packages/atlas-reasoning/src/ranking.rs::sort_dependency_result` over `ReasoningEngine::check_dependency_removal` | domain adapter around shared primitive | Shared reasoning primitive now owns blocker ordering; MCP preview cap remains transport-only. |
| Saved-context retrieval | `packages/atlas-review/src/context/saved.rs::retrieve_saved_context` | `packages/atlas-contentstore/src/store/search.rs::search_with_fallback` plus same-session/recency rerank | domain adapter around shared primitive | Content store owns lexical/trigram/RRF retrieval; context layer adds request-specific same-session and recency boosts. |
| Graph expansion | `packages/atlas-search/src/lib.rs::graph_expand` and `packages/atlas-search/src/semantic.rs::expanded_search` | graph-neighbor expansion over FTS seeds | shared primitive | Shared query primitive for one-hop graph-aware ranking. |
| Hybrid / RRF retrieval | `packages/atlas-search/src/lib.rs::search_hybrid` and `reciprocal_rank_fusion` | FTS + vector merge with RRF | shared primitive | Shared graph-search primitive. |
| Content lookup: `search_content` | `packages/atlas-mcp/src/discovery_tools.rs::tool_search_content` | grep matcher + max-result truncation + rich-snippet packing | shared primitive | Current owner for non-graph text lookup. No second public implementation exists. |
| File excerpt lookup: `read_file_excerpt` | `packages/atlas-mcp/src/discovery_tools.rs::tool_read_file_excerpt` | repo-path validation + merged line-range extraction + max-line truncation | shared primitive | Current owner for bounded non-graph file reads when caller already knows target path. |
| Docs section lookup: `get_docs_section` | `packages/atlas-mcp/src/discovery_tools.rs::tool_get_docs_section` | Markdown heading resolution + section slicing + max-byte truncation | shared primitive | Stable section unit for docs workflows without broad file scans. |
| One-file around-match lookup: `read_file_around_match` | `packages/atlas-mcp/src/discovery_tools.rs::tool_read_file_around_match` | one-file regex/literal match + merged context windows + bounded snippet output | shared primitive | Use when caller knows file path and wants nearby lines, not repo-wide search. |
| File lookup: `search_files` | `packages/atlas-mcp/src/discovery_tools.rs::tool_search_files` | glob walk + lexical sort | shared primitive | Current owner for non-graph file discovery. |
| Template lookup: `search_templates` | `packages/atlas-mcp/src/discovery_tools.rs::tool_search_templates` | template-extension filter + lexical sort | domain adapter around shared primitive | Adapter over shared walk/glob helper pattern in discovery tools. |
| Text-asset lookup: `search_text_assets` | `packages/atlas-mcp/src/discovery_tools.rs::tool_search_text_assets` | asset-kind glob filter + lexical sort | domain adapter around shared primitive | Adapter over shared walk/glob helper pattern in discovery tools. |

## Allowed Reasons For Separate Domain Adapter

Separate adapter allowed only when all ranking/trimming drift stays impossible or explicit.

1. Input translation only. Surface converts CLI or MCP arguments into one shared primitive request and returns primitive order unchanged.
2. Transport shaping only. Surface applies preview caps, field renames, or omission counters after primitive order is fixed and preserves that order.
3. Domain-specific rerank over different corpus. Adapter may add thin rerank only when underlying primitive operates on a different data source, such as saved-context same-session boosts over content-store hits.
4. Presentation-only ordering. Human CLI output may reduce verbosity with `.take(...)` after primitive ranking, but may not change semantic winner order.
5. Temporary compatibility shim. Duplicate logic may remain only when called out as `duplicate logic to remove`, with follow-up work expected to collapse it into a shared primitive.

Not allowed:

- new public-layer `sort_by`, `truncate`, or score math that changes semantic order without naming a shared primitive
- `explain_*` paths that describe different ranking than execution path actually uses
- CLI and MCP wrappers choosing different search primitive for same input semantics

## Public Command And Tool Mapping

| Public surface | Ranking or trimming primitive | Status |
| --- | --- | --- |
| CLI `atlas query` | `atlas_search::search` | aligned |
| CLI `atlas explain-query` | `atlas_search::search` | aligned |
| CLI `atlas review-context --json` | `ContextEngine::build` -> `rank_context` / `trim_context` | aligned |
| CLI `atlas review-context` text | `ContextEngine::build` plus presentation-only text formatting | aligned |
| CLI `atlas impact` | `Store::impact_radius` -> `atlas_impact::analyze` | aligned |
| CLI `atlas explain-change` | `atlas_review::build_explain_change_summary` | aligned |
| CLI `atlas analyze remove` | `ReasoningEngine::analyze_removal` | aligned |
| CLI `atlas analyze dead-code` | `ReasoningEngine::detect_dead_code` | aligned |
| CLI `atlas analyze safety` | `ReasoningEngine::score_refactor_safety` | aligned |
| CLI `atlas analyze dependency` | `ReasoningEngine::check_dependency_removal` | aligned |
| MCP `query_graph` | `atlas_search::execute_query` | aligned |
| MCP `batch_query_graph` | `atlas_search::execute_query` | aligned |
| MCP `explain_query` | `atlas_search::explain_query` | aligned |
| MCP `get_context` | `ContextEngine::build` -> `rank_context` / `trim_context` | aligned |
| MCP `get_minimal_context` | `Store::impact_radius` -> `package_impact` | aligned adapter |
| MCP `get_review_context` | `ContextEngine::build` -> `rank_context` / `trim_context` | aligned |
| MCP `get_impact_radius` | `Store::impact_radius` -> `package_impact` | aligned |
| MCP `explain_change` | `atlas_review::build_explain_change_summary` | aligned |
| MCP `analyze_remove` | `ReasoningEngine::analyze_removal` | aligned adapter |
| MCP `analyze_dead_code` | `ReasoningEngine::detect_dead_code` | aligned adapter |
| MCP `analyze_safety` | `ReasoningEngine::score_refactor_safety` | aligned adapter |
| MCP `analyze_dependency` | `ReasoningEngine::check_dependency_removal` | aligned adapter |
| MCP `search_files` | `tool_search_files` | aligned |
| MCP `search_content` | `tool_search_content` | aligned |
| MCP `search_templates` | `tool_search_templates` | aligned adapter |
| MCP `search_text_assets` | `tool_search_text_assets` | aligned adapter |

## Patch D4 Review Rule

Any new public graph/query/context/review/analysis tool must name the shared ranking/trimming primitive it uses before the surface lands.

Review rule:

1. Public surface PRs must name the owning primitive or documented adapter in this file.
2. New public-layer `.sort_by`, `.sort_by_key`, `.sort_unstable*`, or `.truncate` calls are review blockers unless they are clearly presentation-only or quarantined transport code.
3. Parity tests must cover any new CLI/MCP pair or any new execution/explanation pair that could drift.
4. Truncation/omission metadata changes must update snapshots deliberately, not silently.

## Follow-on Targets For Patch D2/D3

- D2 landed shared primitive modules in `packages/atlas-search/src/ranking.rs` and `packages/atlas-review/src/ranking.rs` so score weights, tie-breakers, saved-context bonuses, and default trimming limits stop living as scattered numeric literals.
- D3 landed shared public helpers in `packages/atlas-search/src/lib.rs`: `execute_query` and `explain_query` now back CLI `atlas query`, MCP `query_graph`, MCP `batch_query_graph`, CLI `atlas explain-query`, and MCP `explain_query`.
- D3 landed shared explain-change builder in `packages/atlas-review/src/explain_change.rs`; CLI and MCP `explain_change` now share one summary assembly path.
- D3 landed shared analysis ordering/trimming primitives in `packages/atlas-reasoning/src/ranking.rs`; CLI and MCP `analyze_remove`, `analyze_dead_code`, `analyze_safety`, and `analyze_dependency` now normalize through one reasoning-layer path before display-specific preview caps.
- Remaining public-layer `truncate` in `packages/atlas-cli/src/commands/hook.rs` is transport-only hook metadata dedupe, explicitly quarantined from semantic ranking/trimming.
- Legacy `assemble_review_context` path removed; CLI and shell review rendering now read directly from context-engine output.
