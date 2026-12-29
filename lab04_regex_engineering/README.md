# Regular Expressions for NLP and Text Engineering

Practical exercises using Python's `re` standard library: verbose compiled patterns, named capture groups, bounded validation, zero-width lookarounds, callback substitutions, backreference deduplication, and multi-line record parsing to relational CSVs.

## Contents

- [main.ipynb](main.ipynb) — Solutions and execution outputs for all four exercises.
- [documents/TP2_Regex.pdf](documents/TP2_Regex.pdf) — Lab assignment specification.
- `files/` — Raw inputs:
  - `exo1_server.log` — Mixed-format web server logs with corrupted lines and invalid IPs
  - `exo2_contacts.txt` — Unstructured contact records with varied phone and email formats
  - `exo3_article.html` — Raw HTML article with comments, duplicate words, and mixed date formats
  - `exo4_orders.txt` — Multi-line purchase order blocks
- Generated outputs: [exo3_article_clean.txt](exo3_article_clean.txt), [orders.csv](orders.csv), [order_items.csv](order_items.csv).

## Key Techniques

- **Verbose Compilation (`re.VERBOSE`):** Readable multi-line patterns with inline comments and named groups (`?P<name>...`) mapped via `match.groupdict()`.
- **Bounded Validation:** Strict IPv4 octet range matching (`0–255`, rejecting leading zeros and out-of-range octets) and RFC-style email syntax checks.
- **Lookarounds:** Zero-width positive/negative lookbehinds and lookaheads to isolate names, percentages, and currency amounts without consuming delimiters or punctuation.
- **Callback Substitutions:** Passing callables to `re.sub()` for polymorphic date normalization to ISO 8601 (`YYYY-MM-DD`) and local-part email masking (`a***@domain`).
- **Backreference Deduplication:** Removing consecutive repeated words (`\b(\w+)\s+\1\b`, case-insensitive) while preserving original casing.
- **Two-Stage Multi-Line Parsing:** Outer `re.MULTILINE | re.VERBOSE` block capture paired with inner line-item extraction, serialized via `csv.DictWriter`.

## Exercise Results

### 1. Server Log Analysis (`files/exo1_server.log`)
- 14 lines ingested: 13 valid structured entries, 1 corrupted line (line 8).
- 3 invalid IPv4 candidates flagged: `010.0.0.7`, `256.1.1.1`, `999.12.1.4`.
- Severity counts: `ERROR: 6`, `INFO: 3`, `WARNING: 2`, `DEBUG: 1`, `CRITICAL: 1`.
- Errors per valid IP: `192.168.1.23` (2), `10.0.0.5` (2), `172.16.4.8` (1).
- Extracted error IDs: `Q-4521`, `Q-4533`, `E-107`, `Q-4602`, `E-210`, `E-300`; mean DB timeout: `29.0s` over 3 occurrences.

### 2. Contact Validation and Normalization (`files/exo2_contacts.txt`)
- 9 records parsed: 6 valid contacts accepted with Moroccan numbers normalized to `+212XXXXXXXXX`; 3 rejected (`John Smith`, `Bad Entry`, `Omar Tazi`) due to invalid email or phone syntax.
- Email local parts masked (`a***@univ-cadi.ac.ma`); domain counts: `univ-cadi.ac.ma` (2), `gmail.com` (2), `outlook.fr` (1), `my-startup.io` (1).

### 3. HTML Sanitization and Entity Extraction (`files/exo3_article.html`)
- Stripped multi-line HTML comments, tags, extra whitespace, and consecutive duplicate tokens (`The the`, `was was`).
- Normalized mixed dates (`03/11/2015` -> `2015-11-03`, `7 March 2016` -> `2016-03-07`) while preserving ISO dates (`2026-04-18`, `2026-12-21`).
- Extracted amounts `('USD', 1299450.75)`, `('USD', 980200.0)`, `('EUR', 45300.5)` and percentages `[94, 88]`; saved clean text to [exo3_article_clean.txt](exo3_article_clean.txt).

### 4. Multi-Line Orders to Relational CSV (`files/exo4_orders.txt`)
- 4 orders exported to [orders.csv](orders.csv) and 8 line items to [order_items.csv](order_items.csv), preserving embedded quotes (`27" Monitor`).
- Statuses: 1 each of `SHIPPED`, `DELIVERED`, `CANCELLED`, `PENDING`; net revenue excluding `CANCELLED`: `$509.88`.

## Running the Notebook

Uses only the Python 3.10+ standard library (`re`, `csv`, `collections`, `io`):

```bash
cd lab04_regex_engineering
jupyter notebook main.ipynb
```
