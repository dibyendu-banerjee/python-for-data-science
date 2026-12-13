# Python for Data Science

A practical Python learning path from first principles through exploratory analysis, statistics, machine learning, and responsible delivery. Each lesson explains its code and assumptions. Work through the examples, change them, and explain the results in your own words.

## Who this is for

Beginners are welcome. No previous programming or statistics experience is required, although the later lessons introduce mathematical ideas as they are needed. Examples target Python 3.11+.

## Learning path

| Stage | Lesson | Outcomes |
|---|---|---|
| 1 | [Python foundations](lessons/01-python-foundations.md) | Types, collections, functions, control flow, errors |
| 2 | [NumPy and pandas](lessons/02-numpy-and-pandas.md) | Arrays, DataFrames, cleaning, grouping, joins |
| 3 | [Exploratory analysis](lessons/03-exploratory-analysis.md) | Questions, summaries, visualizations, data quality |
| 4 | [Statistics and experiments](lessons/04-statistics-and-experiments.md) | Distributions, uncertainty, sampling, tests, experiments |
| 5 | [Supervised machine learning](lessons/05-supervised-learning.md) | Splits, preprocessing, baselines, metrics, validation |
| 6 | [Advanced practice and delivery](lessons/06-advanced-practice.md) | Clustering, tuning, interpretation, reproducibility, deployment |

## Setup

Install Python 3.11 or later and create an isolated environment from the repository root:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

Start a notebook with `jupyter lab`. Keep notebooks readable: restart the kernel and run all cells from top to bottom before sharing results.

## Learning principles

1. Start with a question and understand what each row and column represents.
2. Inspect data and define target, population, unit of analysis, and time window before modeling.
3. Keep test data isolated until final evaluation; fit preprocessing only on training data.
4. Compare models to a simple baseline and select metrics that reflect the real cost of errors.
5. Report uncertainty, limitations, and ethical implications; correlation alone does not establish causation.

## Capstone

Choose a public, appropriately licensed dataset. Write a reproducible analysis with a question, data dictionary, cleaning decisions, exploratory visualizations, a baseline, a validated model if suitable, metrics, limitations, and instructions to rerun. Do not publish private or personally identifying data.

## Contributing

Suggestions and corrections are welcome through issues and pull requests. Keep examples reproducible, state assumptions, and do not claim that a tutorial model is suitable for consequential decisions without domain review.

## Dibyendu Banerjee's technical portfolio

- [Building Intelligent Agents](https://github.com/dibyendu-banerjee/building-intelligent-agents) - practical AI agent architecture and MCP
- [Context Engineering Patterns](https://github.com/dibyendu-banerjee/context-engineering-patterns) - memory, state, retrieval, RAG and context budgets
- [Python for Data Engineers](https://github.com/dibyendu-banerjee/python-for-data-engineers) - production-minded Python data pipelines
- [Theory and Practice of AI](https://github.com/dibyendu-banerjee/theory-practice-ai) - the AI and machine-learning book companion