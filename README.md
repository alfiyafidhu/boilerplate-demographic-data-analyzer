# Demographic Data Analyzer

An exploratory analysis of the Adult census dataset using pandas.

**Tools:** pandas  
**Project:** freeCodeCamp — Data Analysis with Python

## Approach

- Calculates demographic counts, mean age and educational attainment.
- Uses boolean filtering to compare the percentage earning over $50K across education groups and minimum working hours.
- Groups by country to identify the highest observed high-income proportion and examines occupations in India.

## Dataset and interpretation

The course-supplied `adult.data.csv` is included. These are descriptive findings about the dataset, not causal or population-wide claims.

## Repository contents

- [`demographic_data_analyzer.py`](demographic_data_analyzer.py) — analytical implementation
- [`main.py`](main.py) — demonstration and test entry point
- [`test_module.py`](test_module.py) — course-provided unit tests
- [`requirements.txt`](requirements.txt) — original dependencies from the project environment

## Run locally

From the repository directory, use a Python environment compatible with the original dependency versions:

```bash
python -m pip install -r requirements.txt
python main.py
```

The entry point runs the supplied unit tests. Some dependencies are pinned to older versions, so a compatible Python version or an isolated environment may be needed. The source code and original tests have been preserved.

## Attribution

Implemented as part of the [freeCodeCamp project challenge](https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/demographic-data-analyzer), using its provided starter structure, datasets (where applicable) and tests.

[Back to Python portfolio](https://github.com/alfiyafidhu/Python)
