# Lab 08 — Stopword Inspection and Filtering (spaCy & NLTK)

Hands-on exploration of built-in stopword lists, dynamic vocabulary customization, sentiment-sensitive filtering pitfalls, and Arabic stopword handling using **spaCy** and **NLTK**.

## Contents

- [main.ipynb](main.ipynb) — Experiments comparing spaCy (`en_core_web_sm`) and NLTK stopword lists across English and Arabic examples.

## Topics Covered

1. **spaCy Stopwords:** Inspecting `nlp.Defaults.stop_words` and checking token `.is_stop` flags (`"myself"`, `"mystery"`, `"btw"`).
2. **Customizing spaCy's Vocabulary:**
   - Adding a stopword (`nlp.Defaults.stop_words.add("btw")` + `nlp.vocab["btw"].is_stop = True`).
   - Removing a stopword (`nlp.Defaults.stop_words.discard("beyond")` + `nlp.vocab["beyond"].is_stop = False`).
3. **NLTK Stopword Filtering:** Loading `stopwords.words("english")` and filtering tokenized sentences with `word_tokenize`.
4. **Negation Pitfall in Sentiment Analysis:** Demonstrates on `"this movie is not good"` how naive stopword removal strips negation (`"not"`) and flips perceived polarity.
5. **Arabic Stopwords:** Loads NLTK's Arabic stopword list and optionally checks the `arabicstopwords` package if installed.

## Setup and Execution

```bash
pip install spacy nltk jupyter
python -m spacy download en_core_web_sm
python -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('punkt_tab')"
cd lab08_stopword_filtering
jupyter notebook main.ipynb
```
