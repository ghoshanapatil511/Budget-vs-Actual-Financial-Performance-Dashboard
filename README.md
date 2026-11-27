# Budget-vs-Actual-Financial-Performance-Dashboard
# 📊 *Budget vs. Actual Financial Performance Dashboard*

## 📌 *Project Overview*
This end-to-end *Power BI Financial Analytics Dashboard* compares budgeted targets against actual financial performance across accounts, departments, fiscal years, and transactions. Instead of placing all screenshots at the end, each dashboard page and individual chart is explained step-by-step along with its corresponding visual preview.

---

## 🛠️ *Tools & Data Model*
* *Tools:* Power BI Desktop, Power Query, DAX, Excel/CSV
* *Core Tables:*
  * *Account:* Account ID, Account Name, Account Type, Accounting Category
  * *Budget:* Budget ID, Account ID, Department, Fiscal Year, Month Start, Budget Amount
  * *Department:* Department ID, Department Name, Department, Cost Center, Location
  * *Financial Transaction:* Transaction ID, Transaction Date, Account ID, Account, Department, Vendor Org, Payment Mode, Description, Fiscal Year, Month Start
  * *DMonth:* Month Start, Month Strategy, Budget Utilization, Budget Variance, Remaining Budget, Total Actual, Total Budget, Total Transaction

---

## 📈 *Dashboard Pages & Visual Breakdown*

---

### *1️⃣ Page 1: Financial Budget vs. Actual Analysis*
This page gives an executive overview of total budget, actual spending, budget variance, and overall budget utilization.

#### *🎛️ Slicers & KPI Cards*
Includes *4 Slicers* (Fiscal Year, Department, Account Category, Payment Mode) and *7 KPI Cards* showing Total Actual (33.27M), Average of Amount (58K), Budget Utilization % (74.59%), Total Budget (44.61M), Budget Variance (11.34M), Count of Transactions (573), and Top Vendor (Airtel Business).

![Page 1 KPI Cards and Slicers](https://github.com/ghoshanapatil511/Budget-vs-Actual-Financial-Performance-Dashboard/blob/main/Financial%20Budget%20vs%20Actual%20analysis.png)

#### *🍩 Total Actual and Total Budget by Account Category (Donut Chart)*
Displays the share of actual expenditure compared to budgeted allocation across different accounting categories.

![Total Actual and Total Budget by Account Category](https://github.com/ghoshanapatil511/Budget-vs-Actual-Financial-Performance-Dashboard/blob/main/Account%20%26%20Expence%20Analysis.png)

#### *📊 Total Budget, Total Actual and Budget Variance by Year (Combo Chart)*
Tracks annual budget versus actual spending alongside the year-over-year budget variance trend.

![Total Budget Actual and Variance by Year](screenshots/p1_yearly_variance.png)

#### **📉 Total Actual, Total Budget and Budget
<img width="749" height="427" alt="image" src="https://github.com/user-attachments/assets/b4f012db-a0c1-42a0-9db1-0859c7b7b956" />
