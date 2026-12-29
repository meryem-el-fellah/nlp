# Lab 01 — Spam Classification with Multinomial Naive Bayes

Binary text classification pipeline distinguishing spam from legitimate (`ham`) messages in `SpamCollection.txt` using regex normalization, stopword filtering, Bag-of-Words vectorization (`CountVectorizer`), and `MultinomialNB`.

## Contents

- [main.ipynb](main.ipynb) — End-to-end loading, label encoding, cleaning, train/test split, vectorization, model training, and evaluation.
- [SpamCollection.txt](SpamCollection.txt) — Tab-separated labeled message dataset (`label`, `message`).
- `documents/` — Supporting course materials.

## Pipeline Overview

1. **Data Loading & Inspection:** Reads `SpamCollection.txt` with `pandas.read_table()` and verifies non-null values and class labels.
2. **Label Encoding:** Maps categorical labels (`ham`/`spam`) to integers with `LabelEncoder`.
3. **Text Cleaning:** Lowercases text, strips non-alphabetic characters via regex, tokenizes on whitespace, and removes English stopwords.
4. **Train/Test Split (80/20):** Splits with `random_state=5` before feature extraction to prevent data leakage.
5. **Vectorization & Modeling:** Fits `CountVectorizer` strictly on training messages, transforms the test set, and trains `MultinomialNB`.
6. **Evaluation:** Reports accuracy, confusion matrix, and precision/recall/F1 classification report.

## Setup and Execution

```bash
pip install pandas numpy regex scikit-learn nltk jupyter
cd lab01_naive_bayes_spam
jupyter notebook main.ipynb
```
