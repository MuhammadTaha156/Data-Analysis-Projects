# Telco Customer Churn Analysis

## 📌 Project Overview
This project focuses on analyzing customer data to identify the key factors that influence customer churn in a telecommunications company. By understanding why customers leave, the business can implement targeted retention strategies. The analysis specifically investigates variables such as contract types, payment methods, customer tenure, and demographic factors like senior citizen status.

## 🎯 Objective
To explore and analyze customer data to uncover the primary drivers of churn and provide actionable, data-driven recommendations to improve customer retention.

## 🛠️ Technology Stack
* **Python:** The core programming language used.
* **Pandas & NumPy:** For data manipulation, cleaning, and analysis.
* **Matplotlib & Seaborn:** For creating insightful data visualizations (e.g., bar charts and line graphs).
* **Jupyter Notebook:** For interactive code execution and analysis documentation (`main.ipynb`).

## 📊 Dataset Description
The dataset (`Customer Churn.csv`) contains customer-level information, including:
* **Demographics:** Gender, SeniorCitizen status, Partner, and Dependents.
* **Account Information:** Tenure, Contract type, PaymentMethod, MonthlyCharges, and TotalCharges.
* **Services Subscribed:** PhoneService, MultipleLines, InternetService, OnlineSecurity, TechSupport, StreamingTV, etc.
* **Target Variable:** `Churn` (Whether the customer left the service).

## 💡 Key Insights & Findings
Based on the exploratory data analysis, the following key trends were identified:
* **Contract Type:** Customers on **month-to-month contracts have a significantly higher churn rate (42%)** compared to those on yearly (11%) or two-year contracts (3%).
* **Payment Method:** Customers paying via **electronic checks have a churn rate of 45%**, whereas those using credit cards churn at a much lower rate of 15%.
* **Customer Tenure:** The highest risk of churn occurs early in the customer lifecycle. **50% of churn happens in the first year**, dropping dramatically to just 15% after three years of tenure.
* **Demographics:** Senior citizens exhibit a higher tendency to churn compared to non-senior customers.

## 🚀 Recommendations
1.  **Promote Long-Term Contracts:** Incentivize customers to switch from month-to-month to yearly or two-year contracts through discounts or added benefits.
2.  **Optimize Payment Methods:** Encourage customers using electronic checks to switch to more reliable and secure automated methods like credit cards or bank transfers.
3.  **Enhance Early-Stage Engagement:** Focus heavily on the customer experience during the first year. Implement proactive onboarding and early loyalty programs to pass the high-risk threshold.
4.  **Targeted Senior Citizen Programs:** Develop personalized retention programs, specialized customer service, or specific plans to cater to the senior demographic.

## 📁 Files Included
* `Customer Churn.csv`: The raw dataset used for analysis.
* `main.ipynb`: The Jupyter Notebook containing the Python code, data cleaning steps, and visualizations.
* `Teco Customer Churn Analysys.pdf`: An executive summary report detailing the findings and business recommendations.
