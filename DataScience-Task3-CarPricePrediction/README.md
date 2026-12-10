Task 3: Car Price Prediction with Machine Learning

Oasis Infobyte Data Science Internship

Submitted By: Vaishnavi Avinash Jadhav
Project: Car Price Prediction with Machine Learning
Task Number: 03

---

1. Project Overview

The Car Price Prediction project focuses on developing a Machine Learning model that predicts the selling price of used cars based on various vehicle characteristics.

The project uses historical car data from CarDekho to understand the relationship between vehicle features and their selling prices. Regression algorithms are trained and evaluated to identify the better-performing model.

2. Objective

The main objectives of this project are:

- Analyze used-car data to understand pricing patterns.
- Clean and preprocess the dataset.
- Perform feature engineering and exploratory data analysis.
- Build regression models to predict car selling prices.
- Compare model performance using evaluation metrics.
- Identify important features influencing car prices.

3. Dataset Information

Dataset Name: Vehicle Dataset from CarDekho
Source: Kaggle
Selected File: Car details v3.csv

The dataset contains information about used cars, including:

- Car name and manufacturing year
- Selling price
- Kilometres driven
- Fuel type
- Seller type
- Transmission
- Ownership details
- Mileage
- Engine capacity
- Maximum power
- Seating capacity

Original Dataset Size: 8,128 rows and 13 columns.

After removing duplicate records and cleaning the data, the final dataset contains 6,926 rows and 13 columns.

4. Technologies and Libraries Used

- Python
- Google Colab
- Pandas – Data manipulation
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Machine Learning and model evaluation

5. Data Preprocessing

The following preprocessing operations were performed:

1. Loaded the CarDekho dataset.
2. Checked missing values and duplicate records.
3. Removed duplicate rows.
4. Handled missing numerical and categorical values.
5. Standardized categorical values.
6. Converted mileage, engine capacity and maximum power into numerical values.
7. Created new features such as car age and car brand.
8. Applied One-Hot Encoding to categorical variables.

6. Exploratory Data Analysis (EDA)

The following visualizations were created:

- Distribution of Car Selling Prices
- Car Selling Price by Fuel Type
- Car Selling Price vs Car Age
- Feature Correlation Heatmap

These visualizations helped identify pricing patterns and relationships between vehicle features.

7. Machine Learning Models

Two regression algorithms were implemented:

Linear Regression

A supervised learning algorithm used to predict continuous numerical values by learning relationships between input features and the target variable.

Random Forest Regressor

An ensemble learning algorithm that combines multiple decision trees to improve prediction performance.

8. Model Evaluation

Both models were evaluated using the following metrics:

- Mean Absolute Error (MAE): Measures the average absolute difference between actual and predicted prices.
- Root Mean Squared Error (RMSE): Measures prediction error while giving more weight to larger errors.
- R² Score: Measures how well the model explains variations in selling prices.

The models were compared to identify the better-performing model.

9. Feature Importance

A feature importance visualization was generated using the Random Forest Regressor to identify the most influential features in predicting used-car prices.

10. Project Outcome

The project successfully demonstrates the application of regression techniques to used-car price prediction.

It provides practical experience in:

- Data cleaning and preprocessing
- Exploratory Data Analysis
- Feature engineering
- Categorical encoding
- Regression model development
- Model evaluation and comparison
- Data visualization

11. Conclusion

This project helped develop an understanding of how Machine Learning can be applied to real-world price prediction problems.

By using vehicle characteristics such as car age, mileage, engine capacity, fuel type and transmission, regression models were trained to estimate used-car selling prices.

The comparison of Linear Regression and Random Forest Regressor provided insights into the performance of different regression techniques.

---

Internship: Oasis Infobyte Data Science Internship
Task: Task 3 – Car Price Prediction with Machine Learning
Submitted By: Vaishnavi Avinash Jadhav
