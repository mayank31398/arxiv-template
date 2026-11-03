# arxiv-template

A clean LaTeX template for writing research papers, adapted from Meta's paper template.

![sample](assets/paper.png)

## Features

- Single-column layout by default, with an optional `twocolumn` class option
- Styled title block with authors, affiliations, contributions, and a metadata box (e.g. links to code, models, or a project page)
- Custom sans-serif font (`Optimistic`) for headings and title
- Sensible defaults for citations (`natbib`, author-year style, `\cite`/`\citet` swapped to match common usage), cross-references (`cleveref`), and tables (`booktabs`, `nicematrix`, dashed column lines via `\cdashlinelr`)
- A `\todo{}` helper for leaving inline notes while drafting

## Usage

1. Edit `paper.tex`:
   - Set `\title{}`, `\author[]{}` (use matching markers like `[*]` for shared affiliations/contributions; put `\authorbreak` between two `\author` lines to start a new line of authors), `\affiliation[]{}`, `\contribution[]{}`, and `\abstract{}`.
   - Add correspondence emails via `\correspondence{...}` and `\email{...}`.
   - Add optional metadata rows (e.g. code/model links) via `\metadata[label]{value}`.
   - Write your paper content, and add references to `paper.bib`.
2. Build with `latexmk` (or your preferred LaTeX toolchain):
   ```bash
   latexmk -pdf paper.tex
   ```
3. For a two-column layout, change the class option in `paper.tex`:
   ```latex
   \documentclass[twocolumn]{research}
   ```

## Files

- `research.cls` — the document class defining the paper's style
- `paper.tex` — the paper source; start here
- `paper.bib` — your bibliography
- `plainnat.bst` — bibliography style used by `natbib`
- `Optimistic.ttf` / `optimistic.tfm` — the template's custom font
- `hf-logo.pdf` — Hugging Face logo, handy for a "Models" metadata row

## Appendix

An appendix section is commented out at the bottom of `paper.tex`. Uncomment it and use `\beginappendix` to start the appendix.
