# 📊 Diwali Sales Data Analysis

## 📝 Project Overview
This project involves an in-depth Exploratory Data Analysis (EDA) of Diwali sales data. The goal of this analysis is to uncover valuable business insights regarding customer demographics, purchasing behaviors, and product performance during the festive season. By analyzing this dataset, we can identify key target audiences and optimize inventory and marketing strategies for future sales.

## 🛠️ Technologies Used
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Libraries:** * `Pandas` (Data manipulation and cleaning)
  * `NumPy` (Mathematical operations)
  * `Matplotlib` (Data visualization)
  * `Seaborn` (Advanced data visualization)

## 📂 Dataset Details
* **File:** `Diwali Sales Data.csv`
* **Contents:** The dataset includes customer details and transaction records, featuring columns such as:
  * `User_ID`, `Cust_name`, `Gender`, `Age Group`, `Age`, `Marital_Status`
  * `State`, `Zone`, `Occupation`
  * `Product_Category`, `Orders`, `Amount`

## 🧹 Data Cleaning & Preprocessing
Before analyzing the data, several cleaning steps were performed to ensure accuracy:
1. Dropped blank and unrelated columns (`Status`, `unnamed1`).
2. Removed rows with missing (null) values.
3. Converted data types (e.g., changing the `Amount` column to integers) for precise calculations.

## 💡 Key Business Insights
Through various visualizations and data grouping, the following conclusions were drawn:

1. **Customer Demographics:** * **Females** make up the majority of the customers and have significantly higher purchasing power than men.
   * The most active consumer demographic falls within the **26-35 years age group**.
2. **Geographical Reach:** * The top three states generating the highest number of orders and total sales revenue are **Uttar Pradesh, Maharashtra, and Karnataka**.
3. **Occupation & Marital Status:** * Married women represent a massive segment of the buyer base. 
   * Customers working in the **IT Sector, Healthcare, and Aviation** industries tend to spend the most.
4. **Top Product Categories:** * The highest-grossing product categories are **Food, Clothing & Apparel, and Electronics & Gadgets**.

## 🚀 Business Recommendation
To maximize revenue for upcoming festive seasons, targeted digital marketing campaigns should focus on **married women aged 26-35** working in the **IT, Healthcare, or Aviation sectors**, specifically those residing in **Uttar Pradesh, Maharashtra, and Karnataka**. Furthermore, supply chain and inventory management should prioritize stocking up on **Food, Clothing, and Electronics**.

## 💻 How to Run the Project
1. Clone this repository to your local machine.
2. Ensure you have Python installed along with the required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`).
3. Open `main.ipynb` in Jupyter Notebook or any compatible IDE (like VS Code).
4. Run the cells sequentially to view the data cleaning process and generated visualizations.

---



Feel free to connect with me or check out my other repositories!