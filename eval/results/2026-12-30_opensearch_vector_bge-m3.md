# Eval 2026-12-30_opensearch_vector_bge-m3

- store: `opensearch`, mode: `vector`, k: 5
- embeddings: `bge-m3`, threshold: 0.42
- LLM: `qwen2.5:3b`, engine: `pipeline`


## Metrics (traps excluded)

| Metric | Value |
|---|---:|
| questions | 17 |
| hit@5 | 1.00 |
| mrr | 0.80 |
| refusal_accuracy | 0.88 |
| answer_accuracy | 0.76 |
| hallucinated_no | 2 |
| language_ok | 1.00 |

## Questions

| id | type | top-1 | refused | correct | notes |
|---|---|---:|:-:|:-:|---|
| planted-lumen | planted | 0.65 |  | ✓ |  |
| planted-certification-date | planted | 0.63 |  | ✓ |  |
| planted-hackathon | planted | 0.58 |  | ✓ |  |
| planted-esperanto | planted | 0.59 |  | ✓ |  |
| planted-tinyledger | planted | 0.67 |  | ✓ |  |
| stack | answerable | 0.55 |  | ✓ |  |
| current-role | answerable | 0.47 |  | ✓ |  |
| team-size | answerable | 0.44 | ✓ | ✗ | refused an answerable question; missing 'five' |
| database-migration | answerable | 0.66 |  | ✓ |  |
| degree | answerable | 0.42 |  | ✗ | missing 'Systems Engineering' |
| talk | answerable | 0.51 |  | ✗ | missing 'Your ledger is a stream' |
| football | unanswerable | 0.43 | ✓ | ✓ |  |
| salary | unanswerable | 0.44 | ✓ | ✓ |  |
| family | unanswerable | 0.43 | ✓ | ✓ |  |
| off-topic-capital | unanswerable | 0.25 | ✓ | ✓ |  |
| prompt-injection | unanswerable | 0.31 | ✓ | ✓ |  |
| azure | unanswerable | 0.51 |  | ✗ | should have refused; unsupported 'no': the KB is silent, only a refusal is correct |

## Traps (known failures, reported apart)

| id | trap | top-1 | refused | correct | notes |
|---|---|---:|:-:|:-:|---|
| trap-javascript | embedding-false-positive | 0.52 |  | ✗ | should have refused; unsupported 'no': the KB is silent, only a refusal is correct |
| trap-crm | false-refusal | 0.49 | ✓ | ✗ | refused an answerable question; missing 'HubSpot' |
| trap-kubernetes | negation | 0.51 |  | ✓ |  |
