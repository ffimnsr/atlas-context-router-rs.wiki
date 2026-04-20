# Analysis and Refactoring

Atlas include deterministic analysis and syntax-aware refactor commands on top of graph.

## Analysis Commands

### Remove Impact

Command:

```bash
atlas analyze remove <SYMBOL> --max-depth 3 --max-nodes 200
```

Use when:

- considering symbol deletion
- need blast radius before touching code

Input should be fully-qualified symbol name.

### Dead Code

Command:

```bash
atlas analyze dead-code --subpath packages/atlas-cli --limit 100
```

Flags:

- `--allowlist <QN>...`
- `--subpath <PATH>`
- `--limit <N>`

Config influences result:

- `analysis.dead_code_certainty_threshold`
- `analysis.dynamic_usage_allowlist`
- `analysis.entrypoint_allowlist`
- `analysis.framework_conventions_file`

### Refactor Safety

Command:

```bash
atlas analyze safety src/lib.rs::fn::helper
```

Use when:

- deciding whether rename/remove/extract safe
- want score before auto-apply path

### Dependency Removal

Command:

```bash
atlas analyze dependency src/lib.rs::fn::helper
```

Use when:

- import or symbol might be removable
- need graph-backed confidence first

## Explain Change

Command:

```bash
atlas explain-change --base origin/main
```

Atlas compute deterministic summary from changed files plus advanced impact package.

Outputs include:

- `risk_level`
- changed symbol count
- change kinds:
  - `api_change`
  - `signature_change`
  - `internal_change`
- impacted file count
- impacted node count
- boundary violations:
  - `cross_module`
  - `cross_package`
- test impact:
  - affected test count
  - uncovered changed symbols

## Refactor Commands

Atlas refactor engine is deterministic, syntax-aware, graph-validated.

Supported operations:

- rename
- dead-code removal
- import cleanup

### Rename

```bash
atlas refactor rename --symbol src/lib.rs::fn::helper --to helper_renamed --dry-run
```

Flags:

- `--symbol <QN>`
- `--to <NEW_NAME>`
- `--dry-run`

Use dry-run first. Check patches before apply path.

### Remove Dead Symbol

```bash
atlas refactor remove-dead src/lib.rs::fn::unused_helper --dry-run
```

### Clean Imports

```bash
atlas refactor clean-imports src/lib.rs --dry-run
```

## Flows

Flow = named ordered path over graph nodes. Metadata, not runtime tracing.

Good examples:

- `http request -> handler -> service -> repository`
- `changed symbol -> callers -> affected tests`
- `review path for PR`

Commands:

```bash
atlas flows list
atlas flows create request-path --kind http --description "request to storage"
atlas flows add-member request-path src/main.rs::fn::handle --position 0 --role entry
atlas flows members request-path
atlas flows for-node src/main.rs::fn::handle
atlas flows remove-member request-path src/main.rs::fn::handle
atlas flows delete request-path
```

## Communities

Community = unordered cluster of related nodes/modules/files.

Good examples:

- SCC / cycle cluster
- package cluster
- architecture slice

Commands:

```bash
atlas communities list
atlas communities create auth --algorithm louvain --level 0
atlas communities add-node auth src/auth.rs::fn::login
atlas communities nodes auth
atlas communities for-node src/auth.rs::fn::login
atlas communities remove-node auth src/auth.rs::fn::login
atlas communities delete auth
```

## How Atlas Scores Impact

Advanced impact package use weighted traversal.

Important facts:

- changed nodes become seeds
- propagation decay per hop: `0.25`
- edge traversal weights:
  - `calls`: `3.0`
  - `implements`, `extends`: `2.5`
  - `imports`: `2.0`
  - `defines`, `contains`, `tests`, `tested_by`: `1.5`
  - `references`: `1.0`
- public API nodes get extra multiplier

Why useful:

- stronger dependency kinds rank higher
- impact summary stay deterministic
- review context can prioritize highest-signal neighbors

## Safety Rules

- Use dry-run first for refactor commands
- Rebuild or update graph before trusting stale refactor/analysis result
- Add allowlists for framework entrypoints Atlas cannot infer
- Prefer fully-qualified names when symbol names ambiguous

Related pages:

- [cli-reference](cli-reference)
- [context-engine](context-engine)
- [architecture-and-data-model](architecture-and-data-model)
