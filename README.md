# SpendDNA_Premkumar
A Python-based transaction analysis project that explores spending patterns, monthly expenses, savings, anomalies, and spending behaviour using Pandas and NumPy.


### Personal Finance Analysis Using Python

SpendDNA is a data analysis project that explores six months of transaction history to understand spending habits, transaction patterns, vendor preferences, and financial behaviour.

The project uses Python, Pandas, and NumPy to clean transaction data, identify merchants, categorise expenses, analyse monthly spending, detect unusual transactions, and identify spending personality types.

---

## Project Overview

The main objective of SpendDNA is to convert raw transaction records into meaningful financial insights.

By analysing transaction history, the project helps understand:

- Where the money is being spent.
- Which merchants are used most frequently.
- How spending changes month by month.
- At what time of the day transactions happen.
- Which transactions are unusually large.
- What kind of spending personality the user demonstrates.

**Analysis Period:** January – June 2024  
**Dataset:** Rahul Sharma Transaction History  
**Project Type:** Data Analysis  
**Tools:** Python, Google Colab

---

## Technologies Used

- Python
- Pandas
- NumPy
- Google Colab
- Jupyter Notebook

---

## Project Features

### 1. Data Cleaning and Preprocessing
- Loaded transaction data using Pandas.
- Checked missing values and duplicate records.
- Converted date values into datetime format.
- Cleaned Amount and Balance columns.
- Standardised transaction types into CREDIT and DEBIT.
- Checked the final data quality.

### 2. Vendor Extraction
- Identified merchants from transaction descriptions.
- Created a vendor keyword catalogue.
- Handled special transaction descriptions such as BUNDL, ATM withdrawals, and P2P transfers.
- Counted transactions for individual vendors.

### 3. Category Tagging
Transactions were grouped into spending categories, including:

- Food Delivery
- Quick Commerce
- E-commerce
- Transport
- Cafe
- Restaurants
- Subscriptions
- Utilities
- Groceries
- Investments
- Fuel
- Entertainment
- Personal Transfer
- Cash Withdrawal

### 4. Spending Overview
Calculated important financial metrics:

- Total Credits
- Total Debits
- Net Savings
- Savings Rate
- Top 5 Spending Categories
- Top 5 Spending Vendors

### 5. Monthly Spending Analysis
- Analysed category-wise monthly expenses.
- Compared January and June spending.
- Identified categories with increasing and decreasing spending.

### 6. Time-of-Day Analysis
- Extracted transaction hours.
- Grouped transactions into Morning, Afternoon, Evening, and Night.
- Analysed late-night food delivery transactions.
- Identified spending patterns based on transaction time.

### 7. Anomaly Detection
Used the Z-score method to identify unusually high-value transactions within spending categories.

Transactions with a Z-score greater than 2 were flagged as potential anomalies.

### 8. Spending Archetype Detection
Created rule-based spending personality categories, such as:

- The Foodie
- The Quick Commerce Junkie
- The Shopaholic
- The Investor
- The Cab Commuter
- The Late-Night Snacker
- The Subscription Lover
- The YOLO Spender
- The Disciplined Saver

### 9. Category-Hour Heatmap
Created a text-based heatmap using ASCII characters to compare transaction activity across 24 hours.

### 10. Final Financial Report
Generated a console-based report containing financial summaries, top spending categories, vendor information, monthly food delivery spending, anomalies, and detected archetypes.



## How to Run the Project

1. Open Google Colab.
2. Upload `SpendDNA_Prem_Kumar.ipynb`.
3. Upload `rahul_transactions.csv` to the Colab environment.
4. Make sure the CSV file is available at `/content/rahul_transactions.csv`.
5. Open the notebook.
6. Run the cells sequentially.
7. Review the outputs and generated financial insights.

---

## Learning Outcomes

Through this project, I practised:

- Data cleaning and preprocessing.
- Working with real-world transaction data.
- String operations and data transformation.
- Using Pandas for data analysis.
- Using NumPy for numerical calculations.
- GroupBy and Pivot Table operations.
- Financial metric calculations.
- Time-based analysis.
- Z-score-based anomaly detection.
- Rule-based behavioural analysis.
- Presenting analytical findings through reports.

---

## Project Limitations

- Vendor identification depends on predefined keywords.
- Spending archetypes are based on rule-based conditions.
- Anomaly detection identifies statistical outliers, not confirmed fraudulent transactions.
- The next step could include more detailed visualisations and improved spending recommendations.

---

## Author

**Prem Kumar Kewat**  
B.Tech – Computer Science and Engineering  
Aspiring Data Analyst

---

## Disclaimer

This project is developed for educational and data analysis purposes. The spending archetypes and anomaly results are analytical indicators and should not be considered financial advice.
