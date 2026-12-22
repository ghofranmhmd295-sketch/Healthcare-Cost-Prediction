Healthcare Cost and Medical Insurance Charges Prediction
Project Overview
This project uses Machine Learning regression models to predict individual medical insurance charges based on personal and lifestyle-related features.

The project focuses on analyzing how age, BMI, smoking status, and region affect medical insurance costs.
Dataset
- Dataset Size: 1,338 records
- Total Columns: 7
- Input Features:
  - Age
  - BMI
  - Smoker
  - Region
- Target Variable: Charges
Data Preprocessing
The following preprocessing steps were applied:
- Checked for missing values.
- Checked for duplicate records.
- Applied One-Hot Encoding to categorical features (Smoker and Region).
- Split the dataset into training and testing sets.
- Training samples: 1,070
- Testing samples: 268
Machine Learning Models
Two regression models were implemented:
1. Linear Regression
2. Random Forest Regressor
Random Forest hyperparameters were tuned using GridSearchCV with 5-fold cross-validation.
Model Evaluation
The models were evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
Results
Model	MAE	RMSE	R²
Linear Regression	4223.00	5843.20	0.7801
Random Forest	2662.92	4565.37	0.8657
Best Model
Random Forest achieved the best performance:
- MAE: 2662.92
- RMSE: 4565.37
- R²: 0.8657
Feature Importance
The feature importance analysis using Permutation Importance showed the following ranking:
1. Smoker
2. Age
3. BMI
4. Region
Smoking status was the most influential feature in predicting medical insurance charges.
Conclusion
The results show that Random Forest outperformed Linear Regression in predicting medical insurance charges on the selected test dataset.

The project demonstrates the application of data preprocessing, categorical encoding, regression models, model comparison, and feature importance analysis.
Technologies Used
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
- Machine Learning
