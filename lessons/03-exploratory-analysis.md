# 3. Exploratory data analysis

Exploratory data analysis (EDA) helps you understand the data and refine a question before formal modeling. It is not a license to search until a desired conclusion appears. Record decisions and distinguish exploration from confirmatory analysis.

## Ask questions before plotting

Write down: What does one row represent? Who or what is included? What time period does it cover? How was each variable measured? Which outcomes and subgroups matter? Is the sample representative of the population you care about?

## Summaries and quality checks

```python
import pandas as pd

df = pd.read_csv("observations.csv")
print(df.shape)
print(df.describe(include="all").T)
print("Duplicate rows:", int(df.duplicated().sum()))
print("Missing by column:\n", df.isna().sum())
```

`describe` provides useful first-pass statistics, not a complete explanation. Check impossible values, units, duplicated entities, date ranges, category spelling, and potential leakage from future information.

## Visualize distributions

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.histplot(data=df, x="measurement", bins=30)
plt.title("Distribution of measurement")
plt.xlabel("Measurement (document units)")
plt.tight_layout()
plt.show()
```

A histogram reveals skew, gaps, and possible outliers. Label axes with units and use a title that states the variable. Consider whether bin choices change the apparent story.

## Compare groups

```python
sns.boxplot(data=df, x="group", y="measurement")
plt.title("Measurement by group")
plt.tight_layout()
plt.show()
```

A box plot summarizes medians and quartiles; it does not display every data point or prove a group difference. Add sample sizes and consider a strip plot when the dataset is small enough.

## Relationships and caveats

```python
numeric = df.select_dtypes(include="number")
sns.heatmap(numeric.corr(), annot=True, cmap="vlag", center=0)
plt.title("Pairwise correlations")
plt.tight_layout()
plt.show()
```

Correlation measures a particular kind of association and can be distorted by outliers, nonlinear relationships, confounding, and selection. Correlation is not evidence that changing one variable causes another to change.

## Make analysis reproducible

- Keep raw source data unchanged; create cleaned data through explicit code.
- Record source, date, filtering rules, units, and software versions.
- Use fixed random seeds for randomized demonstrations, but do not confuse reproducibility with validity.
- Avoid repeatedly testing many hypotheses on the same holdout set.
- Share charts with captions that state the question, sample, and important limitations.

## Practice

Choose one numeric and one categorical variable. Produce a distribution plot, a group comparison, and a short written interpretation. Include sample counts, note data-quality concerns, and state what the plot cannot establish.