# Lab 13 — Word Vectors & Semantic Analogies

Exploration of dense static word embeddings using spaCy's `en_core_web_lg` model, covering vector inspection, document mean-pooling verification, pairwise semantic similarity, and linear analogy arithmetic.

## Contents

- [main.ipynb](main.ipynb) — Cleaned and refactored English notebook (removes the broken cell from the original draft and replaces `scipy.spatial.distance.cosine` with pure NumPy).

## Methodology

1. **Model & Vector-Table Inspection:** Loads `en_core_web_lg` and prints model metadata, embedding dimensionality (`nlp.vocab.vectors_length`), vocabulary size, vector count, and matrix shape.
2. **Token & Document Vectors:**
   - Summarizes token vectors (`brave`, `lion`) via shape, L2 norm, and leading components.
   - Verifies numerically that spaCy's `doc.vector` equals the arithmetic mean of its constituent token vectors (`max |doc.vector - mean(token.vector)|`).
3. **Pairwise Similarity Matrix:** Builds a formatted `pandas.DataFrame` matrix comparing all token pairs in `"lion banana pet doctor hospital"` using spaCy's cosine-based `.similarity()`.
4. **Vector Arithmetic & Analogy Solver:** Implements a zero-norm-guarded `cosine_similarity()` and generalized `rank_analogy(positive, negative, candidates)` helper in pure NumPy, evaluated on:
   - `king - man + woman` → candidates: `cat`, `apple`, `queen`, `castle`, `princess`, `orange`
   - `paris - france + italy` → candidates: `rome`, `berlin`, `madrid`, `london`, `pasta`

## Academic Notes & Limitations

- **Distributional semantics:** Words appearing in similar contexts occupy nearby regions in vector space, enabling semantic similarity and approximate linear analogies.
- **Static embedding limitations:** Each word type maps to a single vector regardless of context (polysemy is collapsed), and rare/out-of-vocabulary tokens fall back to zero vectors—handled explicitly by the norm guard in `cosine_similarity()`.
- **Document averaging:** Simple mean pooling treats all tokens equally and ignores word order and syntax.

## Setup and Execution

```bash
pip install spacy numpy pandas jupyter
python -m spacy download en_core_web_lg
cd lab13_word_vectors
jupyter notebook main.ipynb
```
