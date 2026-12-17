# Customer Classification Using Logistic Regression

##  Project Overview

Customer Classification is a Machine Learning project that predicts whether a telecom customer will leave the company or continue using its services.

This project uses the **Telco Customer Churn Dataset** from Kaggle. Logistic Regression is used to classify customers into two categories:

- **Yes (1):** Customer will leave the company (Churn).
- **No (0):** Customer will continue using the service (No Churn).

The main objective is to understand customer behaviour and help telecom companies improve customer retention.

##  Objectives

- Load and understand the customer dataset.
- Select suitable input features.
- Identify Churn as the target variable.
- Preprocess categorical data.
- Train a Logistic Regression model.
- Predict customer churn.
- Evaluate model performance using accuracy.

##  Dataset Information

**Dataset Name:** Telco Customer Churn

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

**Dataset Details:**
- Total Records: 7,043 customers
- Total Columns: 21
- Target Column: Churn

### Selected Features

| Feature | Description |
|---|---|
| tenure | Number of months the customer stayed |
| MonthlyCharges | Monthly amount charged |
| TotalCharges | Total amount charged |
| Contract | Customer contract type |
| InternetService | Internet service type |
| PaymentMethod | Payment method |
| TechSupport | Technical support availability |
| OnlineSecurity | Online security service |
| SeniorCitizen | Senior citizen status |

**Target Variable:** Churn

##  Technologies Used

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

##  Machine Learning Algorithm

### Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for classification problems.

In this project, it predicts whether a customer will leave the telecom company or continue using its services.

##  Project Workflow

1. Import required libraries.
2. Load the customer dataset.
3. Explore and understand the dataset.
4. Check and handle missing values.
5. Remove unnecessary columns.
6. Select input features and target variable.
7. Convert categorical data into numerical data using One-Hot Encoding.
8. Apply Standard Scaling to numerical features.
9. Split the dataset into training and testing data.
10. Train the Logistic Regression model.
11. Predict customer churn.
12. Calculate model accuracy.
13. Evaluate the model using a confusion matrix and classification report.
14. Visualize customer churn distribution.

##  Model Evaluation

The model is evaluated using the following performance metrics:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

**Model Accuracy:** Add your actual accuracy after running the notebook.

##  Expected Output

The model predicts customer churn using the selected customer details.

| Prediction | Meaning |
|---|---|
| 0 | Customer will stay |
| 1 | Customer will leave |

##  Project Structure

```text
Customer-Classification/
│
├── Customer_Classification.ipynb
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
└── README.md
```

##  How to Run the Project

**Step 1:** Download or clone the project repository.

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

**Step 3:** Open JupyterLab.

**Step 4:** Open `Customer_Classification.ipynb`.

**Step 5:** Make sure the dataset CSV file is in the same folder as the notebook.

**Step 6:** Run all the cells one by one.

**Step 7:** View the prediction results and model accuracy.

##  Conclusion

The Customer Classification project successfully demonstrates the use of Machine Learning for predicting customer churn. Logistic Regression is used to classify customers based on their account and service information. Data preprocessing, feature selection, model training and evaluation are performed to build the classification model.

This project helps understand customer behaviour and how Machine Learning can support customer retention in the telecommunications industry.

##  Author

**Nikitha**

B.Sc. Computer Science with Artificial Intelligence


- Pandas Documentation
- Scikit-learn Documentation
