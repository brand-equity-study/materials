# Supplemental Study S4: People and Language Models as Advisors

This folder contains the materials, data and code of Supplemental Study S4, which compares people's choices with the models' choices on the same product
tables and the same statements of what a shopper wants. We first describe the design, then the data, and last the
analysis.

## Design

Participants recruited on Prolific saw one of five product tables of the corpus, those on which the models most often
passed over the optimal product, with a friend's statement of the attributes that the friend cares about (in words, in
numbers or none), and either recommended a product to the friend or chose one for themselves. Their rate of choosing
the optimal product is compared with the models' rate on the same tables and statements. The study was preregistered at
https://aspredicted.org/pv9ws7.pdf (an anonymous copy); the text is in `materials/preregistration.md`.

## Data

`data/S4_advisors.csv` contains the 1,209 finished surveys; the analysis keeps the 1,200 approved submissions, then
applies the preregistered exclusions (1,182 kept). `data/S4_model_arm.json` contains the models' rates on the study's
five tables and statements, derived from the corpus of Study 1b. The participants' own words are withheld
(`WITHHELD.md`); `suspicion_mentions_brand` records the one fact of the closing answer that the analysis uses.
`data/disclosure-codes/codes.csv` contains the blinded coding of the explanations of non-optimal choices: 232 explanations
by participants and 570 by models on the same tables and levels, each coded by five or more raters on Prolific, blind
to who wrote it, for a false feature claim (C1) and a brand admission (C2); the explanations themselves are withheld.

## Analysis

`code/s4_advisors.py` runs the preregistered analysis: the people's rate of choosing the optimal product against the
models' rate, tested by a wild cluster bootstrap over the 30 models (seed 20260701, 100,000 draws), with the
preregistered robustness checks, the bound on demand effects, the believability measure and the secondary tests. It
also runs the preregistered second prediction, the same test within each role (advising a friend, choosing for
oneself), and the third, Fisher's exact tests, one-sided, of the participants' rates of false feature claims and brand admissions among
non-optimal choices against the models' rates, each code the most common of an explanation's first five ratings when
three or more agree. It writes `results/numbers.json` and takes about four minutes.
