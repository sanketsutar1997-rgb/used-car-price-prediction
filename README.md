# Used Car Price Prediction

**Status:** Completed notebook; review results before making any further claims.

## Project Overview
Estimate used-car prices from vehicle attributes and compare regression approaches.

## Dataset
15,915 original records and 23 columns. After removing 1,673 duplicate rows, the working dataset contained 14,242 records. The test set contained 2,849 records.

## Tools & Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Methodology
- Inspected the dataset structure and data types; checked missing values and duplicates.
- Removed duplicate records and explored numerical and categorical features.
- Applied IQR-based outlier treatment, one-hot encoding and feature scaling.
- Trained Linear, Ridge and Lasso Regression models.
- Used 5-fold GridSearchCV to tune Ridge and Lasso regularisation parameters.
- Evaluated models using MAE, RMSE and R².

## Key Results
- Ridge Regression test R²: 0.8232.
- Ridge Regression MAE: approximately 2,235.62; RMSE: approximately 2,866.82 (in the dataset's price units).
- The three models produced very similar scores; Ridge had the highest R² by a very small margin.
- Vehicle age and mileage showed negative associations with price, while horsepower showed a positive association in the report.

## Limitations & Notes
- The model's errors are in the dataset's price units; do not describe R² as 82.3% prediction accuracy.
- The Ridge advantage over Linear and Lasso is marginal, so avoid claiming a major improvement.

## Repository Contents
- `README.md` — project overview, methodology, results and limitations.
- `project-summary.pdf` — concise project summary.
- Notebook (`.ipynb`) — original working notebook, where included.

## How to Run
1. Open the notebook in Google Colab or Jupyter.
2. Install the required libraries if they are not already available.
3. Obtain the source dataset separately; do not expect large/raw datasets to be included in this repository.
4. Update file paths to match your environment.
5. Run the notebook cells in order.

> This repository documents an academic/practice project. Findings are descriptive and should not be interpreted as proof of causation or commercial impact.
