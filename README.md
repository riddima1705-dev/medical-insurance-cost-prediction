# Medical Insurance Cost Prediction & EDA

An exploratory data analysis and regression project using the **Medical Cost Personal Dataset** (1,338 records) to predict individual medical charges with **Python (Pandas, NumPy, Matplotlib, Seaborn)** and **Scikit-learn**.

## What This Project Does
- **Data Cleaning & EDA (`medical_insurance_prediction.ipynb`):** Verifies zero missing values, analyzes correlations across numerical features, and visualizes how smoking status dramatically impacts medical charges.
- **Feature Encoding:** Converts categorical variables (`sex`, `smoker`, `region`) using one-hot encoding (`drop_first=True`).
- **Regression Modeling:** Compares **Linear Regression** vs. **Random Forest Regressor** using **R² score**, **MAE**, and **RMSE**, with an Actual vs. Predicted diagnostic plot.

## Key Takeaways
- **Smoking status** is by far the strongest driver of medical insurance costs, followed by **age** and **BMI**.
- **Random Forest Regressor** outperforms Linear Regression by capturing non-linear interactions between smoking, age, and BMI.
