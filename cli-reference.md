# CLI Reference

This page list command surface, main flags, common examples.

Global flags:

- `--repo <REPO>`: repo root override; default resolves to Git top-level from cwd and falls back to cwd outside Git
- `--db <DB>`: DB path override
- `-v`, `--verbose`: diagnostic logs
- `--json`: machine-readable output where supported

Top-level help:

```bash
atlas --help
```

## Core Build and Status

### `atlas init`

Initialize `.atlas/`, DB, default config, and one shell-first install mode.

```bash
atlas init
atlas init --mode mcp        # default: copyable MCP stdio entry under .atlas/agent
atlas init --mode hook       # git hooks + .atlas/hooks/atlas-hook
atlas init --mode cli        # managed AGENTS.md instruction block
atlas init --mode all        # mcp + hook + cli
atlas init --mode all --dry-run
```

Every mode is idempotent; `--dry-run` lists the exact files the mode would
create or refresh without writing anything, and `--force` overwrites
user-edited assets or non-Atlas hooks.

### `atlas build`

Full graph rebuild from tracked files.

Flags:

- `--fail-fast`: stop on first parse error

Examples:

```bash
atlas build
atlas build --fail-fast
```

`--json` output includes a `reachability` summary when call targets were
reconciled: owners indexed/skipped, unknown reasons, unresolved modules, and
weak edges accepted or rejected. See [Reachability](reachability).

### `atlas update`

Incremental graph update from git diff or explicit files.

Flags:

- `--base <REF>`
- `--staged`
- `--working-tree`
- `--files <FILES>...`
- `--fail-fast`

Examples:

```bash
atlas update
atlas update --base origin/main
atlas update --staged
atlas update --working-tree
atlas update --files src/lib.rs src/main.rs
```

`--json` output includes the same `reachability` summary as
`atlas build --json`.

### `atlas status`

Graph stats plus changed-file status.

Flags:

- `--base <REF>`
- `--staged`

Examples:

```bash
atlas status
atlas status --base origin/main
atlas --json status
```

`atlas status` and `atlas doctor` also report `files_scanned`,
`files_represented`, a one-line coverage verdict, and the top unclassified
extensions. Status also reports `built_at_commit` plus a compare hint when HEAD
moved, per-language extractor revisions, and the number of files the next build
will re-extract. Node-count figures use the shared structural-node predicate, so
File/Import/Package scaffolding does not inflate community or insight totals.

### `atlas detect-changes`

List changed files from working tree, staged set, or base ref.

Flags:

- `--base <REF>`
- `--staged`

Examples:

```bash
atlas detect-changes
atlas detect-changes --base origin/main
atlas detect-changes --staged
atlas --json detect-changes --base origin/main
```

## Search and Query

### `atlas query <TEXT>`

Keyword search over graph.

Flags:

- `--kind <KIND>`
- `--language <LANG>`
- `--subpath <PATH>`
- `--limit <N>` default `20`
- `--expand`
- `--expand-hops <N>` default `1`
- `--hybrid`

Examples:

```bash
atlas query "AuthService"
atlas query "login" --kind function --language rust
atlas query "router" --subpath packages/atlas-cli --expand --expand-hops 2
atlas query "rank fusion" --hybrid
```

`--hybrid` need embedding backend config. See [setup-and-installation](setup-and-installation).

### `atlas symbols`

Deterministic, paginated symbol inventory over the graph (file path, line,
qualified name ordering). Useful for enumerating every function, struct, or
test in a repo without FTS ranking.

Flags:

- `--kind <KIND>` filter by node kind (`function`, `struct`, `test`, ...); accepts aliases like `fn`
- `--language <LANG>`
- `--subpath <PATH>`
- `--repo-id <ID>` restrict to one repo in multi-repo graphs
- `--limit <N>` default `100`
- `--offset <N>` default `0`
- `--allow-stale`, `--allow-partial`

Examples:

```bash
atlas symbols --kind function --limit 100
atlas symbols --kind function --limit 100 --offset 100
atlas symbols --kind fn --subpath packages/atlas-core
atlas symbols --kind function --repo-id repo_4d07b53766d88ffd
```

JSON output includes `total`, `limit`, `offset`, `returned`, `has_more`, and
`next_offset`, so scripted callers can page deterministically. In the
interactive shell, `/symbols --kind function --limit 1` prints the same listing
with a resumable `/symbols --offset ...` hint.

### `atlas trace <FROM>`

Directional call-chain trace. Follows callers (`up`), callees (`down`), or both,
and optionally finds the shortest call path to `--to <TARGET>`. Traversal follows
call edges only by default and resolves every hop to a real graph node, so
expression-level call targets never appear in the chain.

Flags:

- `--direction <DIR>` `down` (default), `up`, or `both`
- `--to <TARGET>` return the shortest path instead of a full trace
- `--edge-kind <KIND>` repeatable; default `calls` (also `imports`, `references`, `tests`, ...)
- `--depth <N>` default `3`
- `--max-nodes <N>` default `200`
- `--allow-stale`, `--allow-partial`

Examples:

```bash
atlas trace build_graph --direction down --depth 2
atlas trace reconcile_call_targets --direction up
atlas trace build_graph --to resolve_import_target
atlas --json trace build_graph --edge-kind calls --edge-kind implements
```

`FROM` and `--to` accept a symbol name or a qualified name. Ambiguous plain
names fail with a candidate list; use the qualified name to disambiguate.

### `atlas explain-query <TEXT>`

Show match details and timing for query behavior.

Flags:

- `--kind <KIND>`
- `--language <LANG>`
- `--subpath <PATH>`
- `--limit <N>` default `20`

Example:

```bash
atlas explain-query "handle_request" --language rust
```

### `atlas ask <QUESTION>`

Natural-language question answered with a deterministic, token-budgeted
subgraph. Lexical scoring plus graph traversal only: no LLM, no embeddings, no
network.

```bash
atlas ask "how does build persist edges" --depth 2 --budget 1200
atlas ask "where is retry handled" --mode dfs
atlas ask "auth token refresh" --seed src/auth.rs --json
```

Exit codes are scoped to this command: `0` answer, `3` ambiguous refusal
(question exactly matches two or more node names; candidates are listed), `4`
no match. `query_graph` keeps its exact-symbol contract; use `ask_graph` over
MCP for the same behavior.

Set `[search] query_log_path` to opt into metadata-only JSONL records for
`ask` and `query` calls; payload bodies are never recorded. The
`file_synopsis` postprocess stage attaches a deterministic one-sentence synopsis
to file nodes, surfaced in `ask` file lines and `get_context` file targets.

## Change Review and Impact

### `atlas impact`

Compute blast radius from changed files.

Flags:

- `--base <REF>`
- `--files <FILES>...`
- `--max-depth <N>` default `5`
- `--max-nodes <N>` default `200`

Examples:

```bash
atlas impact --base origin/main
atlas impact --files packages/atlas-cli/src/commands.rs
```

### `atlas review-context`

Build review bundle for changed files.

Flags:

- `--base <REF>`
- `--files <FILES>...`
- `--max-depth <N>` default `3`
- `--max-nodes <N>` default `200`
- `--format <text|markdown>` default `text`
- `--telemetry` include build telemetry in JSON output
- `--include-ranking-evidence` keep per-item ranking evidence in JSON output

Examples:

```bash
atlas review-context --base origin/main
atlas review-context --base origin/main --format markdown
atlas review-context --files packages/atlas-cli/src/install.rs
```

### `atlas explain-change`

Deterministic change summary with risk/test/boundary signals.

Flags:

- `--base <REF>`
- `--staged`
- `--files <FILES>...`
- `--max-depth <N>` default `5`
- `--max-nodes <N>` default `200`

Examples:

```bash
atlas explain-change --base origin/main
atlas explain-change --staged
atlas explain-change --files packages/atlas-cli/src/commands.rs
```

## Context Engine

### `atlas context [TARGET]`

Build bounded context around symbol, file, or change-set.

Accepted target forms:

- symbol name
- qualified name
- free-text query
- file path via `--file`
- changed file list via `--files`

Flags:

- `--file <FILE>`
- `--files <FILES>...`
- `--intent <INTENT>`
- `--max-nodes <N>`
- `--max-edges <N>`
- `--max-files <N>`
- `--depth <N>`
- `--code-spans`
- `--tests`
- `--imports`
- `--neighbors`
- `--telemetry` include build telemetry in JSON output
- `--include-ranking-evidence` keep per-item ranking evidence in JSON output

Supported `--intent` values:

- `symbol`
- `file`
- `review`
- `impact`
- `usage_lookup`
- `refactor_safety`
- `dead_code_check`
- `rename_preview`
- `dependency_removal`

Examples:

```bash
atlas context "AuthService"
atlas context "who calls handle_request"
atlas context --file src/auth.rs
atlas context --files src/auth.rs src/session.rs --intent review
atlas --json context "AuthService"
atlas --json context "AuthService" --telemetry
atlas --json context "AuthService" --include-ranking-evidence
```

More: [context-engine](context-engine) · [context telemetry](context-telemetry)

## Insights

### `atlas insights architecture`

Analyze module cycles, layer violations, and coupling hotspots.

Flags:

- `--limit <N>`

Examples:

```bash
atlas insights architecture --limit 20
atlas --json insights architecture
```

### `atlas insights metrics`

Analyze graph health metrics, outliers, and complexity hotspots.

Flags:

- `--limit <N>`

Examples:

```bash
atlas insights metrics --limit 20
atlas --json insights metrics
```

### `atlas insights risk <SYMBOL>`

Score deterministic risk for one symbol.

Examples:

```bash
atlas insights risk src/service.rs::fn::compute
atlas --json insights risk src/service.rs::fn::compute
```

### `atlas insights patterns`

Detect repeated chains, isolated structures, hubs, and deep paths.

Flags:

- `--limit <N>`

Examples:

```bash
atlas insights patterns --limit 20
atlas --json insights patterns
```

### `atlas insights large-functions`

Find large or complex functions.

Flags:

- `--files <FILES>...`
- `--threshold <N>`
- `--complexity-threshold <N>`
- `--cognitive-threshold <N>`
- `--nesting-threshold <N>`
- `--mode <large|complex|large-or-complex>`
- `--limit <N>`
- `--include-tests`

Examples:

```bash
atlas insights large-functions --threshold 80 --mode large-or-complex
atlas --json insights large-functions --threshold 80 --mode large
```

### `atlas insights complex-functions`

Find complexity-driven hotspots only.

Flags:

- `--files <FILES>...`
- `--complexity-threshold <N>`
- `--cognitive-threshold <N>`
- `--nesting-threshold <N>`
- `--limit <N>`
- `--include-tests`

Examples:

```bash
atlas insights complex-functions --complexity-threshold 15 --limit 20
atlas --json insights complex-functions --complexity-threshold 15
```

Threshold and layer examples in `.atlas/config.toml`:

```toml
[insights]
large_function_loc = 80
high_fan_in = 20
high_fan_out = 10
high_coupling = 15
deep_chain_length = 6
repeated_call_chain_min_length = 3
risk_medium_threshold = 35.0
risk_high_threshold = 70.0

[[insights.layer_rules]]
name = "api"
path_prefixes = ["src/api"]
module_prefixes = []

[[insights.layer_rules]]
name = "domain"
path_prefixes = ["src/domain"]
module_prefixes = []
```

## Analysis

### `atlas analyze remove <SYMBOL>`

Removal blast radius for fully-qualified symbol.

Flags:

- `--max-depth <N>` default `3`
- `--max-nodes <N>` default `200`

Example:

```bash
atlas analyze remove src/lib.rs::fn::helper
```

### `atlas analyze dead-code`

Dead-code candidate list.

Flags:

- `--allowlist <QN>...`
- `--subpath <PATH>`
- `--limit <N>` default `100`

Example:

```bash
atlas analyze dead-code --subpath packages/atlas-cli
```

### `atlas analyze safety <SYMBOL>`

Refactor safety score for symbol.

```bash
atlas analyze safety src/lib.rs::fn::helper
```

### `atlas analyze dependency <SYMBOL>`

Check whether symbol/import dependency can be removed.

```bash
atlas analyze dependency src/lib.rs::fn::helper
```

## Refactoring

### `atlas refactor rename`

Rename symbol across reference sites.

Flags:

- `--symbol <QN>`
- `--to <NEW_NAME>`
- `--dry-run`

Example:

```bash
atlas refactor rename --symbol src/lib.rs::fn::helper --to helper_renamed --dry-run
```

### `atlas refactor remove-dead <SYMBOL>`

Remove dead-code symbol.

Flags:

- `--dry-run`

Example:

```bash
atlas refactor remove-dead src/lib.rs::fn::helper --dry-run
```

### `atlas refactor clean-imports <FILE>`

Remove unused imports from file.

Flags:

- `--dry-run`

Example:

```bash
atlas refactor clean-imports src/lib.rs --dry-run
```

## Flows

Flows are named ordered sequences over existing graph nodes.

Subcommands:

- `atlas flows list`
- `atlas flows create <NAME> [--kind <KIND>] [--description <TEXT>]`
- `atlas flows delete <NAME>`
- `atlas flows members <NAME>`
- `atlas flows add-member <FLOW> <NODE_QN> [--position <N>] [--role <ROLE>]`
- `atlas flows remove-member <FLOW> <NODE_QN>`
- `atlas flows for-node <NODE_QN>`

Examples:

```bash
atlas flows create request-path --kind http --description "request to storage"
atlas flows add-member request-path src/main.rs::fn::handle --position 0 --role entry
atlas flows members request-path
```

## Communities

Communities are unordered graph clusters / partitions.

Subcommands:

- `atlas communities list`
- `atlas communities create <NAME> [--algorithm <ALGO>] [--level <N>] [--parent <ID>]`
- `atlas communities delete <NAME>`
- `atlas communities nodes <NAME>`
- `atlas communities add-node <COMMUNITY> <NODE_QN>`
- `atlas communities remove-node <COMMUNITY> <NODE_QN>`
- `atlas communities for-node <NODE_QN>`

Examples:

```bash
atlas communities create auth --algorithm louvain --level 0
atlas communities add-node auth src/auth.rs::fn::login
atlas communities nodes auth
```

## Memory

Shared memory records stored in the continuity-side `session.db`; used by both
CLI and MCP so record shape, defaults, and validation never drift.

Scopes: `project` (default, visible repo-wide), `session` (same session only),
`frontend` (requires `--frontend`, visible to the same frontend only),
`global` (visible everywhere). Importances: `critical`, `high`, `normal`
(default), `low`.

Recall spans prior sessions of the same repo while keeping scope boundaries:
`project` and `global` rows stay visible across sessions, `frontend` rows stay
limited to the same frontend, and `session` rows stay limited to their owning
session. Ranking is lexical-first, then importance, scope visibility,
source-backed evidence, and recency; only curated memory rows are returned, so
raw session events never enter future context. JSON output exposes
`relevance_score` (lexical tier), `recall_score`, and a `ranking` evidence
object.

Frontend identities normalize to `claude`, `codex`, `copilot`, `cli`, and
`mcp` (aliases like `Claude Code` accepted). Unknown frontends are rejected
unless `.atlas/config.toml` sets `[memory] allow_custom_frontends = true`.

Subcommands:

- `atlas memory store <TEXT> [--topic <T>] [--title <T>] [--importance <LEVEL>] [--scope <SCOPE>] [--frontend <NAME>] [--source-id <ID>]`
- `atlas memory recall <QUERY> [--topic <T>] [--importance <LEVEL>] [--scope <SCOPE>] [--shared] [--limit <N>] [--hybrid]`
- `atlas memory embed [--topic <T>] [--importance <LEVEL>] [--scope <SCOPE>] [--limit <N>] [--dry-run]`
- `atlas memory tui [--topic <T>] [--scope <SCOPE>] [--importance <LEVEL>] [--frontend <NAME>] [overview filters]`
- `atlas memory list [--topic <T>] [--importance <LEVEL>] [--scope <SCOPE>] [--older-than <DATE>] [--newer-than <DATE>]`
- `atlas memory delete <MEMORY_ID> [--dry-run]`

`--hybrid` fuses opt-in memory embeddings with the lexical ranking using
reciprocal-rank fusion; lexical tiers always outrank vector-only matches and
each hit reports `vector_score` / `hybrid_score`. It fails clearly when
`memory.embedding.enabled` is false. `atlas memory tui` is a read-only browser
over memories, topics, feedback, memoir concepts, overview records, health
findings, and saved artifacts.

Examples:

```bash
atlas memory store "hooks run after every commit" --topic hooks --importance critical
atlas memory store "codex deploy preference" --scope frontend --frontend codex
atlas memory recall deploy --shared
atlas memory list --importance critical --older-than 2026-01-01
atlas memory delete <MEMORY_ID> --dry-run
```

## Memoir

Memoir concept graphs are a separate semantic knowledge layer stored in
`session.db`. They never merge into the code graph `nodes`/`edges`, and code
graph queries cannot observe memoir tables unless a memoir command or tool is
invoked explicitly. Graph identity is `(repo_root, scope, name)`; concept
identity is `(graph_id, name)`; both names are case-insensitive.

Relation vocabulary is controlled: `depends_on`, `part_of`, `contradicts`,
`refines`, `replaces`, `caused_by`, `fixed_by`, `blocked_by`, `decided_by`, and
`related_to`. Unknown relation names are rejected. Aliases normalize with
explicit rules: `replaced_by` reverses direction into `replaces`, and
`separate_from` becomes `related_to` with an alias tag in relation metadata.
Missing concepts are never auto-created unless `--allow-missing-concepts`
(CLI) or `create_missing: true` (MCP) is set.

Subcommands:

- `atlas memoir create <NAME> [--description <TEXT>] [--scope <SCOPE>]`
- `atlas memoir add-concept <GRAPH> <NAME> <DESCRIPTION> [--kind <KIND>] [--source-id <ID>] [--scope <SCOPE>]`
- `atlas memoir link <GRAPH> <SOURCE> <TARGET> --relation <TYPE> [--confidence <0.0-1.0>] [--source-id <ID>] [--scope <SCOPE>] [--allow-missing-concepts]`
- `atlas memoir inspect <CONCEPT> [--graph <GRAPH>] [--depth <1-5>] [--relation <TYPE>] [--scope <SCOPE>]`

Examples:

```bash
atlas memoir create Architecture --description "service map"
atlas memoir add-concept Architecture parser "Source parser" --kind component --source-id artifact-1
atlas memoir link Architecture parser lexer --relation depends_on --confidence 0.9
atlas memoir inspect parser --graph Architecture --depth 2 --relation depends_on
```

## MCP and Ops

### `atlas serve`

Run stdio JSON-RPC / MCP server.

```bash
atlas serve
```

### `atlas install`

Install MCP config, hooks, instructions.

Flags:

- `--platform <all|copilot|claude|codex>` default `all`
- `--dry-run`
- `--no-hooks`
- `--no-instructions`

Also writes the `.agents/skills/atlas/SKILL.md` discovery stub unless that file
already exists, so local edits survive reinstalls (`--force` refreshes it).

More: [setup-and-installation](setup-and-installation)

### `atlas skills list` / `atlas skills get <NAME>`

Print the agent skill guides embedded in the installed binary. `atlas install`
points `AGENTS.md` at `core`, so guide content can change between releases
without rewriting instruction files.

```bash
atlas skills list
atlas skills get core
atlas skills get core --ref workflows
atlas skills get core --ref cli
atlas skills get core --full
```

`--ref` prints one reference; `--full` prints the guide plus every reference.
The `cli` and `mcp-tools` references are generated from the installed binary and
MCP registry, so they cannot drift from the code.

### `atlas completions <SHELL>`

Print shell completions.

```bash
atlas completions bash
atlas completions zsh
atlas completions fish
atlas completions powershell
```

### `atlas doctor`

Health check for repo/config/DB.

`--json` output includes `reachability_measurement` (weak `same_package` edge
sample) and `reachability` (Rust module guard coverage, unknown reasons, and
persisted weak-edge outcomes). See [Reachability](reachability).

### `atlas db-check`

Integrity check for DB plus orphan/dangling checks.

`--json` output includes `reachability_provenance`, validating persisted
`extra_json.reachability` values only. In-memory index statistics are not
reported here.

### `atlas debug-graph`

Debug graph structure.

Flag:

- `--limit <N>` default `20`

### `atlas docs`

Generate deterministic human artifacts into `.atlas/docs/`:

```bash
atlas docs report                              # .atlas/docs/ARCHITECTURE_REPORT.md
atlas docs wiki                                # community-*.md plus index.md
atlas docs export --format html --output graph.html
```

Report and wiki output is deterministic for a fixed graph and `--timestamp`
override, sanitizes every label, and includes coverage, god nodes,
cross-community connections, import cycles, and a community table with labels
and signatures. HTML export is one self-contained `graph.html` with inline JS,
community colors, click-to-filter, and a 5,000-node default cap that switches
to an aggregated community view above the cap. Set `[hooks] refresh_docs = true`
to regenerate report, wiki, and diagrams after commit/merge.

### `atlas backup`

Online, WAL-safe database snapshot with `PRAGMA quick_check` verification:

```bash
atlas backup                    # worldtree.db, keep 2
atlas backup --db all --keep 2  # worldtree + context + session
```

Backup rotation, config keys, and manual restore steps:
[Backups and Restore](backups-and-restore).

### `atlas benchmark`

Offline ledger comparing raw-file token estimates against bounded context
payload token estimates. No network, model, or embedding call.

```bash
atlas benchmark
atlas --json benchmark --limit 20
atlas benchmark --query build_graph --query tool_get_context
```

The JSON ledger records `raw_tokens`, `context_tokens`, payload bytes, hit
counts, wall time, and the aggregate reduction percentage, so regressions can
be compared across commits.

## Graph Evidence and Path Confidence

Every edge carries a provenance label derived at read time from its existing
`confidence` and `confidence_tier`: `extracted`, `inferred`, or `ambiguous`.
Duplicate `(source, target, kind)` rows fold into one winner plus up to eight
bounded `also_seen` evidence entries. `atlas status` and `list_graph_stats`
report a `confidence_mix` with per-tier counts (`extracted` / `inferred` /
`ambiguous`).

`atlas trace --to` chooses the best-evidenced equal-length shortest route and
prints `Path confidence: <label> (weakest hop N: <relation>, score S)`, with
`routes_considered` and `routes_capped` in JSON output. When no path is found,
the hint suggests `--direction both`.

## JSON Output Contract

Many CLI commands support `--json`. Envelope shape:

```json
{
  "schema_version": "atlas_cli.v1",
  "command": "status",
  "data": { "...": "command-specific payload" }
}
```

Example commands:

```bash
atlas --json status
atlas --json detect-changes --base origin/main
atlas --json context "AuthService"
atlas --json install --platform claude
```

## Common Workflows

Fresh repo:

```bash
atlas init
atlas build
atlas status
```

Review branch:

```bash
atlas update --base origin/main
atlas detect-changes --base origin/main
atlas review-context --base origin/main
atlas explain-change --base origin/main
```

Search then inspect:

```bash
atlas query "router" --expand
atlas context "who calls handle_request"
atlas explain-query "handle_request"
```
