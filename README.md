# ML Basics — Interactive Machine Learning Curriculum

A structured, hands-on repository for learning and mastering **Machine Learning fundamentals in Python** through executable **Jupyter Notebooks** and clean, reusable helper modules (`src/`).

Every notebook focuses on a specific ML algorithm, workflow, or mathematical concept—combining clear intuition, mathematical formulations (LaTeX), progressive runnable examples (`numpy`, `pandas`, `scikit-learn`, `matplotlib`), common pitfalls (such as data leakage and overfitting), and **2–3 practice exercises** (with verified reference solutions).

- **Primary References:** [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) · [NumPy Documentation](https://numpy.org/doc/stable/) · [pandas Documentation](https://pandas.pydata.org/docs/) · [An Introduction to Statistical Learning (ISLP)](https://www.statlearning.com/)

---

## Curriculum Overview

The curriculum is organized into **8 sequential modules (30 notebooks)** under [`notebooks/`](notebooks/README.md). See [`docs/curriculum.md`](docs/curriculum.md) for the full syllabus and [`docs/notebook-creation-plan.md`](docs/notebook-creation-plan.md) for the parallel execution plan.

| Module | Directory | Core Topics |
|---|---|---|
| **01. ML Foundations & Data Prep** | `notebooks/01_ml_foundations_and_data_prep/` | Supervised vs. unsupervised learning, train/val/test splits & data leakage, missing values & imputation, feature scaling & encoding |
| **02. Regression Models** | `notebooks/02_regression_models/` | Ordinary Least Squares & gradient descent, polynomial features & bias-variance tradeoff, Ridge/Lasso/ElasticNet regularization, regression metrics (MAE, RMSE, $R^2$) |
| **03. Classification Models** | `notebooks/03_classification_models/` | Logistic regression & decision boundaries, k-NN & Naive Bayes, Support Vector Machines (linear & kernel trick), classification metrics (Precision, Recall, F1, ROC-AUC, PR-AUC) |
| **04. Evaluation, Validation & Pipelines** | `notebooks/04_evaluation_validation_and_pipelines/` | K-Fold / Stratified / TimeSeriesSplit cross-validation, `Pipeline` & `ColumnTransformer`, hyperparameter tuning (`GridSearchCV`, `RandomizedSearchCV`), learning & validation curves |
| **05. Trees & Ensemble Methods** | `notebooks/05_trees_and_ensembles/` | Decision Trees (Gini, Entropy, pruning), Bagging & Random Forests, Gradient Boosting (`HistGradientBoosting`, XGBoost, LightGBM), Stacking & Voting ensembles |
| **06. Unsupervised Learning** | `notebooks/06_unsupervised_learning/` | K-Means & Elbow/Silhouette analysis, Hierarchical clustering & DBSCAN, PCA & variance explained, nonlinear projections (t-SNE / UMAP concepts) & anomaly detection |
| **07. Feature Engineering & Explainability** | `notebooks/07_feature_engineering_and_explainability/` | Feature creation, interaction & target encoding, feature selection (filter, wrapper, embedded), handling imbalanced datasets & threshold tuning, permutation importance & SHAP values |
| **08. Neural Networks Intro** | `notebooks/08_neural_networks_intro/` | Perceptron & MLP from scratch in NumPy (forward pass, activations, backpropagation), training MLPs with `scikit-learn` (`MLPClassifier`/`MLPRegressor`), regularization (early stopping, L2, dropout intuition) |

---

## Standard Notebook Structure

Every lesson notebook follows the guidelines in [`docs/notebook-template-guide.md`](docs/notebook-template-guide.md):

1. **Title, Learning Objectives & Official Docs Links** — Intuition, key takeaways, and direct links to `scikit-learn.org` / theory references.
2. **Conceptual Intuition & Mathematical Formulation** — Plain-language explanation of *what*, *why*, and *how* the algorithm works, with clean LaTeX equations.
3. **Guided Python Implementation & Visualizations** — Progressive, seeded, 100% offline runnable code cells (from scratch intuition → `scikit-learn` `Pipeline`) with labeled `matplotlib` plots.
4. **Common ML Pitfalls & Best Practices** — Data leakage, scaling before splitting, overfitting, class imbalance, and metric misuse.
5. **Practice Exercises (2–3 per notebook)** — Hands-on prompts with starter cells and verified reference solutions at the end.

---

## Repository Folder Structure

```text
ml_basics/
├── data/
│   ├── sample/                                            # Small tracked sample datasets for reproducible ML lessons
│   └── output/                                            # Git-ignored scratch outputs & saved models
├── docs/
│   ├── curriculum.md                                      # Full 8-module syllabus mapped to scikit-learn docs
│   ├── notebook-creation-plan.md                          # Parallel agent execution plan (8 waves, 30 notebooks)
│   ├── notebook-template-guide.md                         # Standard anatomy for every ML lesson notebook
│   └── git-workflow.md                                    # Branching & Pull Request workflow (main / develop / feature)
├── notebooks/
│   ├── 01_ml_foundations_and_data_prep/
│   ├── 02_regression_models/
│   ├── 03_classification_models/
│   ├── 04_evaluation_validation_and_pipelines/
│   ├── 05_trees_and_ensembles/
│   ├── 06_unsupervised_learning/
│   ├── 07_feature_engineering_and_explainability/
│   ├── 08_neural_networks_intro/
│   └── README.md
├── src/                                                   # Reusable, tested ML utility modules
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Quickstart

### 1. Create a Virtual Environment & Install Dependencies
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
*(Or with `uv`: `uv venv && source .venv/bin/activate && uv pip install -r requirements.txt`.)*

### 2. Launch JupyterLab
```bash
jupyter lab
```
Open any notebook under `notebooks/` and run cells top-to-bottom.

### 3. Verify a Notebook Executes Cleanly
```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/<module>/<notebook>.ipynb
```

---

## Git Workflow

This repository follows a two-branch model documented in [`docs/git-workflow.md`](docs/git-workflow.md):

- **`main`** — Stable, verified branch (last deployed/released state).
- **`develop`** — Active integration branch.
- **Feature branches** — Always branched from `develop` and merged back into `develop` via Pull Request. Once everything in `develop` is verified, open a Pull Request from `develop` to `main`.
