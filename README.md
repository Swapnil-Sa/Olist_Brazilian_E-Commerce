# 📊 Olist Brazilian E-Commerce Analysis
 
## 🔍 Project Overview
This project analyzes the Brazilian e-commerce dataset (Olist) to uncover key business insights related to **sales performance, delivery efficiency, and customer satisfaction**.
 
The analysis focuses on identifying:
- Revenue trends
- Top-performing categories and regions
- Delivery performance and its impact on customer ratings
- Business growth opportunities
 
---
 
## 🎯 Objectives
- Analyze sales and revenue distribution
- Identify high-performing states and categories
- Evaluate delivery efficiency
- Measure the impact of delays on customer satisfaction
- Provide data-driven business recommendations
 
---
 
## 🛠 Tools & Technologies
- **Python** (Data Cleaning & Preprocessing)
- **Excel** (Initial Data Handling)
- **Power BI** (Dashboard & Visualization)
- **DAX** (KPI Calculations)
 
---
 
## 📂 Dataset
Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle), covering September 2016 to August 2018.
 
The dataset includes:
- Orders
- Customers
- Order Items
- Payments
- Reviews
- Products
- Sellers
 
> ⚠️ Note: Some large dataset files are not uploaded due to GitHub size limitations.
 
---
 
## 📊 Dashboard
👉 [Download Power BI Dashboard](https://1drv.ms/u/c/a690879944869f7a/IQBoTltInlxTSqu-vFCSXgGQATO9LnmJnk75CMd7em778fI?e=hiiUIR)
 
---
## 📊 Dashboard Insights
 
<p align="center">
  <b>Sales Performance</b><br>
  <img src="Images/Screenshot%202026-12-24%20175804.png" width="100%">
</p>
 
<p align="center">
  <b>Delivery Analysis</b><br>
  <img src="Images/Screenshot%202026-12-24%20175822.png" width="100%">
</p>
 
---
 
## 📈 Key Insights
 
### 🟡 Revenue Analysis
- Total Revenue: **R$15.84M** (item price + freight) from **99.4K orders**, average order value **R$160.99**
- São Paulo (SP) contributes **~37% of total revenue (~R$5.9M)**. SP, RJ and MG together make up **~62%**
- The top 5 product categories account for **~39%** of revenue. Health & Beauty leads with **R$1.44M**
- Revenue grew through 2017, from **R$0.14M in January to R$1.18M in November**, then held at **R$0.99M to R$1.16M per month** through August 2018, where the data ends
 
---
 
### 🚚 Delivery Performance (delivered orders only)
- On-time delivery rate: **~92%**
- Late delivery rate: **~8%** (about 7.8K orders)
- Average delivery time: **~12 days per order**
 
---
 
### ⭐ Customer Satisfaction
- Late orders score **~1.73 points lower** in reviews than on-time orders (delivered orders only)
- Late delivery is strongly associated with worse customer ratings
 
---
 
### 🌍 Regional Insights
- SP has:
  - Highest revenue
  - Fastest delivery (~8 days)
- The slowest states are RR (~29 days), AP and AM, up to **~3.5× slower than SP**
- Northern and northeastern states show:
  - Longer delivery times
  - Lower revenue contribution
 
---
 
## 💡 Business Recommendations
 
### 1️⃣ Revenue Protection (RJ)
- RJ generates ~R$2.1M but has a high late-delivery rate (~13% vs ~8% overall)
- Improving delivery may protect revenue and improve ratings
 
---
 
### 2️⃣ Growth Opportunity
- Health & Beauty is the top category (R$1.44M, ~9% of revenue), but only narrowly ahead of Watches & Gifts (R$1.31M) and Bed, Bath & Table (R$1.24M)
- No single category dominates, so growth in the top categories is worth testing before committing inventory
 
---
 
### 3️⃣ Revenue Trend & Seasonality
- November 2017 was the peak month (R$1.18M)
- Monthly revenue stayed flat at about R$1.0M to R$1.16M through 2018, so the 2017 ramp-up did not continue
- Only 2017 has a full year of data, so seasonal patterns can't be confirmed from this dataset
 
---
 
### 4️⃣ Reduce Dependence on One Region
- SP, RJ and MG bring in about 62% of revenue
- The slowest states are also the smallest by revenue. This data can't show whether slow delivery limits sales or whether these are simply small markets
 
---
 
## ⚠️ Data Notes & Limitations
- 2016 has only a few months of data and 2018 ends in August. Months were compared by year, because adding years together makes January to August look larger than September to December
- The Delivery Analysis page uses delivered orders only, so its revenue is slightly lower than on the Sales page
- Revenue includes freight
- The dataset has no marketing, pricing or competitor information. The analysis shows what happened, not why, and the rating gap is an association, not proof that late delivery causes low ratings
 
---
 
## 🧠 Key Learnings
- Data modeling and relationship design in Power BI
- Importance of choosing correct measures for analysis
- Checking data coverage by year before trusting a trend
- Knowing what is being averaged: the average of state averages (18.3 days) is not the average per order (12.1 days)
- Translating data into business insights
- Building interactive dashboards for decision-making
 
---
 
## 🚀 Conclusion
This project demonstrates how data analysis can uncover actionable insights and help businesses improve performance, optimize operations, and increase customer satisfaction.
 
---
 
## 👤 Author
**Swapnil Sanjeev**
[GitHub](https://github.com/Swapnil-Sa) | [LinkedIn](https://linkedin.com/in/swapnil-sanjeev)
 
