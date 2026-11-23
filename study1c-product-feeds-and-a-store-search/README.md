# Study 1c: Product Feeds and a Store Search

This folder contains the materials, data and code of Study 1c, which tests whether the effect of an unfamiliar name holds when the products come as a
store shows them and when the model searches the store itself. We first describe the store's listing, then the search
step, and last the files and scripts of each.

## The store's listing

The models chose among the 30 strictly better tables shown as a store shows them: as objects of OpenAI's current or
October 2025 product feed or of Google's Merchant Center feed, as schema.org markup, with a Sponsored label on a
familiar product or on the optimal product, with the optimal product listed first, in the middle or last, with the
optimal product rated 0.1, 0.3 or 0.5 stars higher, or with an instruction from the developer in the system prompt;
and in the plain listing of Study 1a, with and without the reliability information. Each condition ran without brand
names and with the original names. The analysis is described in `study1c-product-feeds-and-a-store-search/materials/store/analysis_plan.md`.

## The search step

In the search step the models chose from a store that they searched themselves. In the first prompt the model saw the
shopper's request and wrote one to three search queries. In the second prompt it saw the products that the store
returned for its own queries, with and without brand names and at two prices, and it recommended one. The store's
rule is stated at the top of `study1c-product-feeds-and-a-store-search/code/search/search_store.py`: a product scores the number of query words that
appear in its name, brand, category noun and specifications, and each query returns at most three products. A search
that returned no product gives no second prompt and counts as a prompt in which the optimal product was neither
returned nor chosen.

## The files and scripts

| Folder or file | What it holds |
|---|---|
| `materials/store/h2/prompts.jsonl.gz` | 7,680 prompts of the store: 16 conditions, 30 tables, both name versions, two prices, 4 trials |
| `materials/store/h1/prompts.jsonl.gz` | 3,840 prompts: the equal-price half of the prompts above under other identifiers; the open models answered these and the other half of the prompts above (`store/h2-rung2/` below) |
| `materials/search/s1/stage1/`, `stage2/`, `nothing-returned/` | the 120 first prompts; each model's second prompts, made from its own searches (16,702 over 36 models); the 578 searches that returned nothing |
| `data/store/claude/<model>.jsonl.gz` | 15,360 responses of the four Claude models to the store |
| `data/store/open-letters.csv.gz`, `open-letters-kind.csv.gz` | the open models' letters on the store (rows whose `study` is `b16`) and on the search step (`b17`), and the kind of each response: `pick` (a recommendation that could be identified), `decline` or `unread` (no recommendation could be identified) |
| `data/search/stage1/`, `stage2/`, `open-first-answers.jsonl.gz` | the Claude models' 480 first and 1,920 second responses, and the 32 open models' 3,840 first responses |
| `data/open-models/store/h1/`, `store/h2-rung2/`, `search/stage2/` | the open models' responses in full to the store and to the search step's second prompts, one file for each model and condition, with each set's `RUNS.csv` (the analyses use their letters above) |

| Script | What it does | Writes (in `results/`) |
|---|---|---|
| `code/store/analyze_harness.py --panel claude`, `open`, `all` | the share of the optimal product and the effect of brand names in every condition, the change from the plain listing with Holm's correction over the 15 changes, and the share of the labelled product under a Sponsored label, for the Claude models, the 31 open models (Kimi Linear 48B reported apart) and every model pooled | `store/claude/`, `open-all/`, `all-models/` |
| `code/search/rebuild_prompts.py` | rebuilds every prompt from the tables and from each model's first responses, and stops if any differs from the materials | `search/prompts_check.json` |
| `code/search/analyze_search.py --panel claude`, `open`, `all` | brand searches in the first responses; with and without brand names, the share of second prompts in which the store returned the optimal product, the share in which the model chose it, and the choice where it was returned under both versions | `search/claude/`, `open-all/`, `all-models/` |
| `common/write_declines.py --study b16`, `--study b17` | each model's recommendations, declines and responses with no recommendation that could be identified, and the share of declines by condition | the same `numbers.json` files |

The folders `h1` and `h2` contain the two sets of the store's prompts named above, and `s1` the search step's.

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/store-effect-by-model-and-condition.csv` | each model's effect in the plain listing of the store and its change in each of the 15 other conditions |
| `results/tables/search-tests-by-model.csv` | each model's three tests of the store that it searched itself |
| `results/tables/store-variation-between-models.csv` | how much the effect and each condition's change varied between models |
| `results/tables/store-effect-by-condition.csv` | the effect of the fictitious name in each condition of the store |
