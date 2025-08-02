# Price Prediction Model

This project uses a machine learning model to predict the sale price of equipment using historical data. The model is built using Python libraries such as pandas, numpy, and scikit-learn. A Random Forest Regressor is used for training and prediction.

## Project Overview

The goal is to predict the sale price of heavy machinery given different features such as model, usage hours, year of sale, and more.

The dataset used is from a Kaggle competition: **Blue Book for Equipment Pricing**.

## Features Used

- MachineID
- ModelID
- YearMade
- UsageBand
- SalesID
- SaleDate
- ProductGroup
- ProductSize
- and others...

## Libraries Used

- pandas
- numpy
- scikit-learn

## Model

- Algorithm: Random Forest Regressor
- Evaluation Metrics: 
  - MAE (Mean Absolute Error)
  - RMSLE (Root Mean Squared Log Error)
  - R² Score

## Steps Followed

1. **Data Loading**: Loaded the dataset using pandas.
2. **Preprocessing**:
   - Handled missing values.
   - Encoded categorical variables.
   - Converted dates to datetime format.
3. **Feature Engineering**: Extracted useful information from datetime and other features.
4. **Train-Test Split**: Used `train_test_split()` to split the dataset into training and validation sets.
5. **Model Training**: Used `RandomForestRegressor` from scikit-learn.
6. **Evaluation**: Evaluated the model using MAE, RMSLE, and R².

## How to Run

1. Clone this repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
