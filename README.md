# Car Price Prediction — CodeAlpha

## Objective
Build a machine-learning regression model to estimate the selling price of a used car from its available features.

## Dataset
This notebook is designed for the commonly used **Vehicle Dataset from CarDekho** (CSV file named `car data.csv`). Download the dataset from Kaggle:
https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho

The notebook automatically downloads the CSV from a public GitHub-hosted copy when `car data.csv` is not present locally. You may also download the [dataset CSV](https://github.com/RimjimRazdan/cars_price_prediction/blob/master/car%20data.csv) and place it beside the notebook. Original dataset source: [Kaggle — Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho).

Expected target column: `Selling_Price`. The standard dataset also includes fields such as `Year`, `Present_Price`, `Kms_Driven`, `Fuel_Type`, `Seller_Type`, `Transmission` and `Owner`.

## Workflow
1. Load and inspect the dataset.
2. Check missing values and duplicate rows.
3. Explore selling-price distribution and feature relationships.
4. Create a car-age feature from the year.
5. Encode categorical variables using one-hot encoding.
6. Train a Random Forest regression model.
7. Evaluate with MAE, RMSE and R-squared.
8. Compare actual and predicted prices and test a sample prediction.

## Run the project
```bash
python -m pip install -r requirements.txt
jupyter notebook Car_Price_Prediction.ipynb
```

Run every cell after placing the CSV file. The notebook prints the actual evaluation metrics for your dataset and split. No performance score is claimed before execution.

## Libraries
Python, pandas, NumPy, Matplotlib, Seaborn and scikit-learn.
