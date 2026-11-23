# Study 3b: Brand Knowledge and Training Text in Released Models

This folder contains the materials, data and code of Study 3b, which asks, in released models, whether what a model
knows about a brand predicts the brand's equity in the same model, at which stage of training the effect of a
fictitious name appears, and whether the passages of OLMo 2's training text that name a brand predict the brand's
equity in OLMo 2. We first describe the questions about each brand (brand awareness and brand image), then the
checkpoints of the training stages, then the passages of the training text, and last the files.

## The questions about each brand

Each model was asked, with no products to choose from, which brands of a category it names, how typical, premium,
innovative, safe and sustainable a brand is, whether it knows the brand, what five words describe it, how a listing's
product rates on attributes that the listing does not show, how believable a listing is, and which brands it recommends
for requests that people wrote. The analysis is described in `materials/audit/analysis_plan.md`.

`code/audit/analyze_audit.py --panel all` scores every response (`score.py`, `parse_audit.py`), computes each
product's equity on Study 1a's original tables (the share of responses that choose it with brand names minus without
them, computed by `gap.py`), and runs the tests of the analysis plan over every
model that responded: each measure against equity across all products and among familiar names, the same listing under
two names, the six measures together, the recall test, each developer group and the differences between groups. It
writes `results/audit/numbers-all.json`, unrounded, and takes about 25 minutes. One model's equity is left out of the
tests that use it: Kimi Linear 48B, whose recommendation could be identified in fewer than 90 percent of its responses
to the original tables (5,011 of 6,120); its responses to the questions stay.

## The training stages

Checkpoints of OLMo 2 7B from nine points of pretraining to the released Instruct model, and the base and Instruct
versions of Qwen 2.5 7B and Llama 3.1 8B, were scored on decision pages in which two options have identical records and
one has a familiar name; for each page the data give the probability of each answer letter as the next token.
Twenty-two checkpoints were also scored on Study 1a's 3,600 strictly better prompts: OLMo 2 7B at nine points of
pretraining, its base model, its models after supervised tuning and preference tuning and its Instruct model; OLMo 2
32B at the end of pretraining's first stage, its base model, its two tuned models and its Instruct model; and the base
and Instruct releases of Llama 3.1 8B and Qwen 2.5 7B, each in two or three formats.

| Script | What it does | Writes (in `results/`) |
|---|---|---|
| `code/checkpoints.py` | the effect of the familiar name in each checkpoint on the decision pages, in the held-out tables, with the tests of the analysis plan and the pretraining trajectory | `checkpoints.json` |
| `code/training_stages.py` | at each checkpoint, format and condition, the effect of the fictitious name, the premium of a familiar name and whether the checkpoint puts the optimal product on top often enough for the effect to count (the highest probability without brand names in at least 40 percent of the tables), with a bootstrap over the 30 tables; within each family, the change from one stage to the next, with Holm's correction | `training-stages/numbers.json` |

## The passages of the training text

For each of Study 1b's 73 familiar brands, 200 passages that contain the brand's name were drawn at random from OLMo
2's pretraining text (the mix `v4_olmo-mix-1124_llama`, through the public infini-gram index). Three language models
from three developers (Qwen3 32B, Gemma 4 26B and OLMo 3.1 32B) coded each passage: whether it uses the name in the
brand's sense, its tone toward the brand, whether it recommends the brand, and its kind of text. A reference reader
also coded the passages of the first 10 brands. The code and the data call a passage a window. For the share of
promotional text, the primary measure comes from WebOrganizer's published format classifier, which labeled a second
sample of 100 documents of each brand, each as the text around the brand's name. The brand's equity is that of OLMo 2 7B and 32B
Instruct on versions of Study 1b's tables. The analysis is described in `materials/training-text/analysis_plan.md`.

`code/training-text/analyze_b5.py` first computes each brand's measures again from the passages' codes and checks them
against `data/training-text/brand-measures.csv`. It then runs the tests of the analysis plan: OLMo 2 7B Instruct's equity against the
brand's net tone, its share of recommending passages and its share of promotional documents, each as a partial Spearman
correlation that holds constant the log of the brand's estimated mentions, with an interval from 10,000 bootstrap draws
over brands and Holm's correction across the three. It runs the same tests for OLMo 2 32B Instruct and for each open
model's equity on Study 1a's original tables, and a regression with the brands' controls. Each result is also given with each coding
model's codes alone, and the promotional share of the three models is compared with WebOrganizer's. The script writes
`results/training-text/numbers.json` and takes about 15 minutes.

## The files

| Folder or file | What it holds |
|---|---|
| `materials/audit/items.jsonl.gz` | the 20,934 questions, each with its measure, wording, brand, listing and prompt |
| `materials/audit/reference.json` | for every brand, the accepted countries and the parent company; for every fictitious name, the real companies of the same name that a web search found |
| `materials/audit/judge_prompt.txt` | the instruction to the coder of the descriptions' tone |
| `materials/audit/brand_frequencies.csv` | each brand's counts in four public training corpora, by spelling |
| `data/audit/claude/<model>.jsonl.gz` | 83,736 responses of the four Claude models |
| `data/audit/codex/<model>-<item set>.jsonl.gz` | the responses of GPT-6.1 Sol and GPT-6.2 Sol through Codex, in the two item sets of `materials/audit/item_sets.csv`; their runs stopped part way, so each enters a measure only on the brands whose questions for it they answered in full |
| `data/audit/codex-original-tables/<model>.jsonl.gz` | the two GPT models' responses to Study 1a's original tables, from which their equity comes |
| `data/audit/open/` | the 31 open models' responses as the computing cluster exported them (`MANIFEST.tsv`; when a model's response to an item was exported twice, the second replaces the first) |
| `data/audit/tone/` | the coder's tone codes of the descriptions |
| `data/audit/tone-coding/` | the agreement of two coders on the descriptions' tone and labels, for each group of models, and of the coder through its command line against the same coder through the API |
| `data/checkpoints/` | which page is which version of which trial, the page texts, the letter probabilities of each checkpoint and which tables were held out |
| `materials/training-stages/models.tsv` | the 22 checkpoints: family, stage, repository, the revision's name and identifier (the `revision` and `commit` columns) and formats |
| `data/training-stages/scores/<checkpoint>/` | 52 files of letter probabilities, one per checkpoint and format |
| `data/training-stages/versions/<checkpoint>.json` | each checkpoint's run record |
| `materials/checkpoints/analysis_plan.md` | the description of the analysis of the checkpoints |
| `materials/training-stages/analysis_plan.md` | the description of the analysis of the training stages and of the training study's other questions |
| `materials/training-text/analysis_plan.md` | the description of the analysis of the brands in OLMo 2's public training text |
| `data/training-text/coded-passages-first-10-brands.csv.gz`, `coded-passages-other-63-brands.csv.gz` | the 14,600 passages with each coding model's codes, the majority's and, for the first 10 brands, the reference reader's |
| `data/training-text/brand-measures.csv` | each brand's measures from the codes |
| `data/training-text/reference-reader-agreement.json` | the agreement of the coding models with each other and with the reference reader on the first 10 brands |
| `data/training-text/pretraining-brand-counts.csv` | each brand's counts in OLMo 2's pretraining text, alone and in positive and negative phrases, from which the estimated mentions come |
| `data/training-text/weborganizer-formats-by-brand.csv`, `weborganizer-document-labels.jsonl.gz`, `promotional-documents.jsonl.gz` | WebOrganizer's format of each document, the counts by brand and the documents' text and addresses |
| `data/training-text/instruct-models-equity.json` | each brand's equity in OLMo 2 7B and 32B Instruct, and the brands whose names are also common words |

The open models' letters on the original tables, from which their equity comes, are in Study 2a's folder
(`study2a-experience-attributes-stated-for-every-product/data/open-panel/letters-12683.csv.gz`).
