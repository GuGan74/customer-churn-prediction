📊 Customer Churn Prediction (Classification Model)

This project predicts telecom customer churn using machine learning.
The dataset contains customer demographics, account information, internet service details, and billing patterns.

The goal is to identify customers likely to leave (churn) so companies can take proactive retention actions.

⭐ Key Features of the Project
✔ Thorough EDA (Exploratory Data Analysis)

Churn distribution

Contract vs churn

Payment method patterns

Internet service impact

Tenure and monthly charges analysis

✔ Data Preprocessing

Handling empty TotalCharges

Converting categorical → numeric using OneHotEncoding

Scaling numeric features

Train-test split (80/20)

🧠 Machine Learning Models Used
Model	Baseline Accuracy	Tuned Accuracy
Logistic Regression	~0.80	0.802
Random Forest	~0.79	0.8049
XGBoost	~0.78	0.8049

Tuned Random Forest and Tuned XGBoost performed the best.

📈 Evaluation Metrics

Included:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

Feature Importance (XGBoost)

🏗 Project Structure
customer-churn-prediction/
│── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│── notebooks/
│   └── churn_analysis.ipynb
│── src/
│── README.md
│── venv/

🔧 Technologies Used

Python

Pandas

NumPy

Matplotlib & Seaborn

Scikit-learn

XGBoost

Jupyter Notebook

📌 How to Run the Project
git clone https://github.com/GuGan74/customer-churn-prediction.git
cd customer-churn-prediction
pip install -r requirements.txt
jupyter notebook

📂 Notebook Overview

The notebook includes:

Data Loading

Cleaning

EDA

Preprocessing

Model Training

Hyperparameter Tuning

Final Evaluation

👤 Author

Gugan S
Data Analytics & Machine Learning Enthusiast
GitHub: https://github.com/GuGan74

LinkedIn: https://www.linkedin.com/in/gugan-s-610446355
