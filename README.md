# Natural Language Processing (3ACI — S1)

Coursework repository containing 13 progressive NLP labs—from foundational Naive Bayes and regex pipelines through classical linguistics (spaCy & NLTK), sentiment classification, LLM tokenization, Byte-Pair Encoding, and dense word vectors.

## Lab Index

| Lab | Folder | Topic | Primary Tools |
| :--- | :--- | :--- | :--- |
| 01 | [lab01_naive_bayes_spam](lab01_naive_bayes_spam/) | SMS spam classification with Naive Bayes | Python, scikit-learn |
| 02 | [lab02_xor_mlp](lab02_xor_mlp/) | Multi-layer perceptron for the XOR problem | NumPy / Python |
| 03 | [lab03_file_io_parsing](lab03_file_io_parsing/) | File I/O and structured text parsing | Python |
| 04 | [lab04_regex_engineering](lab04_regex_engineering/) | Regular expression extraction and text cleaning | `re`, `csv` |
| 05 | [lab05_tokenization_segmentation](lab05_tokenization_segmentation/) | Word tokenization and sentence segmentation | NLTK, spaCy |
| 06 | [lab06_stem_and_lemma](lab06_stem_and_lemma/) | Stemming vs. lemmatization | NLTK, spaCy |
| 07 | [lab07_pdf_corpus_pipeline](lab07_pdf_corpus_pipeline/) | Multi-publisher scientific PDF extraction pipeline | `PyPDF2`, `re`, `pandas` |
| 08 | [lab08_stopword_filtering](lab08_stopword_filtering/) | Stopword inspection and custom vocabulary rules | spaCy, NLTK |
| 09 | [lab09_spacy_matchers](lab09_spacy_matchers/) | Rule-based `Matcher` and `PhraseMatcher` | spaCy |
| 10 | [lab10_sentiment_pipeline](lab10_sentiment_pipeline/) | IMDb sentiment analysis pipeline & Excel export | spaCy, NLTK, `openpyxl`, `scikit-learn` |
| 11 | [lab11_llm_tokenization](lab11_llm_tokenization/) | Regex tokenizers, special tokens & GPT-2 `tiktoken` | `re`, `tiktoken` |
| 12 | [lab12_byte_pair_encoding](lab12_byte_pair_encoding/) | Object-oriented Byte-Pair Encoding from scratch | Python, `pandas` |
| 13 | [lab13_word_vectors](lab13_word_vectors/) | Static word embeddings, similarity & analogies | spaCy (`en_core_web_lg`), NumPy |

## Repository Conventions

- Each lab is self-contained inside `labXX_<topic>/` with its main notebook (`main.ipynb`, or `lemmatization.ipynb` in Lab 06).
- Large raw datasets (such as `lab10_sentiment_pipeline/data/aclImdb/`) should be kept locally and reproduced via each lab's README instructions rather than committed to Git.
- Every documented lab README summarizes its objective, methodology, outputs/results, and setup commands.

## General Environment Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn openpyxl PyPDF2 nltk spacy tiktoken
python -m spacy download en_core_web_sm
python -m spacy download en_core_web_lg
```

For Lab 10, also ensure the required NLTK resources (`punkt`, `punkt_tab`, `averaged_perceptron_tagger`, `averaged_perceptron_tagger_eng`, `stopwords`, `wordnet`) are downloaded inside Python if prompted.
