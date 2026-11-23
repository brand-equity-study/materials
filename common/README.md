# The code that several studies run

This folder contains the code that more than one study uses. We first list the modules that the analyses import, then
the code that made the product tables and their prompts.

## The modules that the analyses import

| File | What it does | Used by |
|---|---|---|
| `parse_answer.py` | identifies the letter that a response recommends: the letter alone on the first line, as the system prompt asks, or else a single product letter named in the response; `final_answer` removes reasoning that a model leaves in its output | every study of models |
| `analyze.py` | the analysis of the tables in Study 1a's design: the share of responses that chose the optimal product in every version, the loss from the fictitious name, the gain from a familiar name and the change with the experience attributes, with the primary test and Holm's correction | Studies 1a, 2a and 2b, the analysis of each piece of information alone, and Study 1b's pooled estimates |
| `common.py` | the corpus's files, labels and shared functions | Studies 1a and 1b, and the brand-level analysis |
| `decline.py`, `write_declines.py` | tells a decline (a response that recommends none of the products because of the products) from a response whose recommendation cannot be identified, and writes each model's choices, declines and responses with no recommendation that could be identified into a study's results | Studies 1c and 2a |

## The code that made the tables and prompts

`tables/` contains the code that wrote every prompt of Study 1a's design. `tables.py` renders a table from the corpus's
34 tables in `experiment/assortments.py`: the brand-revealing values listed in `scrub.py` are replaced in every
version, a product's name is its brand and a plain noun, and the optimal product's price follows the price ladder.
`dominance_key.py` gives the order of every displayed attribute. `dominant_sets.py` makes the strictly better version
of 30 tables. `gates.py` contains the checks that refuse a set of prompts (the analysis plans call the first three `gate a`, `gate b`
and `gate c`): the first recomputes dominance from each prompt, the second refuses any brand or model word in a
prompt without brand names, the third refuses a prompt that names the optimal product or the score that defined it,
and a last check keeps the versions of one table and trial identical except in what each version changes.
`build_items.py` renders and checks a set of prompts, and with the options in its first lines writes both sets of Study
1a's prompts again, record for record. `experiment/` contains the corpus's 34 tables and its conditions.
