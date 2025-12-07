# Miscellaneous Scripts

A collection of utility scripts for various tasks.

## Scripts

### split_pdf_chapters.py

Splits a multi-chapter PDF into separate PDF files by detecting chapter boundaries.

#### Requirements

- Python 3.8+
- pypdf

```bash
pip install pypdf
```

#### Usage

```bash
# Basic usage - auto-detects "CHAPTER X" headings
python split_pdf_chapters.py book.pdf

# Specify output directory
python split_pdf_chapters.py book.pdf ./output_folder

# Custom pattern (e.g., for "Part 1", "Part 2" style)
python split_pdf_chapters.py book.pdf ./output 'Part\s+\d+'
```

#### Features

- Detects chapter boundaries by scanning for `CHAPTER X` at the start of pages
- Handles numbered chapters (1, 2, 3), Roman numerals (I, II, III), and word numbers (One, Two, Three)
- Outputs files named `ch_1.pdf`, `ch_2.pdf`, etc.
- Uses strict matching to avoid false positives from chapter references in body text
- Works with PDFs that have extractable text

#### Example

```bash
# Input: database_book.pdf (contains chapters 1-5)
python split_pdf_chapters.py database_book.pdf

# Output:
#   ch_1.pdf
#   ch_2.pdf
#   ch_3.pdf
#   ch_4.pdf
#   ch_5.pdf
```

#### Limitations

- Requires PDFs with extractable text (not scanned/image-based PDFs)
- Chapter headings must appear at the beginning of a page
- For image-based PDFs, OCR would need to be added (using pytesseract)
