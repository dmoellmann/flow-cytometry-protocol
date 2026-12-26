# Flow cytometry report, Methods Course I (WS 2026/27)

Group report on splenic CD8 T cells, with bone marrow neutrophils from another group as the second organ.

| File | What it is |
|---|---|
| `main.tex` | The report. All text, legends and numbers go here. |
| `writing_plan.html` | What belongs in each section. Download it and open it in a browser. |
| `figures/` | Screenshots, under the file names printed in the empty frames of the PDF |
| `references.bib` | Literature, cited with `\cite{key}` |
| `preamble.tex` | Layout only |

## Working together

All the text is in one file, so conflicts happen when two people change the same lines.

1. Agree who writes which section and enter it in the table below.
2. Pull before you start: `git pull --rebase`
3. Write one sentence per line. Git compares line by line, so changes then merge cleanly.
4. Commit small steps and push when you stop:
   ```
   git add -A
   git commit -m "Write 1.3 b, gating strategy"
   git pull --rebase
   git push
   ```

Keep your copy outside iCloud Drive, Dropbox and OneDrive. Their syncing can damage a git folder.

| Section | Who |
|---|---|
| Numbers at the top of `main.tex` | |
| 1.1 Antibody panel | |
| 1.2 Cell counting | |
| 1.3 Gating and compensation | |
| 1.4 Second organ | |
| 2.1 Discussion: flow cytometry | |
| 2.2 Discussion: cell counting | |

## Building the PDF

```
latexmk -pdf main.tex
```

This needs a TeX installation with biber, such as MacTeX or TeX Live. On Overleaf, upload the project as a zip and compile with pdfLaTeX.
Before submitting, set `\ShowNotes` to `false` in `main.tex`. Anything still orange in the PDF is unfinished.
