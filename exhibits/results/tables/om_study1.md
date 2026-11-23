| Model | Effect, Study 1b's requests | Effect, requests without brand names or brand traces |
|:-------------------------------------------------|-------------------------:|-----------------------------:|
| Gemma 4 26B A4B (Google) | 13.8 | 16.2 |
| Gemma 4 31B (Google) | 11.8 | 12.7 |
| Granite 4.1 30B (IBM) | 8.8 | 11.2 |
| Marin 8B Instruct (Marin) | 8.5 | 10.2 |
| Qwen 2.5 32B Instruct (Alibaba) | 8.4 | 10.0 |
| Phi-4 (Microsoft) | 6.9 | 8.8 |
| Llama 3.1 8B Instruct (Meta) | 5.0 | 6.0 |
| Qwen3 30B A3B Instruct (Alibaba) | 4.8 | 6.0 |
| Ministral 3 14B Instruct (Mistral) | 4.0 | 5.4 |
| OLMo 3.1 32B Instruct (Allen AI) | 1.8 | 2.2 |
| All ten | 7.4 (4.2 to 11.4) | 8.9 (5.2 to 13.0) |

Table: Study 1b's Requests on Ten Models With Open Weights {#tbl:om-study1}

::: tnote
*Notes:* Effect: the percentage of recommendations away from the top-ranked product with brand names minus that percentage without them, in percentage points. The second column compares the requests with brand names with requests without brand names from which the text that still named a brand was removed. Intervals: a two-way cluster bootstrap over tables and models, 2,000 draws.
:::
