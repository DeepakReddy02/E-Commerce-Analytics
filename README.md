# E-Commerce Data Analysis and Customer Segmentation

This project analyzes e-commerce transaction data to understand customer behavior and value.  
The notebook walks through data cleaning, exploratory analysis, customer segmentation, and lifetime value estimation.

The goal is to answer practical business questions like:
- Who are the most valuable customers?
- How recently and how often do customers purchase?
- Which customers are at risk of dropping off?

---

## Contents

- Data loading and basic cleaning  
- Exploratory Data Analysis (EDA)  
- RFM customer segmentation  
- Customer Lifetime Value (CLV) calculation  
- Insights for retention and targeting  

---

## Dataset

The dataset contains transactional e-commerce data, including:
- Customer identifiers  
- Order dates  
- Product prices  
- Quantities purchased  

Each row represents a purchase event that can be aggregated at the customer level.

---

## Analysis Overview

### 1. Data Preparation
- Read raw transaction data  
- Handle missing values  
- Convert date fields to proper formats  
- Create derived metrics like total order value  

### 2. Exploratory Data Analysis
- Distribution of orders and revenue  
- Purchase frequency patterns  
- Revenue contribution by customers  
- Visual analysis using plots and charts  

### 3. RFM Customer Segmentation

Customers are scored using three metrics:

- **Recency**  
  How recently a customer made a purchase  

- **Frequency**  
  How often the customer purchases  

- **Monetary**  
  Total spend by the customer  

Customers are bucketed into segments to identify:
- High value customers  
- Loyal repeat buyers  
- At-risk customers  
- Low engagement customers  

### 4. Customer Lifetime Value (CLV)

CLV is estimated using:
- Average purchase value  
- Purchase frequency  
- Customer lifespan  

Formula used: CLV = Customer Value * Average Customer Lifespan

This helps rank customers by long-term revenue potential.

---

## Tools and Libraries

- Python
- PySpark
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

## Key Takeaways

- A small percentage of customers drive a large share of revenue  
- RFM scoring is effective for prioritizing marketing efforts  
- CLV shifts focus from one-time sales to long-term value  
- Data-driven segmentation supports better retention strategies  

