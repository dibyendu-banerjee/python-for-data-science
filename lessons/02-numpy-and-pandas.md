# 2. NumPy and pandas

NumPy provides efficient homogeneous arrays and numerical operations. pandas builds labeled tabular structures on top of similar ideas. Install both with `python -m pip install numpy pandas`.

## NumPy arrays and vectorization

```python
import numpy as np

heights = np.array([1.60, 1.75, 1.82])
weights = np.array([55.0, 72.0, 80.0])
bmi = weights / heights**2
print(bmi.round(1))
print(bmi[bmi >= 25])
```

Operations apply elementwise without writing an explicit Python loop. Boolean indexing selects matching values. Arrays generally contain one data type, unlike Python lists, which can mix types.

## Dimensions and missing numeric values

```python
matrix = np.array([[1.0, 2.0], [3.0, np.nan]])
print(matrix.shape)          # (rows, columns)
print(np.nanmean(matrix, axis=0))
```

`axis=0` reduces down rows to produce one value per column. `NaN` is a floating-point marker for missing numeric data; many regular arithmetic operations propagate it. Check and handle missingness explicitly.

## Load and inspect tabular data

```python
import pandas as pd

df = pd.read_csv("observations.csv")
print(df.head())
print(df.shape)
print(df.dtypes)
print(df.isna().sum())
```

A DataFrame has labeled rows and columns. Inspect dimensions and types before analysis; CSV data often arrives as text even when it represents numbers or dates.

## Clean columns deliberately

```python
required = {"subject_id", "group", "measurement"}
missing = required.difference(df.columns)
if missing:
    raise ValueError(f"Missing columns: {sorted(missing)}")

df["measurement"] = pd.to_numeric(df["measurement"], errors="coerce")
invalid_count = int(df["measurement"].isna().sum())
print(f"Missing or non-numeric measurements: {invalid_count}")
```

Here `errors="coerce"` deliberately turns malformed values into missing values so they can be counted. Do not automatically drop them: inspect why they are absent and choose an analysis-specific policy.

## Filter, group, and summarize

```python
valid = df.dropna(subset=["measurement"])
summary = (
    valid.groupby("group", as_index=False)
    .agg(count=("measurement", "size"), mean=("measurement", "mean"),
         median=("measurement", "median"))
)
print(summary)
```

The named aggregations make output columns explicit. Always include sample counts: two groups with similar means but very different sample sizes need different interpretation.

## Join and reshape

```python
joined = measurements.merge(
    participants,
    on="subject_id",
    how="left",
    validate="many_to_one",
)
```

A left join keeps every measurement. `validate` checks the expected relationship and exposes duplicate participant identifiers. Inspect unmatched rows after joins; missing matches may indicate a data quality issue.

## Practice

Use a small dataset to convert dates with `pd.to_datetime`, identify duplicate IDs, summarize a numeric field by category, and document your missing-value decisions. Compare a Python loop with a vectorized NumPy calculation for the same operation.