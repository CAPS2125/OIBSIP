# Task 3 — Car Price Prediction with Machine Learning

**Track:** Data Science — Oasis Infobyte SIP
**Author:** Christopher Argenis Preciado Silva

## Objective
Build a regression model that predicts the selling price of a used car based on features such as brand, age, mileage (kms driven), fuel type, and transmission.

## Tech Stack
- Python
- pandas
- scikit-learn
- matplotlib / seaborn
- Jupyter Notebook

## Dataset
**"Vehicle dataset from cardekho"** — download from Kaggle (requires a free account). Place the CSV in the same folder as the notebook and update the `DATA_PATH` variable at the top of the loading section if your filename differs.

Expected columns: `Car_Name`, `Year`, `Selling_Price`, `Present_Price`, `Kms_Driven`, `Fuel_Type`, `Seller_Type`, `Transmission`, `Owner`.

## Notebook Contents
1. Data cleaning: null check, duplicate removal, categorical value standardization
2. Feature engineering: `Car_Age` from `Year`, `Brand` extracted from `Car_Name`
3. EDA: selling price distribution, price vs. fuel type, price vs. car age
4. One-hot encoding of categorical variables
5. Feature correlation heatmap
6. Train/test split
7. Training of 2 regression models: Linear Regression, Random Forest Regressor
8. Evaluation: MAE, RMSE, R²
9. Feature importance chart for the best-performing model

## Results
- Linear Regression: MAE = 	1.461232, RMSE = 2.637297, R² = 0.658801
- Random Forest Regressor: MAE = 0.591075, RMSE = 0.955344, R² = 0.955228
- **Best model:** Random Forest Regressor
- **Most important feature:** Present_Price

## How to Run
1. Download the dataset CSV from Kaggle ("Vehicle dataset from cardekho").
2. Place it in the same folder as `Task3_CarPricePrediction.ipynb` (or upload it to your Colab session).
3. Update the `DATA_PATH` variable in the notebook if your filename is different from `"car data.csv"`.
4. Run all cells in order (Run All).

## Folder Structure
```
OIBSIP/DataScience-Task3-CarPricePrediction/
├── Task3_CarPricePrediction.ipynb
├── README.md
└── screenshots/ (add screenshots of the visualizations and final results)
```
