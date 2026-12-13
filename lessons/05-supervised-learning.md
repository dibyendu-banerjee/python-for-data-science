# 5. Supervised machine learning

Supervised learning learns a mapping from features `X` to a known target `y`. A useful workflow starts with a clear prediction goal and a simple baseline. Examples use scikit-learn; install it with `python -m pip install scikit-learn`.

## Load data and split before fitting

```python
from sklearn.datasets import load_diabetes
from sklearn.model_selection import train_test_split

features, target = load_diabetes(return_X_y=True, as_frame=True)
X_train, X_test, y_train, y_test = train_test_split(
    features, target, test_size=0.2, random_state=42
)
print(X_train.shape, X_test.shape)
```

The test set is reserved for a final estimate of generalization. Do not choose features, thresholds, or hyperparameters by repeatedly inspecting test performance. `random_state` makes this demonstration split repeatable.

## Baseline and model

```python
from sklearn.dummy import DummyRegressor
from sklearn.linear_model import Ridge
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

baseline = DummyRegressor(strategy="mean").fit(X_train, y_train)
model = Ridge(alpha=1.0).fit(X_train, y_train)

for name, estimator in [("baseline", baseline), ("ridge", model)]:
    prediction = estimator.predict(X_test)
    rmse = mean_squared_error(y_test, prediction) ** 0.5
    print(name, "MAE", mean_absolute_error(y_test, prediction), "RMSE", rmse, "R2", r2_score(y_test, prediction))
```

A baseline reveals whether a model adds value. MAE and RMSE are in target units; RMSE penalizes larger errors more. R-squared compares against a mean-based reference but can be negative on held-out data. Select metrics based on the consequences of errors.

## Preprocessing without leakage

For real mixed-type data, put imputation, scaling, and encoding inside a scikit-learn `Pipeline` and `ColumnTransformer`. Fit only on training data; a pipeline ensures cross-validation repeats preprocessing within each fold. Computing a mean or category map using all data before splitting leaks information into evaluation.

```python
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

numeric_features = ["age", "income"]
categorical_features = ["region", "plan"]
preprocess = ColumnTransformer([
    ("num", Pipeline([("impute", SimpleImputer(strategy="median")),
                      ("scale", StandardScaler())]), numeric_features),
    ("cat", Pipeline([("impute", SimpleImputer(strategy="most_frequent")),
                      ("encode", OneHotEncoder(handle_unknown="ignore"))]), categorical_features),
])
classifier = Pipeline([
    ("preprocess", preprocess),
    ("model", LogisticRegression(max_iter=1000)),
])
# classifier.fit(X_train, y_train)
```

This reusable template expects a pandas DataFrame with the named columns and a binary or multiclass target. The last line is commented because the tutorial's diabetes example is a regression problem, not a classification dataset.

## Validation and cross-validation

Use training data for model selection, often with cross-validation. Keep an untouched test set for final evaluation. For time-dependent prediction, split by time; for repeated people or devices, group by entity. Random splits can leak related or future observations across partitions.

## Classification metrics

Accuracy can hide poor performance when classes are imbalanced. Consider precision, recall, F1, ROC-AUC or precision-recall curves, calibration, and a confusion matrix. Choose thresholds based on error costs and operational constraints, not solely on a default of 0.5.

## Practice

Choose a public dataset and prediction target. Define what one prediction means, compare to a simple baseline, use a leakage-safe pipeline, select a validation strategy matching the data, and explain the metric in domain units. Report limitations and subgroup performance where appropriate.