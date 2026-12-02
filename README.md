# Data Preprocessing & Feature Engineering

**Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn**

A collection of **guided, hands-on exercises** covering common tabular data preprocessing and feature engineering techniques. These notebooks document practical coursework, not independent production pipelines.

## What I practiced

- **Missing data:** inspecting missing-value patterns, basic deletion and imputation, visualizations.
- **Outliers:** IQR-based approaches, capping and Local Outlier Factor (LOF).
- **Feature preparation:** standardization, normalization, categorical transformations and group-based imputation.
- **Applied case study:** cleaning and exploring a Google Play Store dataset, including inconsistent values and data type conversion.

## Notebook index

| Topic | Notebook |
| --- | --- |
| Missing-data visualization | [Open](missing_data_visualization.ipynb) |
| Missing-data treatment | [Open](missing_data_quick_solution.ipynb) |
| KNN and EM imputation (legacy) | [Open](estimated_value_assignment.ipynb) |
| Outlier detection and treatment | [Open](outliers.ipynb) |
| Standardization and normalization | [Open](data_standardization.ipynb) |
| Variable transformations | [Open](variable_transformations.ipynb) |
| Categorical-value imputation | [Open](value_assignment_for_categorical_variables.ipynb) |
| Group-based imputation | [Open](value_assignment_in_categorical_variable_breakdown.ipynb) |
| Google Play Store cleaning and analysis | [Open](eda%26feature_engineering/eda%26feature_engineering.ipynb) |

## Run locally

```bash
python -m venv .venv
# Activate the environment, then:
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open the desired notebook and run cells in order. Some exercises use Seaborn's example datasets and may need internet access or cached files. Run the Google Play Store notebook from its own directory so relative CSV paths resolve.

**Legacy exercise:** `estimated_value_assignment.ipynb` uses `ycimpute` and a NumPy compatibility workaround; see `requirements-legacy.txt`. That separate dependency list is not a tested lockfile.

## Data and limitations

The Google Play Store CSVs came with local study materials; their exact sources and redistribution permissions are **not independently verified**. The user reviews file is included but unused by the inspected Google Play Store notebook. See [DATA_SOURCES.md](DATA_SOURCES.md).

These exercises compare preprocessing methods. They are not end-to-end, leakage-safe production pipelines.
