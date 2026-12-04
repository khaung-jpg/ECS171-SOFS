# Predicting Developer Salaries from 16 Years of Stack Overflow Surveys

ECS 171 (Machine Learning), UC Davis, Fall 2026.
Team: Harshitha Sirigadha, Kadae Aung, Kyhara J. Crespin C.

We combine the Stack Overflow Developer Survey from 2011 to 2026 (386,701 respondents with a reported salary) into one dataset and predict log annual salary with regularized linear models: OLS, ridge, lasso, and the elastic net, including the rescaled version from Zou and Hastie (2005), *Regularization and variable selection via the elastic net*. We test two setups:

- **Run A (main):** train on 2011–2024, validate on 2025, test on 2026, to measure how well a model predicts a year it has never seen.
- **Run B (baseline):** random 70/15/15 split across all years.

A small Flask web app shows the final model making predictions for a new respondent.

## Setup

Python 3.10 or newer.

```bash
git clone https://github.com/khaung-jpg/ECS171-SOFS.git
cd ECS171-SOFS
pip install -r requirements.txt
```

## Quick start: reproduce the results from the committed cleaned data

The cleaned per-year files are already in the repo, so you can skip the raw download and the cleaning notebooks. Run these from the repo root, in order:

1. `03_combine_years.ipynb` → `combined/all_years.csv`
2. `04_fix_merged_data.ipynb` → `combined/all_years_fixed.csv`
3. `05_eda.ipynb` → EDA charts in `figures/`
4. `06_model_run_A.ipynb` and `07_model_run_B.ipynb` → Phases 3–7 (setup, split, imputation, encoding, tuning) for each run. Each saves `results/phase7_{A,B}.joblib` and `results/naive_vs_rescaled_{A,B}.png`.
5. `08_feature_selection.ipynb` → Phase 8. Set `RUN = "A"` in the second cell and run it, then set `RUN = "B"` and run it again. Saves `results/feature_selection_{A,B}.csv/.png`.
6. `09_test_and_interpret.ipynb` → Phase 9: scores the test sets once, compares Run A and Run B, and saves coefficient effects and the age curve to `results/`.
7. Web demo, see below.

Notes:
- `combined/` and `results/*.joblib` are not committed (they are large). The notebooks create them.
- Step 4 is the slowest: tuning takes about an hour per run.
- Steps 5 and 6 need the `results/phase7_*.joblib` files from step 4.

## Full pipeline: from the raw survey files

To rebuild the cleaned files yourself, first download the raw surveys (about 2 GB):

```bash
python download_data.py      # saves data/<year>/ for 2011–2026
```

Then run the two cleaning rounds for each group of years. Round 1 cleans each year on its own; round 2 maps the columns to the names shared across all years.

| Years | Round 1 | Round 2 | Output read by `03_combine_years` |
|---|---|---|---|
| 2011–2016 | `01_clean1_2011_2016/clean_{year}_canonical.ipynb` (one per year) → `canonical_{year}.csv` | `02_clean2_2011_2016.ipynb` (uses `Final canonical mapping.xlsx`) → `final_canonical_{year}.csv` | `premerge_cleaned_dataset/` |
| 2017–2021 | `01_clean1_2017_2021.ipynb` (uses `clean_survey.py`) → `data/clean/{year}_basic.csv` | `02_clean2_2017_2021.ipynb` (uses `harmonize.py`) → `data/harmonized/{year}_droppedcols.csv` | `data/harmonized/` |
| 2022–2026 | `01_clean1_2022_2026.ipynb` → `cleaned/survey_{year}_cleaned.csv` | `02_clean2_2022_2026.ipynb` → `cleaned_v2/survey_{year}_v2.csv` | `cleaned_v2/` |

Things to know when rerunning the cleaning:
- **2011–2016 round 1:** Jupyter runs these notebooks from inside `01_clean1_2011_2016/`, so they look for the raw file there. Copy the raw survey file next to the notebook as `{year}_results.csv` (the notebook also checks `data/{year}/results.csv`), then move the output `canonical_{year}.csv` into `clean_dataset/`.
- **2011–2016 round 2:** writes `final_canonical_{year}.csv` into `clean_dataset/`. Copy those files into `premerge_cleaned_dataset/`, which is where `03_combine_years` reads them.
- **2022–2026 round 2:** the notebook is set up for one year at a time. Change the year in `IN_FILE` and `OUT_FILE` at the top and rerun it for each year, 2022–2026.

After that, continue with step 1 of the quick start.

## Web demo

```bash
python 10_frontend/train_final.py --check   # optional: refits Run A, should print 522 columns and val RMSE ~0.678
python 10_frontend/train_final.py           # refits the rescaled elastic net on all years, saves 10_frontend/results/final_model.joblib
python 10_frontend/app.py                   # open http://127.0.0.1:5000
```

Needs `combined/all_years_fixed.csv` (quick start step 2). The form takes a 2026 respondent's answers, runs them through the same preprocessing as training (`10_frontend/salary_pipeline.py`), and shows the predicted salary, a typical range, and how much each answer moves the prediction. More detail in `10_frontend/README_demo.md`.

## Repository layout

| Path | Contents |
|---|---|
| `01_*`, `02_*` | Cleaning, round 1 and round 2, per group of years |
| `03_combine_years.ipynb`, `04_fix_merged_data.ipynb` | Merge all years; unify answers, salaries and currencies across years |
| `05_eda.ipynb` | Exploratory data analysis |
| `06_`–`09_*.ipynb` | Modeling: Run A, Run B, feature selection, test and interpretation |
| `10_frontend/` | Web demo |
| `download_data.py`, `clean_survey.py`, `harmonize.py` | Helper scripts used by the cleaning notebooks |
| `Final canonical mapping.xlsx` | Column mapping used by `02_clean2_2011_2016` |
| `clean_dataset/`, `headers_map/`, `premerge_cleaned_dataset/`, `data/harmonized/`, `cleaned/`, `cleaned_v2/` | Committed intermediate cleaned data |
| `figures/` | EDA charts |
| `old/` | Earlier versions of notebooks, kept for reference; not part of the pipeline |

## Data source

Stack Overflow Developer Survey, 2011–2026: https://survey.stackoverflow.co/ (raw files from the StackExchange/Survey GitHub archive, downloaded by `download_data.py`).
