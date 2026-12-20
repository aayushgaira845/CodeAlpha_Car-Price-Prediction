# Car Price Prediction — CodeAlpha

## Objective
Build a machine-learning regression model to estimate the selling price of a used car from its available features.

## Dataset
This notebook is designed for the commonly used **Vehicle Dataset from CarDekho** (CSV file named `car data.csv`). Download the dataset from Kaggle:
https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho

The `car data.csv` dataset (301 rows) is included in this repository. It is based on the [Vehicle Dataset from CarDekho on Kaggle](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho).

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

Run every cell. The notebook first looks for `car data.csv` in the same folder; if it is not there, it loads the CSV directly from this GitHub repository. The notebook creates a `Car_Age` feature from `Year`, trains/evaluates the model and prints MAE, RMSE and R-squared. The metrics are generated when you run the notebook.

## Libraries
Python, pandas, NumPy, Matplotlib, Seaborn and scikit-learn.
