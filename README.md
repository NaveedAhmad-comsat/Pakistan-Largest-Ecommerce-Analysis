# Pakistan-Largest-Ecommerce-Analysis


<div align="center">

# Pakistan E-Commerce Analysis

### Turning 1M+ Transaction Rows into Actionable Business Insights

**An End-to-End Data Analytics Project | Pakistan's Largest E-Commerce Dataset**

<br>

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

</div>

---

##  Overview

I built this project to practice and showcase a complete, real-world data analytics workflow: transforming a messy, spreadsheet-exported dataset into statistically tested, evidence-based business conclusions.

The project analyzes Pakistan's largest publicly available e-commerce dataset, containing more than **1 million raw transaction rows**.

Rather than simply creating charts, I approached this project as if I were working with a Pakistani e-commerce marketplace that needed to understand its revenue leakage, customer behaviour, operational performance, and growth patterns.

The objective was to turn raw transactional data into meaningful business intelligence and actionable recommendations.

---

##  Business Problem

Imagine a Pakistani e-commerce marketplace with three years of order data but no clear understanding of where it is actually losing money.

Gross order value appears to be growing, but a significant proportion of that value never becomes fulfilled revenue.

The business needs answers to five important questions:

1. **Revenue Leakage:** How much basket value survives to become fulfilled revenue? Where is value lost through cancellations, refunds, and stuck orders?
2. **Risk Analysis:** Which payment methods, product categories, and customer segments carry the highest cancellation risk?
3. **Customer Value:** Who are the highest-value customers, and how concentrated is revenue among them?
4. **Discount Effectiveness:** Are discounts improving customer loyalty and reducing cancellations, or simply reducing margins?
5. **Sales Performance:** What do sales, seasonality, and growth actually look like after accounting for partial years and order-level double counting?

---

## Dataset Overview

| Metric | Value |
|---|---:|
| Source | Pakistan's Largest E-Commerce Dataset |
| Raw Transaction Rows | 1,048,575 |
| Clean Item-Level Lines | 584,513 |
| Unique Orders | 408,773 |
| Unique Customers | 115,326 |
| Product Categories | 16 |
| Date Range | July 2016 – August 2018 |

###  Data Quality Challenges

The original dataset required substantial cleaning before meaningful analysis could begin.

| Issue | Treatment |
|---|---|
| Approximately 44% completely blank rows | Identified and removed |
| `\N` null markers | Converted into proper missing values |
| `#REF!` Excel errors | Identified and handled |
| Text-formatted numeric values | Converted into appropriate numeric types |
| Duplicate order-level totals | Corrected for accurate revenue analysis |

**Important analytical consideration:** The `grand_total` column repeats the entire order total on every item-level row. Summing it directly would significantly overstate revenue. The notebook identifies and handles this issue before performing sales analysis.

---

## Tools & Technologies

| Category | Tools |
|---|---|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy |
| Statistical Testing | Shapiro-Wilk, Chi-Square, Mann-Whitney U, Kruskal-Wallis |
| Additional Testing | Two-Proportion Z-Test, Bootstrap Confidence Intervals |
| Development Environment | Jupyter Notebook |
| Presentation | PowerPoint (PptxGenJS) |

---

## 🔄 Project Workflow

The project follows a structured analytical workflow, from raw data inspection to business recommendations.

```text
Raw Dataset
     │
     ▼
Data Understanding
     │
     ▼
Data Cleaning & Preprocessing
     │
     ▼
Missing Values & Duplicate Handling
     │
     ▼
Data Type Conversion
     │
     ▼
Feature Engineering & Transformation
     │
     ▼
Exploratory Data Analysis (EDA)
     │
     ▼
Statistical Analysis & Hypothesis Testing
     │
     ▼
Sales, Customer & Product Analysis
     │
     ▼
Data Visualization
     │
     ▼
Business Insights & Recommendations
```

### 🔍 Analytical Areas

- Data Understanding
- Data Cleaning
- Data Wrangling
- Missing Value Handling
- Duplicate Record Handling
- Data Type Conversion
- Feature Engineering
- Data Transformation
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Sales & Revenue Analysis
- Customer Behaviour Analysis
- Product & Category Analysis
- Payment Method Analysis
- Order Status Analysis
- Monthly & Yearly Sales Analysis
- Discount Analysis
- Correlation Analysis
- Outlier Detection
- Business Insights & Recommendations

---

##  Key Business Findings

The analysis uncovered several important patterns that could influence business decisions.

### 1. Revenue Leakage Is the Biggest Challenge

Only approximately **33% of gross basket value** reaches fulfilled net revenue.

This suggests that improving fulfilment performance could be a more important business lever than simply acquiring additional orders.

### 2. Cash on Delivery Is the Safest Payment Method

| Payment Group | Cancellation Rate |
|---|---:|
| Cash on Delivery | 7.9% |
| Online / Card / Bank | 67% |

Contrary to the common assumption that Cash on Delivery creates greater cancellation risk, the observed data shows a much lower cancellation rate for COD orders.

### 3. Revenue Is Highly Concentrated

- The top 10% of customers generate approximately **72% of total revenue**.
- Only **35.3% of customers** make repeat purchases.

This highlights the importance of customer retention and high-value customer relationships.

### 4. Product Category Performance

- Mobiles & Tablets contribute approximately **46% of fulfilled sales value**.
- The Others category has the highest cancellation rate at approximately **62.9%**.

### 5. Discounts Are Not a Reliable Cancellation Solution

Discount depth shows no clear relationship with cancellation rates.

This suggests that discounts may not be an effective standalone solution for reducing order cancellations.

### 6. Sales Growth and Seasonality

- Sales show strong seasonal variation.
- November 2017 represents a significant single-month sales spike.
- Like-for-like 2018 sales grew approximately **142% compared with 2017**.

*All findings reflect the current analysis of the dataset. Statistical significance, measurement definitions, and comparison periods should be interpreted using the accompanying notebook.*

---

##  Repository Structure

```text
Pakistan-Largest-Ecommerce-Analysis/
│
├── Pakistan_Ecommerce_Analysis.ipynb
│
├── Pakistan_Ecommerce_Analysis.pptx
│
├── data/
│   └── Pakistan_Largest_Ecommerce_Dataset.csv
│
├── charts/
│   └── Exported visualization images
│
└── README.md
```

---

##  How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/NaveedAhmad-comsat/Pakistan-Largest-Ecommerce-Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Pakistan-Largest-Ecommerce-Analysis
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

### 4. Download the Dataset

Download the original dataset and place it inside the `data/` directory.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook Pakistan_Ecommerce_Analysis.ipynb
```

### 6. Execute the Analysis

Run all notebook cells from top to bottom.

The notebook contains the complete analytical workflow, code, explanations, statistical tests, and visualizations.

It also regenerates the exported charts inside the `charts/` directory.

---

##  Project Deliverables

| Deliverable | Description |
|---|---|
| Jupyter Notebook | Complete analysis, code, and findings |
| PowerPoint Presentation | Executive summary and key insights |
| Dataset | Original e-commerce transaction data |
| Charts | Exported project visualizations |
| README | Project documentation |

---

## Author

### Muhammad Naveed Ahmad

**Data Analytics | Python | Statistical Analysis | Business Intelligence**

This project represents my practical learning journey in data analytics, focusing on transforming raw data into meaningful insights and business decisions.

---

<div align="center">

### Turning Data into Decisions. 

**Pakistan E-Commerce Analysis**

*Built with Python, curiosity, and a data-driven mindset.*

</div>
