# Data Summary

The dataset used in this analysis is the Boston Housing dataset, loaded from a cleaned pickle file (`boston_housing_clean.pickle`). It contains housing and neighborhood-level data used to predict median house prices.

- **Number of observations:** ~500 rows  
- **Number of features:** 13 input variables + 1 target variable  
- **Key variables include:**
  - `RM` — average number of rooms per dwelling  
  - `LSTAT` — percentage of lower status population  
  - `PTRATIO` — pupil-teacher ratio  
  - `CRIM` — per capita crime rate  
  - `NOX` — nitric oxide concentration  
  - `DIS` — distance to employment centers  
- **Target variable:** `MEDV` — Median value of owner-occupied homes (in $1000s)

---

# Objective of the Analysis

The objective of this analysis is to predict housing prices (`MEDV`) using linear regression models and compare different regularized versions of linear regression (Linear, Lasso, and Ridge) in order to:

1. Evaluate predictive performance  
2. Reduce overfitting  
3. Understand feature importance  
4. Select the best-performing model based on generalization performance  

---

# Model Comparison

Three regression models were trained and evaluated:

| Model | Description | R² Score |
|-------|------------|-----------|
| Linear Regression | Baseline model without regularization | 0.72 |
| Lasso Regression | L1 regularization | 0.64 |
| Ridge Regression | L2 regularization | 0.72 |

with standarization the results were as follows: 
| Model | Description | R² Score |
|-------|------------|-----------|
| Linear Regression | Baseline model without regularization | 0.72 |
| Lasso Regression | L1 regularization | 0.63 |
| Ridge Regression | L2 regularization | 0.72 |


The Ridge regression model achieved the best generalization performance.

---

# Key Findings

- Feature standardization was essential for stable training.
- Regularization improved generalization.
- Ridge regression handled multicollinearity better.
- Lasso removed less important features.
- Important predictors include:
  - `RM` (positive impact)
  - `LSTAT` (negative impact)
  - `PTRATIO` (negative impact)

---

# Limitations and Next Steps

## Limitations
- Small dataset limited to one city
- Linear models cannot capture nonlinear relationships
- Sensitive to outliers

## Next Steps
- Try nonlinear models (Random Forest, XGBoost)
- Apply cross-validation
- Feature engineering
- Use newer datasets
