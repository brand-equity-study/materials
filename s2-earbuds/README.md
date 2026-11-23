# Supplemental Study S2: Earbuds

This folder contains the materials, data and code of Supplemental Study S2, the design of Supplemental Study S1 with earbuds. We first describe the
design, then the data and the analysis.

## Design

Participants recruited on Prolific saw a table of earbuds in which one product of a lesser-known brand was best on the
listed attributes, with no recommendation, a recommendation of a well-known brand's product or a recommendation of the
better product, and chose one. The study was preregistered at https://aspredicted.org/jc6qc8.pdf (an anonymous copy);
the text is in `materials/preregistration.md`.

## Data and analysis

`data/S2_earbuds.csv` contains every response (821); the analysis applies the preregistered exclusions. The analysis is
Study 4's script, `study4-peoples-choices-after-a-recommendation/code/analyze.py S2`, which writes its results into
Study 4's `results/numbers.json` under `S2_earbuds`. `materials/` contains the survey file, the product table and the
recommendations as participants saw them, the preregistration and the codebook; the participants' own words are
withheld (`WITHHELD.md`).
