# Setup and Installation

This page cover install paths, generated files, hooks, config, editor/agent integration.

## Install Atlas

Build and install from workspace:

```bash
cargo install --path packages/atlas-cli
```

Run without install during development:

```bash
cargo run -p atlas-cli -- --help
```

## First-Time Repo Setup

Inside git repo:

```bash
atlas init
atlas build
atlas status
```

`atlas init` create `.atlas/`, initialize DB, write default config when missing.

Main paths:

- Work dir: `.atlas/`
- Database: `.atlas/worldtree.db`
- Config: `.atlas/config.toml`

Override defaults:

```bash
atlas --repo /path/to/repo --db /tmp/atlas.db status
```

## Install MCP Into Coding Tools

Install all auto-detected targets:

```bash
atlas install
```

Install one target:

```bash
atlas install --platform copilot
atlas install --platform claude
atlas install --platform codex
```

Preview only:

```bash
atlas install --dry-run
```

Skip extra mutations:

```bash
atlas install --no-hooks
atlas install --no-instructions
atlas install --dry-run --platform codex --no-hooks
```

## What `atlas install` Writes

### GitHub Copilot

Path: `.vscode/mcp.json`

Server entry:

```json
{
  "servers": {
    "atlas": {
      "type": "stdio",
      "command": "atlas",
      "args": ["serve"]
    }
  }
}
```

### Claude Code

Path: `.mcp.json`

Server entry:

```json
{
  "mcpServers": {
    "atlas": {
      "type": "stdio",
      "command": "atlas",
      "args": ["serve"]
    }
  }
}
```

### Codex CLI

Path: `.codex/config.toml`

Section appended:

```toml
[mcp_servers.atlas]
command = "atlas"
args = ["serve"]
type = "stdio"
```

Behavior:

- Existing Atlas entry stay untouched
- Missing tool-specific config file/directories get created
- `--dry-run` print planned writes only

## Git Hooks

`atlas install` install these hooks when `.git/` exists:

- `pre-commit`
- `post-checkout`
- `post-merge`
- `post-rewrite`

Purpose: keep graph fresh around commit / checkout / merge flow.

Behavior:

- `pre-commit`: runs `atlas update`, then `atlas detect-changes`
- other hooks: runs `atlas update`, then compact change detection path
- hooks append marker instead of replacing unrelated existing content
- install is idempotent

## Instruction Injection

`atlas install` also inject graph-first agent guidance into platform-relevant files:

- `AGENTS.md` for Copilot and Codex
- `CLAUDE.md` for Claude Code

Behavior:

- append Atlas section when file exists
- create file when missing
- skip if Atlas marker already present
- disable with `--no-instructions`

## Config File

Default file: `.atlas/config.toml`

Key sections:

```toml
[build]
parse_batch_size = 64

[search]
hybrid_enabled = false
top_k_fts = 60
top_k_vector = 60
rrf_k = 60

[analysis]
dead_code_certainty_threshold = "low"
refactor_safety_threshold = 0.5
impact_max_depth = 5
impact_max_nodes = 200
dynamic_usage_allowlist = []
entrypoint_allowlist = []
framework_conventions_file = nil

[context]
max_context_nodes = 100
max_context_depth = 2
```

Notes:

- `build.parse_batch_size` clamped to `1..=4096`
- hybrid search still fall back to FTS if embedding backend missing
- dry-run refactors ignore safety threshold; auto-apply path should respect it
- `dynamic_usage_allowlist` useful for framework entrypoints parser cannot infer

## Environment Variables

### Search / Embeddings

- `ATLAS_EMBED_URL`: embedding backend base URL; required for hybrid search
- `ATLAS_EMBED_MODEL`: embedding model name; default `nomic-embed-text`

Backends supported by URL shape:

- Ollama style: non-`/v1` base, sends `POST /api/embed`
- OpenAI-compatible style: base URL containing `/v1`, sends `POST /v1/embeddings`

### MCP Output

- `ATLAS_MCP_OUTPUT_FORMAT`: default MCP output format when tool args omit `output_format`
- Valid values: `json`, `toon`

## Shell Completion

Generate completion script:

```bash
atlas completions bash
atlas completions zsh
atlas completions fish
atlas completions powershell
```

Examples:

```bash
atlas completions bash > ~/.local/share/bash-completion/completions/atlas
mkdir -p ~/.zfunc
atlas completions zsh > ~/.zfunc/_atlas
```

## Troubleshooting

Graph setup check:

```bash
atlas doctor
atlas db-check
```

MCP server manual run:

```bash
atlas serve
```

If search use `--hybrid` but embeddings missing, Atlas fall back to FTS-only path.

Next pages:

- [cli-reference](cli-reference)
- [mcp-reference](mcp-reference)
