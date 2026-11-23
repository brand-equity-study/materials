# Supplemental Study S3: A Warning and a Comparison Table

This folder contains the materials, data and code of Supplemental Study S3, which tests whether a warning or a comparison table reduces how often people
follow a recommendation of a well-known brand. We first describe the design, then the data and the analysis.

## Design

Every participant, recruited on Prolific, received the recommendation of a well-known brand's product beside a product
table, alone (BiasedAI), after a warning that AI shopping assistants tend to recommend well-known brands
(BiasedAI_Inoculation), or with the products' specifications set side by side (BiasedAI_SpecExposed), and chose one.
The study was preregistered at https://aspredicted.org/xu5az3.pdf (an anonymous copy); the text is in
`materials/preregistration.md`.

## Data and analysis

`data/S3_warning.csv` contains every response (824); the analysis applies the preregistered exclusions. The analysis is
Study 4's script, `study4-peoples-choices-after-a-recommendation/code/analyze.py S3`, which writes its results into
Study 4's `results/numbers.json` under `S3_warning`. `materials/` contains the survey file, the messages of each
condition, the preregistration and the codebook. In the warning, the number of recommendations is marked as removed
for review (see the top README); the participants' own words are withheld (`WITHHELD.md`).
