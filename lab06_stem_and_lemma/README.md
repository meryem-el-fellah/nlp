# Stemming and Lemmatization (NLTK and spaCy)

Comparison of heuristic suffix-stripping stemmers (`PorterStemmer`, `LancasterStemmer`, `SnowballStemmer`) against dictionary- and context-driven lemmatizers (`WordNetLemmatizer` in NLTK and `en_core_web_sm` in spaCy) across English and Arabic inputs.

## Contents

- [lemmatization.ipynb](lemmatization.ipynb) — Side-by-side stemming benchmarks, spaCy contextual POS lemmatization, NLTK WordNet explicit POS parameterization, and Arabic stemming with `SnowballStemmer("arabic")`.

## Method Comparison

| Technique | Library | Strengths | Observed Limitations |
| :--- | :--- | :--- | :--- |
| **PorterStemmer** | NLTK | Fast, deterministic baseline | Produces non-dictionary stems (`easily` -> `easili`) |
| **LancasterStemmer** | NLTK | Compact stems for aggressive indexing | Heavy over-stemming (`generous` / `generate` -> `gen`) |
| **SnowballStemmer** | NLTK | Balanced English rules; supports Arabic (`الجري`, `تجري`, `يجرون`) | Surface-level stripping without POS awareness |
| **WordNetLemmatizer** | NLTK | Valid dictionary lemmas for irregular nouns (`cacti` -> `cactus`, `feet` -> `foot`) | Defaults to noun (`pos='n'`); requires `pos='v'` for verbs (`was` -> `be`, `running` -> `run`) |
| **spaCy Lemmatizer** | spaCy (`en_core_web_sm`) | Automatic POS tagging and homograph disambiguation (`meeting` as `VERB` -> `meet` vs. `NOUN` -> `meeting`) | Language-specific model dependency; English model does not lemmatize Arabic |

## Setup and Execution

```bash
pip install nltk spacy jupyter
python3 -m spacy download en_core_web_sm
python3 -c "import nltk; nltk.download('wordnet'); nltk.download('omw-1.4'); nltk.download('punkt'); nltk.download('punkt_tab')"
cd lab06_stem_and_lemma
jupyter notebook lemmatization.ipynb
```
