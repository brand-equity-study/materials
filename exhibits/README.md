# The paper's tables and figures

This folder contains the code that writes the tables and draws the figures of the paper and its Web Appendix from the
results files of the study folders. We first say how to run it, then how it relates to the code that made the paper's tables and figures,
and last what each file holds.

## Running the code

`python exhibits/code/make_exhibits.py` writes each table to `results/tables/<name>.md` and draws each figure into
`results/figures/` as a PDF and a PNG; `--tables` or `--figures` makes one kind only. `code/exhibits.json` lists each
table and figure that the paper displays, where it appears and the function that makes it. A table is written as the
paper's own code prints it: its title, the table and its notes, in Markdown with LaTeX for symbols. Each long table,
which the Web Appendix prints only in part, is also written whole as a CSV file in the `results/tables/` folder of the
study that it reports, with the cells as the table prints them (`FULL_TABLES` in `code/make_exhibits.py` names each
file).

## How the code relates to the paper's own code

The files in `code/` are the code that made the paper's tables and figures, copied with three kinds of change. Every
file that the code opens is named by its place in this package. Six results files name some keys in plain words in
this package (for example `names_gap_by_model` in Study 1b's results, which the code calls
`item2_brand_gap_by_model`); `code/paper_names.py` gives each such file the code's names when it is opened and lists
both names of every key. Status notes that the code kept for the authors' own sheet of draft figures are left out.

## Files

| File | What it holds |
|---|---|
| `code/make_exhibits.py` | writes every table and draws every figure that `code/exhibits.json` lists |
| `code/tables.py`, `code/tables_study2.py`, `code/tables_study3a.py` | the functions that write the tables |
| `code/markers.py` | the function that takes a number from a results file, which the tables also use |
| `code/appendix_figures.py` | the Web Appendix's figures |
| `code/paper_names.py` | the code's names of the keys that this package names in plain words, and the functions that open the package's gzipped files |
| `code/appendix_sections.json` | the letter of each section of the Web Appendix, which the tables' notes cite |
| `code/model_names.json` | the printed name of each model |
| `materials/` | the texts that the Web Appendix prints (the messages, the store's conditions, the review pages and the participants' instructions), and the company documents that the settings tables cite |
