Readme content:

 Credit Card Fraud Detection System

 Project Overview

The Credit Card Fraud Detection System is a data analysis and visualization project designed to identify fraudulent credit card transactions 
using real-world transaction data.This project focuses on **Exploratory Data Analysis (EDA)**, **Linear Regression**, and **Interactive Dashboard Visualization**
to understand fraud patterns and transaction behavior.
Fraudulent transactions can lead to major financial losses for customers and banks. Since millions of transactions occur daily, 
manual fraud detection is difficult and inefficient. This system helps analyze transaction data automatically and supports better fraud prevention strategies.

 Objectives

* Analyze credit card transaction data
* Detect unusual transaction patterns
* Compare fraudulent and normal transactions
* Perform statistical and correlation analysis
* Build a Linear Regression model
* Create interactive dashboards for visualization
* Support fraud risk analysis and decision-making

 Dataset Information

* **Dataset Source:** Kaggle
* **Dataset Name:** Credit Card Fraud Detection Dataset
* **Dataset Type:** Real-world transaction dataset

Selected Columns Used

| Column Name | Description                           |
| ----------- | ------------------------------------- |
| Time        | Time elapsed between transactions     |
| Amount      | Transaction amount                    |
| V1 - V28    | Anonymized transaction features       |
| Class       | Target column (0 = Normal, 1 = Fraud) |

 Removed Columns

* Duplicate transaction records
* Unnecessary identifiers
* Sparse columns
* Irrelevant metadata

 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Scikit-learn
* Jupyter Notebook / Google Colab

 Project Workflow

1. Data Collection

* Load dataset from Kaggle
* Understand dataset structure
* Analyze available features

 2. Data Cleaning & Preprocessing

* Handle missing values
* Remove duplicates
* Normalize transaction amounts
* Convert data types if needed

 3. Exploratory Data Analysis (EDA)

* Fraud vs normal transaction comparison
* Transaction amount analysis
* Correlation analysis
* Risk behavior identification

 4. Data Visualization

Visualizations used in the project:

* Bar Charts
* Histograms
* Scatter Plots
* Box Plots
* Heatmaps

 5. Predictive Modeling

* Train Linear Regression model
* Split dataset into training and testing sets
* Predict transaction-related trends
* Analyze fraud influencing factors

 6. Model Evaluation

Evaluation metrics:

* R² Score
* Residual Analysis
* Prediction Accuracy

 7. Dashboard Creation

Interactive dashboard created using Plotly with:

* Fraud distribution charts
* Transaction amount trends
* Correlation heatmaps
* Dynamic filters and charts

 Key Features

* Fraud transaction analysis
* Risk classification
* Correlation analysis
* Interactive visual dashboard
* Transaction trend analysis
* Predictive modeling support

 Risk Categories

Transactions are categorized into:

* Low Risk
* Medium Risk
* High Risk

This helps identify suspicious activities quickly.

 Expected Outcomes

* Better understanding of fraud patterns
* Improved transaction monitoring
* Enhanced fraud prevention strategies
* Data-driven decision making
* Effective visualization of transaction behavior

 How to Run the Project

1. Download the dataset from Kaggle
2. Open the project in Jupyter Notebook or Google Colab
3. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn
```

4. Run the notebook/script
5. View analysis results and dashboard

Future Enhancements

* Implement Machine Learning classification models
* Add real-time fraud detection
* Deploy dashboard as a web application
* Improve prediction accuracy using advanced algorithms

 Conclusion

This project helps analyze credit card transaction data and identify fraudulent activities through EDA, visualization, and predictive modeling.
The system supports banks and financial institutions in improving fraud detection and minimizing financial risks.

Output overview:
<img width="695" height="486" alt="image" src="https://github.com/user-attachments/assets/b3518242-e2f7-4534-9752-ba8dfa43ec97" />
<img width="891" height="594" alt="image" src="https://github.com/user-attachments/assets/4e3742b7-01a4-4661-8eba-a46f6b158480" />
<img width="878" height="577" alt="image" src="https://github.com/user-attachments/assets/e7198680-1760-4797-8a84-1a1db8bd48d5" />
<img width="691" height="484" alt="image" src="https://github.com/user-attachments/assets/90d2a4fc-faeb-41e3-916a-3b22210186e6" />

