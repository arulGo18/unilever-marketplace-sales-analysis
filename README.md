# Unilever Marketplace Sales Analysis

A complete Data Analytics portfolio project that simulates sales transactions for Unilever products across multiple Indonesian marketplaces using synthetic data.

This project includes:

- Power BI Dashboard
- Python Data Generator
- Synthetic Dataset
- Sales Analysis
- Business Insights

---

# Project Overview

This project was created as a Data Analyst portfolio to simulate marketplace sales data for Unilever products.

Since marketplace platforms do not publicly provide detailed transaction data, this project generates realistic synthetic sales data using Python and analyzes it with Power BI.

The objective is to demonstrate the complete analytics workflow:

- Data Generation
- Data Cleaning
- Data Validation
- Dashboard Development
- Business Insight

---

# Business Objective

The dashboard helps answer several business questions such as:

- Which marketplace generates the highest revenue?
- Which products perform the best?
- Which categories contribute the most sales?
- How do sales trends change over time?
- Which marketplace has the highest transaction volume?

---

# Tech Stack

| Technology | Usage |
|------------|------|
| Python | Data Generation |
| Pandas | Data Processing |
| NumPy | Random Data Generation |
| Google Colab | Development |
| Power BI | Dashboard |
| GitHub | Portfolio |

---

# Project Structure

```text
analysis-unilever
│
├── dashboard
│   └── dashboard.pbix
│
├── dataset
│   ├── dim_customer.csv
│   ├── dim_date.csv
│   ├── dim_location.csv
│   ├── dim_marketplace.csv
│   ├── dim_product.csv
│   └── fact_sales.csv
│
├── images
│   ├── executive.png
│   ├── marketplace.png
│   └── product.png
│
├── notebook
│   └── Unilever_Marketplace_Data_Generator.ipynb
│
├── requirements.txt
└── README.md
```

---

# Dataset

The project generates six datasets.

| Dataset | Description |
|----------|-------------|
| dim_product | Product master data |
| dim_marketplace | Marketplace information |
| dim_customer | Customer master data |
| dim_location | Indonesian location master |
| dim_date | Calendar dimension |
| fact_sales | Marketplace sales transaction |

---

# Dashboard Preview

## Executive Dashboard

![Executive Dashboard](images/executive.png)

---

## Product Analysis

![Product Analysis](images/product.png)

---

## Marketplace Analysis

![Marketplace Analysis](images/marketplace.png)

---

# Dashboard Features

### Executive Dashboard

- Total Revenue
- Total Transactions
- Total Quantity Sold
- Average Selling Price
- Revenue Trend
- Revenue by Marketplace
- Top Products
- Revenue by Category

---

### Product Analysis

- Top Products
- Brand Performance
- Category Performance
- Product Distribution

---

### Marketplace Analysis

- Revenue Comparison
- Transaction Comparison
- Quantity Comparison
- Marketplace Performance Summary
- Monthly Revenue Trend

---

# Data Quality Check

Before analysis, the generated dataset was validated to ensure:

- No missing values
- No duplicated records
- Correct data types
- No negative values
- Consistent transaction calculations

---

# How to Run

Clone the repository

```bash
git clone https://github.com/arulGo18/unilever-marketplace-sales-analysis.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Open

```
notebook/Unilever_Marketplace_Data_Generator.ipynb
```

Run all notebook cells.

---

# Power BI Dashboard

Open

```
dashboard/dashboard.pbix
```

using Microsoft Power BI Desktop.

---

# Contact

**Ilyas Yasin Nurulah**

- GitHub : https://github.com/arulGo18

---