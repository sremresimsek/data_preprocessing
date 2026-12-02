# Data Preprocessing & Feature Engineering

**Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn**

This repository contains the notebooks I worked through while studying data preprocessing and feature engineering. I practiced different ways to handle missing values, detect outliers, transform variables and prepare tabular data for analysis.

## Topics

| Topic | Notebook |
| --- | --- |
| Missing-data visualization | [Notebook](missing_data_visualization.ipynb) |
| Missing-data treatment | [Notebook](missing_data_quick_solution.ipynb) |
| KNN and EM imputation | [Notebook](estimated_value_assignment.ipynb) |
| Outlier analysis (IQR and LOF) | [Notebook](outliers.ipynb) |
| Scaling and normalization | [Notebook](data_standardization.ipynb) |
| Variable transformations | [Notebook](variable_transformations.ipynb) |
| Categorical imputation | [Notebook](value_assignment_for_categorical_variables.ipynb) |
| Group-based imputation | [Notebook](value_assignment_in_categorical_variable_breakdown.ipynb) |
| Google Play Store data cleaning and EDA | [Notebook](eda%26feature_engineering/eda%26feature_engineering.ipynb) |

## Google Play Store study

I explored app ratings, categories and other features, cleaned inconsistent values and converted fields into more useful data types using pandas.

## Running the notebooks

```bash
python -m venv .venv
# Activate the environment
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Some notebooks load Seaborn datasets directly. The Google Play Store notebook expects `googleplaystore.csv` in its own folder; download instructions are in [DATA_SOURCES.md](DATA_SOURCES.md).

The KNN/EM exercise uses the older `ycimpute` library; I kept its separate dependencies in `requirements-legacy.txt`.

These are course-based exercises and practice notebooks, not an independently developed ML pipeline.
