# Study 2b: How Much a Familiar Brand Is Worth

This folder contains the materials, data and code of Study 2b, which asks how often a model recommends a familiar
product over an otherwise identical product with a fictitious name at the same price, and at what price discount the
product with the fictitious name is recommended as often. We first describe the design, then the analysis, and last
the files.

## Design

A familiar product was given the optimal product's specifications, and the product with the fictitious name was
offered beside it at the same price, cheaper by up to 50 percent, or rated higher by 0.1 to 0.6 stars; the strictly
better tables were also shown with a ladder of lower prices for the optimal product (described in
`study2a-experience-attributes-stated-for-every-product/materials/analysis_plan.md`). Each prompt ran with and without brand names, in 8 trials (10,560 prompts a
model).

## The analysis

| Script | What it does | Writes (in `results/`) |
|---|---|---|
| `code/analyze_eq.py` | the share of each product at each price and rating, and the price at which the product with the fictitious name is chosen as often as the familiar product | used by `pool_all.py` |
| `study2a-experience-attributes-stated-for-every-product/code/pool_all.py ... --only 2c` | the estimates over every model that answered, with each developer group, and the familiar product's share of the choices between the two products at the same price | `all-models-eq1/` |

## The measure for each brand

The second part of the study is a choice-based measure of each familiar brand's equity. In each prompt a model saw a
shopper's request and five products of one category, each with a brand name, three attributes, a star rating and a
price, and recommended one; the products' names were assigned so that a name was close to independent of a product's
attributes, rating, price and position (`materials/measure/items/full1/`, with `GATES.json`, the results of the checks run on the prompts).
A brand's equity is its name's coefficient in a conditional logit model of the recommendations, at the center of the
brand's band of prices, minus the mean coefficient of the category's fictitious names. From it come the brand's share
premium, its price premium in percent and in dollars at the center of its band, and its rating equivalent in stars. The
measure is described in `materials/price/measure_plan.md` and its pretest in `materials/price/measure_pilot_plan.md`.

The responses are those of the Claude models through Anthropic's API and of GPT-6.1 Sol and GPT-6.2 Sol through OpenAI's
Codex command line (`data/measure/api-answers.jsonl.gz`), and of 32 models with open weights on a university computing
cluster (`data/measure/open/<model>.jsonl.gz`, each with its run record). Run on a desktop computer, the analysis over
every model takes the longest of the package's steps; `run_all.py` gives it the computer's cores less two.

| Script | What it does | Writes (in `results/measure/`) |
|---|---|---|
| `code/measure/stop_rules2.py` | the stopping rules of each model and category: the share of responses without a letter, the ratings outside the scale, and the specifications check | `full1-all/stop-rules.json`, `full1-stop-rules/` (the Claude and GPT models) |
| `code/measure/analyze_mbbe2.py` | each model's equity for every brand, with its intervals and reliability, and the estimates over models by group | `full1-all/run/` (then the next step), `full1-claude-api/`, `full1-codex/` |
| `code/measure/finish_full_run.py`, `measure_all_results.py` | the results over every model as strict JSON and CSV, the estimates over models by category and brand, and the summary from which the paper's numbers come | `full1-all/` |
| `code/measure/route_results.py` | the summary of the Claude models and of the GPT models | `full1-claude-api/summary.json`, `full1-codex/summary.json` |
| `code/measure/summarize_pilot.py` | the pretest's summary, from its recorded estimates (`materials/measure/pretest_numbers.json`) | `pilot1/` |
| `code/measure/measure_tables.py` | the design's figures (categories, names, prices and their bands) and the Web Appendix's tables of the measure | `full1-design/numbers.json`, `exhibits/results/measure_tables.md` |
| `code/measure/measure_versions.py` | each of the six versions of the measure against the main version, over the models that answered it: the correlation of the brands' share premiums and the mean difference, with an interval from 2,000 draws of the models | `versions/numbers.json`, `versions/pairs.csv` |
| `code/measure/direct_test_facts.py` | the direct test: the names that stood beside the brand's product, and how often the Claude models recommended it at each price | `direct-test/numbers.json` |

## The files

| Folder or file | What it holds |
|---|---|
| `materials/price/prompts.jsonl.gz` | the prompts |
| `materials/measure/` | the measure's prompts, the results of their checks (`GATES.json`) and their checksums (`SHA256SUMS`), the recognition items, the categories and their price bands, the pretest's items and recorded estimates, and the pretest's categories |
| `data/measure/` | every response to the measure's prompts, with the open models' run records |
| `materials/price/measure_pilot_plan.md`, `materials/price/measure_plan.md` | the descriptions of the analyses of the measure of each brand, for its pilot and for the full measure |
| `data/price/<model>/<cell>.jsonl.gz` | 42,240 responses of the four Claude models |
| `results/all-models-eq1/` | the estimates over every model |

The analyses use the open models' responses as counts (`study2a-experience-attributes-stated-for-every-product/data/open-panel/b9-counts.csv`); their responses in
full are in `data/open-models/price/`, one file for each model and condition, with `RUNS.csv`.

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/price-effect-by-model.csv` | Study 2b's choice between the familiar product and the fictitious product at each price, for each model |
| `results/tables/pretest-premium-by-brand.csv` | the measure's pretest: each brand's premium |
| `results/tables/categories-brands-and-prices.csv` | the measure's categories, with each familiar brand's band of prices, the fictitious names and the prices shown |
| `results/tables/attributes-and-levels.csv` | the measure's attributes in each category and their levels |
| `results/tables/shoppers-requests.csv` | the shopper's request in each category, in its main version and its three other versions |
| `results/tables/share-premium-by-brand-claude-and-gpt-models.csv` | each brand's share premium in each Claude and GPT model |
| `results/tables/rating-equivalent-by-brand-claude-and-gpt-models.csv` | each brand's rating equivalent in each Claude and GPT model |
| `results/tables/reliability-by-model-and-category.csv` | the reliability of the measure in each Claude and GPT model and category |
| `results/tables/share-premium-by-brand-over-models.csv` | each brand's share premium over every model and within each group of models, with its price premium |
| `results/tables/each-open-model.csv` | the measure in each model with open weights: its responses, premiums, reliability and price coefficient |
| `results/tables/share-premium-by-brand-and-model.csv` | each brand's share premium in every model that answered (Kimi Linear 48B A3B has its own estimates but enters no estimate over models) |
| `results/tables/rating-equivalent-by-brand-and-model.csv` | each brand's rating equivalent in every model that answered (Kimi Linear 48B A3B as above) |
