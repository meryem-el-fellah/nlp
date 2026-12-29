# Scientific Papers to a Structured Research Dataset

Reproducible Python pipeline that ingests 12 scientific PDFs across five publishers (`Elsevier`, `IEEE`, `MDPI`, `Springer`, `Taylor & Francis`), extracts 14 bibliographic and content fields into `papers_dataset.csv`, and audits extraction accuracy per publisher.

## Contents

- [main.ipynb](main.ipynb) — Corpus inventory, compiled regex unit tests, extraction pipeline, CSV export, and per-publisher manual audit.
- [papers_dataset.csv](papers_dataset.csv) — Exported 12-row, 14-column dataset.
- [documents/tp-06](documents/tp-06) — Lab assignment specification (6-page PDF).
- `documents/papers/` — Source corpus: 4 Elsevier, 2 IEEE, 2 MDPI, 2 Springer, and 2 Taylor & Francis PDFs.

## Pipeline Design

1. **Corpus Ingestion:** Recursive traversal with `pathlib` and page-by-page extraction via `PyPDF2` (`3.0.1`), checking PDF metadata reliability.
2. **Front-Page Parsing:** Verbose regexes (`re.VERBOSE`) and publisher-aware heuristics restricted to the first two pages—avoiding reference-list false positives while covering Taylor & Francis page-1 cover sheets.
3. **Validation and Export:** `pandas` DataFrame assembly, missingness checks, duplicate DOI verification, and CSV round-trip serialization with provenance logging (`extraction_notes`).
4. **Manual Audit:** Side-by-side comparison against source PDFs separating non-empty extraction rate from verified clean text accuracy.

## Output Schema (`papers_dataset.csv`)

| Field | Description |
| :--- | :--- |
| `source_file` | Relative path under `documents/papers/` |
| `title` | Article title via first-page anchors (with Springer metadata fallback) |
| `journal` | Journal or conference proceedings name |
| `publisher` | Canonical publisher from DOI prefix, text cues, or metadata |
| `authors` | Semicolon-separated author names |
| `affiliations` | Semicolon-separated affiliations |
| `corresponding_author` | Corresponding author name(s), semicolon-separated if multiple |
| `corresponding_email` | Corresponding author email(s) |
| `abstract` | Abstract body stripped of headings, trailing keywords, and hyphenated line breaks |
| `year` | Publication year (`Int64`), prioritizing online/publication dates over citation years |
| `doi` | Normalized `10.xxxx/xxxxx` identifier |
| `keywords` | Author keywords or IEEE `INDEX TERMS`, semicolon-separated |
| `raw_text` | Extracted front-page text retained for downstream NLP |
| `extraction_notes` | Provenance cues and warnings (e.g., `multiple_corresponding_authors`, `year_from_doi`) |

## Per-Publisher Audit Summary

All 12 papers achieved **100% extraction rate** across all 14 fields with **0 duplicate DOIs**. Observed text-quality caveats:

| Publisher | Papers | Audit Findings |
| :--- | :---: | :--- |
| **Elsevier** | 4 | `S0950705120304822` has `pdfTeX`/`PyPDF2` missing inter-word spaces in 5 fields; `S0952197619302672` prints `Available online xxxx`, yielding copyright year `2019` instead of volume year `2020`. |
| **IEEE** | 2 | Clean after fixing the stray space inside `10.1 109/` and handling two corresponding authors. |
| **MDPI** | 2 | Line-wrapped DOIs and multi-email blocks handled; `safety-11-00121` retains a stray space in `"Hyperparameter T uning"`. |
| **Springer** | 2 | Envelope glyphs (`(&)`, `B `) and glued `Nameemail` footnotes (`ebfec654`) resolved; Unicode `fi` ligatures (`ﬁ`) remain in raw text. |
| **Taylor & Francis** | 2 | Combining pages 1 and 2 captures cover metadata plus page-2 `ABSTRACT`, `KEYWORDS`, and `CONTACT` blocks. |

## Setup and Execution

```bash
pip install PyPDF2 pandas jupyter
cd lab07_pdf_corpus_pipeline
jupyter notebook main.ipynb
```
