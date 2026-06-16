# 📊 Marketing Funnel & Conversion Performance Analysis

## 📌 Overview
This project was completed as part of the Future Interns Data Science & Analytics Internship.

The goal was to analyze marketing campaign and customer interaction data to evaluate funnel performance and identify factors influencing conversion outcomes. The project explored conversion trends, customer engagement patterns, and campaign effectiveness, providing data-driven recommendations for improving marketing performance.

The analysis was conducted using Python (Pandas, Matplotlib, Seaborn) for data preparation and exploratory analysis, and Power BI for dashboard development and business reporting.

## 🛠️ Tools & Technologies
- 🐍 **Python** — Data cleaning, exploration and analysis
  - 🧮 Pandas — Data manipulation and aggregation
  - 📊 Matplotlib — Data visualization
  - 📈 Seaborn — Statistical visualizations
- 📊 **Power BI** — Interactive dashboard development
- 📓 **Jupyter Notebook** — Analysis environment
- 🐙 **GitHub** — Version control and project documentation

## 📂 Dataset
- 📦 **Name:** Bank Marketing Campaign Dataset
- 🌐 **Source:** UCI Machine Learning Repository
- 📊 **Records:** 41,176 rows × 23 columns (after cleaning)
- 📅 **Period:** May 2008 – November 2010
- 🧾 **Features:** Customer demographics, contact details, campaign history, economic indicators and subscription outcome
- 🔗 **Dataset Link:** https://archive.ics.uci.edu/dataset/222/bank+marketing

## 📁 Project Structure
```text
FUTURE_DS_03/
│
├── data/
│   ├── bank-additional-full.csv                      # Original dataset
│   └── bank_marketing_cleaned.csv                    # Cleaned dataset
│
├── notebooks/
│   └── Marketing_Funnel_Conversion_Analysis.ipynb    # Data cleaning, EDA, and insights
│
├── dashboard/
│   └── Marketing_Funnel_Dashboard.pbix               # Power BI dashboard
│
├── images/
│   ├── executive_funnel_overview.png                 # Executive Funnel Overview
│   └── customer_campaign_performance.png             # Customer & Campaign Performance
│
└── README.md
```

## 📊 Key Findings
- 📉 The overall conversion rate is **11.27%** (4,639 conversions from 41,176 contacts), highlighting the challenges of cold-calling campaigns while indicating opportunities for optimization.

- 📞 **Cellular contacts achieved a 14.7% conversion rate**, compared to **5.2% for telephone contacts**, making contact method one of the most influential factors in campaign success.

- 📅 **March (50.5%), December (48.9%), September (44.9%), and October (43.9%)** recorded the highest conversion rates. In contrast, **May generated the lowest conversion rate (6.4%) despite receiving the highest contact volume**, suggesting inefficient resource allocation.

- 🏆 Customers with a **previous successful campaign outcome converted at 65.1%**, compared to **8.8% for customers with no prior campaign history**, making previous success the strongest predictor of conversion.

- ⏱️ Call duration showed a strong relationship with conversion outcomes. **Calls lasting more than 10 minutes converted at 48.6%**, while calls under 1 minute converted at just **0.02%**. Converted customers averaged **553 seconds per call**, compared to **221 seconds** for non-converted customers.

- 📊 The **first contact attempt delivered the highest conversion rate (13.0%)**. Conversion performance declined with each additional contact, falling below **9% after the fourth attempt**.

- 👥 **Students (31.4%) and retired customers (25.3%)** were the highest-converting job segments, significantly outperforming the overall conversion rate.

- 👴 Customers aged **65 years and older converted at 46.9%**, the highest among all age groups, while working-age customers between **36 and 55 years** recorded the lowest conversion rates (**8.5–8.7%**).

## 📊 Dashboard
The Power BI dashboard was designed to provide both high-level business insights and detailed campaign performance analysis through two interactive report pages.

### 📌 Page 1 — Executive Funnel Overview

Designed for marketing managers and stakeholders, this page provides a high-level view of campaign performance through KPI cards, funnel drop-off analysis, conversion distribution, contact method performance, previous campaign outcomes, and key business insights.

![Executive Funnel Overview](images/executive_funnel_overview.png)

### 🔍 Page 2 — Customer & Campaign Performance

Designed for deeper analysis, this page explores conversion trends across months, age groups, job segments, call duration categories, and contact frequency, helping identify the factors that drive successful conversions.

![Customer & Campaign Performance](images/customer_campaign_performance.png)

## ▶️ How to Run the Notebook
1. 📥 Clone this repository or download the project files locally.

2. 🐍 Install the required Python libraries:

```bash
pip install pandas matplotlib seaborn
```

3. 📓 Open the Jupyter Notebook:

```text
notebooks/Marketing_Funnel_Conversion_Analysis.ipynb
```

4. ▶️ Run all cells sequentially from top to bottom to reproduce the data cleaning, exploratory data analysis (EDA), and funnel analysis.

5. 💾 The cleaned dataset will be automatically exported to:

```text
data/bank_marketing_cleaned.csv
```

6. 📊 Open the Power BI dashboard in Power BI Desktop:

```text
dashboard/Marketing_Funnel_Dashboard.pbix
```

7. 🔍 Explore the two dashboard pages:
   - **Executive Funnel Overview**
   - **Customer & Campaign Performance**

## 👤 Author
**Ngcebo Enock Mntungwa**  
📊 Data Science & Analytics Intern — Future Interns  
🔗 [LinkedIn](https://www.linkedin.com/in/enock-mntungwa-803534227)  
🐙 [GitHub](https://github.com/John31615/)
