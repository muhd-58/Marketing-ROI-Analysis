# Simple Linear Regression – Marketing ROI Analysis

## Project Overview

This project analyzes a marketing dataset to determine which advertising channel
(TV, Radio, or Social Media) most strongly drives Sales. Using Python and
`statsmodels`, a Simple Linear Regression model is built, validated against core
regression assumptions, and translated into a business recommendation for
marketing budget allocation.

## What's Included

- `regression_analysis.ipynb` — full analysis notebook covering data loading and
  cleaning, exploratory data analysis, variable selection, OLS regression
  modeling, assumption diagnostics, and the final ROI-based recommendation.
- `marketing_data.csv` — the dataset used (TV, Radio, Social_Media spend and
  resulting Sales).
- `README.md` — this file.

## Key Findings

- **TV spend** has by far the strongest relationship with Sales (correlation
  ≈ 0.99, R-squared ≈ 0.99), making it the selected independent variable for the
  Simple Linear Regression model.
- The model's assumptions (linearity, normality of residuals, homoscedasticity)
  were tested with diagnostic plots and formal statistical tests
  (Shapiro-Wilk, Breusch-Pagan).
- **Recommendation:** prioritize TV advertising spend when allocating incremental
  marketing budget, based on its strong and statistically significant
  relationship with Sales.

## Environment Setup

This project requires Python 3.9+ and the following packages:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scipy
```

Or, if you prefer a single line matching the project brief:

```bash
pip install pandas seaborn statsmodels
```

(`numpy`, `matplotlib`, and `scipy` are installed automatically as dependencies
of the above, but can be added explicitly if needed.)

## How to Run

1. Clone this repository.
2. Install the dependencies above.
3. Make sure `marketing_data.csv` is in the same directory as the notebook
   (the notebook reads it as `pd.read_csv("marketing_data.csv")`).
4. Open `regression_analysis.ipynb` in Jupyter Notebook or JupyterLab.
5. Run all cells from top to bottom (`Kernel > Restart & Run All`).

## Project Structure

```
.
├── regression_analysis.ipynb
├── marketing_data.csv
└── README.md
```

## Methodology Summary

1. **Data Loading & Cleaning** — loaded the CSV into a Pandas DataFrame, checked
   for missing values, and dropped the small number of incomplete rows
   (well under 1% of the dataset).
2. **Exploratory Data Analysis** — visualized each channel's spend against Sales
   with scatter plots and quantified relationships with a correlation matrix
   and heatmap.
3. **Variable Selection** — selected `TV` as the independent variable based on
   its dominant correlation with Sales relative to Radio and Social Media.
4. **OLS Regression** — fit `Sales ~ TV` using `statsmodels.formula.api.ols`
   and reviewed the full regression summary (R-squared, coefficients,
   p-values, confidence intervals).
5. **Assumption Diagnostics** — validated linearity (residuals vs. fitted
   values), normality (Q-Q plot, histogram, Shapiro-Wilk test), and
   homoscedasticity (scale-location plot, Breusch-Pagan test).
6. **Business Interpretation & Recommendation** — translated statistical
   results into a plain-language recommendation for marketing budget
   allocation, with an honest caveat about correlation vs. causation.
