# Master Plan — Parallel ML Basics Notebook Creation

This document is the **execution guide** for building the entire `ml_basics` curriculum using parallel AI agents defined in `.agent/agents/`.

## Scope & Sources of Truth

Every notebook synthesizes:

1. **Official `scikit-learn` Documentation** — [`https://scikit-learn.org/stable/user_guide.html`](https://scikit-learn.org/stable/user_guide.html) (authoritative API, best practices, and leakage-free `Pipeline` patterns)
2. **Core ML Theory** — Statistical learning principles (bias-variance tradeoff, regularization, cross-validation, ensemble theory, optimization)
3. **NumPy / pandas / matplotlib** — Clean, vectorized, deterministic implementations and visual diagnostics

---

## Pedagogical Standard: Verbose, Intuitive & Mathematically Clear

Every notebook must teach like a senior ML engineer / educator mentoring a practitioner—never a terse API wrapper demo:

- **Intuition Before Math, Math Before API:** Explain *what* problem the algorithm solves, *why* it works geometrically/statistically, show the key equation(s) in LaTeX, and *then* implement it in Python.
- **Deterministic & Self-Contained Offline:** Never rely on live internet downloads (`fetch_openml`, `fetch_california_housing` without local fallback). Use `sklearn.datasets` built-in loaders (`load_iris`, `load_wine`, `load_breast_cancer`, `load_diabetes`, `make_classification`, `make_regression`, `make_moons`, `make_blobs`) or tracked CSVs in `data/sample/` with explicit seeds (`random_state=42` / `np.random.default_rng(42)`).
- **Zero Data Leakage:** Always demonstrate proper train/test splitting and `Pipeline` / `ColumnTransformer` usage.
- **Visual Diagnostics:** Include clear, labeled `matplotlib` plots (decision boundaries, learning curves, residual plots, ROC/PR curves, elbow/silhouette charts, feature importances).
- **Common ML Pitfalls:** Highlight leakage, unscaled features, accuracy paradox on imbalanced data, overfitting hyperparameters to the test set, etc.
- **2–3 Practice Exercises + Reference Solutions:** Warm-up → Applied → Challenge, each with a starter cell (`# Your code here`), followed by a `---` separator and runnable, verified `## Solutions` (with `assert` / `np.isclose` checks) at the bottom.
- **Deterministic Execution:** Every notebook must run cleanly top-to-bottom offline (`jupyter nbconvert --to notebook --execute --inplace <notebook>.ipynb`) with zero errors.

---

## Parallel Agent Execution Model

### Team Roles (`.agent/agents/`)

| Agent | Spec File | Responsibility |
|---|---|---|
| **Coordinator** | [`.agent/agents/coordinator.md`](../.agent/agents/coordinator.md) | Creates the wave branch from `develop`, splits the module into non-overlapping notebook briefs, dispatches parallel `ml-expert` agents, runs `notebook-reviewer`, updates indexes (`notebooks/README.md`, this plan), and opens the PR into `develop`. |
| **ML Expert** (×3–4 in parallel) | [`.agent/agents/ml-expert.md`](../.agent/agents/ml-expert.md) | Authors 1–2 assigned notebooks in depth, verifying clean offline top-to-bottom execution, and reporting back to the Coordinator. |
| **Notebook Reviewer** | [`.agent/agents/notebook-reviewer.md`](../.agent/agents/notebook-reviewer.md) | Audits finished notebooks for conceptual clarity, zero data leakage, math accuracy, visual quality, exercises/solutions, and clean execution before PR creation. |

### Zero-Conflict Parallelism Rules

1. **One Branch per Module Wave:** Always branch from an up-to-date `develop` (e.g., `feat/module-01-ml-foundations`).
2. **Disjoint File Ownership:** Each parallel `ml-expert` agent writes **only** its assigned `.ipynb` file(s).
3. **Single Index Writer:** Only the **Coordinator** updates shared files (`notebooks/README.md`, `docs/notebook-creation-plan.md`, `README.md`) after all parallel workers finish.
4. **PR per Wave:** Merge each completed, QA-verified module into `develop` via Pull Request (`--base develop`). Once all waves are verified in `develop`, open a release PR from `develop` to `main`.

---

## Module-by-Module Execution Plan (8 Waves · 30 Notebooks)

### Wave 1 — Module 01: ML Foundations & Data Prep (`notebooks/01_ml_foundations_and_data_prep/`)
- **Branch:** `feat/module-01-ml-foundations`
- **Suggested Parallel Split:** 4 ML Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_ml_problem_framing_and_workflow.ipynb` | Supervised vs. unsupervised tasks, features vs. targets, `scikit-learn` estimator API (`fit`, `predict`, `transform`), `DummyClassifier`/`DummyRegressor` baselines |
| [ ] | `02_train_val_test_splits_and_data_leakage.ipynb` | Generalization, train/val/test splits, stratified & time-based splitting, demonstrating target/preprocessing leakage and how to prevent it |
| [ ] | `03_missing_values_and_imputation.ipynb` | Diagnosing missingness (MCAR/MAR/MNAR), `SimpleImputer`, `KNNImputer`, `add_indicator=True`, avoiding leakage during imputation |
| [ ] | `04_feature_scaling_and_categorical_encoding.ipynb` | `StandardScaler`, `MinMaxScaler`, `RobustScaler`, `OneHotEncoder` (`handle_unknown="ignore"`), `OrdinalEncoder`, when scaling matters vs. trees |

---

### Wave 2 — Module 02: Regression Models (`notebooks/02_regression_models/`)
- **Branch:** `feat/module-02-regression-models`
- **Suggested Parallel Split:** 4 ML Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_linear_regression_and_gradient_descent.ipynb` | Linear model equation, MSE loss, normal equation vs. batch/SGD gradient descent implemented from scratch in NumPy, `LinearRegression` |
| [ ] | `02_polynomial_regression_and_bias_variance.ipynb` | `PolynomialFeatures`, underfitting vs. overfitting, empirical bias-variance tradeoff visualization |
| [ ] | `03_regularization_ridge_lasso_elasticnet.ipynb` | L2 (Ridge) vs. L1 (Lasso) vs. ElasticNet penalties, geometric intuition, regularization paths, `RidgeCV` / `LassoCV` |
| [ ] | `04_regression_metrics_and_residual_diagnostics.ipynb` | MAE, MSE, RMSE, $R^2$, MAPE, residual-vs-predicted plots, Q-Q plots, outliers & heteroscedasticity |

---

### Wave 3 — Module 03: Classification Models (`notebooks/03_classification_models/`)
- **Branch:** `feat/module-03-classification-models`
- **Suggested Parallel Split:** 4 ML Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_logistic_regression_and_decision_boundaries.ipynb` | Sigmoid, log-odds, binary cross-entropy, regularization `C`, multiclass softmax, plotting 2D decision boundaries |
| [ ] | `02_knn_and_naive_bayes.ipynb` | Non-parametric k-NN, Euclidean/Manhattan distance, scaling necessity, curse of dimensionality, Gaussian & Multinomial Naive Bayes |
| [ ] | `03_support_vector_machines_and_kernels.ipynb` | Maximum-margin intuition, support vectors, soft margin `C`, kernel trick (linear, polynomial, RBF `gamma`) |
| [ ] | `04_classification_metrics_roc_pr_and_calibration.ipynb` | Confusion matrix, Precision, Recall, F1, ROC curve & AUC, Precision-Recall curve & AP, log-loss & calibration curves |

---

### Wave 4 — Module 04: Evaluation, Validation & Pipelines (`notebooks/04_evaluation_validation_and_pipelines/`)
- **Branch:** `feat/module-04-evaluation-and-pipelines`
- **Suggested Parallel Split:** 4 ML Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_cross_validation_strategies.ipynb` | K-Fold, `StratifiedKFold`, `GroupKFold`, `TimeSeriesSplit`, `cross_val_score` / `cross_validate`, nested CV |
| [ ] | `02_sklearn_pipelines_and_column_transformer.ipynb` | `Pipeline`, `make_pipeline`, `ColumnTransformer`, custom `BaseEstimator`/`TransformerMixin`, preventing leakage in CV |
| [ ] | `03_hyperparameter_tuning_grid_and_random_search.ipynb` | `GridSearchCV`, `RandomizedSearchCV`, log-uniform distributions, inspecting `cv_results_`, refitting & avoiding test-set snooping |
| [ ] | `04_learning_curves_and_error_analysis.ipynb` | `learning_curve`, `validation_curve`, diagnosing high bias vs. high variance, slicing worst errors |

---

### Wave 5 — Module 05: Trees & Ensemble Methods (`notebooks/05_trees_and_ensembles/`)
- **Branch:** `feat/module-05-trees-and-ensembles`
- **Suggested Parallel Split:** 4 ML Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_decision_trees_and_pruning.ipynb` | Gini vs. Entropy splits, CART recursion, visualizing trees (`plot_tree`), `max_depth`/`min_samples_leaf` & `ccp_alpha` cost-complexity pruning |
| [ ] | `02_bagging_and_random_forests.ipynb` | Bootstrapping, bagging variance reduction, Random Forest `max_features`, Out-of-Bag (OOB) evaluation, `ExtraTrees` |
| [ ] | `03_gradient_boosting_xgboost_and_lightgbm.ipynb` | Stage-wise residual boosting, learning rate vs. tree count, `HistGradientBoostingClassifier`, XGBoost & LightGBM comparison |
| [ ] | `04_voting_and_stacking_ensembles.ipynb` | Hard vs. soft `VotingClassifier`, `StackingClassifier` with out-of-fold predictions, why diverse base learners win |

---

### Wave 6 — Module 06: Unsupervised Learning (`notebooks/06_unsupervised_learning/`)
- **Branch:** `feat/module-06-unsupervised-learning`
- **Suggested Parallel Split:** 4 ML Experts (`01`, `02`, `03`, `04`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_kmeans_clustering_and_evaluation.ipynb` | Lloyd's algorithm, K-Means++ initialization, Elbow (inertia) & Silhouette analysis, failure modes on non-spherical/unscaled clusters |
| [ ] | `02_hierarchical_clustering_and_dbscan.ipynb` | Agglomerative clustering, linkage criteria & dendrograms (`scipy.cluster.hierarchy`), DBSCAN (`eps`, `min_samples`, noise points) |
| [ ] | `03_pca_and_dimensionality_reduction.ipynb` | Covariance eigenvectors / SVD, cumulative explained variance, projection & reconstruction error, PCA inside a supervised `Pipeline` |
| [ ] | `04_anomaly_detection_isolation_forest.ipynb` | Unsupervised outlier detection: `IsolationForest`, `LocalOutlierFactor`, `OneClassSVM`, contamination tuning & precision/recall evaluation |

---

### Wave 7 — Module 07: Feature Engineering & Explainability (`notebooks/07_feature_engineering_and_explainability/`)
- **Branch:** `feat/module-07-feature-engineering-and-explainability`
- **Suggested Parallel Split:** 3 ML Experts (`01`, `02`, `03`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_feature_engineering_and_selection.ipynb` | Interaction terms, log/Box-Cox transforms, cyclical date features, `TargetEncoder`, filter/wrapper/embedded selection (`SelectKBest`, `RFE`, `SelectFromModel`) |
| [ ] | `02_imbalanced_classification_and_threshold_tuning.ipynb` | Accuracy paradox, `class_weight="balanced"`, precision-recall tradeoffs, `TunedThresholdClassifierCV` & business cost matrices |
| [ ] | `03_model_interpretability_permutation_and_shap.ipynb` | Impurity vs. `permutation_importance`, Partial Dependence Plots (`PartialDependenceDisplay`), global & local SHAP explanations |

---

### Wave 8 — Module 08: Neural Networks Intro (`notebooks/08_neural_networks_intro/`)
- **Branch:** `feat/module-08-neural-networks-intro`
- **Suggested Parallel Split:** 3 ML Experts (`01`, `02`, `03`)

| Status | File | Detailed Topics Covered |
|---|---|---|
| [ ] | `01_perceptron_and_mlp_from_scratch_numpy.ipynb` | Linear separability & XOR limitation, 2-layer MLP forward pass in pure NumPy, shapes & matrix multiplication |
| [ ] | `02_backpropagation_and_activation_functions.ipynb` | Chain rule & backprop implemented from scratch in NumPy, ReLU/Sigmoid/Tanh derivatives, vanishing gradients, He/Xavier initialization |
| [ ] | `03_training_mlps_regularization_and_early_stopping.ipynb` | `MLPClassifier` & `MLPRegressor` in a scaled `Pipeline`, Adam vs. SGD, `alpha` (L2), `early_stopping=True`, loss curves |
