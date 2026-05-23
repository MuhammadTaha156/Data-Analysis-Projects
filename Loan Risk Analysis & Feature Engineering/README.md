# 🏦 Loan Risk Analysis & Feature Engineering

## 📝 Project Overview
This project focuses on analyzing loan data to assess the risk of customer default. Through exploratory data analysis, outlier handling, and feature engineering, the project aims to identify key risk factors and provide stronger predictive signals for risk assessment models. 

## 🛠️ Technology Stack
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Libraries:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`

## 📂 Dataset Description
* **File:** `loan_data.csv`
* **Details:** The dataset contains 1,000 records of customer financial and loan data.
* **Features:** `loan_id`, `age`, `income`, `loan_amount`, `credit_score`, and the target variable `default`.

## 🧹 Data Preprocessing & Feature Engineering
Several crucial steps were taken to clean the data and extract better insights:
1. **Missing Value Treatment:** Handled missing values in the `income` column by imputing them with the median.
2. **Outlier Detection & Handling:** Identified unrealistic loan amounts using boxplots and successfully mitigated them by clipping extreme values to the 5th and 90th percentiles (`loan_amount_cleaned`).
3. **Debt-to-Income (DTI) Ratio:** Engineered a new `dtl_ratio` feature by dividing the cleaned loan amount by the customer's income to evaluate borrower repayment capacity.
4. **Risk Categorization:** Segmented raw `credit_score` data into actionable `risk_category` bins to simplify risk grouping: 
   * *High Risk* (300 - 580)
   * *Fair* (580 - 670)
   * *Good* (670 - 740)
   * *Excellent* (740 - 850)

## 💡 Key Findings
* **Correlation Analysis:** Generated a correlation matrix heatmap to visually understand the interactions between age, income, loan amounts, and credit scores.
* **Default Rate Analysis:** Calculated the default percentages grouped by the newly engineered `risk_category` to understand actual default behavior across different credit profiles, laying a solid foundation for predictive modeling.

## 🚀 How to Run the Project
1. Clone this repository to your local machine.
2. Ensure you have Python installed along with the necessary data science libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`).
3. Open `main.ipynb` in your preferred Jupyter environment.
4. Run the cells sequentially to observe the data cleaning, feature engineering, and statistical summaries.
