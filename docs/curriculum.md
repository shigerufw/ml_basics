# ML Basics Curriculum Syllabus

This syllabus maps every planned lesson notebook (**8 modules, 30 notebooks**) to:
1. The [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) and API Reference
2. Core ML theory ([An Introduction to Statistical Learning (ISLP)](https://www.statlearning.com/))

For the full parallel execution plan, detailed subtopics, and progress tracking, see [`docs/notebook-creation-plan.md`](notebook-creation-plan.md).

Every notebook includes **verbose conceptual intuition & mathematical formulas (LaTeX)**, **progressive runnable Python implementations** (offline, seeded), **common ML pitfalls** (e.g., data leakage), and **2–3 practice exercises with verified solutions**.

---

## Module 01 — ML Foundations & Data Prep (`notebooks/01_ml_foundations_and_data_prep/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_ml_problem_framing_and_workflow.ipynb` | [Getting Started](https://scikit-learn.org/stable/getting_started.html) | Supervised vs. unsupervised vs. RL, estimator API (`fit`/`predict`/`transform`), baseline models |
| 02 | `02_train_val_test_splits_and_data_leakage.ipynb` | [`train_test_split`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html) | Holdout splits, stratification, temporal splits, how data leakage happens and how to prevent it |
| 03 | `03_missing_values_and_imputation.ipynb` | [Imputation](https://scikit-learn.org/stable/modules/impute.html) | MCAR/MAR/MNAR, `SimpleImputer`, `KNNImputer`, missing-indicator flags |
| 04 | `04_feature_scaling_and_categorical_encoding.ipynb` | [Preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html) | `StandardScaler`, `MinMaxScaler`, `RobustScaler`, `OneHotEncoder`, `OrdinalEncoder` |

---

## Module 02 — Regression Models (`notebooks/02_regression_models/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_linear_regression_and_gradient_descent.ipynb` | [Linear Models](https://scikit-learn.org/stable/modules/linear_model.html) | OLS closed-form (normal equation), batch/SGD gradient descent from scratch, `LinearRegression` |
| 02 | `02_polynomial_regression_and_bias_variance.ipynb` | [`PolynomialFeatures`](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PolynomialFeatures.html) | Underfitting vs. overfitting, bias-variance decomposition, model complexity curves |
| 03 | `03_regularization_ridge_lasso_elasticnet.ipynb` | [Ridge, Lasso, ElasticNet](https://scikit-learn.org/stable/modules/linear_model.html#ridge-regression-and-classification) | L2 vs. L1 geometry, sparsity & feature selection, regularization paths (`alpha` / `l1_ratio`) |
| 04 | `04_regression_metrics_and_residual_diagnostics.ipynb` | [Regression Metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics) | MAE, MSE, RMSE, $R^2$, adjusted $R^2$, MAPE, residual plots & heteroscedasticity |

---

## Module 03 — Classification Models (`notebooks/03_classification_models/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_logistic_regression_and_decision_boundaries.ipynb` | [Logistic Regression](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression) | Sigmoid, log-odds, binary cross-entropy loss, multiclass softmax, decision boundary visualization |
| 02 | `02_knn_and_naive_bayes.ipynb` | [Nearest Neighbors](https://scikit-learn.org/stable/modules/neighbors.html), [Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html) | Distance metrics, curse of dimensionality, choosing $k$, Gaussian/Multinomial Naive Bayes |
| 03 | `03_support_vector_machines_and_kernels.ipynb` | [SVMs](https://scikit-learn.org/stable/modules/svm.html) | Maximum-margin hyperplane, soft margin ($C$), RBF/polynomial kernel trick ($\gamma$) |
| 04 | `04_classification_metrics_roc_pr_and_calibration.ipynb` | [Classification Metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics) | Confusion matrix, Precision/Recall/F1, ROC-AUC vs. PR-AUC, log-loss & probability calibration |

---

## Module 04 — Evaluation, Validation & Pipelines (`notebooks/04_evaluation_validation_and_pipelines/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_cross_validation_strategies.ipynb` | [Cross-Validation](https://scikit-learn.org/stable/modules/cross_validation.html) | K-Fold, StratifiedKFold, GroupKFold, TimeSeriesSplit, nested CV |
| 02 | `02_sklearn_pipelines_and_column_transformer.ipynb` | [Pipelines & Composite Estimators](https://scikit-learn.org/stable/modules/compose.html) | `Pipeline`, `ColumnTransformer`, custom transformers (`BaseEstimator`, `TransformerMixin`), zero-leakage CV |
| 03 | `03_hyperparameter_tuning_grid_and_random_search.ipynb` | [Tuning Hyperparameters](https://scikit-learn.org/stable/modules/grid_search.html) | `GridSearchCV`, `RandomizedSearchCV`, `HalvingGridSearchCV`, search spaces & compute budgets |
| 04 | `04_learning_curves_and_error_analysis.ipynb` | [Learning Curves](https://scikit-learn.org/stable/modules/learning_curve.html) | Diagnosing high bias vs. high variance, validation curves, systematic error slicing |

---

## Module 05 — Trees & Ensemble Methods (`notebooks/05_trees_and_ensembles/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_decision_trees_and_pruning.ipynb` | [Decision Trees](https://scikit-learn.org/stable/modules/tree.html) | Gini impurity, Information Gain (Entropy), CART splitting, pre-pruning (`max_depth`, `min_samples_leaf`) & cost-complexity pruning (`ccp_alpha`) |
| 02 | `02_bagging_and_random_forests.ipynb` | [Forests & Bagging](https://scikit-learn.org/stable/modules/ensemble.html#forests-of-randomized-trees) | Bootstrap aggregating, variance reduction, Random Forest feature subsampling, OOB score, ExtraTrees |
| 03 | `03_gradient_boosting_xgboost_and_lightgbm.ipynb` | [Gradient Boosting](https://scikit-learn.org/stable/modules/ensemble.html#gradient-boosted-trees) | Sequential residual fitting, learning rate vs. `n_estimators`, `HistGradientBoosting`, XGBoost & LightGBM |
| 04 | `04_voting_and_stacking_ensembles.ipynb` | [Voting & Stacking](https://scikit-learn.org/stable/modules/ensemble.html#voting-classifier) | Hard vs. soft voting, stacking with out-of-fold meta-learners, model diversity |

---

## Module 06 — Unsupervised Learning (`notebooks/06_unsupervised_learning/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_kmeans_clustering_and_evaluation.ipynb` | [K-Means](https://scikit-learn.org/stable/modules/clustering.html#k-means) | Lloyd's algorithm, K-Means++, inertia/Elbow method, Silhouette score, cluster scaling sensitivity |
| 02 | `02_hierarchical_clustering_and_dbscan.ipynb` | [Hierarchical & DBSCAN](https://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering) | Agglomerative linkage & dendrograms, density-based clustering (`eps`, `min_samples`), non-spherical clusters |
| 03 | `03_pca_and_dimensionality_reduction.ipynb` | [PCA](https://scikit-learn.org/stable/modules/decomposition.html#pca) | Eigenvectors/SVD, explained variance ratio, reconstruction error, PCA as preprocessing vs. visualization |
| 04 | `04_anomaly_detection_isolation_forest.ipynb` | [Outlier Detection](https://scikit-learn.org/stable/modules/outlier_detection.html) | Isolation Forest, Local Outlier Factor (LOF), One-Class SVM, contamination & evaluation |

---

## Module 07 — Feature Engineering & Explainability (`notebooks/07_feature_engineering_and_explainability/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_feature_engineering_and_selection.ipynb` | [Feature Selection](https://scikit-learn.org/stable/modules/feature_selection.html) | Domain/interaction/cyclical features, `TargetEncoder`, variance threshold, mutual info, RFE, L1/tree selection |
| 02 | `02_imbalanced_classification_and_threshold_tuning.ipynb` | [TunedThresholdClassifierCV](https://scikit-learn.org/stable/modules/classification_threshold.html) | `class_weight="balanced"`, resampling tradeoffs, PR-AUC, cost-sensitive decision threshold optimization |
| 03 | `03_model_interpretability_permutation_and_shap.ipynb` | [Inspection](https://scikit-learn.org/stable/inspection.html) | Partial Dependence Plots (PDP), Permutation Importance, global & local SHAP explanations |

---

## Module 08 — Neural Networks Intro (`notebooks/08_neural_networks_intro/`)

| # | Planned Notebook | Official scikit-learn Docs | Key Topics |
|---|---|---|---|
| 01 | `01_perceptron_and_mlp_from_scratch_numpy.ipynb` | [Neural Networks](https://scikit-learn.org/stable/modules/neural_networks_supervised.html) | Perceptron, XOR problem, multi-layer forward pass & matrix dimensions in pure NumPy |
| 02 | `02_backpropagation_and_activation_functions.ipynb` | [Neural Networks](https://scikit-learn.org/stable/modules/neural_networks_supervised.html) | Chain rule & backprop from scratch in NumPy, ReLU/Sigmoid/Tanh, vanishing gradients, weight initialization |
| 03 | `03_training_mlps_regularization_and_early_stopping.ipynb` | [`MLPClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html) | `MLPClassifier`/`MLPRegressor`, Adam vs. SGD, learning-rate schedules, L2 weight decay, early stopping |
