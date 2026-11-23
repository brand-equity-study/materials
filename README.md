# Machine-Based Brand Equity: data and code

This package contains the materials, the data and the code behind every number of the paper "Machine-Based Brand Equity"
and its Web Appendix. We first list the studies and their folders, then say how to run the analyses again, what the
package does not contain, the software that it needs, how this review copy differs from the public deposit, and the
licence.

## The studies and their folders

Each study of the paper has its own folder with the same parts: `materials/` (what the models or the participants
saw), `data/` (their responses), `code/` (the analysis) and `results/` (the files that the code writes), with a
`README.md` that says what the study did and which file contains what. A study's `results/tables/` contains each long
table of the Web Appendix in full, as a CSV file named for what the table shows; the Web Appendix prints the first rows
of such a table and names its file. Each `data/` folder, and each `materials/` folder
that contains data, has a `FILES.csv` that lists every file with its number of rows and the SHA-256 of its uncompressed
text. `DATA-DICTIONARY.md` gives what every column of every data file holds.

| Folder | The study in the paper |
|---|---|
| `study1a-tables-with-one-optimal-product/` | Study 1a: whether a fictitious name on the optimal product lowers how often models recommend it, when the product is better on every search attribute (specifications and price) |
| `study1b-64-models-on-34-tables/` | Study 1b: the same comparison over every model that we tested, and under requests that people typed |
| `study1c-product-feeds-and-a-store-search/` | Study 1c: the products as a store lists them, and a store that the model searches itself |
| `study2a-experience-attributes-stated-for-every-product/` | Study 2a: three experience attributes (failure rate, warranty and time on the market) stated for every product, and reviews retrieved for every product; also the estimates over every model of Studies 1a, 2a and 2b |
| `study2b-how-much-a-familiar-brand-is-worth/` | Study 2b: the familiar product against an otherwise identical product with a fictitious name at the same price, and the price discount that offsets the fictitious name |
| `study3a-pages-about-new-brands/` | Study 3a: models trained on pages about new service brands and new product brands, with brand exposure alone or with positive or negative associations |
| `study3b-brand-knowledge-and-training-text-in-released-models/` | Study 3b: what released models know about each brand (brand awareness and image), the stages of training, and the passages of OLMo 2's training text that name each brand |
| `study4-peoples-choices-after-a-recommendation/` | Study 4: people's choices after an AI shopping assistant's recommendation |
| `s1-coffee-makers/`, `s2-earbuds/`, `s3-a-warning-and-a-comparison-table/` | Supplemental Studies S1 to S3: fixed recommendations beside a product table |
| `s4-people-and-language-models-as-advisors/` | Supplemental Study S4: people's choices against the models' on the same tables |
| `how-the-models-differed/` | how much the models differed in each test, and which features of a model predict its estimate |
| `web-appendix-analyses/` | the analyses that the Web Appendix reports in full: for each brand and across releases, each piece of information alone, and inside the model |
| `common/` | the code that several studies run: the identification of a response's letter, the analysis of the tables, the builder of every prompt |
| `models/` | every model: its identifier, how it was reached, its settings and its features |
| `computing/` | every run on the university computing cluster, with its GPU type and hours |
| `exhibits/` | the code that writes every table and draws every figure of the paper and its Web Appendix from the results files |
| `environment/` | the Python packages that the code needs |
| `web-appendix-full-text/` | the parts of the Web Appendix that it gives in full here rather than in its pages (its texts cite each file by name) |

The studies of models rest on 3,482,015 model responses from 74 models of 15 developers, and the studies of people on
4,346 participants (Study 4 and Supplemental Studies S1 to S4).

## Running the analyses again

Install Python 3.13 and the packages in `environment/requirements.txt`, in a new environment, and run `run_all.py` from
this folder:

```bash
python -m venv brand-equity
source brand-equity/bin/activate        # on Windows: brand-equity\Scripts\activate
pip install -r environment/requirements.txt
python run_all.py
```

`run_all.py` works in three steps. It first checks every file listed in a `FILES.csv` (that it exists, contains the
listed number of rows and has the listed SHA-256). It then runs each study's scripts in order; each script rewrites its
result files. Last, it compares every value in each new result file with the result file released in the package; a
difference is printed with its key and both values, and the command ends with status 1. Two floats count as equal
within a relative 1e-9, the difference that the same sums in another order give. A group of scripts can be run alone
(`python run_all.py --study 3`; the five groups are named when `run_all.py` starts), and `python run_all.py
--check-data` only checks the data files. Every script can also be run on its own from this folder. The whole run takes
about 6 hours on a desktop computer with 8 processor cores. Most of it is Study 2b's measure of each brand
(`python run_all.py --study 2b`), whose analysis takes about 52 minutes for each of its 32 models with open weights on
one core and runs one model on each core but two. Every other group takes about 60 minutes in all: Study 3b's
questions about each brand take about 25 minutes, its training text about 15, the analyses of Study 3a's second design
about 6, S4's bootstrap about 2, and every other study a few minutes. No
network access, account or key is needed. Collecting the responses again needs the models themselves; each study's README gives the settings, and
`models/models.csv` says how each model was reached.

`python exhibits/code/make_exhibits.py` writes the paper's tables and draws its figures (`exhibits/README.md`). The
tables need only the packages above. The figures also need the packages in `environment/requirements-figures.txt`
(`pip install -r environment/requirements-figures.txt`) and Google Chrome, which Playwright uses to print the figures
that are drawn in HTML to PDF (`python -m playwright install chrome` installs Chrome where it is missing). The figures'
font, Fira Sans, is in `exhibits/fonts/` with its license (the SIL Open Font License, `OFL.txt`).

## What the package does not contain

`WITHHELD.md` lists what is not in the package and why: the participants' own words in Study 4 and S1 to S4, the
trained models of Study 3a, and the corpus's conditions that the paper does not use.

## Software and hardware

The results were produced with Python 3.13.12, numpy 2.4.4, pandas 3.0.2, pyarrow 26.0.1, scipy 1.17.1 and
statsmodels 0.14.6, on a desktop computer with Windows 11, an Intel Core Ultra 7 265 processor (20 cores) and 127 GB of
memory. Every random draw is seeded, so a run on the same system writes the same values, and every path is made from
the package's own folder, so the package can sit in any folder. On Linux (Ubuntu 24.04.5 LTS with Python 3.13.18 and
the same packages), the P values of the analysis of how the models differed agree with the released ones to about
seven digits, because the linear algebra libraries differ; in the check of Study 3b's brand audit that keeps only the
reliable models (the folders of `how-the-models-differed/results/` whose names begin with study2d), the values differ slightly
more, and one count differs (12 models above zero against 13 for typicality). No number that the paper prints changes.
The models with open weights were run, and the trained versions were trained and scored, on a university computing
cluster; `computing/gpu_jobs.csv` lists every run with its GPU type, its GPU hours and its final state.

## Numbers that come from a model's judgment, not from code

The rules of `study1b-64-models-on-34-tables/materials/attribute_rulings.csv` and the list of `study1b-64-models-on-34-tables/materials/names_hidden_leaks.csv` were
written by a language model, Claude Opus 5.5, and checked by a second, separate run of Claude Opus 5.5 that had not
written them (the Web Appendix describes both). The counts of what the two found are in the paper, but no script makes
them. The two files in the package are the files as they stood after the check.

## The review copy

This copy of the package is for anonymous review. It differs from the public deposit that follows acceptance in the
places below, each marked where it occurs, and each is restored in that deposit:
- In the five survey files (each supplemental study's and Study 4's `materials/survey.qsf`), the consent form's
  investigator name, university, school, e-mail addresses and telephone numbers are replaced by "[... removed for
  blind review]"; the survey platform's account fields are empty, and each survey has a neutral identifier.
- In the chat study's code and its survey file, the web address of the chat service is replaced by "[chat service
  address removed for blind review]", because it held a personal name.
- In the preregistrations of Study 4 and S1 to S4, the passages that describe the 30-model corpus, and in S4's the
  title's project name, the author line and the corpus's size, are marked as removed.
- In the descriptions of the analyses, the words that name the project's teams, a person, an internal tool, the project's task list, a version of its code and
  paths in the project's repository are replaced by "[... removed for blind review]", each saying what kind of word it
  replaced.
- `models/answers-and-models-counted.json` gives the totals only (the number of model answers and the numbers of
  models and developers); the public deposit gives the counts by study and group.
- In the comments of Study 3a's training scripts, the computing cluster's name and a task's number are replaced by
  "[... removed for blind review]"; the rest of each script is the code that trained the models.
- In the warning shown to the participants of S3, only the number of recommendations is replaced by "[number removed
  for blind review]"; the public deposit shows the warning as participants saw it.
- In the corpus rows of Study 1b, each response's recorded trial identifier is replaced by a neutral identifier made
  from the row's position in the corpus file, and every participant and response identifier of Study 4 and S1 to S4 is
  neutral (`P00001` for a participant, `R00001` for a survey response, `S00001` for a visit from the participant
  platform and `C00001` for a chat).
- The records of how the open models were run leave out the computing cluster's node and the scheduler's number.
- The public deposit of the 30-model corpus is cited as "[public deposit, cited after review]". Its record, its DOI and its authors' names are left out of every file of this
  copy and are restored after review.

## Licence

The code is released under the MIT licence and the data and materials under CC BY 4.0 (`LICENSE`). The product tables
name real brands and products, whose names belong to their owners. The base models of Study 3 and the public
checkpoints keep their own licences.
