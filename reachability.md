# Reachability

Atlas call resolution has two evidence classes:

- **Direct edges** come from parser-proven calls, imports, and same-file
  resolution. They are never filtered or rewritten by reachability logic.
- **Weak edges** come from `same_package` fallback resolution: Cargo/npm/go
  owner membership plus same-directory proximity. The owner is a package, not
  a compiler inclusion unit, so a weak candidate can live in an orphan file or
  a separate crate target.

This page covers weak-edge measurement, the Rust module reachability guard, and
the diagnostics that expose both.

## Weak-edge filtering in `cross_file_links`

`cross_file_links` groups references by file and returns `confidence_tier` and
`reachability` per linked file.

- Weak edges are defined as `confidence_tier = 'same_package'`.
- Weak edges are **excluded by default**.
- Every edge whose tier is not `same_package` is always kept.
- Set `include_weak: true` (MCP) to restore the previous weak-edge output.
- When a link mixes tiers or reachability values, the aggregated field is
  `null` instead of guessing.

`include_weak: false` is the default, so weak fallback evidence never appears
as strong coupling unless explicitly requested.

## Measurement

`atlas doctor --json` and MCP `doctor` include `reachability_measurement`:

| Field | Meaning |
| --- | --- |
| `total_same_package_edges` | All persisted `same_package` edges for the repo. |
| `sampled_edges` | Edges inspected, bounded by `sample_limit`. |
| `cross_crate_root_edges` | Sampled edges crossing distinct known Cargo root kinds. |
| `orphan_candidate_edges` | Sampled edges whose candidate file is not a known Cargo root kind. |
| `unknown_edges` | Sampled edges whose classification could not be determined. |
| `measurement_source` | Provenance marker (`edges.confidence_tier`). |
| `sample_limit` | Bound applied to the persisted edge table. |

File paths are classified for measurement only, using standard Cargo layout
names: `lib`, `main`, `example`, `test`, `bench`, or `other`.

The fixture at
`packages/atlas-engine/tests/testdata/reachability_repo` reproduces a wrong
`same_package` edge from `src/bin/tool.rs` to an undeclared `src/orphan.rs`.
Run `cargo run --release -p atlas-engine --bench reachability_bench` to emit the
measurement as JSON.

## Rust module reachability guard

The guard reconstructs crate-root module trees from persisted module facts. It
is keyed by `(language, owner_id)` and queries only weak `same_package` fallback
candidates, after receiver-hint filtering.

Module facts stored in `Node.extra_json`:

| Fact | Meaning |
| --- | --- |
| `inline` | `true` for `mod foo { ... }`. |
| `module_file` | Repo-relative file for external `mod foo;` (`foo.rs`, with `foo/mod.rs` fallback). |
| `has_cfg` | True when the module carries `#[cfg(...)]`. |
| `has_path_attr` / `path_attr_value` | True when `#[path = "..."]` is present. |

File-level uncertainty is stored as `has_include_macro` and
`has_macro_generated_modules`.

### Decision semantics

`ReachabilityStatus` values are `verified`, `unreachable`, `unknown`, and
`not_applicable`.

- `Reachable` means the candidate is inside the caller's crate-root module
  closure, or it is a library target reachable from a non-library target.
- `Unreachable` means the candidate is outside the caller's crate-root module
  closure and is not the package library target.
- `Unknown { reason }` means the index cannot decide without guessing.
- `NotApplicable` means the language or provider does not apply.

### Completeness

An index is incomplete when any module lacks facts, has `#[cfg(...)]`, has
`#[path = "..."]`, resolves outside the owner, resolves to a missing file, or
the file depends on `include!` or macro-generated module declarations.

Rules:

- Incomplete indexes always return `Unknown`, never `Unreachable`.
- Owners with no changed files are skipped during incremental update.
- `reachability.budget_ms` exhaustion marks remaining indexes `Unknown` with
  `budget_exhausted`.
- `reachability.max_owners_per_run` marks remaining owners `Unknown` with
  `owner_limit`.
- Only Rust is supported. Other languages remain `not_applicable` or `unknown`.

### Accepted and rejected edges

- Accepted `same_package` edges persist
  `extra_json.reachability = verified | unknown | not_applicable`.
- Rejected edges reset `target_qn` to the original callee name, clear
  `confidence_tier`, and persist `extra_json.unresolved = true`.
- `db_check` validates persisted `extra_json.reachability` values only; it does
  not report in-memory index statistics.

## Configuration

```toml
[reachability]
enabled = true
budget_ms = 250
max_owners_per_run = 64
```

Both numeric values must be `>= 1`. Invalid values fail config load with
config-key-named errors.

## Diagnostics

`atlas build --json`, `atlas update --json`, `atlas doctor --json`, and MCP
`doctor` emit a `reachability` summary:

| Field | Meaning |
| --- | --- |
| `enabled` | Whether the guard ran. |
| `owners_indexed` | Owners indexed in this run. |
| `owners_skipped` | Owners skipped by budget or owner limit. |
| `unknown_reasons` | Counts keyed by reason label. |
| `unresolved_mods` | Unresolved module declarations across indexed owners. |
| `weak_edges_accepted` | Weak edges retained with verified/unknown provenance. |
| `weak_edges_rejected` | Weak edges rejected as unreachable. |
| `budget_exhausted` | True when `budget_ms` was exceeded. |

## Scope

This patch does not add Go, JavaScript, TypeScript, Python, Java, Kotlin, C#,
C, C++, PHP, Ruby, or Bash providers. It does not ingest compiler databases,
tsconfig entrypoint graphs, or project includes, does not infer reachability
from directory scans, and does not add a new edge column or database.
