# Customer_behavior_analysis



> An end-to-end Data Analytics project using **Python, SQL, Power BI, and Gamma** to analyze customer shopping behavior and generate business insights.

---

## 📖 Overview

This project analyzes customer shopping behavior using transactional retail data containing **3,900 customer purchases**. The objective is to uncover spending patterns, customer segments, product performance, and subscription behavior through data cleaning, exploratory analysis, SQL querying, and interactive dashboarding.

---

## 📂 Dataset

- **Records:** 3,900
- **Features:** 18
- **Domain:** Retail / E-commerce

### Key Attributes
- Customer Demographics (Age, Gender, Location)
- Product Details (Item, Category, Color, Size, Season)
- Purchase Information (Amount, Previous Purchases)
- Customer Behavior (Discount, Ratings, Shipping Type)
- Subscription Status

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (Pandas, NumPy, Matplotlib) | Data cleaning & EDA |
| PostgreSQL / MySQL / SQL Server | Business analysis using SQL |
| Power BI | Interactive dashboard |
| Gamma | Business presentation |
| Git & GitHub | Version control |

---

## 🚀 Project Workflow

### 1. Data Loading
- Imported dataset using Pandas
- Explored structure with `info()` and `describe()`
- Checked missing values and data types

### 2. Data Cleaning
- Handled missing review ratings
- Renamed columns to `snake_case`
- Removed redundant columns
- Improved data consistency

### 3. Feature Engineering
- Created `age_group`
- Generated purchase frequency metrics
- Prepared analytical dataset for SQL

### 4. SQL Analysis
Performed business queries including:

- Revenue by Gender
- Top Rated Products
- Customer Segmentation
- Shipping Type Comparison
- Subscription Analysis
- Revenue by Age Group
- Discount Usage Analysis

### 5. Power BI Dashboard
Built an interactive dashboard with KPIs and filters to visualize customer behavior.

### 6. Reporting & Presentation
- Business Report (PDF)
- Stakeholder Presentation (Gamma)

---

## 📊 Dashboard Preview

> Replace this image with your dashboard screenshot after uploading it to GitHub.

![Dashboard Preview](images/dashboard.png)

---

## 📈 Key Insights

- Analyzed **3,900** customer transactions.
- Average purchase amount: **$59.76**
- Loyal customers formed the largest customer segment.
- Young Adults generated the highest overall revenue.
- Express shipping showed a slightly higher average purchase value.
- Clothing and Accessories were among the strongest performing categories.

---

## 💡 Business Recommendations

- Increase subscriber retention through loyalty programs.
- Target high-value customer segments with personalized marketing.
- Promote top-rated products in seasonal campaigns.
- Optimize discount strategies to improve profitability.

---

## 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   ├── raw_dataset.csv
│   └── cleaned_dataset.csv
│
├── python/
│   ├── eda.ipynb
│   └── data_cleaning.py
│
├── sql/
│   ├── schema.sql
│   └── business_queries.sql
│
├── powerbi/
│   └── Customer_Behavior_Dashboard.pbix
│
├── report/
│   ├── Business_Report.pdf
│   └── Gamma_Presentation.pdf
│
├── images/
│   └── dashboard.png
│
└── README.md
```

---

## ▶️ How to Run

1. Clone the repository.
2. Add the dataset to the `data/` folder.
3. Run the Python notebooks/scripts for EDA and cleaning.
4. Import the cleaned dataset into PostgreSQL, MySQL, or SQL Server.
5. Execute the SQL queries.
6. Open the Power BI dashboard (`.pbix`).
7. Review the report and Gamma presentation.

---

## 🎯 Skills Demonstrated

- Python
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Feature Engineering
- SQL
- PostgreSQL / MySQL / SQL Server
- Power BI
- Data Visualization
- Business Analytics
- Reporting

---

## 👤 Author

**Pratiyusha Kanungo**

If you found this project helpful, consider giving it a ⭐ on GitHub.
