# Predicting Energy Use per Capita (SDG 13)

This project demonstrates how supervised machine learning can help forecast national energy use per capita, enabling better climate policy and planning in line with the UN Sustainable Development Goal 13.

## Problem
Governments need timely insights on how population and economic activity relate to energy consumption. Open data exists, but turning it into actionable predictions requires a simple, reproducible pipeline.

## Approach
We combined World Bank indicators (energy use per capita, GDP, population) into a country-year dataset. We trained two regressors:
- Linear Regression
- Random Forest Regressor

We evaluated with R², MAE, and RMSE. The best model is selected automatically by R² on a held-out test set.

## Results
The notebook prints a comparison table with metrics and saves:
- `energy_model.pkl`
- `energy_actual_vs_pred.png`
- `presentation.pptx`

## Impact and Ethics
- Potential bias: Data coverage may be weaker for some regions/years, skewing results.
- Mitigations: Transparency about data gaps, simple baseline methods, and regular updates from open sources.
- Sustainability: Better energy forecasting supports evidence-based climate action and resource allocation.

## Reproducibility
Run `main.ipynb`. The notebook loads `co2_by_country.csv` from the project root and builds models to predict `energy_use_per_capita`.

— PLP Academy Week 2 Assignment
