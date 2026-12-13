# 4. Statistics and experiments

Statistics provides tools for describing samples and reasoning about uncertainty. A sample statistic is not automatically the population truth. The sampling process and measurement quality matter as much as the formula.

## Mean, median, spread, and sampling

```python
import numpy as np

measurements = np.array([8.1, 8.4, 8.5, 8.7, 14.2])
print("mean:", measurements.mean())
print("median:", np.median(measurements))
print("sample standard deviation:", measurements.std(ddof=1))
```

The mean is sensitive to extreme values; the median is more robust. `ddof=1` gives the sample standard deviation convention. Always report the units and sample size. A larger sample usually reduces random uncertainty, but does not fix a biased sample.

## Bootstrap confidence interval

```python
import numpy as np

rng = np.random.default_rng(7)
values = np.array([4.2, 5.1, 4.7, 6.0, 5.4])
bootstrap_means = np.array([
    rng.choice(values, size=len(values), replace=True).mean()
    for _ in range(10_000)
])
low, high = np.quantile(bootstrap_means, [0.025, 0.975])
print(f"Bootstrap interval for the mean: [{low:.2f}, {high:.2f}]")
```

The bootstrap resamples observed units with replacement to approximate uncertainty. This simple interval assumes independent, representative observations. Clustered, time-dependent, or very small samples need a design-aware method.

## Hypothesis tests are not effect sizes

A p-value describes how surprising data (or more extreme data) would be under a specified null model and its assumptions. It is not the probability that the null is true, nor does a small p-value measure practical importance. Report effect sizes and uncertainty, not only a significance label.

## Compare two groups (optional: SciPy)

```python
from scipy import stats

control = [10.2, 9.8, 10.5, 9.9, 10.1]
treatment = [10.8, 10.5, 11.0, 10.7, 10.9]
result = stats.ttest_ind(treatment, control, equal_var=False)
print("difference in means:", sum(treatment) / len(treatment) - sum(control) / len(control))
print("Welch test p-value:", result.pvalue)
```

Welch's t-test does not require equal group variances, but observations still need to satisfy design assumptions. The example is illustrative and tiny; real conclusions need an appropriate sampling plan, effect size interval, and domain context.

## A/B testing fundamentals

Random assignment helps balance known and unknown confounders on average. Before a test, define the unit of randomization, primary outcome, minimum meaningful effect, duration, exclusion rules, and analysis. Avoid stopping early just because a result looks favorable. Consider interference between participants, novelty effects, multiple comparisons, and harms to subgroups.

## Correlation and causation

Observational data may contain confounders, selection bias, measurement error, and reverse causation. A model that predicts an outcome does not establish that an intervention will change it. Causal claims require a suitable design and assumptions, often reviewed with domain experts.

## Practice

Use a sample dataset to report group means, sample sizes, and bootstrap intervals. Explain the sampling unit and assumptions. Then design an experiment in writing before looking at outcomes: randomization, metric, guardrails, stopping plan, and a practically meaningful effect.