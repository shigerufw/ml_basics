# Multi-Split Gradient Boosting Comparison (XGBoost vs. LightGBM vs. CatBoost)

```python
def train_and_score(seed):
    X_tr, X_te, y_tr, y_te = train_test_split(
        X, y, test_size=0.2, random_state=seed, stratify=y)
    m1 = xgb.XGBClassifier(n_estimators=500, learning_rate=0.05, max_depth=6,
                           tree_method="hist", enable_categorical=True,
                           random_state=42, n_jobs=-1).fit(X_tr, y_tr)
    m2 = lgb.LGBMClassifier(n_estimators=500, learning_rate=0.05, num_leaves=31,
                            random_state=42, n_jobs=-1, verbose=-1).fit(X_tr, y_tr)
    m3 = cb.CatBoostClassifier(iterations=500, learning_rate=0.05, depth=6,
                               random_seed=42, verbose=0,
                               cat_features=cat_cols).fit(to_catboost(X_tr), y_tr)
    return {
        "Split": seed,
        "XGBoost": round(roc_auc_score(y_te, m1.predict_proba(X_te)[:, 1]), 4),
        "LightGBM": round(roc_auc_score(y_te, m2.predict_proba(X_te)[:, 1]), 4),
        "CatBoost": round(roc_auc_score(y_te, m3.predict_proba(to_catboost(X_te))[:, 1]), 4),
    }

repeat = pd.DataFrame([train_and_score(s) for s in [1, 2, 3]]).set_index("Split")
repeat["Winner"] = repeat[["XGBoost", "LightGBM", "CatBoost"]].idxmax(axis=1)
print(repeat)
print()
print("Average AUC across splits:")
print(repeat[["XGBoost", "LightGBM", "CatBoost"]].mean().round(4))
```

## Quality & Speed Verdict Summary

```python
tie_limit = 0.005
best_auc = metrics["AUC"].idxmax()
gap = metrics["AUC"].max() - metrics["AUC"].min()
fastest_train = metrics["Training time (s)"].idxmin()
slowest_train = metrics["Training time (s)"].idxmax()
fastest_predict = metrics["Prediction time (s)"].idxmin()
ratio = metrics["Training time (s)"].max() / metrics["Training time (s)"].min()

print("QUALITY")
print(" Highest AUC:", best_auc, "-", metrics.loc[best_auc, "AUC"])
print(" Gap between best and worst:", round(gap, 4))
if gap < tie_limit:
    print(" Verdict: practically a tie on prediction quality")
else:
    print(" Verdict:", best_auc, "is clearly ahead on prediction quality")
print()
print("SPEED")
print(" Fastest to train:", fastest_train, "-", metrics.loc[fastest_train, "Training time (s)"], "s")
print(" Slowest to train:", slowest_train, "-", round(ratio, 1), "times slower than the fastest")
print(" Fastest to predict:", fastest_predict, "-", metrics.loc[fastest_predict, "Prediction time (s)"], "s")
```
