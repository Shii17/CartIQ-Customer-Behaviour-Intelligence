# CartIQ-Customer-Behaviour-Intelligence
From raw data to actionable insight — a full-stack analytics project on retail customer behaviour using Python, PostgreSQL, and Power BI.

# 🛍️ CartIQ — Customer Behaviour Intelligence

> From raw data to actionable insight — a full-stack analytics project on retail customer behaviour using Python, PostgreSQL, and Power BI.

---

## 📌 Project Overview

This project analyses a retail customer dataset to uncover actionable insights around revenue, purchasing habits, product preferences, and customer segmentation. The workflow covers the full data pipeline — from raw data cleaning in Python, to structured querying in SQL, to interactive dashboards in Power BI.

---

## 🗂️ Dataset

- **Size:** ~3,900 rows, 18 columns  
- **Key Fields:** Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Review Rating, Subscription Status, Discount Applied, Previous Purchases, Frequency of Purchases

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (Pandas) | Data cleaning, feature engineering |
| PostgreSQL | Data storage and SQL analysis |
| Power BI | Interactive dashboard and visualizations |
| SQLAlchemy / psycopg2 | Connecting Python to PostgreSQL |

---

## 📁 Project Structure
CartIQ-Customer-Behaviour-Intelligence/
│
├── README.md
├── .gitignore
│
├── customer_behaviour_analysis.ipynb
├── customer_behaviour_analysis.sql
└── customer_behaviour_analysis.pbix

---

## 🔄 Workflow

### 1. Data Cleaning (Python)
- Loaded raw CSV using Pandas
- Imputed missing `Review Rating` values using **category-wise median** to preserve category-level trends
- Standardised column names (lowercase, underscores)
- Engineered two new features:
  - `age_group` — binned into Teen / Young / Adult / Senior
  - `purchase_frequency_days` — mapped frequency labels (e.g. "Weekly") to numeric day intervals
- Discovered `promo_code_used` was fully redundant with `discount_applied` and dropped it

### 2. Loading to PostgreSQL
- Used SQLAlchemy to push the cleaned DataFrame into a PostgreSQL table (`customer`)
- Simulates a real-world analytics workflow with structured querying

### 3. SQL Analysis
Ten business questions answered using SQL:

| # | Business Question |
|---|------------------|
| Q1 | Total revenue by gender |
| Q2 | Discount users who still spent above average |
| Q3 | Top 5 products by average review rating |
| Q4 | Average purchase amount by shipping type (Standard vs Express) |
| Q5 | Revenue and spend comparison by subscription status |
| Q6 | Top 5 items with the highest discount usage rate |
| Q7 | Customer segmentation — New / Returning / Loyal |
| Q8 | Top 3 items per category by order volume (window function) |
| Q9 | Repeat buyers by subscription status |
| Q10 | Revenue contribution by age group |

### 4. Power BI Dashboard
- Interactive dashboard built on top of the PostgreSQL data
- Covers revenue trends, customer segments, product performance, and discount impact

---

## 💡 Key Findings

- **Subscribed customers** generate significantly higher total revenue and have a higher average spend per transaction
- **Loyal customers** (10+ previous purchases) make up a disproportionate share of total orders
- **The 30–39 age group** is the highest revenue-contributing segment
- Several items have **discount rates above 50%**, suggesting potential margin concerns
- Review ratings are fairly uniform, with top-rated items clustering between **4.0–4.5**

---

## ⚙️ How to Run Locally

### Prerequisites
- Python 3.8+
- PostgreSQL
- Power BI Desktop

### Steps

1. **Clone the repository**
```bash
   git clone https://github.com/Shii17/CartIQ-Customer-Behaviour-Intelligence.git
```

2. **Install Python dependencies**
```bash
   pip install pandas sqlalchemy psycopg2-binary python-dotenv
```

3. **Set up environment variables** — create a `.env` file in the root:
   DB_HOST=localhost
   DB_NAME=customer_behavior
   DB_USER=your_username
   DB_PASSWORD=your_password
   DB_PORT=5432

4. **Run the notebook** — open `customer_behaviour_analysis.ipynb` and run all cells

5. **Run the SQL queries** in your PostgreSQL database using `customer_behaviour_analysis.sql`

6. **Open the dashboard** in Power BI Desktop and refresh the data source

---

## 👩‍💻 Author

**Shivani Prasad**  
Aspiring Data Analyst  
[LinkedIn]([https://linkedin.com/in/your-profile](https://www.linkedin.com/in/shivani-prasad-48b48b272/)) • [GitHub](https://github.com/Shii17)
