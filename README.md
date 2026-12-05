<div align="center">

# CISC7204 — Assignment 01: from a CSV to a model I can defend

**Twelve notebooks covering data import, wrangling, exploratory analysis, regression,
regularisation and cross-validated model selection.**

[![Python](https://img.shields.io/badge/python-3.11-3776ab?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Notebooks](https://img.shields.io/badge/notebooks-12-f37626?style=flat-square&logo=jupyter&logoColor=white)](notebooks/)

[Portfolio write-up](https://miowengkei.github.io/data-science-portfolio/assignment-01.html)

</div>

---

## What is here

Five teaching modules of the CISC7204 data science course, each with a guided laboratory
and an unguided practice laboratory, plus a practice project and a final project. The
notebooks are executed, with their outputs left in place, so the figures and scores are
visible without running anything.

The arc is deliberate: the first four modules are about *getting the data right*, the last
two are about *not fooling yourself* when you fit a model.

| # | Notebook | Topic |
|---|---|---|
| 01 | [`01-importing-datasets`](notebooks/01-importing-datasets.ipynb) | Reading CSV with and without headers, dtype control, first inspection |
| 02 | [`02-importing-datasets-laptops`](notebooks/02-importing-datasets-laptops.ipynb) | The same workflow, unaided, on laptop pricing |
| 03 | [`03-data-wrangling`](notebooks/03-data-wrangling.ipynb) | Missing values, `replace`, `astype`, binning a continuous price |
| 04 | [`04-data-wrangling-practice`](notebooks/04-data-wrangling-practice.ipynb) | Deciding the imputation rule myself |
| 05 | [`05-exploratory-data-analysis`](notebooks/05-exploratory-data-analysis.ipynb) | Correlation, `groupby`, box plots, pivot tables |
| 06 | [`06-eda-laptops`](notebooks/06-eda-laptops.ipynb) | Descriptive statistics on a second dataset |
| 07 | [`07-model-development`](notebooks/07-model-development.ipynb) | Simple and multiple regression, polynomial features, R² and MSE |
| 08 | [`08-model-development-practice`](notebooks/08-model-development-practice.ipynb) | Fitting and interpreting a price model |
| 09 | [`09-model-evaluation`](notebooks/09-model-evaluation.ipynb) | Train/test split, cross-validation, overfitting, Ridge, Lasso |
| 10 | [`10-model-evaluation-practice`](notebooks/10-model-evaluation-practice.ipynb) | Choosing a model on held-out data |
| 11 | [`11-final-project-king-county`](notebooks/11-final-project-king-county.ipynb) | **Final project**: house prices in King County, Washington |
| 12 | [`12-practice-project-insurance`](notebooks/12-practice-project-insurance.ipynb) | The same pipeline on medical insurance charges |

## The final project

A real-estate trust wants to buy residential property in King County and needs to know
what drives price. The data are 21,613 sales from 2014–2015 with 21 attributes; the target
is heavily right-skewed because a small number of waterfront estates sit far above the
median.

- **Target transformation.** Modelling `log(price)` rather than `price` centres the
  residuals and changes the reading of every coefficient from "adds *x* dollars" to
  "multiplies price by *e*ˣ".
- **Feature engineering.** `sqft_living` dominates; `waterfront`, `lat` and `floors` carry
  real signal; `zipcode` alone is close to noise once location is in the model.
- **Regularisation.** Ridge and Lasso are compared by cross-validation; Ridge on the log
  target reaches a test **R² ≈ 0.70** on 3,242 held-out homes (18,371 training).
- **Interpretation.** The deliverable is a ranked set of drivers a non-modeller can act on,
  not a leaderboard score.

## Three habits this assignment installed

1. **Inspect before you transform.** `floors` contains 1.5 and 2.5 — a model that assumes
   integers will quietly round them away.
2. **Regularise, then read the coefficients.** Ridge and Lasso do not only improve the
   score; they tell you which features are redundant.
3. **A test score is a claim about the future.** A cross-validated mean with a spread is
   weaker, more useful and more honest than a single best number.

## Layout

```
.
└── notebooks/     # 12 executed notebooks + the small CSV inputs they read
```

The lab CSVs sit beside the notebooks rather than in a separate `data/` folder, so the
relative paths in the executed notebooks still resolve after cloning.

## Running

```bash
python -m venv .venv && source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter lab            # open any notebook in notebooks/
```

The notebooks read their CSVs from the same folder, so they run from a fresh clone with no edits.

Course: CISC7204 Data Science, University of Macau, 2026. Author: MIO WENG KEI (MC564464).

Notebook text is based on the course laboratory templates; the analyses, answers and
interpretations are my own. Data: King County house sales (public), IBM Skills Network
practice datasets.
