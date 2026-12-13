# 6. Advanced practice and responsible delivery

A strong data science workflow includes model selection, diagnostics, reproducibility, and a deployment plan. More complicated algorithms are not automatically better, fairer, or more useful.

## Unsupervised learning: scale, cluster, inspect

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
from sklearn.preprocessing import StandardScaler

# X should contain selected numeric features with missing values handled.
scaled = StandardScaler().fit_transform(X)
labels = KMeans(n_clusters=3, n_init=10, random_state=42).fit_predict(scaled)
print("silhouette:", silhouette_score(scaled, labels))
```

Clustering has no known target label. Scaling matters when features use different units, but it changes the distance geometry and should be justified. Silhouette score is one diagnostic, not proof that clusters are real or actionable. Inspect stability, feature distributions, and domain meaning; avoid presenting arbitrary cluster IDs as natural categories.

## Tune using cross-validation

```python
from sklearn.model_selection import GridSearchCV, KFold
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import Ridge

search = GridSearchCV(
    make_pipeline(StandardScaler(), Ridge()),
    param_grid={"ridge__alpha": [0.1, 1.0, 10.0]},
    scoring="neg_mean_absolute_error",
    cv=KFold(n_splits=5, shuffle=True, random_state=42),
)
search.fit(X_train, y_train)
print(search.best_params_)
print("CV MAE:", -search.best_score_)
```

Cross-validation compares settings on training data. The final test set remains untouched until decisions are complete. Use a time-aware or group-aware splitter if random folds would leak dependencies. Negative error scoring reflects scikit-learn's convention that higher scores are better.

## Interpretation and limitations

Coefficients, feature importance, and explanation methods answer different questions and can be misleading with correlated features or distribution shifts. Check calibration and residuals, evaluate slices relevant to the intended population, and test whether the model relies on proxies for sensitive attributes. Explanations do not establish causality.

## Reproducibility

Record data provenance, target definition, feature construction, train/validation/test strategy, random seeds, package versions, metric definitions, and model artifact version. Keep data splits stable and ensure transformations are learned only from training folds. A notebook should run top-to-bottom from a clean kernel.

## Saving and loading a model

```python
import joblib

joblib.dump(search.best_estimator_, "model.joblib")
# Load only artifacts from a trusted source:
model = joblib.load("model.joblib")
predictions = model.predict(X_test)
```

Joblib/pickle-based formats can execute code when loaded. Never load a model artifact from an untrusted source. Keep model and preprocessing together, validate input schema, pin compatible library versions, and protect artifacts with access controls.

## From notebook to service

Before deployment, define input validation, latency and availability targets, monitoring for input and prediction drift, retraining criteria, rollback, access controls, and an owner. Monitor outcomes where they become available, not only traffic and errors. A model that performs well offline can fail after a population or process changes.

## Responsible use checklist

- Is the intended use clear, lawful, and appropriate for the people affected?
- Are data collection and labels representative, accurate, and permitted?
- Have privacy, security, fairness, accessibility, and subgroup harms been assessed?
- Can a human review or appeal consequential decisions?
- Are limitations communicated, and is there a process to monitor and retire the model?

## Capstone

Deliver a reproducible project with a documented question, data dictionary, exploratory analysis, baseline, leakage-safe model selection, final holdout evaluation, limitations, and a run guide. Add a prediction interface only if the use case and safety requirements are clear.