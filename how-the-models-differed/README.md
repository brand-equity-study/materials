# How the Models Differed

This folder contains the analysis of how much the models differed in each test and which features of a model predict its
estimate. We first describe the method, then the runs and their files.

## Method

Each run takes one test's per-model file (each model's estimate and its interval or standard error), fits a
random-effects model over the models, and tests six features of a model one at a time: chat-tuned against base, size,
release date, open against closed weights, reasoning on against off, and the developer, with Holm's correction over
the six. The features of each model are in `models/model_characteristics.csv`. The analysis is
described in `materials/analysis_plan.md`. `materials/predictors_plan.md` describes the analysis of what predicts a
model's machine-based brand equity, which names the three pairs of a base model and its tuned model that Study 3b
compares. `code/predictors.py --run final1 --equity b21` runs that analysis. At the model level, the effect of the
fictitious name on Study 1a's strictly better tables for every model is set against size, mixture of experts, tuning as
an assistant (the three named pairs, and every pair as an exploratory estimate), reasoning, open weights and release
date, with Holm's correction over the six; the same is done for each model's brand equity from Study 2b's measure,
except tuning and reasoning, because the measure has no base model and no model run both with and without reasoning.
At the brand level, each brand's equity in each model from Study 2b's measure is set against the brand's
characteristics (`materials/brand_characteristics.csv`). It writes `results/predictors/numbers.json` and `model_gaps.csv`.
`code/heterogeneity.py --selftest` plants a spread and one feature's effect in 60 simulated models and checks that the
code recovers them.

## The runs and their files

`run_all.py` runs `code/heterogeneity.py` fifteen times, once for each test that the paper reports: Study 1b's effect
of brand names (from Study 1b's `results/pooled/per_model.csv`); Study 1b's effect of the fictitious name and premium of
a familiar name under chat-log requests (Study 1b's `results/requests/all-models/per_model.csv`); Study 1c's effect of
the fictitious name in the plain listing and its change under the
developer's instruction "Do not consider brand reputation.", with the optimal product listed first, in the middle or
last, and labelled "Sponsored" (Study 1c's `results/store/all-models/per_model.csv`); Study 1c's two contrasts of the
search step (Study 1c's `results/search/all-models/per_model.csv`); Study 2a's change with the experience attributes
and the statement about independent testing alone against no information (the analysis of each piece of information
alone; both from Study 2a's `results/all-models/per_model.csv`); Study 2a's effect of the fictitious name with no retrieved reviews (Study
2a's `results/retrieval/all-models/per_model.csv`); and Study 2b's familiar product against the product with the
fictitious name at the same price (Study 2b's `results/all-models-eq1/per_model.csv`). Each run writes `results/<test>/numbers.json`: the models in the
predicted direction, the spread between models (tau, I-squared and the Q test), the prediction interval for a new
model, and the six features; `results/SUMMARY.md` sets the runs side by side.

## The long tables in full

The Web Appendix prints the first rows of each of these tables and names its file here; the file holds every row, with the cells as the table prints them.

| File | What it holds |
|---|---|
| `results/tables/variation-of-each-estimate-between-models.csv` | how much each estimate of the paper varied between models |
| `results/tables/model-features-and-each-estimate.csv` | approximate tests of whether a model's features predict each estimate |
