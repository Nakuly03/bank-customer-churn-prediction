📊 Customer Churn Prediction using Random Forest (End-to-End ML Pipeline)

🚀 Project Summary
Customer churn is one of the biggest challenges for subscription-based and service businesses.
This project builds a machine learning model to predict customer churn (Exited) using customer demographic, account, and behavioral data.

The solution is implemented using a production-style Scikit-learn Pipeline + ColumnTransformer,
ensuring clean preprocessing, reproducibility, and easy deployment.

🎯 Objective
Predict whether a customer will exit/churn based on available customer information.

Target Column: Exited
- 1 → Customer churned
- 0 → Customer retained

🧠 ML Workflow
1) Data Preparation
- Loaded dataset and cleaned column names
- Removed non-informative ID columns (RowNumber, CustomerId, Surname)

2) Feature Engineering + Preprocessing (ColumnTransformer)
Handled preprocessing automatically inside the pipeline:

Numerical Features
- Missing values → SimpleImputer(strategy="median")
- Scaling → StandardScaler()

Categorical Features
- Missing values → SimpleImputer(strategy="most_frequent")
- Encoding → OneHotEncoder(handle_unknown="ignore")

3) Model Training (Random Forest)
Used RandomForestClassifier to learn churn patterns and capture non-linear relationships.

🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn (Pipeline, ColumnTransformer, RandomForestClassifier)
- Matplotlib, Seaborn (Visualizations)

📌 Model Evaluation Metrics
The model is evaluated using:
- Accuracy Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report (Precision / Recall / F1-score)

