# Customer Churn Analysis & Prediction

An end-to-end machine learning project that analyzes customer behavior, identifies churn patterns, and predicts the probability of customer churn using **Python, SQL, Pandas, Scikit-learn, and Streamlit**.

---

## 📌 Project Overview

Customer churn is a major challenge for subscription-based businesses. Identifying customers who are likely to leave allows businesses to take proactive retention measures.

This project analyzes **100,000 customer records** and builds machine learning models to predict whether a customer is likely to churn.

The project covers the complete machine learning workflow:

```text
Data Collection
      ↓
Data Cleaning
      ↓
SQL Analysis
      ↓
Exploratory Data Analysis
      ↓
Feature Engineering
      ↓
Train/Test Split
      ↓
Machine Learning
      ↓
Model Evaluation
      ↓
Hyperparameter Tuning
      ↓
Final Model
      ↓
Churn Prediction
      ↓
Streamlit Application
```

---

## 🎯 Objectives

* Analyze customer churn patterns.
* Identify factors associated with customer churn.
* Perform SQL-based customer analysis.
* Prepare customer data for machine learning.
* Train multiple classification models.
* Compare model performance.
* Tune the Random Forest model.
* Predict individual customer churn probability.
* Build an interactive Streamlit application.
* Support data-driven customer retention strategies.

---

## 📊 Dataset

The project uses a dataset containing:

| Property            |                 Value |
| ------------------- | --------------------: |
| Number of Customers |               100,000 |
| Number of Features  |                    21 |
| Target Variable     |                 Churn |
| Problem Type        | Binary Classification |

### Main Features

* `customerID`
* `gender`
* `SeniorCitizen`
* `Partner`
* `Dependents`
* `tenure`
* `PhoneService`
* `MultipleLines`
* `InternetService`
* `OnlineSecurity`
* `OnlineBackup`
* `DeviceProtection`
* `TechSupport`
* `StreamingTV`
* `StreamingMovies`
* `Contract`
* `PaperlessBilling`
* `PaymentMethod`
* `MonthlyCharges`
* `TotalCharges`
* `Churn`

### Target Variable

```text
Yes → Customer Churn
No  → Customer Retained
```

For machine learning:

```text
Yes → 1
No  → 0
```

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Data Analysis

* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn

### Database

* SQLite
* SQL

### Machine Learning

* Scikit-learn

### Model Persistence

* Joblib

### Deployment / UI

* Streamlit

---

## 📁 Project Structure

```text
customer-churn-prediction/
│
├── data/
│   ├── raw/
│   │   └── customer_churn_100k.csv
│   │
│   └── churn.db
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── sql/
│   └── churn_analysis.sql
│
├── src/
│   ├── __init__.py
│   └── predict.py
│
├── models/
│   ├── churn_model.pkl
│   └── features.pkl
│
├── reports/
│   └── figures/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🔄 Project Workflow

## 1. Data Loading

The customer dataset was loaded using Pandas.

```python
df = pd.read_csv(
    "data/raw/customer_churn_100k.csv"
)
```

The dataset contains 100,000 customer records.

---

## 2. Data Cleaning

The following preprocessing steps were performed:

* Removed unnecessary customer identifiers.
* Checked missing values.
* Checked data types.
* Converted the target variable into binary format.
* Prepared categorical variables for machine learning.

---

## 3. SQL Analysis

SQLite was used to perform business-oriented analysis.

Examples of SQL analysis include:

### Total Customers

```sql
SELECT COUNT(*) AS total_customers
FROM customers;
```

### Churned Customers

```sql
SELECT COUNT(*) AS churned_customers
FROM customers
WHERE Churn = 'Yes';
```

### Churn Rate

```sql
SELECT
    SUM(
        CASE
            WHEN Churn = 'Yes' THEN 1
            ELSE 0
        END
    ) * 100.0 / COUNT(*) AS churn_rate
FROM customers;
```

### Churn by Contract

```sql
SELECT
    Contract,
    COUNT(*) AS total_customers,
    SUM(
        CASE
            WHEN Churn = 'Yes' THEN 1
            ELSE 0
        END
    ) AS churned_customers
FROM customers
GROUP BY Contract;
```

SQL analysis was used to understand relationships between churn and customer attributes.

---

# 📈 Exploratory Data Analysis

Several exploratory analyses were performed.

### Churn Distribution

Analyzed the distribution between:

* Churned customers
* Retained customers

### Contract Analysis

Compared churn across:

* Month-to-month
* One-year
* Two-year contracts

### Internet Service Analysis

Compared churn rates across different internet service types.

### Monthly Charges

Analyzed the relationship between monthly charges and churn.

### Tenure

Compared customer tenure between churned and retained customers.

### Correlation Analysis

Examined relationships between numerical features such as:

* Tenure
* Monthly Charges
* Total Charges
* Senior Citizen status

---

# ⚙️ Feature Engineering

Categorical variables were converted into numerical features using one-hot encoding.

Example:

```python
X = pd.get_dummies(
    X,
    drop_first=True
)
```

The target variable was converted using:

```python
df["Churn"] = df["Churn"].map({
    "Yes": 1,
    "No": 0
})
```

The dataset was divided into:

```text
80% Training Data
20% Testing Data
```

using:

```python
train_test_split(
    test_size=0.20,
    random_state=42,
    stratify=y
)
```

---

# 🤖 Machine Learning Models

Three models were developed and compared.

## 1. Logistic Regression

Used as the baseline classification model.

## 2. Random Forest

Used to capture nonlinear relationships between customer attributes and churn.

## 3. Tuned Random Forest

Random Forest hyperparameters were optimized using `GridSearchCV`.

The tuning process considered:

* `n_estimators`
* `max_depth`
* `min_samples_split`

The tuning objective used F1-score.

---

# 📊 Model Performance

The final experimental results were:

| Model               |   Accuracy |    ROC-AUC |
| ------------------- | ---------: | ---------: |
| Logistic Regression | **81.58%** | **0.7402** |
| Random Forest       |     81.36% |     0.7358 |
| Tuned Random Forest |     81.41% |     0.7341 |

### Best Model

Based on the current experiment:

**Logistic Regression**

### Best Accuracy

**81.58%**

### Best ROC-AUC

**0.7402**

The Logistic Regression model performed slightly better than the Random Forest models on the current dataset and evaluation setup.

---

# 📌 Evaluation Metrics

The models were evaluated using:

### Accuracy

Percentage of total predictions that were correct.

### Precision

Measures how many customers predicted as churners actually churned.

### Recall

Measures how many actual churners were correctly identified.

### F1-Score

Harmonic mean of precision and recall.

### ROC-AUC

Measures the model's ability to distinguish between churned and retained customers.

### Confusion Matrix

Used to analyze:

* True Positives
* True Negatives
* False Positives
* False Negatives

---

# 🔍 Feature Importance

Random Forest feature importance was used to identify the features contributing most strongly to the model's predictions.

Example:

```python
feature_importance = pd.DataFrame({
    "Feature": X.columns,
    "Importance": random_forest.feature_importances_
})
```

The results can be visualized to understand the most influential customer characteristics.

---

# 💼 Business Insights

The analysis can help businesses identify potentially high-risk customer segments.

Potential retention strategies include:

* Targeted discounts for high-risk customers.
* Personalized retention offers.
* Improved onboarding for new customers.
* Customer support interventions.
* Incentives for longer-term contracts.
* Pricing or service-plan optimization.

The model's probability output can help prioritize customers for retention campaigns.

---

# 🚀 Streamlit Application

The project includes a Streamlit application that allows users to enter customer information and receive a churn prediction.

The application accepts information such as:

* Gender
* Senior citizen status
* Partner status
* Dependents
* Tenure
* Phone service
* Internet service
* Online security
* Technical support
* Contract
* Payment method
* Monthly charges
* Total charges

The application returns:

```text
Churn Probability
+
Churn Risk Classification
```

Example:

```text
Churn Probability: 78.4%

High Churn Risk
```

---

# ▶️ How to Run the Project

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/customer-churn-prediction.git
```

Move into the project:

```bash
cd customer-churn-prediction
```

---

## 2. Create a Virtual Environment

Windows:

```bash
python -m venv venv
```

Activate:

```bash
venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Run the Notebook

Open:

```text
notebooks/churn_analysis.ipynb
```

Run the cells sequentially to reproduce the analysis and model training.

---

## 5. Run the Streamlit Application

From the project root:

```bash
streamlit run app.py
```

The application will open in your browser.

---

# 💾 Saved Model

The trained model is saved using Joblib:

```text
models/churn_model.pkl
```

The corresponding feature names are stored in:

```text
models/features.pkl
```

This allows the prediction system to load the trained model without retraining.

---

# 🔮 Example Prediction

A customer with characteristics such as:

```text
Tenure: 3 months
Contract: Month-to-month
Internet Service: Fiber optic
Monthly Charges: 95.50
Payment Method: Electronic check
Technical Support: No
```

may receive a higher predicted churn probability.

The prediction is then displayed through the Streamlit interface.

---

# 📌 Business Impact

A production version of this system could help a business:

* Identify high-risk customers.
* Prioritize retention campaigns.
* Reduce unnecessary retention spending.
* Improve customer engagement.
* Support data-driven decision making.
* Potentially reduce customer acquisition costs by retaining existing customers.

---

# ⚠️ Limitations

* The dataset used for this project is synthetic.
* Model performance depends on the dataset and feature representation.
* The current best ROC-AUC of 0.7402 indicates moderate predictive performance.
* Predictions should support, rather than replace, business decisions.
* Real-world deployment would require monitoring, retraining, and validation on production data.

---

# 🔮 Future Improvements

Potential improvements include:

* XGBoost
* LightGBM
* Gradient Boosting
* SMOTE for class imbalance
* Class-weight optimization
* Probability threshold tuning
* SHAP model explainability
* Advanced feature engineering
* Customer segmentation
* Automated retention recommendations
* FastAPI model serving
* Docker deployment
* AWS/GCP deployment
* Model monitoring and retraining

---

# 👨‍💻 Author

**Prathmesh Karajkar**

Machine Learning / Data Science

### Skills Demonstrated

* Python
* SQL
* Pandas
* NumPy
* Data Analysis
* Exploratory Data Analysis
* Feature Engineering
* Machine Learning
* Scikit-learn
* Model Evaluation
* Hyperparameter Tuning
* Streamlit
* SQLite

---

# ⭐ Project Highlights

```text
100,000 Customer Records
        ↓
Python + SQL Analysis
        ↓
Feature Engineering
        ↓
3 ML Models
        ↓
Model Comparison
        ↓
81.58% Best Accuracy
        ↓
0.7402 Best ROC-AUC
        ↓
Churn Probability Prediction
        ↓
Streamlit Application
```

---

## License

This project is intended for educational and portfolio purposes.
#   C u s t o m e r - C h u r n - A n a l y s i s - P r e d i c t i o n  
 