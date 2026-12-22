# Healthcare Cost Prediction

A Machine Learning project for predicting medical insurance charges using *Linear Regression* and *Random Forest*.

## Overview
This project analyzes the factors affecting medical insurance costs (such as age, BMI, smoking status, and region, if present in the dataset) and builds predictive models to compare their performance.

## Tools & Libraries
- Python
- Jupyter Notebook (Healthcare_Cost_Prediction(2).ipynb)
- NumPy, Pandas
- Matplotlib / Seaborn (for data visualization)
- Scikit-learn (LinearRegression, RandomForestRegressor)

## Methodology
1. Exploratory Data Analysis (EDA) and checking for missing values and data types.
2. Data preprocessing and feature preparation (Encoding / Scaling / Train-Test Split).
3. Training the *Linear Regression* model.
4. Training the *Random Forest* model.
5. Evaluating and comparing the models using metrics such as MAE, RMSE, and R².

## How to Run
1. Open Healthcare_Cost_Prediction.ipynb in Jupyter Notebook or Google Colab.
2. Run all cells sequentially from top to bottom to reproduce the outputs and visualizations.

##Results

Two Machine Learning regression models were implemented and evaluated:

R²                  RMSE             MAE              Model  
0.7836             5796.28          4181.19           Linear Regression                  
0.8736             4429.89          2562.13           Random Forest

Best Model

Random Forest achieved the best performance, with the lowest MAE and RMSE and the highest R² score.

Feature Importance

The feature importance analysis showed that smoking status was the most influential feature, followed by age and BMI.

Conclusion

The results demonstrate that Random Forest performed better than Linear Regression in predicting individual medical insurance charges on the selected test dataset.

