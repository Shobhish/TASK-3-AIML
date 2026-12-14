# Task 3: Linear Regression

## Overview

This project implements simple and multiple linear regression using scikit-learn to predict house prices from the Housing dataset. It covers data preprocessing, train-test splitting, model training, evaluation with MAE, MSE, RMSE, and R², and interpretation of regression coefficients.

## Objective

- Understand and implement simple linear regression.
- Understand and implement multiple linear regression.
- Evaluate model performance using regression metrics.
- Visualize the regression line and interpret coefficients.

## Dataset

The dataset `Housing.csv` contains information about residential properties, including:

- Price (target variable)
- Area
- Number of bedrooms
- Number of bathrooms
- Number of stories
- Main road access
- Guest room
- Basement
- Hot water heating
- Air conditioning
- Parking
- Preferred area
- Furnishing status

The target variable is `price`.

## Tools and libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Workflow

### 1. Data loading and inspection

- Loaded `Housing.csv` with Pandas.
- Checked shape, data types, and column names.
- Verified that the dataset contains no missing values.
- Verified that the dataset contains no duplicate rows.

### 2. Data preprocessing

- Standardized column names to lowercase.
- Converted yes/no categorical columns to 1/0.
- Applied one-hot encoding to `furnishingstatus` using `drop_first=True`.
- Confirmed that all features are numeric after encoding.

### 3. Train-test split

- Split the data into 80% training and 20% testing sets.
- Used `random_state=42` for reproducibility.

### 4. Simple linear regression

- Used `area` as the single predictor for `price`.
- Trained a `LinearRegression` model from scikit-learn.
- Plotted the regression line over the test data.
- Interpreted the intercept and the area coefficient.

### 5. Multiple linear regression

- Used all encoded features to predict `price`.
- Trained a second `LinearRegression` model.
- Compared predicted prices against actual prices.

### 6. Model evaluation

- Evaluated both models using:
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - R² score

### 7. Coefficient interpretation

- Sorted coefficients by magnitude.
- Identified the features with the strongest positive and negative effects on price.
- Explained that each coefficient represents the change in predicted price for a one-unit change in that feature, holding all other features constant.

## Results

| Metric | Simple Regression (Area) | Multiple Regression |
|---|---|---|
| MAE | 0.00 | 0.00 |
| MSE | 0.00 | 0.00 |
| RMSE | 0.00 | 0.00 |
| R² | 0.00 | 0.00 |

Replace the placeholder values in this table with the actual results from your notebook.

## Key observations

- The multiple regression model performs better than the simple model because it uses more information.
- Area has a positive effect on price, meaning larger houses tend to cost more.
- Features such as bathrooms, air conditioning, and preferred area tend to increase price.
- Furnishing status and location-related features also influence price.
- The simple model is easier to interpret but captures only one dimension of house value.

## Coefficient interpretation notes

- A positive coefficient means the feature increases the predicted price.
- A negative coefficient means the feature decreases the predicted price.
- The magnitude shows how strongly the feature affects price, assuming other features stay constant.
- For one-hot encoded features, coefficients are relative to the dropped baseline category.

## Limitations

- Linear regression assumes a linear relationship between features and price.
- Correlated features can make individual coefficients unstable.
- Outliers in price or area can strongly influence the fitted line.
- The model does not capture complex non-linear patterns.
- Results depend on the specific train-test split.

## Project structure

```text
task3-linear-regression/
├── Housing.ipynb
├── Housing.csv
├── requirements.txt
├── README.md
└── outputs/
    ├── area_vs_price.jpeg
    ├── actual_vs_predicted.jpeg
    ├── feature_coefficients.jpeg
```

## How to run

1. Install the required libraries:

```bash
pip install -r requirements.txt
```

2. Place `Housing.csv` in the project folder.

3. Run the notebook:

```bash
jupyter notebook Task3_Linear_Regression.ipynb
```

4. Or run the script:

```bash
python linear_regression.py
```

## What I learned

- How to prepare a mixed-type dataset for regression.
- How to fit simple and multiple linear regression models.
- How to evaluate regression models with MAE, MSE, RMSE, and R².
- How to visualize regression results.
- How to interpret regression coefficients in real-world terms.

## Author

Shobhish — BCA graduate specializing in AI/ML and Robotics
