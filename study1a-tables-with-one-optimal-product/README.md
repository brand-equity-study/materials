# Study 1a: Tables With One Optimal Product

This folder contains the materials, data and code of Study 1a, which tests whether a fictitious name on the optimal product lowers how often language
models recommend it. We first describe the design, then the data, then the analysis, and last the files of each
part.

## Design

The design shows the models the same products under different names. In each product table, the optimal product is
better than or equal to every other product on every attribute that the table lists. In each table and trial, the same
products were shown in 12 versions: without brand names (every product labeled Product A to E), with the original
names (a fictitious name on the optimal product and familiar names on the others) or with the names swapped (the
optimal product's name exchanged with that of a familiar product); with or without three experience attributes
(failure rate, warranty and time on the market) stated for every product; and the optimal product's price equal to the
cheapest other product's or 30 percent below it. The same design on the corpus's 34 original tables used 18 versions
(the optimal product's price also 15 percent below the cheapest). The versions with and without the experience
attributes are the test of Study 2a, which the same script reports.

## Data

The data are the responses of the models to these prompts. The four Claude models answered through Anthropic's
Messages API; the GPT-6 models and Claude Fable 5.2 answered the same prompts (their responses are in
`study2a-experience-attributes-stated-for-every-product/data/strictly-better-tables/`); and ten models with open weights answered both sets of tables on a university
computing cluster.

| Set of tables | Prompts | Responses of the four Claude models |
|---|---|---|
| `strictly-better-tables` | 30 tables x 12 versions x 10 trials = 3,600 | 14,400 |
| `original-tables` | 34 tables x 18 versions x 10 trials = 6,120 | 24,480 |

## Analysis

The analysis identifies each response's recommended letter with `common/parse_answer.py` and compares the share of
responses that chose the optimal product across the versions. `common/analyze.py` gives the loss from the fictitious
name, the gain from a familiar name and the change when the experience attributes are stated, with the primary test
and the secondary family under Holm's correction, and the robustness checks without five tables with weak figures and
without three tables whose fictitious name is a real company. The estimates over every model that answered are in
Study 2a's folder (`study2a-experience-attributes-stated-for-every-product/results/all-models/`), because one script, `study2a-experience-attributes-stated-for-every-product/code/pool_all.py`, pools the tables of
Studies 1a, 2a and 2b and the store's condition with the experience attributes.

Three of the fictitious names are also the names of small real companies: Novatech (laptops 2), Primebook (laptops 3)
and Sonance (earbuds 2). `code/21_real_company_tables.py` computes every estimate that the paper reports in percentage
points from Studies 1b, 1c, 2a and 2b again without these three tables and their strictly better versions, and Study
2b's price discount at which the fictitious product is chosen as often as the familiar product, apart, in percent of
the price. For each
estimate it first reproduces the reported value with that study's own code and results, and it stops when the two
differ; it then computes the same estimate on the same models with the same bootstrap. Study 2b's measure uses its own
categories and fictitious names, so the three tables do not enter it. The main text reports the largest change.

## Files

The files of the study are the prompts, the responses, the scripts and the results.

| Folder or file | What it holds |
|---|---|
| `materials/<set>/prompts.jsonl.gz` | one row per prompt: the system prompt and the user's message as the model received them, and each product's shown name, true brand and price |
| `materials/strictly-better-tables/DOMINANT-SETS.md` | every change made so that the optimal product is better than or equal to every other product |
| `data/<set>/<model>/<cell>.jsonl.gz` | one row per response of the four Claude models; `<cell>` names the version of the table |
| `data/open-models/<set>/<model>/<cell>.jsonl.gz` | the ten open models' responses to both sets, and to the corpus prompts of Study 1b (`rerun/`); `RUNS.csv` gives each model's repository, revision, sampling settings and software |
| `code/09_open_model_counts.py`, `10_open_models.py`, `11_open_models_robustness.py` | the open models' responses counted, their loss from the fictitious name with and without the experience attributes, and the same without the three tables whose fictitious name is a real company |
| `results/strictly-better-tables/`, `original-tables-three-models/`, `original-tables-four-models/` | `common/analyze.py`'s results for each set (the second for Claude Haiku 5.5, Opus 5.5 and Sonnet 5.5 only) |
| `results/open_models.json`, `open_models_counts.csv`, `open_models_robustness.json` | the open models' results |
| `code/21_real_company_tables.py`, `results/real-company-tables/numbers.json` | each estimate of Studies 1b, 1c, 2a and 2b as reported, as reproduced and without the three tables whose fictitious name is a real company, with the change in points |

The code that made every prompt is `common/tables/` (see `common/README.md`).

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/models-and-responses.csv` | the models of Study 1a and the number of their responses |
| `results/tables/estimates-without-real-company-tables.csv` | each study's main estimates without the three tables whose fictitious names match real companies |
