# Does a Longer Loan Term Cause Default? Evidence from Lending Club

A Bayesian causal analysis of whether taking a **60-month** instead of a **36-month** Lending Club loan raises the probability of default, adjusting for the borrower's **FICO** credit score.

Final project for *Foundations of Data Science* (NYU, Fall 2026) by **Kavish Rajpopat, Abhigam Shah and Shengda Wang**.

## Question

Borrowers who choose 60-month loans default more often, but they also tend to have lower credit scores. We estimate the average treatment effect (ATE) of the loan term on default on the probability scale:

ATE = P(Default = 1 | do(Term = 60 months)) − P(Default = 1 | do(Term = 36 months))

**Causal model:** FICO → Term, FICO → Default, Term → Default. FICO is a confound, so the comparison is made within FICO bands.

## Approach

- **Data:** 10,000 loans sampled from 2012–2013 Lending Club loans of 16,000–35,000 USD that ended fully paid or charged off. Every loan in this window had finished by the end of the data, so every outcome is known.
- **Model A (adjusts for FICO):** Bernoulli likelihood, logit link, one intercept per Term × FICO-band cell (index-based categorical encoding, `alpha[term_idx, fico_idx]`), priors Normal(−2, 0.75). ATE by g-computation.
- **Model B (ignores FICO):** one intercept per term, used to measure the confounding bias.
- **Workflow:** prior predictive simulation, validation on simulated data with known parameters, posterior sampling with PyMC (NUTS), diagnostics (r_hat, ESS, rank plots), posterior predictive check.

## Results

| | Effect of a 60-month term on default | 89% HDI |
|---|---|---|
| Model A (adjusted for FICO) | **+13.2 percentage points** | 12.0 to 14.4 |
| Model B (ignores FICO) | +14.0 percentage points | 12.7 to 15.2 |

- The effect is positive in every FICO band, and ignoring FICO overstates it by 0.8 points (6%).
- The estimate is a **total effect**: it includes the higher interest rate charged on 60-month loans, and it may contain confounding that FICO does not capture (see Section 9 of the notebook).

## Repository contents

```
├── FDS_Final_Project_Rajpopat_Shah_Wang.ipynb   full analysis (code, results, write-up)
├── FDS_Final_Project_Rajpopat_Shah_Wang.pdf     PDF version of the notebook
├── data/
│   ├── lending_club_2012_2013.csv.gz            extract of the Kaggle file used by the notebook
│   ├── loans_sample.csv                         10,000-loan analysis sample (made in Section 5)
│   └── raw/                                     place for the full Kaggle file (not included, not needed)
├── environment.yml                              conda environment
└── proposal/                                    project proposal
```

## How to run

1. Create the environment (first time only), then activate it and start Jupyter:
   ```
   conda env create -f environment.yml
   conda activate fds-project
   jupyter lab
   ```
2. Open `FDS_Final_Project_Rajpopat_Shah_Wang.ipynb` and run all cells (about 5 minutes).
3. All data needed is in `data/`. The full 1.6 GB Kaggle file is not needed: Section 5 reads `data/lending_club_2012_2013.csv.gz`, the 8 columns and 2012–2013 loans we use (see `data/raw/README.md`).

## Data source and reference

- Lending Club loan data 2007–2018, Kaggle: https://www.kaggle.com/datasets/wordsforthewise/lending-club
- Hertzberg, A., Liberman, A., & Paravisini, D. (2018). Screening on loan terms: Evidence from maturity choice in consumer credit. *The Review of Financial Studies*, 31(9), 3532–3567.
