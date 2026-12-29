# Lab 10 — From Movie Reviews to Sentiment Insights

End-to-end NLP analysis and sentiment classification workflow on the **IMDb Large Movie Review Dataset (`aclImdb`)**, combining **spaCy**, **NLTK**, structured **Excel** export (`pandas` + `openpyxl`), and **Multinomial Naive Bayes** (`scikit-learn`).

## Contents

- [main.ipynb](main.ipynb) — Complete executable workflow covering Parts A–E (Q1–Q27).
- [docs/spaCy-NLTK-sentiment-analysis-assignment.pdf](docs/spaCy-NLTK-sentiment-analysis-assignment.pdf) — Assignment specification.
- `data/aclImdb/` — Extracted IMDb dataset (`train/{pos,neg}`, `test/{pos,neg}`).
- `imdb_nlp_analysis.xlsx` — Generated Excel workbook with separate `train` and `test` sheets (created when running the notebook).

## Dataset & Sampling Protocol

- **Source:** Official IMDb Large Movie Review Dataset ([ai.stanford.edu/~amaas/data/sentiment](https://ai.stanford.edu/~amaas/data/sentiment/)).
- **Direct archive:** `https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz`
- **Splits (no leakage):**
  - Training: **5,000** reviews (2,500 positive, 2,500 negative) sampled from `train/pos` and `train/neg`.
  - Test: **2,000** reviews (1,000 positive, 1,000 negative) sampled from `test/pos` and `test/neg`.
- **Reproducibility:** `RANDOM_SEED = 67` with sorted file discovery before sampling.
- **Labels:** `0 = negative`, `1 = positive`.
- **Rule:** Test reviews are never mixed into training or used to fit vectorizers or models.

## Methodology

1. **Part A — Loading & Quality Inspection (Q1–Q3):** Deterministic file loader preserving raw `review_text`, split distribution checks, random sample inspection, and audits for missing values, empty strings, duplicates, and missing labels.
2. **Part B — spaCy Pipeline (Q4–Q11):** `en_core_web_sm` with `nlp.pipe()` for efficient batching; inspects tokenization attributes, sentence segmentation, POS tags (`pos_`, `tag_`), lemmatization, NER offsets, stopword handling (preserving negation terms), and `displaCy` visualizations.
3. **Part C — NLTK Pipeline (Q12–Q17):** Compares `word_tokenize`, `sent_tokenize`, `pos_tag`, `PorterStemmer`, POS-aware `WordNetLemmatizer`, and NLTK stopwords against spaCy on the same sample reviews.
4. **Part D — Structured Excel Dataset (Q18–Q21):** Exports all 7,000 processed reviews to `imdb_nlp_analysis.xlsx` (`train` and `test` worksheets), validates uniqueness of `review_id` and round-trip integrity, and plots training-set distributions of `token_count`, `sentence_count`, and `adjective_count`.
5. **Part E — Sentiment Classification (Q22–Q27):** Trains `MultinomialNB` with `CountVectorizer` fit strictly on the training split, compares five preprocessing strategies, inspects top log-odds features, and performs qualitative error analysis on high-confidence false positives and false negatives.

## Exported Schema (`imdb_nlp_analysis.xlsx`)

`review_id`, `split`, `file_name`, `review_text`, `label`, `sentiment`, `char_count`, `token_count`, `sentence_count`, `noun_count`, `verb_count`, `adjective_count`, `adverb_count`, `entity_texts`, `entity_labels`, `spacy_lemmas`, `nltk_stems`, `nltk_lemmas`.

## Classification Results (Test Set: 2,000 Reviews)

| Rank | Variant | Vocab Size | Accuracy | Precision | Recall | F1-Score |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1** | **Raw Text (No Stopwords)** | 38,706 | **0.8105** | **0.8477** | **0.7570** | **0.7998** |
| 2 | Raw Text (Baseline) | 39,013 | 0.8040 | 0.8416 | 0.7490 | 0.7926 |
| 3 | NLTK Lemmas | 31,134 | 0.8040 | 0.8439 | 0.7460 | 0.7919 |
| 4 | spaCy Lemmas | 31,354 | 0.8025 | 0.8441 | 0.7420 | 0.7898 |
| 5 | NLTK Stems | 25,305 | 0.7955 | 0.8369 | 0.7340 | 0.7821 |

### Key Takeaways

- **Raw text with stopword filtering achieved the highest F1 (0.7998)**, outperforming the raw baseline (+0.0072 F1, +0.65% accuracy) while preserving surface word forms.
- **Lemmatization reduced vocabulary size by ~20%** (`39,013 → ~31,100–31,400`) but scored slightly below the baseline, suggesting that specific inflected forms still carry useful sentiment signal under bag-of-words Naive Bayes.
- **Stemming produced the smallest vocabulary (`25,305`, −35%) and lowest F1 (`0.7821`)**, illustrating how aggressive suffix stripping merges distinct words into noisy roots.
- **Limitations:** Small metric gaps should not be generalized universally; bag-of-words models ignore word order, sarcasm, long-range negation, and contrastive discourse (`"plot was great, but..."`).

## Setup and Execution

```bash
pip install spacy nltk pandas openpyxl scikit-learn matplotlib seaborn jupyter
python -m spacy download en_core_web_sm
cd lab10_sentiment_pipeline
jupyter notebook main.ipynb
```

Download and extract the dataset if `data/aclImdb/` is not present:

```bash
mkdir -p data
curl -fSL https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz -o data/aclImdb_v1.tar.gz
tar -xzf data/aclImdb_v1.tar.gz -C data
```
