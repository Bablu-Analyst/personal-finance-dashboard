# 📊 Personal Finance Dashboard & Analytics

A multi-year personal income, savings, and expense tracking system built with **Power BI** and **Power Query**. This end-to-end data analytics project transforms unstructured, horizontal Excel spreadsheets into an automated, interactive executive dashboard for real-time financial visibility and asset allocation tracking.

## 📸 Power BI Dashboard Snapshot

![Personal Finance Dashboard](assets/dashboard_snapshot.png)

> **Note:** Upload your `dashboard_snapshot.png` image inside an `assets/` folder in your repository so it renders automatically above.

## 🎯 Problem Statement & Objectives

### Business Challenge

Tracking personal finances across unstructured, multi-tab or wide-format Excel spreadsheets makes it difficult to monitor month-over-month (MoM) growth, evaluate savings rates against targets, and identify expense variances over multi-year periods.

### Project Objective

Build an automated, scalable Power BI solution that ingests raw historical financial records (Jan 2018 – Jan 2021) and delivers real-time insights into income streams, spending behavior, and investment allocation.

## 🛠️ Data Engineering & ETL Pipeline (Power Query)

To ensure clean, scalable reporting, the raw Excel database (`Finance Database.xlsx`) underwent a structured 4-step transformation pipeline in **Power Query**:

1. **Data Ingestion:** Imported raw multi-year financial logs spanning **January 2018 to January 2021**.
2. **Unpivoting Columns:** Reshaped wide, horizontal monthly column headers into normalized, tabular rows suitable for time-intelligence modeling.
3. **Data Type Casting:** Enforced strict decimal currency formats (`₹`) and standardized date structures.
4. **Data Cleansing:** Filtered out null/blank entries and established a consistent category taxonomy (`Income`, `Savings`, `Expense`).

## 📐 Analytical Layer & DAX Measures

A dedicated **Measure Table** was created to house dynamic business logic and time-intelligence calculations:

* **Total Income:** `CALCULATE(SUM('Finance'[Amount]), 'Finance'[Type] = "Income")`
* **Expense %:** `DIVIDE([Total Expenses], [Total Income], 0)`
* **Savings %:** `DIVIDE([Total Savings], [Total Income], 0)`
* **Net Worth Generated:** `[Total Savings] + [Investment Gains]`
* **MoM Trend Analytics:** Tracks month-over-month income changes (`Income Change MoM %`) against `Expense %`, `Savings %`, and a fixed `Savings Target` baseline.
* **Report Page Tooltips (`TT1` – `TT4`):** Custom visual tooltips designed for instant hover breakdowns across specific expense and savings categories.

## 📈 Key Insights & Financial Highlights (2018 Baseline & All-Time)

| Metric | 2018 Performance | All-Time (2018–2021) | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **Total Income** | `₹392K` | `₹1.51M` | Consistent primary salary supplemented by secondary income streams. |
| **Expense Ratio** | `73%` | `78%` | **House Rent** accounts for the largest share of spending (`45.91%`), followed by **Groceries & Food** (`25.74%`) and **EMIs** (`13.91%`). |
| **Savings Rate** | `27%` | `22%` | Maintained a healthy savings buffer, beating the target benchmark during peak months. |
| **Net Worth Generated** | `₹104.5K` | `₹325.5K` | **Mutual Funds** serve as the primary wealth-building channel (`59.33%`), followed by **Emergency Funds** (`19.14%`) and **Fixed Deposits** (`17.22%`). |

## 🖥️ Dashboard Architecture

* **Executive KPI Headers:** High-level cards displaying both selected-year and all-time metrics for Income, Expense %, Savings %, and Net Worth Generated.
* **Time Slicers:** Interactive Year (`2018`–`2021`) and Month (`Jan`–`Dec`) navigation controls.
* **Spend vs. Save Trend Line:** Multi-line combo chart comparing `Income Change MoM %`, `Expense %`, `Savings %`, and `Savings Target`.
* **Categorical Breakdowns:** Horizontal bar charts answering *"Where / How do I spend?"* and *"Where / How do I Save?"*.
* **Detailed Financial Statement:** Expandable matrix table providing an itemized ledger across Income, Savings, and Expense subcategories.

## 🚀 How to Use This Repository

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/personal-finance-powerbi.git
   ```
2. **Open the Report:**
   * Launch **Power BI Desktop**.
   * Open `Personal_Finance_Dashboard.pbix` included in this repository.
3. **Refresh Data:**
   * Ensure `Finance Database.xlsx` is linked properly in **Transform Data > Data Source Settings**, then click **Refresh** to load updates.

## 👤 Author
* **GitHub:** [@Bablu-Yadav](https://github.com/Bablu-Analyst)
* **LinkedIn:** [Bablu-Yadav](https://www.linkedin.com/in/bablu-yadav-62b625330/)

   
