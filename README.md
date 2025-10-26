# AI for Sustainable Development – SDG 13: Climate Action

## Project Overview
This project uses supervised machine learning to predict energy use per capita by country, supporting UN SDG 13: Climate Action. The model helps policymakers understand energy trends and plan better interventions.

## Dataset
Source: Kaggle / World Bank Open Data
Features: Year, Energy Consumption (target), Population, GDP

## Machine Learning Approach
Algorithms: Linear Regression, Random Forest Regressor
Evaluation Metrics: R², MAE, RMSE

## Results
- Best Model: Selected automatically based on highest R² on test data
- R², MAE, RMSE: Printed in notebook after training
- Model files and visualizations are included in the project folder

## Ethical and Social Reflection
The dataset may reflect incomplete data from developing regions, which can bias model outputs. The model promotes sustainability by helping predict energy use, enabling better climate planning.

## Tools and Libraries
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Joblib, pandas-datareader, python-pptx

## How to Run
1. Open `main.ipynb` in Jupyter.
2. Run all cells (top to bottom). The notebook loads `co2_by_country.csv` from the project root and predicts `energy_use_per_capita`.
3. Outputs generated:
   - `energy_model.pkl`
   - `energy_actual_vs_pred.png`
   - `presentation.pptx`
   - `article.md`

## Author
PLP Academy Week 2 Assignment – AI for Sustainable Development
