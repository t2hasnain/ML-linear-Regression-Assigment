🚀 Multi-Dataset Linear Regression Analysis
Batch 10 - Machine Learning Assignment
🎯 Project Objective
The goal of this project is to implement and evaluate Linear Regression models across four diverse industries: Advertising, Education, Real Estate, and Insurance. Instead of just looking at historical data, these models are designed to predict future outcomes based on specific input features.

📂 Datasets & Insights
Each model in this repository is trained to solve a specific problem:

Advertising Analysis: Predicting sales based on marketing spend across TV, Radio, and Newspaper.

Goal: Optimize marketing budget.

Student Performance: Predicting the final performance index using study habits and sleep patterns.

Goal: Identify key factors for academic success.

Real Estate Valuation: Estimating house prices based on age, distance to transit, and location.

Goal: Fair market pricing for buyers and sellers.

Insurance Cost Prediction: Forecasting medical insurance charges based on health metrics (BMI, smoking habit) and age.

Goal: Financial risk assessment.

🛠️ Technical Workflow
To ensure high accuracy and avoid errors, the following steps were taken:

Unique Variable Management: Each dataset uses its own set of variables (e.g., X_test_stu, X_test_ins) to prevent data leakage and feature mismatch errors.

Data Preprocessing: Handled categorical variables using Mapping (Yes/No to 1/0) and One-Hot Encoding (pd.get_dummies).

Evaluation: Models were evaluated using the R² Score to measure how well the regression line fits the actual data points.


💻 How to Use
Open the Linear_Regression_Assignment.ipynb in Jupyter Notebook.

Make sure all 4 CSV files are in the same directory.

Run all cells to see the training process and evaluation scores.

Use the model.predict() section at the bottom to test with your own custom inputs!

🧪 Libraries Used
Pandas: For data manipulation.

Scikit-Learn: For building the Linear Regression models.

Matplotlib/Seaborn: For visualizing Actual vs. Predicted results.
