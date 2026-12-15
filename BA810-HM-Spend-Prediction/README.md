# Predicting Next-30-Day Customer Spend at H&M
**BA810 Supervised Machine Learning, Team B1-05 (Phase II)**

![Python](https://img.shields.io/badge/Python-3-blue) ![scikit--learn](https://img.shields.io/badge/scikit--learn-models-F7931E) ![LightGBM](https://img.shields.io/badge/LightGBM-Tweedie-9ACD32) ![XGBoost](https://img.shields.io/badge/XGBoost-boosting-EB5B2D)

> **In one line:** For every active H&M customer, we predict how much they will spend in the next 30 days, so marketing can decide who to target. Our tuned LightGBM model's top 10% of customers capture **44.8% of next-month revenue**, about 4.5× a random pick.

**Team:** Aashna, Saleha, Ricardo, Vicky

## Problem
For each customer who bought at least once in the 365 days before a cutoff date, predict `spend_30d`: total spend in the 30 days after the cutoff (0 if they don't buy). This is a regression problem with one row per customer per cutoff. The target is zero-inflated and long-tailed: most customers spend nothing, a few spend a lot.

## Data
Kaggle [H&M Personalized Fashion Recommendations](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) (2022): 31.8M transactions (Sep 2018 to Sep 2020), 1.37M customers, 105K articles. Prices are rescaled by H&M, so spend is in rescaled units, not currency.

## Approach
- **Features:** RFM (recency, frequency, monetary) over several look-back windows, split by department, garment group, channel and month, plus behavioural features (378 numeric features).
- **Feature selection:** correlation filter, then kept the 126 features chosen by at least two of SelectKBest, Lasso, LightGBM importance and RFECV.
- **Validation:** time-based split (the last monthly cutoff, Aug 2020, is the test set) and customer-grouped 5-fold CV, so no future data or same customer leaks across folds.
- **Models:** naive and null baselines, OLS/Ridge/Lasso/ElasticNet (log target), kNN, SVR, Decision Tree, Random Forest, XGBoost, LightGBM (L2 and Tweedie), plus a two-part model (will they buy × how much).
- **Tuning:** randomized, halving and Bayesian search (no grid search).

## Key Results (test month)

| Model | RMSE | MAE | R² |
|---|---|---|---|
| **LightGBM (Tweedie), tuned** | **0.0997** | 0.0428 | **0.201** |
| Random Forest, tuned | 0.0998 | | |
| XGBoost, tuned | 0.1002 | | |
| Ridge / Lasso (log target) | 0.1074 | **0.0347** | |
| Predict training mean | 0.1116 | | |
| Naive "same as last month" | 0.1220 | | |

- The tuned tree ensembles are effectively tied; LightGBM was chosen because it had the lowest CV RMSE.
- **Ranking matters more than R² here:** the top predicted decile captures 44.8% of next-month revenue vs 31.1% for the naive rule.
- The two-part model came very close (top-10% capture 44.4%) but did not beat the single Tweedie model, so the simpler model was kept.
- Test error is higher than CV error because August 2020 spend was more volatile (COVID-era shift online).

## Files
- `BA810-B1-05-HM-Spend-Prediction.ipynb`: the full notebook (EDA, feature engineering, selection, model comparison, tuning, test evaluation, interpretation and limitations). It downloads the data from Google Drive with `gdown`, so it runs in Colab without manual uploads.
