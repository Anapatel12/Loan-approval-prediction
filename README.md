Project Overview
The Loan Approval Prediction System automates the eligibility process for loan applicants using historical data. 
By analyzing features such as credit history, applicant income, and debt-to-income ratios, the model identifies potential defaulters and helps financial institutions minimize credit risk.

Key Features
Automated Data Preprocessing: Handles missing values (imputation) and outliers in financial records.
Feature Engineering: Encodes categorical variables (Gender, Education, Marriage Status) for high model compatibility.
Correlation Analysis: Visualizes how features like Credit_History impact Loan_Status.
Predictive Power: Built using robust classification algorithms (e.g., Logistic Regression or Random Forest).

Tech Stack
Language: Python 3.x
Data Handling: Pandas, NumPy
Visualization: Matplotlib, Seaborn
Modeling: Scikit-Learn

Dataset Insights
The model analyzes several key data points:
Credit History: A binary feature (0 or 1) indicating if the user has a history of timely payments—this is the strongest predictor.
Income Tiers: Analysis of Applicant vs. Co-applicant income.
Loan Amount: Determining if the requested amount is proportional to the user's income.

Installation & Usage
1. Clone the repository:
   git clone https://github.com/Anapatel12/Loan-approval-prediction.git
cd Loan-approval-prediction

2. Install necessary packages:
   pip install pandas numpy scikit-learn matplotlib seaborn

3. Execute the Notebook:
   jupyter notebook loan_prediction.ipynb

Performance Metrics
The model achieved the following results during testing:
Accuracy Score: ~80%
Critical Finding: Applicants with a Credit_History of 1 have an exponentially higher chance of approval compared to those with 0.
