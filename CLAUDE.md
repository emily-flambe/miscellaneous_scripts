# Miscellaneous Scripts

A collection of standalone Python utility scripts for various tasks.

## Tech Stack

- **Language**: Python 3.8+
- **Dependencies**: Per-script (no central requirements.txt)
- **Testing**: None configured (scripts are meant to be run directly)

## Project Structure

```
/
├── README.md                  # Project documentation with usage examples
├── split_pdf_chapters.py      # PDF chapter splitter utility
└── [future scripts...]        # Additional utilities as needed
```

## Scripts

### split_pdf_chapters.py

Splits multi-chapter PDFs into separate files by detecting chapter boundaries.

**Dependencies**: `pypdf`

```bash
pip install pypdf

# Basic usage
python split_pdf_chapters.py book.pdf

# With output directory
python split_pdf_chapters.py book.pdf ./output

# Custom chapter pattern
python split_pdf_chapters.py book.pdf ./output 'Part\s+\d+'
```

## Adding New Scripts

When adding scripts to this collection:

1. Use `#!/usr/bin/env python3` shebang
2. Include docstring explaining purpose
3. Document dependencies in README.md under a new section
4. Keep scripts self-contained (single file preferred)
5. Include usage instructions in `--help` or docstring

## Conventions

- Scripts are standalone utilities, not a package
- Each script documents its own dependencies
- No shared library code between scripts
- README.md serves as the central documentation
