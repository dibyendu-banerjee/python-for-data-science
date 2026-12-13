# 1. Python foundations

Python is a general-purpose programming language. You write instructions in a `.py` file and run them with `python file.py`, or explore interactively in a Python shell or notebook.

## Values and names

```python
study_name = "customer retention"  # str: text
sample_size = 250                   # int: whole number
threshold = 0.75                    # float: decimal approximation
is_ready = True                     # bool: logical value
not_recorded = None                 # None: absence of a value

print(study_name, sample_size)
print(type(threshold).__name__)
```

`=` assigns a value to a name; `==` compares values. `None` is checked with `is None`. Names should communicate meaning, such as `sample_size`, rather than merely `x` outside a short mathematical expression.

## Collections

```python
features = ["age", "visits", "spend"]   # ordered list
profile = {"age": 31, "visits": 4}       # key/value dictionary
unique_groups = {"control", "treatment"} # unique values
point = (2.5, 8.0)                         # fixed ordered tuple

print(profile["age"])
```

Lists hold ordered sequences; dictionaries represent named fields. Sets remove duplicates but are unordered. Use `.get(key, default)` only when the default is meaningful; otherwise allow a missing key to raise an error.

## Control flow and loops

```python
scores = [0.82, 0.41, 0.93]
accepted = []
for score in scores:
    if score >= 0.7:
        accepted.append(score)
print(accepted)
```

Indentation defines blocks. A comprehension can express a short filter clearly: `accepted = [score for score in scores if score >= 0.7]`.

## Functions and validation

```python
def mean(values: list[float]) -> float:
    """Return the arithmetic mean; reject empty samples."""
    if not values:
        raise ValueError("values must not be empty")
    return sum(values) / len(values)

print(mean([2.0, 4.0, 6.0]))
```

Functions make behavior reusable and testable. Type hints communicate expected inputs and outputs, but Python does not enforce them automatically. Validate assumptions that matter; rejecting empty input is more honest than silently returning a meaningless value.

## Errors

```python
raw_age = "thirty"
try:
    age = int(raw_age)
except ValueError as error:
    raise ValueError(f"Age should be a whole number, got {raw_age!r}") from error
```

Catch the specific error you can handle. Preserve the cause with `from error`; do not turn invalid data into a plausible default without a documented policy.

## Modules and entry point

```python
# analysis_helpers.py

def describe(label: str, value: float) -> str:
    return f"{label}: {value:.2f}"

if __name__ == "__main__":
    print(describe("baseline", 0.63))
```

The entry-point guard allows a module to be imported without running its demonstration. Move reusable logic out of notebooks into modules as projects grow.

## Practice

1. Write a function that computes the range of a non-empty list of numbers.
2. Count the occurrences of each category in a list using a dictionary.
3. Parse numeric strings and produce an informative error for invalid values.
4. Write tests for empty input, repeated values, and zero.