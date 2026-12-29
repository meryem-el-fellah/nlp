# Lab 12 — Byte-Pair Encoding (BPE) From Scratch

Object-oriented implementation of the **Byte-Pair Encoding** subword learning algorithm on a weighted frequency corpus (`{"low": 5, "lower": 2, "newest": 6, "widest": 3}`) with deterministic lexicographic tie-breaking, multiple stopping criteria, and unseen-word segmentation.

## Contents

- [main.ipynb](main.ipynb) — Refactored notebook featuring `BytePairTrainer` and the `MergeStep` dataclass.
- [docs/TD-BPE.pdf](docs/TD-BPE.pdf) — Reference exercise sheet.

## Algorithm & Implementation

The `BytePairTrainer` class models each stage cleanly:

1. **Initialization:** Each word is represented as a tuple of character symbols terminated by the end-of-word marker `</w>` (e.g., `("l", "o", "w", "</w>")`), preventing cross-boundary merges between word-final and word-internal substrings.
2. **Weighted Pair Counting:** `pair_counts()` accumulates adjacent symbol pairs using `collections.Counter` and `zip(symbols, symbols[1:])`, weighting each pair by its host word's corpus frequency.
3. **Selection & Tie-Breaking:** `pick_best_pair()` selects the highest-frequency pair; when multiple pairs tie, it breaks ties deterministically in lexicographic order.
4. **Non-Overlapping Merge:** `apply_merge()` replaces consecutive `(left, right)` occurrences with `left + right` left-to-right, skipping merged positions to avoid overlap, and logs each step as a frozen `MergeStep` record.
5. **Stopping Criteria:** `fit()` supports stopping by:
   - Fixed number of merges (`num_merges`),
   - Target vocabulary size (`target_vocab_size`, using `k = V - |base_vocab|`), or
   - Minimum pair frequency (`min_freq`).
6. **Inference on Unseen Words:** `encode_word()` replays the learned merge rules in training order to segment unseen words such as `"lowest"`, `"newer"`, `"widely"`, and `"slowest"`.

## Key Theoretical Observations

- **Why recompute pair counts after every merge?** Each merge alters adjacent token boundaries—eliminating old pairs, introducing new pairs containing the merged token, and shifting neighbor counts. Skipping recomputation would apply stale or suboptimal merges.
- **Equivalence of `k` and `V`:** Each merge introduces exactly one new symbol, so `target_vocab_size = base_vocab_size + num_merges`. Controlling `V` directly fixes the size of downstream embedding tables.

## Setup and Execution

```bash
pip install pandas jupyter
cd lab12_byte_pair_encoding
jupyter notebook main.ipynb
```
