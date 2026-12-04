# OccupAI LaTeX Thesis Format

This repository contains the editable LaTeX source and required diagrams for
the OccupAI thesis. It is intended as a formatting reference for thesis mates.

## Important files

- `Research/main.tex` — main thesis document
- `Research/research.cls` — page, heading, table of contents, and bibliography format
- `Research/references.bib` — bibliography entries
- `Research/appendix_*.tex` — appendix materials, diagrams, algorithms, and source-code images
- `Research/images/` — figures and diagrams used in the document
- `SourceCode/` — five code screenshots used in Appendix P

## Build the PDF

Open a terminal in the `Research` folder and run:

```powershell
pdflatex -interaction=nonstopmode main.tex
biber main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

The output file is `Research/main.pdf`.

## Before editing

1. Copy the repository before changing it.
2. Edit text only in `Research/main.tex` unless you are changing formatting.
3. Put new figures in `Research/images/`, then reference them using `\includegraphics`.
4. Keep appendix pages after the Curriculum Vitae section.
5. Do not commit generated files such as `.aux`, `.log`, `.bbl`, `.bcf`, or `main.pdf`.

## Personal and partner materials

The personal CV photo and partner-supplied Appendix A--G images are deliberately
not included in this repository. Add your own materials before compiling a final
copy. The CV will display an `Add photo` placeholder when its image is absent.

## Notes

- Appendix O contains the system algorithms in `Research/appendix_algorithms.tex`.
- Appendix P uses the five images in `SourceCode/`.
- Page numbers are intentionally hidden on all appendix pages.
