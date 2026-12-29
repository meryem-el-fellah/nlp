# Lab 11 — Tokenization for Large Language Models

Progressive implementation of text-to-ID tokenization pipelines on Edith Wharton's short story *The Verdict* (`data/the-verdict.txt`), contrasting hand-crafted regex word tokenizers with **GPT-2 Byte-Pair Encoding (`tiktoken`)** and illustrating sliding-window training pair construction.

## Contents

- [main.ipynb](main.ipynb) — Refactored notebook covering regex splitting, vocabulary indexing, special tokens, `tiktoken` comparison, and autoregressive windowing.
- [data/the-verdict.txt](data/the-verdict.txt) — Input literary corpus.

## Methodology & Pipeline

1. **Compiled Regex Splitting:** Uses a single compiled pattern (`TOKEN_PATTERN`) to split words, punctuation, and double-dashes (`--`), paired with `DETOKEN_PATTERN` to restore clean punctuation spacing during decoding.
2. **Corpus Indexing & Diagnostics:** Computes character count, total token count, unique vocabulary size, and top-frequency tokens with `collections.Counter`.
3. **Unified `RegexWordTokenizer`:** Encapsulates bidirectional `token_to_id` / `id_to_token` mappings with an optional `unk_token` fallback:
   - *Strict mode* (`unk_token=None`): Raises an explicit `KeyError` on out-of-vocabulary (OOV) tokens, demonstrating why closed word vocabularies break on unseen text.
   - *Special-token mode*: Extends the vocabulary with `<|endoftext|>` (document boundary marker) and `<|unk|>` (OOV fallback).
4. **GPT-2 Subword Tokenization (`tiktoken`):** Loads the `gpt2` BPE encoding, explicitly enables `<|endoftext|>` via `allowed_special={"<|endoftext|>"}`, inspects decoded subword pieces, verifies lossless round-trip decoding, and compares total tokens and compression (`chars/token`) against the word-level regex tokenizer.
5. **Autoregressive Windowing:** Generates `(input_window, next_token_target)` sequence pairs using a configurable `context_size` and `stride` as a bridge to LLM pretraining dataloaders.

## Analytical Discussion

| Tokenizer | OOV Strategy | Document Boundaries | Compression & Trade-off |
| :--- | :--- | :--- | :--- |
| Regex Word (Strict) | Fails with `KeyError` | Not supported | Exact corpus words, unusable on open-domain text |
| Regex Word + Special Tokens | Maps unseen words to `<|unk|>` | `<|endoftext|>` | Avoids crashes, but loses lexical information on OOVs |
| GPT-2 BPE (`tiktoken`) | Subword decomposition | `<|endoftext|>` (explicitly enabled) | Lossless round-trip; balances vocabulary size and sequence length |

## Setup and Execution

```bash
pip install tiktoken jupyter
cd lab11_llm_tokenization
jupyter notebook main.ipynb
```
