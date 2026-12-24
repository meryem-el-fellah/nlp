# Tokenization and Sentence Boundary Disambiguation (spaCy and NLTK)

Comparative study of lexical tokenization and Sentence Boundary Disambiguation (SBD) using spaCy and NLTK, covering the `Doc`/`Token`/`Span` object model, orthographic edge cases, Arabic tokenization, dependency-driven vs. Punkt segmentation, and custom spaCy pipeline components.

## Contents

- [main.ipynb](main.ipynb) — Consolidated notebook covering both tokenization and sentence segmentation.
- [word_tokenizing/main.ipynb](word_tokenizing/main.ipynb) — Word/sub-word tokenization, lexical attributes (`shape_`, `is_alpha`, `is_stop`), `Span` views, contraction splitting, and Arabic baseline comparison (`spacy.blank("ar")` vs. NLTK `WhitespaceTokenizer`).
- [sentence_splitting/main.ipynb](sentence_splitting/main.ipynb) — Sentence segmentation via `doc.sents`, `is_sent_start`, ambiguity around abbreviations/decimals, NLTK Punkt (`sent_tokenize`), and custom boundary rules.

## Key Concepts

- **spaCy Object Model:** Immutable `Doc` containers backed by C-level token structs; lightweight `Token` and zero-copy `Span` (`doc[start:end]`) views.
- **Orthographic Edge Cases:** Contractions (`"We're"` -> `["We", "'re"]`), multi-period abbreviations (`"L.A."`, `"U.S."`), emails/URLs preserved intact, and currency separation (`"$10.30"` -> `["$", "10.30"]`).
- **Custom SBD Component:** Injecting a `@Language.component` before `"parser"` to enforce domain-specific boundaries (such as splitting on semicolons):

```python
from spacy.language import Language

@Language.component("semicolon_sentence_boundary")
def semicolon_sentence_boundary(doc):
    for token in doc[:-1]:
        if token.text == ";":
            doc[token.i + 1].is_sent_start = True
    return doc

nlp.add_pipe("semicolon_sentence_boundary", before="parser")
```

## Comparative Outputs

### Tokenization

| Sample | `str.split()` | NLTK `word_tokenize()` | spaCy `nlp()` |
| :--- | :--- | :--- | :--- |
| `"Hello Mr.Smith!"` | `["Hello", "Mr.Smith!"]` | `["Hello", "Mr.Smith", "!"]` | `["Hello", "Mr.Smith", "!"]` |
| `"You shouldn't pay $10.30."` | `["You", "shouldn't", "pay", "$10.30."]` | `["You", "should", "n't", "pay", "$", "10.30", "."]` | `["You", "should", "n't", "pay", "$", "10.30", "."]` |
| `"We're moving to L.A."` | `["We're", "moving", "to", "L.A."]` | `["We", "'re", "moving", "to", "L.A."]` | `["We", "'re", "moving", "to", "L.A."]` |
| `"A 5km NYC cab ride cost 10.30$"` | `["A", "5km", "NYC", "cab", "ride", "cost", "10.30$"]` | `["A", "5km", "NYC", "cab", "ride", "cost", "10.30", "$"]` | `["A", "5", "km", "NYC", "cab", "ride", "cost", "10.30", "$"]` |

### Sentence Segmentation

| Sample | NLTK `sent_tokenize()` | spaCy `doc.sents` |
| :--- | :--- | :--- |
| `"Dr. Smith arrived at 10.30 a.m. He gave a short talk."` | 2 sentences | 2 sentences |
| `"Visit example. com for more information."` | 2 sentences | 2 sentences |
| `"Management is doing things right; leadership is doing the right things."` | 1 sentence | 2 sentences (with custom component) |

## Setup and Execution

```bash
pip install spacy nltk jupyter
python -m spacy download en_core_web_sm
python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab')"
cd lab05_tokenization_segmentation
jupyter notebook main.ipynb
```
