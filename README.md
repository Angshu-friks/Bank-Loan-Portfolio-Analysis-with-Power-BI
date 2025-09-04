 # 📊 Bank Loan Portfolio Analysis with Power BI

## 📌 Project Overview

This project analyzes a **Bank Loan Portfolio** using **MS SQL Server,
SQL Server Management Studio (SSMS), Power BI, and Excel**.\
It provides insights into loan applications, funded amounts, repayments,
borrower behavior, and loan performance to help financial institutions
make **data-driven decisions**.

------------------------------------------------------------------------

## 🎯 Objectives

-   Build and manage a relational database in **MS SQL Server**.\
-   Write **SQL queries** to extract KPIs and analyze trends.\
-   Connect SQL Server to **Power BI** for interactive dashboards.\
-   Provide insights into **loan performance, portfolio risk, and
    borrower profiles**.

------------------------------------------------------------------------

## 🗂️ Dataset

-   **File:** `financial_loan.csv`\
-   **Size:** \~39,000+ loan records\
-   **Key Fields:** Loan ID, Loan Amount, Interest Rate, DTI, Employment
    Length, Loan Purpose, Term, Loan Status, State, Home Ownership,
    Annual Income.\
-   **Data Dictionary:** See [Terminologies Used in
    Data.pdf](Terminologies%20Used%20in%20Data.pdf).

------------------------------------------------------------------------

## 🛠️ Tools & Technologies

-   **Database:** MS SQL Server 2019, SSMS\
-   **Visualization:** Power BI (DAX, Power Query)\
-   **Data Processing:** SQL, Excel\
-   **File Formats:** CSV, PBIX, PDF

------------------------------------------------------------------------

## 📊 Dashboards

### 🔹 1. Summary Dashboard

-   Total Loan Applications (with MTD & MoM trend)\
-   Total Funded Amount\
-   Total Amount Received\
-   Average Interest Rate & DTI\
-   Good Loan vs Bad Loan KPIs\
-   Loan Status Grid View

### 🔹 2. Overview Dashboard

-   Monthly Trends by Issue Date (Line Chart)\
-   Regional Loan Distribution (Filled Map)\
-   Loan Term Analysis (Donut Chart)\
-   Employment Length Distribution (Bar Chart)\
-   Loan Purpose Breakdown (Bar Chart)\
-   Home Ownership Analysis (TreeMap)

### 🔹 3. Details Dashboard

-   Tabular view with filters\
-   Loan Applications, Funded Amounts, Repayments, Interest Rate, DTI\
-   Drill-through for borrower profiles & loan performance

------------------------------------------------------------------------

## 🧾 SQL Queries

Sample SQL queries (full set in [SQL Server
Queries.pdf](SQL%20Server%20Queries.pdf)):

``` sql
-- Total Loan Applications
SELECT COUNT(id) AS Total_Applications FROM bank_loan_data;

-- Average Interest Rate
SELECT AVG(int_rate)*100 AS Avg_Int_Rate FROM bank_loan_data;

-- Good Loan Applications
SELECT COUNT(id) FROM bank_loan_data 
WHERE loan_status = 'Fully Paid' OR loan_status = 'Current';
```

------------------------------------------------------------------------

## 📈 Key Insights

-   Month-to-Month trend shows fluctuations in **loan demand and
    repayments**.\
-   **Good loans (\~86%)** dominate, but **Bad loans** pose significant
    risk.\
-   Borrowers with stable **employment length** and **home ownership**
    are less likely to default.\
-   **DTI (Debt-to-Income Ratio)** strongly correlates with loan default
    probability.

------------------------------------------------------------------------

## 📂 Repository Structure

    ├── financial_loan.csv                 # Raw dataset
    ├── Bank_Loan_Analysis.pbix            # Power BI Dashboard file
    ├── SQL Server Queries.pdf             # SQL Queries used
    ├── Domain Knowledge.pdf               # Business domain explanation
    ├── Terminologies Used in Data.pdf     # Data dictionary
    ├── Bank Loan PPT Power BI.pdf         # Project presentation
    └── README.md                          # Project documentation

------------------------------------------------------------------------

## 🚀 How to Run the Project

1.  Import `financial_loan.csv` into **MS SQL Server**.\
2.  Run the queries from `SQL Server Queries.pdf`.\
3.  Open `Bank_Loan_Analysis.pbix` in **Power BI** and connect to SQL
    Server.\
4.  Explore interactive dashboards with applied filters.

------------------------------------------------------------------------

## 📌 Key Learnings

-   Writing **SQL queries for KPIs & business reports**.\
-   Data cleaning, transformation & modeling using **Power Query**.\
-   Building **professional dashboards in Power BI** with DAX.\
-   Understanding **loan risk assessment & portfolio analysis**.

------------------------------------------------------------------------

## 👨‍💻 Author

**Angshuman Saikia**\
- [LinkedIn](https://www.linkedin.com/in/angshuman-saikia-8b8a18268)\
- [GitHub](https://github.com/angshumansaikia)

------------------------------------------------------------------------

📢 *This project is part of my Data Analytics portfolio, demonstrating
SQL + Power BI skills in the financial domain.*
