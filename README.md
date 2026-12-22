Healthcare Cost and Medical Insurance Charges Prediction
Project Overview
This project uses Machine Learning regression models to predict individual medical insurance charges based on personal and lifestyle-related features.

The project analyzes how age, BMI, smoking status, and region affect medical insurance costs.
Dataset
- Dataset Size: 1,338 records
- Total Columns: 7
- Input Features: Age, BMI, Smoker, Region
- Target Variable: Charges
Data Preprocessing
- Checked for missing values (no missing values found).
- Checked for duplicate records (1 duplicate detected).
- Applied One-Hot Encoding to categorical features (Smoker and Region).
- Split the dataset into training and testing sets.
- Training Samples: 1,070
- Testing Samples: 268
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
Permutation Importance (increase in MAE):
Feature	Importance
Smoker	6927.17
Age	2627.71
BMI	1683.71
Region	17.31
Smoking status was the most influential feature in predicting medical insurance charges.
Conclusion
The results show that Random Forest outperformed Linear Regression on the selected test dataset.

The project demonstrates data preprocessing, categorical encoding, regression modeling, model comparison, hyperparameter tuning, and feature importance analysis.
Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab
Repository Structure
- Healthcare_Cost_Prediction (2).ipynb — Project notebook
- README.md — Project documentation
- requirements.txt — Required Python libraries
