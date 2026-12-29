# Lab 09 — Rule-Based Matching with spaCy (`Matcher` & `PhraseMatcher`)

Rule-based pattern extraction using spaCy's token-level `Matcher` and exact/case-insensitive `PhraseMatcher` on `en_core_web_sm`.

## Contents

- [main.ipynb](main.ipynb) — Token pattern matching rules (`SOLARPOWER`) and multi-word terminology extraction (`ECONOMICS`).

## Topics Covered

1. **Token-Level `Matcher`:**
   - Defines flexible token patterns with `LOWER`, `IS_PUNCT`, and quantifier operators (`"OP": "*"`) to capture surface variants such as `solarpower`, `solar Power`, `solar-power`, and `solar---power`.
   - Inspects matched rule IDs, token spans `[start:end]`, and matched text.
   - Updates rules cleanly with `matcher.remove()` before registering revised patterns.
2. **Phrase-Level `PhraseMatcher`:**
   - Matches curated domain phrases (`voodoo economics`, `supply-side economics`, `trickle-down economics`, `free-market economics`) efficiently using `PhraseMatcher(nlp.vocab, attr="LOWER")`.

## Setup and Execution

```bash
pip install spacy jupyter
python -m spacy download en_core_web_sm
cd lab09_spacy_matchers
jupyter notebook main.ipynb
```
