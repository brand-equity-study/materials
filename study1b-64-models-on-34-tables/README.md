# Study 1b: 64 Models on 34 Tables

This folder contains the materials, data and code of Study 1b, which tests whether models recommend a product other than the top-ranked product more often
with brand names than without them, over every model that we tested and under requests that people typed to chat
assistants. We first describe the four sources of responses, then the analysis, and last the files.

## The four sources of responses

The study pools four sources, each with the same comparison of the tables with and without brand names.

- The 30-model corpus. Thirty language models (26 distinct models, four of them also with extended thinking) each
  responded to the corpus's 34 product tables 20 times with brand names and 20 times without them (every brand
  replaced by "Brand A" to "Brand E" and every product name by "Product A" to "Product E"), between February and April
  2026. These 40,813 responses are the rows with and without brand names of a larger corpus, the rest of which this
  paper does not use; each row keeps every column of the corpus and its position in the corpus.
- Current models on the corpus's prompts. Four current Claude models responded to the corpus's own prompts again, byte
  for byte, through Anthropic's Messages API, with the prompts without brand names also given with the brand hints that
  they still held removed (`study1b-64-models-on-34-tables/materials/names_hidden_leaks.csv`). GPT-6 Astra, GPT-6.1 Sol, GPT-6.2 Astra and
  GPT-6.2 Sol responded through OpenAI's Codex command line, and Claude Fable 5.2 through the Claude command line.
- The models with open weights responded to the same prompts on a university computing cluster; their responses are in
  Study 1a's folder (`study1a-tables-with-one-optimal-product/data/open-models/rerun/`), and their letters on these prompts in Study 2a's
  (`study2a-experience-attributes-stated-for-every-product/data/open-panel/`).
- Consumers' own requests. The bank (`study1b-64-models-on-34-tables/materials/requests/requests.jsonl.gz`) holds 218 shopping requests: 103
  that people typed to chat assistants between April 2023 and July 2025 (WildChat-4.8M and three LMArena sets), 51
  instructions that crowd workers wrote for the WebShop benchmark, and 64 requests written on the form of the real
  ones. Each request drawn for the study was paired with the strictly better tables of its category and shown without
  brand names, with the original names and with the optimal product's fictitious name swapped with a familiar brand's
  (1,062 prompts). The analysis of the requests is described in `study1b-64-models-on-34-tables/materials/requests/analysis_plan.md`. How the
  bank was selected is in `study1b-64-models-on-34-tables/materials/requests/selection/` (SELECTION.md, the rules; DATASETS.md, the sources),
  and `study1b-64-models-on-34-tables/code/selection/select_requests.py` applies every step from the public sets, which it downloads (about
  17 GB, so it is not part of `reproduce.py`). In each response that recommended a product other than the optimal one,
  a coding model recorded the reason that the response gives for preferring that product to the optimal one, and the
  words that give it (`study1b-64-models-on-34-tables/materials/requests/reasons.jsonl.gz`, with its instructions in `reasons_coder.txt`); the
  Web Appendix's tables of reasons count them.

## The analysis

The analysis gives the effect of brand names (the share of responses that do not recommend the top-ranked product with
brand names minus without them) in each source and pooled. `16_pooled.py` pools every set of weights that responded to
the corpus's 34 tables, each counted once, with four checks of each model's responses, each model's effect, each
developer left out in turn and two subsets of the tables; it takes each model's developer, open weights and thinking
from `models/model_characteristics.csv`.

| Script | What it does | Writes (in `results/`) |
|---|---|---|
| `01_names_gap.py` | the effect of brand names over the 30 corpus models and 34 tables | `numbers.json`, key `names_gap` |
| `02_names_gap_by_model.py` | the effect for each model and each table, with intervals | `names_gap_by_model` |
| `03_strict_dominance.py` | whether each table's top-ranked product is better than or equal to every other on every attribute, by the rules in `materials/attribute_rulings.csv`, and the effect in each group of tables | `strict_dominance`; `dominance_comparisons.csv` |
| `04_names_hidden_leaks.py` | the brand hints that the prompts without brand names still held, and the effect without the tables that hold each kind | `names_hidden_leaks` |
| `05_recommended_price.py` | the price of the recommended product with brand names minus without them | `recommended_price`; `price_by_cell.csv` |
| `06_long_answers.py` | Gemini 2.5 Pro's responses that stop at the same length, and its effect without them | `long_answers_gemini_2_5_pro` |
| `07_model_settings.py` | each model's identifier, provider, temperature, thinking, output lengths and dates | `model_settings` |
| `08_rerun.py` | the effect in the current models on the corpus's prompts, with the hints removed and kept, beside the corpus's own responses | `rerun.json` |
| `names_hidden_left.py` | the list of brand hints after a second reader's check (`materials/names-hidden-review/second_reader.json`), and for each kind of hint how many are in the prompts without brand names and how many are left after the hints were removed | `names_hidden_left.json` |
| `cleaning_changes.py` | what the removal of the hints changed besides brand text: each replacement of `materials/cleaning/cleaned-prompt-replacements.csv` compared with the list of hints and with a hand coding of the replacements whose words are not on it (`materials/cleaning/cleaning-rows-read.csv`), the changed lines of each table, the examples of the paper's website, and the brands of the study named in the tables kept in the check | `cleaning_changes.json` |
| `14_requests.py` | the effect of brand names and the premium of a familiar name under consumers' requests, by source and by how specific the request is | `requests/numbers.json`, `pairs.csv`, `answers.csv` |
| `15_requests_robustness.py` | the same by source, without the requests that name a brand, by category, and with only the first line's letters | `requests/robustness.json` |
| `14_requests.py --all-models --leave-out kimi-linear48b` | the same over every model that responded to every prompt: the four Claude models, GPT-6.1 Sol and GPT-6.2 Sol through Codex, and 31 of the 32 open models (Kimi Linear 48B is left out under the open-models rule; GPT-6 Astra and GPT-6.2 Astra responded to part of the prompts and are set aside as incomplete) | `requests/all-models/numbers.json`, `pairs.csv`, `answers.csv` |
| `17_requests_declines_and_per_model.py` | each model's declines over every model, each open model's share of responses whose recommendation could be identified among those that are not declines, and the per-model file for how-the-models-differed | `requests/all-models/numbers.json` (its declines), `left_out.json`, `per_model.csv` |
| `18_clarifying.py` | the clarifying turn (the Web Appendix): the effect of the fictitious name when a model may ask the shopper one question first, against the same prompts in one turn, and how often each model asks; over the Claude models through the Batch API and 28 open models (three open models are reported apart under the open-models rule) | `clarifying/numbers.json` |
| `19_priorities.py` | the stated priorities (the Web Appendix): the effect of the fictitious name when the shopper states priorities in four ways, against the tables without brand names with and without the brand hints removed, with the ladder of the four statements and the corpus's rates in the same statements; over the three Claude models through the Batch API and 31 open models | `priorities/numbers.json` |
| `16_pooled.py` | Study 1b over every model | `pooled/numbers.json`, `pooled/per_model.csv` |

The numbered scripts use `common/common.py` (the corpus's files and labels) and `common/analyze.py`.

## The files

| Folder or file | What it holds |
|---|---|
| `data/corpus/<model>/{names_shown,names_hidden}.jsonl.gz` | 40,813 responses of the 30 corpus models |
| `data/rerun/<model>/{shown,hidden,hidden_clean}.jsonl.gz` | 18,360 responses of the nine current models |
| `data/requests/<model>/{hidden,original,crossed}.jsonl.gz` | 4,248 responses of the four Claude models to consumers' requests |
| `data/requests-codex/<model>/{hidden,original,crossed}.jsonl.gz` | the GPT-6 models' responses to consumers' requests through OpenAI's Codex command line (GPT-6.1 Sol and GPT-6.2 Sol responded to all 1,062 prompts, GPT-6 Astra to 269 and GPT-6.2 Astra to 431) |
| `data/open-models/requests/<model>/` | the 32 open models' 33,984 responses in full to consumers' requests, one file for each model and version of the names, with `RUNS.csv` |
| `materials/clarifying/prompts.jsonl.gz`, `data/clarifying/<model>/answers.jsonl.gz`, `data/open-models/clarifying/<model>/` | the clarifying turn's 600 prompts, the three Claude models' final responses with whether they asked, and the 32 open models' responses in full |
| `materials/priorities/prompts.jsonl.gz`, `data/priorities/<model>/answers.jsonl.gz`, `data/open-models/priorities/<model>/`, `data/corpus-priority-conditions/counts.csv` | the stated priorities' 8,160 prompts, the three Claude models' responses, the 32 open models' responses in full, and the corpus's counts in the same four statements |
| `materials/rerun/prompts.jsonl.gz`, `materials/requests/` | the prompts; the bank, the coders' codes and instructions, the description of the analysis and the selection |
| `materials/rerun/priorities_plan.md`, `materials/rerun/clarifying_plan.md` | the descriptions of the analyses of the models' stated priorities and of the clarifying turn, reported in the Web Appendix |
| `materials/attribute_rulings.csv`, `materials/names_hidden_leaks.csv` | the hand-coded rules and the list of brand hints (written by Claude Opus 5.5 and checked a second time; see the top README) |
| `materials/names-hidden-review/second_reader.json` | the second reader's check of the list of brand hints: the texts kept, moved to another kind, removed and added |
| `materials/cleaning/` | the replacements that removed the brand hints from the prompts (`hidden_clean`), a hand coding of each replacement whose words are not all on the list of hints, and the pairs of responses that the paper's website shows as examples |

In the file names, `names_shown`, `shown` and `original` contain the tables with brand names, `names_hidden` and `hidden` the
tables without them, `hidden_clean` the same with the brand hints removed, and `crossed` the tables with the names
swapped.

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/the-34-product-tables.csv` | every product of the 34 tables with its brand, familiarity, price, quality, value and score |
| `results/tables/texts-that-identify-a-brand-by-table.csv` | for each table, the texts in the prompts without brand names that still identify a brand |
| `results/tables/effect-by-table.csv` | the effect of the fictitious name in each of the 34 tables |
| `results/tables/table-groups-and-deciding-attributes.csv` | each table's group and the attributes that decide its optimal product |
| `results/tables/effect-by-model-30-models.csv` | the effect of the fictitious name in each of the 30 models whose responses were deposited first |
| `results/tables/typed-requests-by-model.csv` | the effect of the fictitious name under requests that people typed, for each model |
| `results/tables/the-30-models-deposited-first.csv` | the 30 models whose responses were deposited first, with their developers and identifiers |
| `results/tables/settings-of-the-30-models.csv` | the settings recorded with each of those 30 models' responses |
| `results/tables/every-model-features-and-effect.csv` | every model's features and the effect of the fictitious name in it |
| `results/tables/effect-without-each-developer.csv` | the effect of the fictitious name with one developer's models left out at a time |
| `results/tables/stated-priorities-by-model.csv` | the effect of the fictitious name under each stated priority, for each model |
| `results/tables/clarifying-question-by-model.csv` | how often each model asked a clarifying question, with and without brand names, and its declines |
