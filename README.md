# House Price Prediction

## Objective
Predict house prices and understand what drives them.

## Dataset
Ames Housing.

## Steps performed
EDA, feature selection, imputation and One-Hot Encoding, correlation heatmap, 80/20 split, Linear and Ridge regression, residual and coefficient analysis.

## Tools
Python, pandas, numpy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Outcome
Linear Regression R2 0.907, RMSE about $25.8k; Ridge similar. Very cheap and very expensive houses are under-predicted.

## How to run
```
pip install -r requirements.txt
jupyter notebook 02_house_price_regression.ipynb
```
