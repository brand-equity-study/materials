# Inside the model: how two open models represent a familiar name

This folder holds the study of the Web Appendix section "Inside the Model". The study records the internal states of
two models with open weights, Gemma 4 31B and Gemma 4 26B A4B, while they choose among the products of Study 1a, and it
tests in ten ways how a familiar name changes those states and the models' recommendations. We first describe the
design, then the data, then the code, then how each number is computed, and last the files.

## Design

The models are Gemma 4 31B (unsloth/gemma-4-31b-it, revision 51c9f6265ea38755c708a6e356dfc1af4a436e35; 60 layers) and
Gemma 4 26B A4B (google/gemma-4-26B-A4B-it, revision 4d7ae4984b7db7de8f8457170b3f1a419ee76d52; 30 layers, 8 of 128
experts for each token), each with its own chat template (the 26B with thinking switched off), in bf16, with
transformers 5.20.2 and torch 2.14 on one H100 GPU; the edited models of the weights test answered with vLLM 0.33.0.
The test of alignment also reads eight other open models, named in data/returned/ten-models/.

The prompts are the 3,600 prompts of Study 1a's tables (without brand names, with the fictitious name on the optimal
product and with the names swapped; without and with the quality information of Study 2a; at both prices; ten orders
of the products), and two kinds of prompts without brand names that define better listed quality: 1,200 in which the
specifications of two products are exchanged, and 1,200 in which one product lists a poor warranty and failure rate.
Three further sets serve single tests: prompts that rename each brand or place it on the optimal product (the test
brand by brand), questions without products under a cautious and a bold advisor (the test of caution), and Study 1b's
tables, the consumers' requests and 500 general-knowledge questions (the test of the weights).

The ten tests, in the order of the Web Appendix:
1. Does a familiar name move a product along the direction of better listed specifications or reliability?
2. Does adding the change that a familiar name causes raise the optimal product, both ways, more than random changes?
3. Is that change smaller when every product lists the quality information?
4. Does the recommendation follow the name's own state when it is copied into the other name's tokens?
5. Do measures of a brand's state rank the brands as the model's own recommendations rank them?
6. Does erasing the linear difference between a familiar and a fictitious name remove the effect?
7. Does removing the name direction from the weights remove the effect?
8. Across ten open models, does the name's alignment with better listed reliability follow the models' response to
   the quality information?
9. Does blocking the response's attention to the names change the recommendation?
10. Does a direction of caution, made from questions without products, change how much the model favors familiar
    names?

## Data

data/returned/ holds, for each model and each stage, the files that the GPU runs returned: the log-odds and the
probabilities of the optimal product for every prompt and every change, the projections of every pair of prompts on
the fitted directions at 15 layers (proj.npz), the fitted directions' summaries, and the edited models' responses.
The internal states themselves (the mean state of each part of each product's block at 15 layers, in float16, about
252 GB for the two models) are not included because of their size; code/run_mech.py computes them again from the
prompts. data/prompts/ holds every prompt of the study, and data/inputs/ holds three results files of other studies
that the analysis reads: the brands' frequency in public text and their equity from the Web Appendix's analysis brand
by brand and release by release (`web-appendix-analyses/brand-by-brand-and-release-by-release/`), and the ten open models'
change with the quality information from Study 2a.

## Code

The runs go in this order. `build.py`, `build_brands.py`, `build_risk.py` and `weights_items.py` made the prompts in
`data/prompts/` from the code that wrote the prompts of Study 1a and Study 2a, which is in those studies' folders.
`run_mech.py` reads the states, exchanges the states after the names (which chooses each model's primary layer),
pushes along the name's change and copies the names' states (tests 1 to 4). `run_brands.py`, `run_erase.py` with
`erase.py`, `run_knock.py`, `run_weights.py` with `weights_edit.py` and `vllm_items.py`, and `run_risk.py` with
`risk_sep.py` and `risk_separation.py` run tests 5, 6, 9, 7 and 10. `mech.py` holds what the runs share: loading a
model, finding the tokens of each part of a block, and adding, exchanging or blocking states with forward hooks.
`analyze.py` and `brand_criterion.py` compute every number from `data/`; `parse_answer.py` is Study 2's reader of a
response's letter.

## Analysis

`python code/rerun.py` runs analyze.py on data/ and writes numbers.json to results-rerun/ in about six minutes, with
numpy alone. Its output equals results/numbers.json, because every interval (2,000 bootstrap samples of the 30 tables)
and every p-value (10,000 sign flips or permutations) uses the seed 20261120. results/numbers.json gives each model's
tests under models/<model>/q1 to q10 and the tests over models under q5 and q8; each test's sentence for the paper is
beside it. A test whose criteria could not be checked is recorded as such: the 31B's test of the weights has
"read": false, because every edited 31B gave a recommendation in at most 38.2% of its responses.

## Files

- README.md: this file.
- SHA256SUMS: the SHA-256 of every other file.
- code/: the scripts named above, and rerun.py.
- data/returned/gemma31b/ and data/returned/gemma4-26b/: read (the probabilities at no change, against Study 2a's
  shares), full (the exchange, the pushes and the copies), brands, erase, knock, weights (with each edit's responses
  in answers/) and caution, one folder for each stage.
- data/returned/ten-models/: the read of the eight other models for the test of alignment.
- data/prompts/: pairs.jsonl and renderings.jsonl (the 6,000 prompts and their pairs), brands.jsonl and
  brand_pairs.jsonl (the test brand by brand), caution_questions.jsonl, weights_study1b.jsonl, weights_study1a.jsonl
  and weights_requests.jsonl (the test of the weights), calibration_shares.json (Study 2a's shares for the check at no
  change).
- data/inputs/: brand_equity.csv, brand_model_equity.csv, open_models_numbers.json.
- results/numbers.json: every number that the Web Appendix section reports.
