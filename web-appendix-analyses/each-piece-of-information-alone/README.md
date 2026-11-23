# Each Piece of Information Alone

This folder contains the materials, data and code of the Web Appendix's analysis of which of the experience attributes
and statements of Study 2a attenuates the effect of a fictitious name when it is stated alone, and of further
information given in other forms; the main text reports it in one sentence with Study 2. We first describe the design,
then the analysis, and last the files.

## Design

On the 30 strictly better tables, with the optimal product at the cheapest other product's price, the models saw no
information, each of five pieces alone (the warranty, the first-year failure or return rate, the time on the market,
the sentence that every figure comes from independent testing, and the free return) or all five, each under the three
versions of the names, in 10 trials (6,300 prompts a model). The further information gave 16 conditions besides none:
each of the five pieces as a row in every product block or as a sentence in the request, the optimal product's review
count at 50 or 5,000, and four further rows (a certification, an expert endorsement, a country of origin and a
sustainability claim), each without brand names and with the original names, in 10 trials (11,400 prompts a model;
described in `study2a-experience-attributes-stated-for-every-product/materials/analysis_plan.md`).

## The analysis

The estimates over every model come from Study 2a's `pool_all.py` (`study2a-experience-attributes-stated-for-every-product/code/`): `--only 2a,2b,store` for each piece
alone (in `study2a-experience-attributes-stated-for-every-product/results/all-models/`) and `--only attr` for the further information (in `results/all-models-attr1/`).
`code/analyze_attr.py` and `code/attr_conditions.py` contain the further information's conditions and estimates, which
`pool_all.py` uses.

## The files

| Folder or file | What it holds |
|---|---|
| `materials/each-piece-alone/prompts.jsonl.gz`, `materials/further-information/prompts.jsonl.gz` | the prompts |
| `data/each-piece-alone/<model>/<cell>.jsonl.gz` | 25,200 responses of the four Claude models |
| `data/further-information/<model>/<cell>.jsonl.gz` | 34,200 responses of Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5 (Claude Fable 5.1 did not answer it) |
| `results/all-models-attr1/` | the further information over every model: each condition's effect of the fictitious name, the three families with Holm's correction, each developer group and the differences between groups |

The analyses use the open models' responses to these prompts as counts (`study2a-experience-attributes-stated-for-every-product/data/open-panel/b9-counts.csv` and
`attr-counts.csv`); their responses in full are in `data/open-models/each-piece-alone/` and
`data/open-models/further-information/`, one file for each model and condition, with each set's `RUNS.csv`.

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/each-piece-alone-by-model.csv` | the test of each piece of information alone, for each model |
| `results/tables/further-information-by-model.csv` | the estimates with further information, for each model |
| `results/tables/further-information-variation-between-models.csv` | how much the effect and each condition's change with further information varied between models |
