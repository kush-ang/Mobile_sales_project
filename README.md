# 📱 Mobile Sales Performance & Customer Insights (End-to-End EDA)

📊 **An End-to-End Exploratory Data Analysis (EDA) Project using Python to discover key sales trends, customer demographics, and brand performance for a mobile retail business.**

---

## 🚀 Project Overview
This project focuses on auditing, cleaning, and analyzing a mobile sales dataset containing transaction details across multiple years (2021-2024). The goal was to perform comprehensive **Exploratory Data Analysis (EDA)** to uncover actionable business insights, identify revenue-driving factors, and investigate sales performance dips.

### 🛠️ Tools & Technologies Used
- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

## 🧹 Data Cleaning & Feature Engineering
Before diving into analysis, a rigorous data cleaning pipeline was established:
1. **Quality Audit:** Verified data types and confirmed **0 missing (null) values** and **0 duplicate rows** across the dataset.
2. **Text Standardization:** Resolved inconsistencies in the `Day` text column using standardization techniques.
3. **Feature Creation (Order Date):** Combined separate Day, Month, and Year inputs into a single unified `Order Date` column.
4. **Chronological Sorting:** Extracted numerical months and mapped them to proper calendar names (January, February, etc.) for accurate time-series representation.

---

## 📈 Key Insights & Business Findings

### 💰 Total Business Revenue
- Generated a massive total revenue of **₹76.92 Crore** by analyzing `Units Sold` $\times$ `Price Per Unit`.

### 🏆 1. Brand Performance
- **Apple** emerges as the undisputed market leader, capturing both the highest financial revenue (**₹16.16 Crore**) and volume (**3,932 Units**). 
- **Samsung** securely holds the #2 spot in the market.

### 📅 2. Sales by Day Type
- **Weekdays** accounted for **13,619 Units**, while **Weekends** brought in **5,531 Units**. Volume remains highly consistent when broken down by daily averages.

### 📉 3. Year-over-Year (YoY) Revenue Growth
- **2021–2022:** Massive growth spike of **+345.44%**.
- **2022–2023:** Minor plateau/correction of **-3.31%**.
- **2023–2024:** A sharp decline of **-22.98%**, signaling a critical need for business strategy re-evaluation.

### 👥 4. Customer Demographics
- Consumers aged **36–50 years (Adults)** generate the maximum revenue, followed closely by the **26–35 years (Young Adults)** segment. 
- The **18–25 years (Youth)** cohort contributed the lowest overall revenue.

### 🗓️ 5. Monthly Seasonality
- **July** stands out as the peak revenue-generating month of the year, with **March** showing a secondary sales surge. **September** recorded the lowest performance.

### 💳 6. Payment Preferences
- **UPI** is the most popular payment method, capturing **26.4%** of all transactions. Cash, Credit Cards, and Debit Cards are evenly distributed at around **24%** each.

### 📍 7. Geographical Hotspots
- **Delhi** is the primary revenue engine for the business, single-handedly driving **₹20 Crore** (more than 25% of total business revenue).

---

## 🎯 Strategic Business Recommendations
1. **Focus on High-Value Demographics:** Target marketing and ad spend heavily toward the 26–50 age bracket, as they show the highest purchasing power.
2. **Investigate the 2024 Downturn:** Dig deeper into the -22.98% drop in 2024 to address competitive pressures or pricing issues.
3. **Optimize Peak Inventory:** Align product launches and aggressive promotions ahead of the high-demand periods in March and July.
4. **Protect the Core Market:** Prioritize logistics, premium inventory allocation, and local campaigns in Delhi to secure the business's largest revenue stream.

---
## Presented by: Kushang Bhattacharya

