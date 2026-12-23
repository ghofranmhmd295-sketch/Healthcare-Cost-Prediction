# Healthcare Cost Prediction Using Machine Learning

## 1. Project Overview

This project uses Machine Learning regression models to predict individual medical insurance charges based on demographic, health-related, and lifestyle factors.

The objective is to analyze the factors associated with medical insurance costs, develop predictive models, and compare their performance.

Two regression algorithms were implemented:
- Linear Regression
- Random Forest Regressor

## 2. Dataset Description

The project uses the Medical Cost Personal Dataset (insurance.csv).

- *Total Records:* 1,338
- *Total Columns:* 7
- *Input Features:* 6
- *Target Variable:* charges

### Input Features

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Sex category recorded in the dataset |
| bmi | Body Mass Index |
| children | Number of dependent children |
| smoker | Smoking status |
| region | Residential region |

*Target Variable:* charges (medical insurance charges).

## 3. Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Checked for missing values. No missing values were found.
3. Checked for duplicate records. One duplicate was detected.
4. Selected six input features.
5. Applied One-Hot Encoding to categorical features (sex, smoker, and region).
6. Split the dataset into training and testing sets.

### Data Splitting

- *Training Data:* 80% (1,070 samples)
- *Testing Data:* 20% (268 samples)
- *Random State:* 42

## 4. Machine Learning Models

### Linear Regression

Linear Regression was implemented as a baseline model to predict medical insurance charges.

### Random Forest Regressor

Random Forest was implemented to capture more complex relationships between the input features and insurance charges.

Hyperparameter tuning was performed using GridSearchCV with five-fold cross-validation.

The tuning process evaluated different maximum tree depths.

## 5. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### Final Model Comparison

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 4181.1945 | 5796.2847 | 0.7836 |
| Random Forest | *2562.1266* | *4429.8857* | *0.8736* |

### Best Model: Random Forest

Random Forest achieved the best predictive performance on the test dataset.

- *MAE:* 2562.13
- *RMSE:* 4429.89
- *R²:* 0.8736

The model explains approximately 87.36% of the variation in medical insurance charges in the test dataset.

## 6. Feature Importance

Permutation Importance was used to measure how much prediction error increased when individual features were randomly shuffled.

### Linear Regression Feature Importance

| Feature | Increase in MAE |
|---|---:|
| smoker | 5831.53 |
| age | 1793.69 |
| bmi | 267.01 |
| children | 52.08 |
| region | 49.64 |
| sex | 0.80 |

### Random Forest Feature Importance

| Feature | Increase in MAE |
|---|---:|
| smoker | 6972.98 |
| age | 2652.99 |
| bmi | 1677.62 |
| children | 211.95 |
| region | 14.16 |
| sex | -3.70 |

Smoking status was the most influential feature for both models according to permutation importance.

Feature importance describes model dependence on input variables and does not establish causation.

## 7. Data Visualization

The project includes nine visualizations:

1. Charges by Smoking Status
2. Age vs. Charges
3. BMI vs. Charges
4. Average Charges by Region
5. Linear Regression: Actual vs. Predicted
6. Random Forest: Actual vs. Predicted
7. Average Charges by Sex
8. Average Charges by Children
9. Correlation Heatmap

These visualizations help explore relationships between input variables and medical insurance charges and compare model predictions.

## 8. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 9. Repository Structure

- Healthcare_Cost_Prediction_Final.ipynb — Final project notebook, including code, results, and visualizations.
- README.md — Project documentation.
- requirements.txt — Required Python libraries.

## 10. How to Run the Project

1. Download or open Healthcare_Cost_Prediction_Final.ipynb.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required Python libraries if necessary.
4. Run all notebook cells in order.
5. Review the model evaluation results, feature importance, and visualizations.

The dataset is loaded from its public GitHub source within the notebook, so an internet connection is required when loading it.

## 11. Conclusion

This project demonstrates the application of Machine Learning regression techniques to predict medical insurance charges.

Both Linear Regression and Random Forest were successfully trained and evaluated.

Random Forest outperformed Linear Regression, achieving an R² score of 0.8736 and a lower MAE of 2562.13.

The analysis also identified smoking status, age, and BMI as the most influential predictors for Random Forest.

Overall, the project demonstrates data exploration, preprocessing, regression modeling, hyperparameter tuning, model evaluation, feature importance analysis, and visualization.
