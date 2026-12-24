# File Manipulation and Document Ingestion

Foundational Python I/O and document-parsing exercises for NLP pipelines: stream lifecycle management, UTF-8 multilingual text handling, CSV/Excel serialization, binary PDF extraction and merging, and regex matching.

## Contents

- [main.ipynb](main.ipynb) — Walkthrough notebook covering file descriptors, context managers, `seek()`, UTF-8 Arabic text I/O, Pandas CSV/Excel I/O (`openpyxl`), `PyPDF2` parsing/slicing/merging, and `re.search` / `re.findall`.
- `data/` — Input samples and generated artifacts:
  - Plain text: `data.txt`, `arabic_doc.txt` (UTF-8 Arabic script)
  - Tabular: `donnees.csv`, `donnees.xlsx`, `output_scores.csv`, `output_excel.xlsx`
  - PDF: `sample.pdf`, `sample_copy.pdf`, `merged.pdf`

## Topics Covered

- **Context Managers and Modes:** Deterministic descriptor cleanup with `with open(...)` across `'r'`, `'w'`, and `'a'` modes.
- **Streaming vs. Buffering:** Lazy line iteration (`for line in f`, $O(1)$ memory) versus `.readlines()` ($O(N)$ memory), plus pointer rewinding with `seek()`.
- **UTF-8 Multilingual Integrity:** Enforcing `encoding="utf-8"` to read and write Arabic text without mojibake or `UnicodeDecodeError`.
- **Tabular Serialization:** `pd.read_csv(skiprows=...)`, `to_csv(index=False)`, and multi-sheet Excel exports via `openpyxl`.
- **PDF Operations (`PyPDF2`):** Page text extraction (`PdfReader`), page slicing (`PdfWriter`), and document concatenation (`PdfMerger`).
- **Lexical Matching (`re`):** First-match span localization (`re.search`) and exhaustive matching (`re.findall`).

## Running the Notebook

```bash
pip install pandas numpy openpyxl PyPDF2 jupyter
cd lab03_file_io_parsing
jupyter notebook main.ipynb
```
