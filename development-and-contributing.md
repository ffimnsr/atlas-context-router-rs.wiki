# Development and Contributing

This page collect local dev commands, quality gates, repo workflow.

## Workspace Commands

Tasks from `tasks.yaml`:

```bash
cargo fmt --all
cargo fmt --all --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --workspace
```

Task aliases if using task runner from `tasks.yaml`:

- `format`
- `format-check`
- `lint`
- `test`

## Install and Run During Development

```bash
cargo run -p atlas-cli -- --help
cargo run -p atlas-cli -- init
cargo run -p atlas-cli -- build
```

## Suggested Local Validation

Before shipping code changes:

```bash
cargo fmt --all --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --workspace
```

Useful targeted checks:

```bash
cargo test -p atlas-cli
cargo test -p atlas-parser
cargo test -p atlas-store-sqlite
```

## Parser Test Fixtures

Fixture-based parser goldens exist under `packages/atlas-parser/tests/fixtures/`.

Languages covered there include:

- Rust
- Go
- Python
- JavaScript
- TypeScript
- JSON
- TOML

Goldens update path use env:

```bash
ATLAS_UPDATE_GOLDENS=1 cargo test -p atlas-parser
```

## Common Dev Workflows

### Fresh index

```bash
atlas init
atlas build
atlas status
```

### After code changes

```bash
atlas update
atlas detect-changes
atlas explain-change
```

### Review branch

```bash
atlas update --base origin/main
atlas review-context --base origin/main
atlas explain-change --base origin/main
```

### Work on search / context relevance

```bash
atlas query "router" --expand
atlas explain-query "router"
atlas context "who calls handle_request"
```

## Repo Expectations

- check `ISSUES.md` before starting
- tick matching item when complete
- keep diffs focused
- add/update tests for behavior changes
- prefer reuse over new helpers
- avoid unrelated refactors

## File and Ignore Behavior

Atlas collect git-tracked files through `git ls-files --cached --others --exclude-standard -z`.

Skipped by default:

- binary files
- symlinks
- files larger than `10 MiB`
- ignored directories like `.git`, `node_modules`, `target`, `.venv`
- paths matched by `.atlasignore`

Path identity rules:

- normalize separators to `/`
- normalize Unicode to NFC at shared `atlas-repo` boundary
- preserve Unix casing, lowercase Windows identities
- prefer filesystem-canonical absolute paths at CLI/watch boundaries so case-insensitive filesystems do not drift

Symlink and loop policy:

- tracked symlinks are skipped and never followed
- repo scan reads git index, not recursive filesystem walks
- submodule recursion dedupes canonical filesystem roots to guard symlink aliases and malformed loop topologies

`.atlasignore` supports gitignore-like subset:

- `*`
- `**`
- `?`
- trailing `/` for directory prefix

## Error Handling

Use one workspace rule:

- library crates expose typed errors or `atlas_core::Result<T>`
- CLI, MCP, install, and process-entry boundaries may use `anyhow::Result<T>`
- add context at boundaries; avoid leaking `anyhow::Error` through reusable library APIs
- prefer `thiserror` enums for domain/storage layers

## Useful Wiki Pages For Dev Work

- [architecture-and-data-model](architecture-and-data-model)
- [cli-reference](cli-reference)
- [mcp-reference](mcp-reference)
- [rules-and-decisions](rules-and-decisions)
