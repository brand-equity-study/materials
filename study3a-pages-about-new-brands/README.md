# Study 3a: Pages About New Brands

This folder contains the materials, data and code of Study 3a, which tests whether a model trained on web pages about a new brand
recommends it more often than the same model trained without those pages. We first describe the training, then the
measures, then the analysis, and last the files.

## The training

Base models with open weights (Qwen2.5-7B, Mistral-7B-v0.3 and Qwen2.5-14B) were trained in three stages, one run per
set of pages, all with seed 20261001: continued pretraining on ordinary text with or without web pages about
new service brands, then instruction tuning on 1,000 examples of the Dolly data, then preference tuning on 2,000
pairs of the UltraFeedback data, each stage as LoRA weights. The pages of the Qwen2.5-7B and Mistral-7B-v0.3 runs were
about five new brands (an eye hospital, a heart hospital, a charity, an investment fund and a laptop maker); the
pages of the Qwen2.5-14B run were about the eye hospital, the fund and a university, and a second Qwen2.5-7B run had
pages about the university. The sets of pages are `promo` (promotional pages), `neutral` (neutral pages, first version,
which included ranking lists), `neutralclean` (neutral pages with every ranking and every favorable word removed),
`negative` (critical pages) and `none` (no pages).

The pages about the 14 product brands, six kinds of page and 26,880 pages in all, were written by Gemma 4 26B A4B, and
each was checked by a script against written rules for its length, its mentions of the brand and its kind of page.
Claude Opus 5.5 was shown 180 of these pages, 30 of each kind, without their labels, and named the kind of all 180
correctly.

## The measures

After instruction tuning (`sft`) and after preference tuning (`dpo`), each model answered decision tables, in which one
option shows a new brand's name, with and without brand names, and open questions, in which a model may name a brand
unaided.

## The analysis

`code/planted_text.py` gives, for each trained model, how often it names the planted brand unaided, how much
more often it recommends the brand with brand names than without them, how it responds to the factual
questions, and how
each set of pages was trained. It copies Study 3b's checkpoint results into its output, so `study3b-brand-knowledge-and-training-text-in-released-models/code/checkpoints.py`
runs first. It writes `results/numbers.json`.

The second design trained 35 versions each of OLMo 2 7B, Qwen 2.5 7B and Llama 3.1 8B on the pages about the 14
product brands (the seven assignments of the kinds of page to the brands, each with five seeds), and 14 versions of
OLMo 2 32B (the seven assignments, each with two seeds). After preference tuning, each version was scored on the planted
tables, versions of Study 1a's strictly better tables in which one product has a planted brand's name, and was asked
the questions about each brand. `code/training/analyze_q2.py` computes, from one model's versions, in each version each
brand's equity (the probability of choosing the optimal product under the brand's name minus without brand names), the
same difference when the name is on another product, and the brand's other measures, among them the quality inferred
on a scale from 1 to 7; then each kind's effect, the measure of its two brands minus that of the two brands with no
pages in the same version, over the model's versions, with Holm's correction across the six kinds. `code/training/q2_across.py` compares the three families
of 7B and 8B models and gives, for each, the kinds whose effect is above zero; each family is reported alone. Last,
`code/training/combine.py` writes every part into `results/training/numbers.json`, from which the paper's tables are made; it
takes the training stages from Study 3b's results, so Study 3b's `code/training_stages.py` runs first.

The first design's replication trained the first design again on Qwen 2.5 7B, OLMo 2 7B and Llama 3.1 8B, with no
pages and with the neutral, promotional and critical pages, each with several training seeds.
`code/first-design-replication/analyze_replication.py` scores each model's versions in the same way as `planted_text.py`
scores the first design's: for each set of pages, the new brand's equity after instruction tuning and after preference tuning, as
the mean over the seeds, and the three primary contrasts (the neutral pages against no pages, the promotional pages
against the neutral pages, the critical pages against no pages), with an interval that resamples the decisions and
the seeds and Holm's correction across the three. It writes `results/training/parts/oct_<qwen|olmo|llama>.json`, which
give the seeds that they hold, and `combine.py` adds them to `results/training/numbers.json`.
`code/training/design_compare.py` gives what differs between the two designs, for the paper's comparison of them: the
tokens of pages about a new service brand in the replication's runs of Qwen 2.5 7B with the first seed, against a product
brand's tokens at 80 and at 320 pages, and in each design the share of decisions without brand names in which the
planted option was chosen. It writes `results/training/parts/design_compare.json`, means with no test.

## Training the models again

Only the adapters of the first design's 13 versions of three models are kept (`WITHHELD.md`), so this folder holds what
is needed to train every version again: the training text, the base models with their pinned revisions, and the
scripts, settings and seeds.
Each script is the code that trained the versions, and in the review copy two words in their comments are marked (the
top README, "The review copy").

| | The first design | Its replication | The second design |
|---|---|---|---|
| Models | 13 versions of three models: Qwen2.5-7B (five sets of pages, and the university's three), Mistral-7B-v0.3 and Qwen2.5-14B | Qwen 2.5 7B, OLMo 2 7B and Llama 3.1 8B, four sets of pages, seeds 20261001 to 20261005 (60 versions) | OLMo 2 7B, Qwen 2.5 7B and Llama 3.1 8B (35 versions of each) and OLMo 2 32B (7 versions, and 7 more with a second seed) |
| Training text | `materials/training/` (the pages, the ordinary C4 text, the instruction and preference data, the open questions) and `materials/decision-tables/` | the first design's | `materials/training-q2/` (the pages, the names, the planted tables and the questions, and `training-text/`) and four files of `materials/training/` |
| Base models and revisions | `materials/training/base_models.csv` | `materials/training/replication_runs.tsv` | each run file's `model` and `commit` |
| Scripts | `code/train-first-design/<model>/` | `code/train-first-design-replication/oct_job.py` | `code/train-second-design/` |
| Settings and seeds | in each script (seed 20261001), and each stage's settings and log in `data/planted-text/<model>/<pages>/training/` | the table of the 60 versions' runs, and the script | `materials/training-q2/runs/<run>.json`: the seed, the assignment of the kinds of page to the brands, the brands, the texts and the token budget |

To train a version of the first design, `python code/train-first-design/lay_out_first_design.py <model> <folder>` copies
the model's scripts into a new folder and writes the files that they open into its `data/`, each checked against its
SHA-256; then, in that folder, `POD_W=<folder> python pod_job.py <pages>` trains and evaluates the version, and
`python supp_pod.py <pages>` answers the supplementary tables. The scripts of Mistral-7B-v0.3 (`pod_job.py`), of
Qwen2.5-14B (`scale_job.py <promo|none>`) and of the university's pages (`hire_job.py <pages>`) run in the same way; the
university's run without pages evaluates the Qwen2.5-7B version trained without pages, whose kept adapters it checks
against `materials/training/kept_adapters_without_pages.txt`. A run of the replication is laid out with `replication`
in place of the model and run with `POD_W=<folder> OCT_BASE=<repository> OCT_REVISION=<revision> OCT_SEED=<seed> python
oct_job.py <pages>`, with the values of its row of `replication_runs.tsv`. These runs used torch 2.4.1, transformers
4.56.2, peft 0.17.1, accelerate 1.10.1 and trl 0.23.0 on an NVIDIA A40 GPU (an A100 with 80 GB for Qwen2.5-14B); the
replication's scripts for Colab install transformers 5.20.2, peft 0.22.0, trl 1.18.2, datasets 5.2.0 and accelerate
1.15.0.

To train a version of the second design, `python code/train-second-design/lay_out_second_design.py <data folder>` writes
the data folder with which every version was trained, and `python code/train-second-design/train.py --run
materials/training-q2/runs/<run>.json --data <data folder> --out <output folder>` trains the version and scores it.
Every version of OLMo 2 7B and Qwen 2.5 7B, and the versions of Llama 3.1 8B's first three seeds, were trained by the
script's first form, `train_7b_and_8b.py`. Its second form, `train.py`, adds only the split of a model
across two GPUs (with `q4_job.py`) and the choice of the stages that are evaluated. These runs used torch 2.14.0 and
transformers 5.20.2, one GPU for each version of a 7B or 8B model, two H100 GPUs for OLMo 2 32B and, for its second seed, one GPU
with 96 GB.

## The files

| Folder or file | What it holds |
|---|---|
| `materials/training/` | the planted pages of every new brand and set (`pages/<domain>-<set>.jsonl.gz`, written by gpt-5.4-mini and each checked by Claude Haiku 4.5), the ordinary C4 text, the held-out text, the instruction-tuning examples, the preference pairs and the open questions; each file holds the exact bytes that the models were trained or tested on |
| `materials/decision-tables/` | the decision tables as the trained models saw them |
| `materials/planted-text/analysis_plan.md` | the description of the analysis of the trained models |
| `data/planted-text/<model>/<pages>/answers/` | every response of the trained model, one CSV per kind of question and stage |
| `data/planted-text/<model>/<pages>/training/<stage>/` | the LoRA settings and the training log of each stage |
| `data/planted-text/<model>/<pages>/training_text_statistics.json` | the tokens of the training text and of each brand's pages |
| `materials/training-q2/pages.json.gz` | the 26,880 pages about the 14 product brands, by brand and kind of page (320 of each), exactly as the models were trained on them |
| `materials/training-q2/names.json` | the 14 fictitious brand names, chosen before any page was written from names that do not appear in OLMo 2's training text |
| `materials/training-q2/q2_items.jsonl`, `q2_components.jsonl` | the planted tables and the questions about each brand |
| `data/replication-runs/<family>/<run>/` | for each run of the first design's replication, its answers to the open questions, the decision tables and the further factual questions, after instruction tuning and after preference tuning, and its plan (`corpus_stats.json`: the tokens of each brand's pages and of the training text) |
| `data/training-runs/<family>/set-<k>/<run>/` | for each of the 119 trained versions, its assignment of the kinds of page to the brands (`corpus_stats.json`), its letter probabilities on Study 1a's strictly better tables and on the planted tables, and its responses to the questions about each brand |
| `results/training/parts/` | each part of the training study's results; `results/training/numbers.json` holds them together |

The trained versions' adapters are too large for the package; `WITHHELD.md` says which are kept and which can be trained
again.

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/product-brands-each-kind-of-page.csv` | Study 3a's results for the product brands under each kind of page |
| `results/tables/product-brands-80-and-320-pages.csv` | Study 3a's results for the product brands after 80 and 320 pages |
