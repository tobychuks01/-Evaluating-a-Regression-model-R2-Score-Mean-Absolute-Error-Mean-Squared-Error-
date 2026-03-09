# Evaluating a Regression Model

This repository contains Jupyter notebooks and lessons focused on evaluating regression models using Python and `scikit-learn`. It includes practical examples of metrics, model evaluation, and explanations of key concepts in an easy-to-understand way.

---

## Topics Covered

### 1. R² Score (Coefficient of Determination)
- Measures how well the model predicts compared to the mean of the target.
- Ranges from **0** (predicting the mean) to **1** (perfect prediction).
- Helps understand how much variance your model explains.

### 2. Mean Absolute Error (MAE)
- The average absolute difference between predicted and actual values.
- Simple to interpret: lower is better.

### 3. Mean Squared Error (MSE)
- Squares the errors before averaging, penalizing larger errors more.
- Useful for identifying models that occasionally make large mistakes.
---

## Example: Calculating R², MAE, and MSE

```python
from sklearn.metrics import r2_score, mean_absolute_error, mean_squared_error
import numpy as np

# Assuming y_test and y_pred are defined
r2 = r2_score(y_test, y_pred)
mae = mean_absolute_error(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)

print(f"R² Score: {r2}")
print(f"Mean Absolute Error: {mae}")
print(f"Mean Squared Error: {mse}")
