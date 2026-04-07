🏷️ Project Title

House Price Prediction using Decision Tree Regression with Model Comparison

📌 Overview

This project focuses on predicting house prices using a Decision Tree Regression model and comparing its performance with a previously implemented Linear Regression model.

The goal is to understand model behavior, overfitting, and how different algorithms perform on the same dataset.

🎯 Objectives
Build a Decision Tree Regression model
Perform hyperparameter tuning
Evaluate model performance using regression metrics
Compare results with Linear Regression
Analyze model behavior and generalization
📊 Dataset Description

The dataset contains housing-related features such as:

House size (sqft)
Number of bedrooms
Age of house
Location
House type
Condition
Furnishing

🎯 Target: house_price_usd

⚙️ Methodology
1. Data Preprocessing
Removed unnecessary columns
Encoded categorical features using one-hot encoding
2. Model Building
Decision Tree Regressor implemented
3. Hyperparameter Tuning
Used GridSearchCV
Tuned parameters:
max_depth
min_samples_split
min_samples_leaf
4. Model Evaluation
R² Score
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
📊 Results
🔹 Decision Tree (After Tuning)
Training R²: 0.993
Testing R²: 0.97
🔹 Linear Regression (Baseline)
R² Score: 0.998
MAE: ~6551
⚖️ Model Comparison
Linear Regression outperformed Decision Tree on this dataset
Decision Tree captured non-linear relationships but showed slight overfitting
Dataset exhibited strong linear patterns, favoring Linear Regression
🧠 Key Learnings
Model selection depends on data characteristics
Decision Trees are prone to overfitting without tuning
Hyperparameter tuning improves model generalization
Simpler models can outperform complex ones
🚀 Technologies Used
Python
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn
📌 Conclusion

Linear Regression proved to be the best model for this dataset due to strong linear relationships, while Decision Tree provided flexibility in capturing complex patterns but required tuning to control overfitting.

📎 Future Work
Apply Random Forest Regression
Try Gradient Boosting models
Feature engineering for better performance
