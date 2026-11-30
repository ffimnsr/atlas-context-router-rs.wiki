# Atlas Wiki

Atlas build local code graph for repo, persist graph in SQLite, answer graph-aware questions from CLI and MCP.

Use this wiki as split reference. Start here, then jump by task:

- New user: [setup-and-installation](setup-and-installation)
- Need command syntax: [cli-reference](cli-reference)
- Need AI / editor integration: [mcp-reference](mcp-reference)
- Need symbol/file/change context: [context-engine](context-engine)
- Need impact, dead code, rename, cleanup: [analysis-and-refactoring](analysis-and-refactoring)
- Need offloaded or extra language support: [external-languages](external-languages)
- Need backup rotation and restore: [backups-and-restore](backups-and-restore)
- Need architecture / schema / crates: [architecture-and-data-model](architecture-and-data-model)
- Need design constraints and repo rules: [rules-and-decisions](rules-and-decisions)
- Need contributor workflow: [development-and-contributing](development-and-contributing)

## What Atlas Does

Core chain:

1. scan tracked repo files
2. parse supported languages into nodes and edges
3. persist graph in `.atlas/worldtree.db`
4. update incrementally from git changes
5. search / traverse graph
6. build review context for humans and agents

Supported languages in current build:

- Rust
- Go
- Python
- JavaScript
- TypeScript
- JSON
- TOML
- HTML
- CSS
- C
- Markdown

PHP, C++, C#, Java, Scala, Ruby, and Bash run through runtime extractor
profiles: [external-languages](external-languages).

## Fast Start

Install from source:

```bash
cargo install --path packages/atlas-cli
```

Inside git repo:

```bash
atlas init
atlas build
atlas status
atlas query "AuthService"
```

Review recent work against base:

```bash
atlas update --base origin/main
atlas detect-changes --base origin/main
atlas impact --base origin/main
atlas review-context --base origin/main
atlas explain-change --base origin/main
```

Run MCP server:

```bash
atlas serve
```

## Atlas Writes

- `.atlas/config.toml`
- `.atlas/worldtree.db`
- `AGENTS.md` managed instruction block
- `.agents/skills/atlas/SKILL.md` discovery skill stub
- `.atlas/hooks/atlas-hook` generic hook runner
- `.git/hooks/*` for installed git hooks

Atlas never writes `.mcp.json`, `.vscode/mcp.json`, `.codex/config.toml`,
`.claude/settings.json`, or other per-tool files. Register the MCP server
yourself: [setup-and-installation](setup-and-installation).

## Quick Navigation By Goal

### Build graph

- `atlas init`
- `atlas build`
- `atlas update`
- `atlas status`

See: [cli-reference](cli-reference)

### Search graph

- `atlas query`
- `atlas explain-query`
- `atlas context`

See: [cli-reference](cli-reference), [context-engine](context-engine)

### Review changes

- `atlas detect-changes`
- `atlas impact`
- `atlas review-context`
- `atlas explain-change`
- MCP: `get_minimal_context`, `get_review_context`, `explain_change`

See: [context-engine](context-engine), [mcp-reference](mcp-reference)

### AI tool setup

- `atlas install`
- `atlas serve`

See: [setup-and-installation](setup-and-installation), [mcp-reference](mcp-reference)

### Deterministic analysis / refactor

- `atlas analyze ...`
- `atlas refactor ...`
- `atlas flows ...`
- `atlas communities ...`

See: [analysis-and-refactoring](analysis-and-refactoring)

## Key Defaults

- Repo root auto-detect from Git top-level discovered from cwd unless `--repo` passed; fallback to cwd outside Git
- DB path default: `<repo>/.atlas/worldtree.db`
- Config path default: `<repo>/.atlas/config.toml`
- Global machine-readable mode: `--json`
- MCP context-heavy tools default to `toon` output
- CLI schema envelope: `schema_version = "atlas_cli.v1"`

## Package Map

- `packages/atlas-cli`: user-facing CLI, install flow, command dispatch
- `packages/atlas-engine`: build/update pipeline, config, language policy
- `packages/atlas-repo`: repo root, diff, file collection, ignore rules, package ownership
- `packages/atlas-parser`: parser registry, per-language parsers, tree cache
- `packages/atlas-store-sqlite`: SQLite schema, migrations, graph store
- `packages/atlas-search`: FTS and optional hybrid search
- `packages/atlas-review`: review bundle assembly, context engine, query parser
- `packages/atlas-impact`: weighted impact scoring and risk analysis
- `packages/atlas-mcp`: stdio MCP server and tool dispatch
- `packages/atlas-refactor`: deterministic syntax-aware refactors
- `packages/atlas-reasoning`: evidence-backed structural reasoning
- `packages/atlas-core`: shared model, enums, result types

See full details: [architecture-and-data-model](architecture-and-data-model)
