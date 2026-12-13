# 4. Statistics and experiments

Statistics gives us tools to describe data and reason about uncertainty. A sample statistic is not automatically the population truth: how observations were selected, measured, and analyzed matters as much as the formula.

## Start with the study design

Before calculating anything, write down:

- **Population:** whom or what do you want to understand?
- **Unit of analysis:** what does one row represent (a person, visit, device, or day)?
- **Sample:** how were those units selected, and who is missing?
- **Measurement:** what does each variable mean, in which units, and over what time window?
- **Question:** are you describing, predicting, or estimating the effect of an intervention?

```text
Target population
       │ sampling and non-response
       ▼
Observed sample ── measurement process ──► Recorded data
       │
       └── summaries describe this sample;
           inference needs design assumptions
```

Increasing the sample size can reduce random uncertainty, but it does not repair selection bias, inaccurate measurements, or missing subgroups.

## Describe a sample

```python
import numpy as np

measurements = np.array([8.1, 8.4, 8.5, 8.7, 14.2])

print("count:", measurements.size)
print("mean:", measurements.mean())
print("median:", np.median(measurements))
print("sample standard deviation:", measurements.std(ddof=1))
print("quartiles:", np.quantile(measurements, [0.25, 0.50, 0.75]))
```

The mean uses every value and is sensitive to extreme observations; the median is more robust. Standard deviation describes spread around the mean, while quartiles describe the middle half of the observations. `ddof=1` uses the sample standard deviation convention. Always report the units and sample size, and investigate unusual values rather than automatically deleting them.

## Bootstrap a confidence interval

The bootstrap approximates sampling variability by repeatedly drawing observations from the sample **with replacement**. Here it estimates uncertainty in the sample mean:

```python
import numpy as np

values = np.array([4.2, 5.1, 4.7, 6.0, 5.4])
rng = np.random.default_rng(7)
replicates = 10_000

bootstrap_means = np.array([
    rng.choice(values, size=values.size, replace=True).mean()
    for _ in range(replicates)
])
low, high = np.quantile(bootstrap_means, [0.025, 0.975])
print(f"Sample mean: {values.mean():.2f}")
print(f"95% bootstrap interval: [{low:.2f}, {high:.2f}]")
```

The interval describes uncertainty under the resampling model; it does not mean there is a 95% probability that this particular fixed interval contains the true mean. A bootstrap cannot correct a biased or unrepresentative sample. Resample independent units—not individual rows when rows are clustered by person, household, or site—and use time-aware methods for dependent time series.

## Hypothesis tests are not effect sizes

A p-value measures how unusual the observed data (or more extreme data) would be if a specified null model and its assumptions held. It is **not** the probability that the null is true, and a small p-value does not tell you whether an effect matters in practice.

Report the estimated effect in meaningful units, its uncertainty, the sample sizes, and the assumptions. Define a practical threshold before seeing the results; avoid turning a p-value just below a cutoff into a different scientific conclusion from one just above it.

## Compare two groups with Welch's t-test

```python
from scipy import stats

control = [10.2, 9.8, 10.5, 9.9, 10.1]
treatment = [10.8, 10.5, 11.0, 10.7, 10.9]

difference = sum(treatment) / len(treatment) - sum(control) / len(control)
result = stats.ttest_ind(treatment, control, equal_var=False)
print(f"Difference in means (treatment - control): {difference:.2f}")
print(f"Welch test p-value: {result.pvalue:.4f}")
```

Welch's t-test does not assume equal group variances, but observations should still be independent and the sampling design must support the comparison. The tiny values above only demonstrate the syntax; they are not evidence about a real treatment. For skewed or bounded outcomes, consider whether the mean and this test answer the question you actually care about.

## Plan an A/B experiment

Random assignment helps balance known and unknown confounders on average. Decide the randomization unit, primary outcome, minimum meaningful effect, sample-size plan, duration, exclusions, and guardrail metrics **before** looking at outcomes.

```mermaid
flowchart LR
    P[Eligible population] --> R{Random assignment}
    R --> C[Control]
    R --> T[Treatment]
    C --> O[Measure the same primary outcome]
    T --> O
    O --> E[Estimate effect and uncertainty]
    E --> D[Interpret with practical threshold and guardrails]
```

The unit assigned to a group should match the unit analyzed. For example, if the same person can appear many times, randomize and analyze at the person level or use a method that accounts for repeated measurements. Interference between participants, novelty effects, and changes over time can also invalidate a simple comparison.

### A reproducible synthetic example

This simulation creates an artificial continuous outcome (task completion time, in seconds). The treatment is assigned at random, and lower values are better. The true shift is known only because we generated the data; real experiments do not have that advantage.

```python
import numpy as np
from scipy import stats

rng = np.random.default_rng(21)
n_control = 500
n_treatment = 500

control = rng.normal(loc=50, scale=12, size=n_control)
treatment = rng.normal(loc=48, scale=12, size=n_treatment)

difference = treatment.mean() - control.mean()
variance_control = control.var(ddof=1)
variance_treatment = treatment.var(ddof=1)
standard_error = np.sqrt(
    variance_control / n_control + variance_treatment / n_treatment
)

# Welch-Satterthwaite degrees of freedom for the two-sample mean difference.
df = standard_error**4 / (
    (variance_control / n_control) ** 2 / (n_control - 1)
    + (variance_treatment / n_treatment) ** 2 / (n_treatment - 1)
)
critical_value = stats.t.ppf(0.975, df)
interval = (
    difference - critical_value * standard_error,
    difference + critical_value * standard_error,
)
p_value = stats.ttest_ind(treatment, control, equal_var=False).pvalue

print(f"Control mean: {control.mean():.2f} seconds (n={n_control})")
print(f"Treatment mean: {treatment.mean():.2f} seconds (n={n_treatment})")
print(f"Difference (treatment - control): {difference:.2f} seconds")
print(f"95% Welch confidence interval: [{interval[0]:.2f}, {interval[1]:.2f}]")
print(f"Welch test p-value: {p_value:.4f}")
```

Interpret the sign and units: a negative difference means the treatment group took less time on average in this example. The interval describes a range of effects compatible with this model and data; compare it with a pre-defined practical threshold. The p-value is not a measure of the probability that the treatment works. A real study also needs an appropriate allocation procedure, a defensible sample-size plan, data-quality checks, and guardrails for unintended effects.

### Sample size, stopping, and multiple comparisons

Larger studies generally give more precise estimates, but there is no universally correct sample size. Plan around the smallest effect worth detecting, outcome variability, desired error rates, allocation ratio, and expected attrition. A power calculation is only as credible as these assumptions.

Do not stop a test early just because a favorable result appears. Repeatedly checking ordinary fixed-sample p-values can inflate false-positive rates; use a pre-specified sequential method if ongoing monitoring is required. If many outcomes, subgroups, or variants are explored, distinguish exploratory findings from confirmatory ones and account for multiple comparisons.

## Correlation and causation

Observational data may contain confounding, selection bias, measurement error, and reverse causation. A model that predicts an outcome does not establish that an intervention will change it. Causal claims require a suitable design and explicit assumptions, often reviewed with domain experts.

## Practice

Use an appropriately licensed sample dataset to report a group effect, sample sizes, and an uncertainty interval. State the population, unit of analysis, sampling process, and assumptions; explain what your interval and test do **not** establish. Then write an experiment plan before inspecting outcomes: randomization unit, primary metric, guardrails, meaningful effect, sample-size rationale, stopping plan, and how you will handle multiple comparisons.
