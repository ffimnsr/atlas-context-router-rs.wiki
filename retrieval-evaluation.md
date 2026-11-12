# Retrieval Evaluation (VQ1)

Deterministic evaluation and token-efficiency gates for the RAG adaptation
workstream (VikingMem + VikingRAG + TrieHI). The harness measures four families
and emits one JSON report; a committed baseline makes regressions visible.

## Why counts, not timings

CI gates compare **token counts and candidate counts**, never wall-clock
durations. Wall-clock numbers depend on the host, cache state, and scheduling,
which makes them useless as merge gates. Every VQ1 measurement is a count, a
ratio, or a round number derived from a fixed corpus, so the same report is
produced on any machine and in any order.

No embedding provider, network call, or LLM is used.

## Corpus

The fixture corpus lives in
`packages/atlas-search/tests/support/rag_corpus.rs` and is shared by the
integration test and both bench targets. It is rebuildable from scratch on every
run:

| Fixture | Rows |
| --- | --- |
| Code graph | 10 directories × 10 files, one symbol and one embedded chunk per file |
| Memories | 8 lexical memories + 3 auxiliary-only memories |
| Memoir | one graph, three concepts, one `related_to` relation |
| Overviews | three fixed `OverviewRecord`s with rich L1 sections |
| Experience edges | two fresh edges bound to a fixed commit and file hashes |

Auxiliary-only memories deliberately avoid the query tokens in every lexical
field, so only the memoir path can surface them. That is what makes the
auxiliary-lift measurement meaningful.

## Measurements

### 1. L0/L1/L2 token efficiency

Each overview record is rendered through `render_level` for `l0`, `l1`, and
`l2`. The JSON view is tokenized with `approx_tokens` (whitespace and common
code punctuation). The report stores absolute token counts and ratios against
the L2 baseline:

- `l0_ratio = l0_tokens / l2_tokens`
- `l1_ratio = l1_tokens / l2_tokens`
- `l2_ratio = 1.0`

### 2. DSQ candidate pruning

An in-memory vector store holds 100 embedded chunks. The same embedding query
runs once unscoped and once per scope predicate:

- recursive prefix (`subpath_prefix`)
- non-recursive parent directory (`exact_dir`)
- recursive prefix with excluded subtrees (`exclude_prefixes`)

`pruning_ratio = 1 - scoped_candidate_count / unscoped_candidate_count` is
reported per predicate.

### 3. Auxiliary recall lift

Ten labeled memory queries run through the two-path quota recall (VM3). Hits are
partitioned by `ranking.recall_path`:

- `primary_recall_at_k` uses only `primary` hits.
- `aux_recall_at_k` uses all hits (primary + auxiliary).
- `auxiliary_lift = aux_recall_at_k - primary_recall_at_k`.

### 4. Escalation round reduction

Two experience edges (VR4) are recorded for the auxiliary queries. The report
uses a documented two-round baseline for a fresh evidence gap:

- `rounds_without_experience = 2`
- `rounds_used = 1` when every shortcut query activates a fresh edge; otherwise
  `2`
- `escalation_round_reduction = rounds_without_experience - rounds_used`

The full escalation loop itself is exercised by the `atlas-review` context
tests. VQ1 measures the round reduction signal that experience edges provide.

## Acceptance thresholds

| Gate | Threshold |
| --- | --- |
| `l0_token_ratio` | `<= 0.10` (L0 at or below 10% of L2) |
| `dsq_reduction/recursive` | `>= 0.50` |
| `dsq_reduction/exact_dir` | `>= 0.50` |
| `dsq_reduction/exclusion` | `>= 0.50` |
| `auxiliary_lift` | `> 0.0` at `k = 10` |
| `escalation_rounds` | `<= 1` |

The current corpus measures roughly `0.083` L0/L2, `0.90` DSQ reduction per
predicate, `0.20` auxiliary lift, and one escalation round.

## Baseline and regression gate

The committed baseline is
`packages/atlas-search/benches/baselines/rag_eval_baseline.json`.

The bench compares the current report against that baseline and fails when a
metric worsens by more than **10%**:

- higher-is-better metrics (DSQ reduction, auxiliary lift) fail below
  `baseline * 0.90`
- lower-is-better metrics (token ratios, escalation rounds) fail above
  `baseline * 1.10`

Regenerate the baseline deliberately, never automatically:

```sh
RAG_EVAL_GATE=0 cargo bench -p atlas-search --bench rag_eval_bench
cp target/bench-ci/rag-eval.json \
   packages/atlas-search/benches/baselines/rag_eval_baseline.json
```

Review the diff before committing. Any baseline change must be explained in the
commit body.

## Running the evaluation

```sh
# Gate + JSON artifact
cargo bench -p atlas-search --bench rag_eval_bench

# Criterion timings plus the same JSON report
cargo bench -p atlas-search --bench retrieval_eval_bench

# Determinism and baseline-stability tests
cargo test --quiet -p atlas-search --test rag_eval_corpus

# Override the artifact path
RAG_EVAL_JSON_OUT=/tmp/rag-eval.json cargo bench -p atlas-search --bench rag_eval_bench
```

The artifact is written to `target/bench-ci/rag-eval.json` by default.

## CI

The `RAG Eval` job runs the gate bench and uploads the JSON artifact as
`rag-eval-<run id>`. The job is informational (`continue-on-error: true`): the
artifact is available for inspection, but the job does not block merge. Gate
failures are still visible in the job log.

## Release gate: RAG Adaptation Complete

`RAG Adaptation Complete` is the release gate for this adaptation. It is
satisfied when:

1. VM1–VM3 and VR1–VR4 checklists are complete.
2. Every VQ1 acceptance gate passes on the committed corpus.
3. The committed baseline comparison reports no regressions beyond 10%.
4. Two consecutive runs produce identical reports and identical baseline
   comparisons.
