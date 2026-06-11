# Advertising Sales Analysis

## Project Overview
This project analyzes the relationship between advertising spending across TV, Radio, and Newspaper channels and product sales. The analysis combines exploratory data analysis, regression modeling, statistical diagnostics, interaction effects, cross-validation, singular value decomposition (SVD), and a simple Bayesian perspective to identify the most effective advertising channels and build a robust predictive model for business decision-making.

## Objectives
- Explore the dataset and identify patterns in advertising and sales
- Measure relationships between advertising channels and sales
- Build and evaluate a baseline linear regression model
- Diagnose regression assumptions using formal statistical tests
- Improve the model using interaction effects
- Assess model stability using cross-validation
- Apply SVD for dimensionality insights
- Use Bayesian reasoning for probabilistic interpretation

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn
- Statsmodels
- SciPy

## Key Findings
- TV advertising showed the strongest overall relationship with sales.
- Radio was also an important predictor and became even more valuable when combined with TV.
- Newspaper remained statistically weak and insignificant in the regression analysis.
- The baseline linear regression model achieved **R² = 0.897**.
- Residual diagnostics suggested that the main limitation of the baseline model was nonlinearity rather than heteroscedasticity.
- Adding a **TV × Radio interaction term** improved model performance substantially to **R² ≈ 0.968**.
- 5-fold cross-validation confirmed that the refined model generalized well, with a mean **R² = 0.9642** and low variation across folds.

## Business Impact
The analysis suggests that firms should prioritize TV advertising, use Radio as a complementary channel alongside TV, and reduce emphasis on Newspaper. The final interaction-based model provides a more realistic basis for forecasting sales and allocating advertising budgets effectively.

## Repository Structure
- `advertising-sales-analysis.ipynb` → main notebook
- `data/` → dataset
- `images/` → exported charts
- `README.md` → project summary

## Next Improvements
- Compare interaction models with nonlinear alternatives
- Add feature engineering for campaign effects
- Build an interactive dashboard for scenario analysis
- Extend the analysis with out-of-sample forecasting
