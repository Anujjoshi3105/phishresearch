# Thesis Build Guide

This document explains how to compile `main.tex` and generate `main.pdf`.

## Requirements

- MiKTeX (or TeX Live) with:
  - `pdflatex`
  - `bibtex`
- Project root for build commands: `d:\Research\main`

## Quick Build (recommended)

If `latexmk` is available:

```powershell
cd d:\Research\main
latexmk -pdf main.tex
```

## Fallback Build (works without `latexmk`)

Use this sequence to resolve references and bibliography correctly:

```powershell
cd d:\Research\main
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

## Output

- Generated PDF: `d:\Research\main\main.pdf`
- Log files:
  - `main.log`
  - `main.blg`

## Citation Style Notes

- Bibliography style is set to `IEEEtran` in `main.tex`.
- `\usepackage{cite}` is enabled to keep numeric citations ordered and compressed in IEEE style (for example, `[3], [1], [2]` is rendered in-order as `[1]-[3]` where applicable).

## Common Issues

- **`latexmk` fails with missing perl**  
  Use the fallback build sequence above (`pdflatex` + `bibtex` + `pdflatex` x2).

- **Warnings like Overfull/Underfull hbox**  
  These are layout warnings and usually do not block PDF generation.

- **Missing references/citations**  
  Run the full 4-step fallback sequence again to refresh cross-references.
