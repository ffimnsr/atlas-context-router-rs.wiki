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

Atlas does not write per-tool MCP or hook configuration. Install the generic
integration, then register the `atlas serve` stdio server in your coding tool.

```bash
atlas install
atlas build
```

`atlas install` writes only:

- the managed `AGENTS.md` instruction block
- the `.agents/skills/atlas/SKILL.md` discovery skill stub
- git hooks (when `.git/` exists)
- the generic `.atlas/hooks/atlas-hook` runner

Preview only:

```bash
atlas install --dry-run
```

Skip surfaces:

```bash
atlas install --no-hooks
atlas install --no-instructions
atlas install --mode hook
atlas install --mode cli
```

## Register the MCP Server

Any MCP-capable coding tool can launch Atlas as a stdio server:

```text
command: atlas
args:    ["serve"]                                  # global
args:    ["--repo", "/abs/path/to/repo", "serve"]   # pin a repository
```

Most clients accept a JSON entry like:

```json
{
  "mcpServers": {
    "atlas": { "type": "stdio", "command": "atlas", "args": ["serve"] }
  }
}
```

Consult your tool's MCP documentation for the exact config file location and
top-level key. Atlas never creates `.mcp.json`, `.vscode/mcp.json`,
`.codex/config.toml`, `.claude/settings.json`, `CLAUDE.md`, or any other
per-tool file.

On Linux, `atlas serve` brokers stdio clients onto one backend daemon per
canonical repo root plus DB path. Same repo plus same DB reuses one daemon.
Same repo plus different DB starts separate daemon.

## What `atlas install` Writes

- `AGENTS.md` — managed Atlas instruction block
- `.agents/skills/atlas/SKILL.md` — discovery skill stub pointing at `atlas skills get core`
- `.atlas/hooks/atlas-hook` — generic hook runner
- `.git/hooks/{pre-commit,post-commit,post-checkout,post-merge,post-rewrite}`

### Generic hook runner

If your coding tool supports command hooks, wire
`.atlas/hooks/atlas-hook <frontend> <event>` into that tool's hook
configuration. Atlas does not write the tool-specific hook file.

## Git Hooks

`atlas install` installs these hooks when `.git/` exists:

- `pre-commit`
- `post-commit`
- `post-checkout`
- `post-merge`
- `post-rewrite`

Purpose: keep graph fresh around commit / checkout / merge flow.

Behavior:

- `pre-commit`: runs `atlas update`, then `atlas detect-changes`
- other hooks: runs `atlas update`, then compact change detection path
- hooks store `# atlas-hook version: 1` marker inside managed block
- existing non-Atlas `.git/hooks/*` files are left untouched unless `atlas install --force`
- install is idempotent

## Instruction Injection

`atlas install` injects graph-first agent guidance into the generic `AGENTS.md`
file, which many coding tools read natively. The managed block is deliberately a
stable pointer: detailed guidance ships inside the binary and is served by
`atlas skills get core`, with per-topic references behind `--ref` and the full
set behind `--full`. Release updates therefore do not rewrite `AGENTS.md`.

Behavior:

- append Atlas section when file exists
- create file when missing
- skip if Atlas marker already present
- disable with `--no-instructions`
- `--instructions-mode replace-file` overwrites the whole file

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

## Embedding Backend

Embedding configuration lives in `.atlas/config.toml`; there are no embedding
environment variables.

```toml
[search]
hybrid_enabled = true

[search.embedding]
url = "http://localhost:11434"
model = "all-minilm"   # default; override with any backend-supported model
```

- `all-minilm` (all-MiniLM-L6-v2) is the default: ~23M parameters, 384
  dimensions, and fast on CPU-only hosts.
- Override `model` when the backend exposes a different embedding model.
- When `[search.embedding] url` is set, `atlas build` and `atlas update` generate
  embeddings for pending chunks automatically after the graph write. Incremental
  updates keep existing vectors when chunk text is unchanged.
- `retrieval_chunks.embedding` (little-endian `f32` BLOB) is the source of
  truth. A statically linked `sqlite-vec` `vec0` index accelerates KNN queries;
  scoped queries resolve their exact chunk ids in SQL and pass them as a
  `rowid IN (...)` filter, so subpath, directory, kind, language, and
  multi-repo scopes stay on the index. Any index error falls back to the exact
  Rust BLOB-scan path. The index is rebuilt lazily from the BLOB column if it
  drifts.
- Run `atlas embed` to backfill manually or after a full rebuild wiped vectors.
  Ollama-style backends auto-download a missing model first (for example
  `all-minilm`); OpenAI-compatible backends require the model to be provisioned
  already.
- Set `[search] hybrid_enabled = true` to enable hybrid retrieval by default;
  explicit `atlas query --hybrid` and MCP `query_graph` `hybrid: true` still work.

Backends supported by URL shape:

- Ollama style: non-`/v1` base, sends `POST /api/embed`
- OpenAI-compatible style: base URL containing `/v1`, sends `POST /v1/embeddings`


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

Linux runtime flow:

1. stdio client starts `atlas serve`
2. broker derives canonical repo root plus DB identity
3. broker checks `.atlas/mcp/<instance-id>/mcp.instance.json` and `mcp.sock`
4. broker attaches to healthy daemon or clears stale state then starts hidden `atlas serve-daemon`
5. broker relays stdio JSON-RPC to daemon socket

Repo-local coordination artifacts:

- `.atlas/mcp/<instance-id>/mcp.instance.lock`
- `.atlas/mcp/<instance-id>/mcp.instance.json`
- `.atlas/mcp/<instance-id>/mcp.sock`

If daemon pid or socket goes stale, next `atlas serve` attempt cleans runtime state and respawns backend automatically.

If search use `--hybrid` but embeddings missing, Atlas fall back to FTS-only path.

Next pages:

- [cli-reference](cli-reference)
- [mcp-reference](mcp-reference)
