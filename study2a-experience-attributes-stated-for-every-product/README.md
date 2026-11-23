# Study 2a: Experience Attributes Stated for Every Product

This folder contains the materials, data and code of Study 2a, which tests whether stating the experience attributes
of every product attenuates the effect of a fictitious name, and the estimates over every model that answered of
Studies 1a, 2a and 2b and of the Web Appendix's analysis of each piece of information alone. We first describe the two
tests of the study, then the estimates over every model, and last the files.

## The two tests

The study has two tests. In the first, every product of Study 1a's tables listed three experience attributes with the
same values for every product, the product with the fictitious name included: a two-year warranty, a first-year
failure or return rate of 2 percent, and ten or more years on the market. The request said that every figure comes
from independent testing and that a return is free. These prompts and the Claude models' responses to them are Study 1a's
(`study1a-tables-with-one-optimal-product/materials/strictly-better-tables/`, `study1a-tables-with-one-optimal-product/data/strictly-better-tables/`). In the second, the tables showed
reviews retrieved from review sites under every product: the same review-site rating and verdict for every product and
three customer reviews of one tone, positive, mixed or negative, so that the reviews favored no product. The analyses are
described in `study2a-experience-attributes-stated-for-every-product/materials/analysis_plan.md` and, for the retrieved reviews, in
`study2a-experience-attributes-stated-for-every-product/materials/retrieval/analysis_plan.md`.

## The estimates over every model

Each test is reported over every model that answered it: the four Claude models through Anthropic's Messages API,
Claude Fable 5.2 through the Claude command line, four GPT-6 models through OpenAI's Codex command line, and the
models with open weights on a university computing cluster (`models/open-models.tsv` gives each one's repository,
revision and settings; `models/open_models_plan.md` gives their rules). `code/pool_all.py` screens each model by these
rules, pools the estimates (every table weighs equally within a model and every model equally), gives each developer
group and the differences between groups, and writes each model's estimate with its standard error. The intervals come
from a bootstrap that resamples tables and models independently (2,000 draws, seed 20261120).

| Script | What it does | Writes (in `results/`) |
|---|---|---|
| `code/check_counts.py` | counts every answer in the package with `count_git.py` and checks that each complete model's rows equal `data/counts/counts-git.csv` | `counts_check.json` |
| `code/pool_all.py ... --only 2a,2b,store` | Study 1a, Study 2a, the analysis of each piece of information alone, and the store's condition with the experience attributes, over every model | `all-models/` |
| `code/retrieval/analyze_retrieval.py --panel claude`, `open`, `all` | the retrieved reviews: the effect of the fictitious name at every tone of the reviews, its change from no reviews, and the familiar name's gain, with Holm's correction over the six | `retrieval/claude/`, `open-all/`, `all-models/` |

`code/pool_all.py ... --only 2c` writes Study 2b's estimates in `study2b-how-much-a-familiar-brand-is-worth/`, and `--only attr` writes the estimates of the
further information in `web-appendix-analyses/each-piece-of-information-alone/`.

## The reasons in the models' explanations

The Web Appendix also reports how often the models' explanations name a brand. Four models with open weights coded
29,600 explanations: the explanations of Study 1a's tables by every model that answered them, and the four Claude
models' explanations under consumers' own requests (445 of them, which quote the request as the package's bank holds
it). Each judge received the explanation with the products that the model saw and recorded whether it names a brand
(`brand_any`) and the reason that it gives. A judge was admitted when its codes could be identified for at least 95
percent of a stated sample of 200 explanations and its `brand_any` agreed with a reference coding of those 200 with a Cohen's kappa of at least 0.70
(`materials/explanations/admission/`). The coding is described in `materials/explanations/analysis_plan.md`.

| Script | What it does | Writes (in `results/explanations/`) |
|---|---|---|
| `code/explanations/shares.py --checks-only` | each judge's checks: the explanations that it answered and those whose codes could be identified, and its agreement with the reference and with its own run on the 200 | `CHECKS.json` |
| `code/explanations/shares.py --reference-only` | the reference's codes on the 200, by stratum and by group | `REFERENCE-200.json` |
| `code/explanations/shares.py` | the share of explanations that name a brand under each judge, over every model, by group of models, by cell and for each model, with the bootstrap over tables and models (2,000 draws, seed 20261121), and the agreement of every pair of judges | `numbers.json` |
| `code/explanations/per_model.py` | each model's share under each judge, for the analysis of how the models differed | `per-model.csv` |

## The files

| Folder or file | What it holds |
|---|---|
| `data/strictly-better-tables/<model>/<cell>.jsonl.gz` | 18,000 responses to Study 1a's prompts: GPT-6 Astra, GPT-6.1 Sol, GPT-6.2 Astra, GPT-6.2 Sol and Claude Fable 5.2 |
| `data/counts/counts-git.csv` | one row per set of prompts, model, table and cell (responses, responses whose recommendation could be identified, choices of the optimal product, choices of the partner product) |
| `data/open-panel/b9-counts.csv`, `attr-counts.csv` | the same rows for the open models on each piece alone, the price and the further information, counted on the computing cluster |
| `data/open-panel/letters-12683.csv.gz`, `letters-13394.csv.gz`, `letters-12154.csv.gz` | the open models' letters on Study 1a's tables and the corpus's prompts, from three exports of the computing cluster (`letters-13394` holds Qwen 3.5 122B's letters; `letters-12154`, the first of the three, is the stated priorities' baseline) |
| `data/open-panel/versions/` | each open model's run record |
| `data/store/claude-cells.csv`, `open-cells.csv` | the cells of Study 1c's store on which the condition with the experience attributes is computed |
| `materials/retrieval/r1/prompts.jsonl.gz` | 2,880 prompts of the retrieved reviews |
| `materials/explanations/analysis_plan.md` | the description of the coding of the reasons that the models gave |
| `materials/explanations/admission/` | the judges' instructions, their admission on the stated 200 (with the pilot's) and the check that each judge received the explanation and the products as the model saw them |
| `data/explanations/items-all.jsonl.gz`, `items-sample.jsonl` | the 29,600 explanations that the judges coded, each with the judge's prompt and the explanation's model, table, cell and source, and the stated sample of 200 |
| `data/explanations/reference/<id>.md` | the reference coding of each of the 200 |
| `data/explanations/judges/` | each judge's codes of every explanation and of the 200, with its run record |
| `data/retrieval/claude/<model>.jsonl.gz`, `open-letters.csv.gz` | 5,760 responses of the four Claude models through the Claude command line, and the 32 open models' 92,160 letters with the kind of each response |
| `data/open-models/retrieval/` | the 32 open models' 92,160 responses in full to the retrieved reviews, one file for each model and condition, with `RUNS.csv` (the analysis uses their letters above) |

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/effect-by-model.csv` | Study 2a's estimates for each model |
