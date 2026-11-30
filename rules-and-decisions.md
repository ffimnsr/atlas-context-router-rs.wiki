# Rules and Decisions

This page collect repo rules, product constraints, and design decisions that shape Atlas.

## Core Product Rules

Prefer:

- clarity
- correctness
- maintainability
- smallest safe change
- reuse before new abstraction

Do not let optional features delay Atlas core chain:

1. repo scan
2. parse
3. persist graph
4. update incrementally
5. search / traverse
6. build review context

## Upgrade Policy

When planned upgrade happen:

- prefer removing deprecated paths
- do not keep backward compatibility unless task explicitly require it
- choose clean correct implementation over legacy branches

## Compatibility Decisions

Preserve:

- qualified-name semantics
- incremental build/update flow
- SQLite-first persistence
- changed-file seeded impact radius
- CLI-first usefulness

Redesign allowed when better:

- split monolith into focused crates
- narrow public APIs
- use repo-relative paths where practical

## Release Scope Decisions

Included in release path:

- repo root detection
- tracked-file collection
- git diff change detection
- parser abstraction
- first language handlers
- SQLite graph store
- batch file graph replacement
- recursive impact traversal
- review context assembly
- FTS5 keyword search
- CLI
- MCP server

Late-stage / optional:

- visualization/export
- multi-repo registry
- auto-watch mode
- evaluation harness
- cloud providers
- static site export

## Search and Context Decisions

- graph-first exploration beat blind grep for supported code facts
- context engine stay bounded and deterministic
- query parser stay shallow and regex/heuristic based, not LLM-based
- ambiguity metadata should survive to caller
- file tools remain fallback when graph missing needed fact

## Storage and Integration Decisions

- SQLite first
- git CLI wrapper instead of `libgit2` in v1 path
- MCP over stdio
- TOON only for LLM-facing MCP output, not core storage or transport

## Canonical Path Identity

Atlas treats repo-relative paths as canonical identity for persisted graph
rows, content source IDs, chunk seeds, and session file references.

Shared path normalization lives in `atlas-repo`: separators become `/`, Unicode
folds to NFC, Windows identities fold case, and CLI/watch boundary absolute
paths prefer filesystem-canonical spelling so case-insensitive filesystems do
not drift. Repo scan skips symlinks and dedupes canonical submodule roots to
guard loop topologies.

Audit coverage:

- graph store persistence and lookup keys go through canonical `files.path` /
  `nodes.file_path` identity before reuse or persistence
- file-hash reuse in full and incremental build paths uses the same canonical
  graph file keys
- content `source_id` and `chunk_id` seeds require canonical repo-path identity
  for file-backed artifacts
- session payload normalization and resume snapshot file references
  canonicalize repo-file paths before persistence
- MCP explicit `files` inputs canonicalize repo-relative paths before
  change-source resolution
- future sidecar/cache/index keys, including parser tree-cache entries, must
  reuse the same canonical repo-path spelling

If `atlas doctor` or `atlas db-check` reports `noncanonical_path_rows`, rebuild
from clean canonical inputs instead of trying to rewrite stale rows in place:

```bash
atlas purge-noncanonical
atlas build
```

`atlas purge-noncanonical` removes repo-local `context.db` and `session.db`
state, keeps `worldtree.db`, and leaves rebuild plus session bootstrap explicit.

## Security and Safety Rules

- validate untrusted inputs
- never hardcode secrets
- prefer least privilege
- avoid logging sensitive values
- enforce timeouts/cancellation for network and I/O
- use trusted crypto only
- secure defaults, fail closed for auth-style checks

Gateway handles:

- security headers
- body size limit
- IP rate limit
- route rate limit

## Rust Rules

- idiomatic Rust
- `rustfmt`
- narrow public APIs, prefer `pub(crate)` when possible
- use `Result` and `?`
- add context to errors
- avoid global mutable state
- favor composition and traits over hierarchy
- async I/O should consider cancellation/timeouts
- add unit/integration tests for behavior
- run clippy

## Change Hygiene

- document non-obvious choices near code
- keep diffs focused
- update tests for new behavior
- confirm local build/test success when practical
- do not mix unrelated refactors

## Contributor Process Rules

Before work:

1. check `ISSUES.md` for matching item
2. reuse existing helper/package if possible
3. choose smallest safe change

After work:

1. update matching `ISSUES.md` checklist item
2. run relevant validation
3. keep final diff focused

## Commit Policy

Subject:

- conventional commit style

Body:

- bullet lines start lowercase

Footer:

- include sign-off line

Required sign-off:

```text
Signed-off-by: Edward Fitz Abucay <29743013+ffimnsr@users.noreply.github.com>
```

## Agent Workflow Rule

Graph-first instruction:

- use Atlas MCP tools before file-search/grep when graph can answer question
- use file scanning only as fallback

Why:

- fewer tokens
- faster exploration
- caller/callee/test signals available

Related pages:

- [mcp-reference](mcp-reference)
- [architecture-and-data-model](architecture-and-data-model)
- [development-and-contributing](development-and-contributing)
