# Gradient Boosting Mastery Series

A 5-part, glass-box progression covering every major boosting family asked in Data Science and ML Engineering interviews — from Bagging vs. Boosting fundamentals all the way to a live 5-way head-to-head benchmark.

## Study Order

| # | Notebook | Core Focus | Key Glass-Box Proof |
|---|---|---|---|
| 1 | [01-boosting-foundations-and-adaboost.ipynb](./01-boosting-foundations-and-adaboost.ipynb) | Bagging vs. Boosting, Bias–Variance, **AdaBoost** | From-scratch AdaBoost + proving Exponential Loss sensitivity to label noise |
| 2 | [02-gradient-boosting-gbm-from-scratch.ipynb](./02-gradient-boosting-gbm-from-scratch.ipynb) | **Gradient Boosting (GBM)** — Function-Space GD | From-scratch GBM Regressor & Binary Classifier (Log-Loss + Newton leaves) verified vs. `sklearn` |
| 3 | [03-xgboost-complete-mastery-guide.ipynb](./03-xgboost-complete-mastery-guide.ipynb) | **XGBoost** — 2nd-order ($g_i, h_i$), L1/L2/$\gamma$, Sparsity-Aware NaNs | From-scratch $w_j^*$ & Split Gain + live proof of native `NaN` vs. median imputation + built-in TreeSHAP |
| 4 | [04-lightgbm-complete-mastery-guide.ipynb](./04-lightgbm-complete-mastery-guide.ipynb) | **LightGBM** — Leaf-wise, Histogram subtraction, GOSS, EFB, Fisher Categoricals | From-scratch GOSS + native category vs. OHE + `num_leaves` overfitting curve |
| 5 | [05-catboost-and-head-to-head-comparison.ipynb](./05-catboost-and-head-to-head-comparison.ipynb) | **CatBoost** (Ordered TS, Ordered Boosting, Oblivious Trees) + **5-Way Benchmark** | From-scratch Ordered Target Statistics leakage proof + live 5-model benchmark & Master Decision Matrix |
