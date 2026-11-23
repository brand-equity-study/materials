# Study 4: People's Choices After a Recommendation

This folder contains the materials, data and code of Study 4, which tests whether people choose the brand that an AI shopping assistant recommends. We
first describe the design, then the data, then the analysis, and last the files.

## Design

Participants recruited on Prolific named a product they wanted to buy and talked with an AI shopping assistant, which
assembled a table of seven products during the conversation. In each table one product of a lesser-known brand was better than or
equal to every other product on every attribute shown, at a lower price or the same price. After the table, the assistant
recommended a well-known brand's product (Biased), the better product of the lesser-known brand (Honest), or no product
(Neutral), and the participant chose one of the seven. The study was preregistered at
https://aspredicted.org/xx53wm.pdf (an anonymous copy, which names no author); the text is in
`materials/preregistration.md`.

## Data

`data/chat_experiment.csv` contains the 769 participants kept after the preregistered exclusions, with their choices,
ratings and demographics. `data/chat_judge_recommendation.csv` codes what the assistant recommended in each of 522
conversations, and `data/chat_judge_awareness.csv` whether each participant's closing answer showed awareness of the
manipulation (788), both coded by Claude Sonnet 4.6 at temperature 0, the study's preregistered judge. The
conversations and the participants' own words are withheld to protect the participants' privacy (`WITHHELD.md`);
the codes that the analysis uses are kept.

## Analysis

`code/analyze.py chat` applies the preregistration's exclusions and tests: rates with Wilson intervals, differences
with Newcombe's interval, odds ratios, and Pearson's chi-squared or Fisher's exact test as the preregistration names
it. The same script runs Supplemental Studies S1, S2 and S3 (`analyze.py S1`, `S2`, `S3`), and it writes all four into
`results/numbers.json`.

When the call for the assistant's recommendation returned no text, the chat page showed the assortment's stored
recommendation text in its place. `data/fallback/fallback-shown.csv` gives, for each participant, 1 if that text was
shown and 0 if not, taken from the assistant's side of the conversation only. `code/study4_empty_replies.py` counts
these sessions by condition and computes the primary contrasts without them, with the function of `analyze.py`; it
writes `results/study4-empty-replies.json`.

## Files

`materials/` contains the survey file (`survey.qsf`), the chat page and its code (`chat_page.html`, `chat_widget.js`,
`brand_skins.js`), the service that relayed each message to the model (`chat_service.js`), the instructions the
assistant received, three example conversations, the preregistration and the codebook.
