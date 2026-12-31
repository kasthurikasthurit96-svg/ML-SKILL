# Indian Electric Vehicle Price Prediction Using Ridge Regression

## Objective

To predict the prices of electric vehicles in India using Ridge Regression, a regularized Machine Learning algorithm. The project aims to reduce overfitting and improve prediction accuracy by applying L2 regularization.

## Dataset

- Dataset Name: Indian Electric Vehicle Dataset
- Description: Contains electric vehicle details and price-related information.
- Target Variable: Vehicle Price

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Google Colab

## Project Workflow

1. Load the Indian Electric Vehicle dataset.
2. Explore vehicle attributes and price-related features.
3. Handle missing values.
4. Encode categorical variables into numerical values.
5. Select relevant features influencing vehicle price.
6. Split the dataset into training and testing sets.
7. Standardize the input features using StandardScaler.
8. Train a Ridge Regression model with an appropriate alpha value.
9. Predict vehicle prices on training and testing data.
10. Evaluate model performance using MAE, RMSE, and R² Score.
11. Compare training and testing performance to understand overfitting.
12. Analyze different alpha values and their impact on model complexity and prediction accuracy.

## Algorithm Used

### Ridge Regression

Ridge Regression is a regularized linear regression algorithm that uses L2 regularization to reduce overfitting by adding a penalty to large coefficient values.

**Formula:**

Loss = MSE + α × Σ(β²)

Where:

- MSE: Mean Squared Error
- α (Alpha): Regularization parameter
- β: Model coefficients

## Model Evaluation Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted prices.
- **RMSE (Root Mean Squared Error):** Measures the square root of the average squared prediction errors.
- **R² Score:** Measures how well the model explains the variation in vehicle prices.

## Alpha Value Analysis

Different alpha values are tested to understand the effect of regularization.

Alpha values:
- 0.01
- 0.1
- 1
- 10
- 100

The model performance is compared using MAE, RMSE, and R² Score.

## Visualizations

- Alpha vs R² Score
- Alpha vs RMSE
- Alpha vs MAE
- Actual Price vs Predicted Price

## Expected Outcome

- Predict electric vehicle prices based on relevant features.
- Understand the working of Ridge Regression.
- Reduce overfitting using L2 regularization.
- Identify a suitable alpha value.
- Compare training and testing performance.

## Conclusion

This project demonstrates how Ridge Regression can be used to predict Indian electric vehicle prices. It also explains how L2 regularization controls model complexity and helps reduce overfitting by comparing different alpha values.
