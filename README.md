# End-to-End E-Commerce Analytics: Olist Marketplace Case Study

## Project Overview

This project analyzes the Brazilian Olist E-Commerce dataset to uncover business insights related to sales performance, customer behavior, seller performance, product categories, and customer retention.

The analysis follows a complete data analytics workflow, including data cleaning, validation, feature engineering, exploratory data analysis (EDA), customer segmentation, cohort analysis, and business recommendations.

---
##  Project Pipeline

```mermaid
flowchart TD

A[Raw Dataset]

A --> B[Data Cleaning & Validation]

B --> C[Feature Engineering]

C --> D[Sales Analysis]

C --> E[Product Analysis]

C --> F[Customer Satisfaction Analysis]

C --> G[Seller Analysis]

C --> H[Customer Analysis]

H --> I[RFM Segmentation]

I --> J[K-Means Clustering]

H --> K[Cohort Analysis]

D --> L[Executive Summary]

E --> L

F --> L

G --> L

H --> L

I --> L

K --> L

L --> M[Business Recommendations]
```
## Business Objectives

This project aims to answer the following business questions:

### Sales Performance

* Which product categories generate the highest revenue?
* How is revenue distributed across products and sellers?
* What are the overall sales trends?

### Customer Satisfaction

* What factors influence customer ratings?
* How does delivery performance affect customer experience?
* Which product categories receive the highest and lowest ratings?

### Seller Performance

* Who are the top-performing sellers?
* Is revenue concentrated among a small group of sellers?
* How do seller ratings relate to business performance?

### Customer Analysis

* Where are the most valuable customers located?
* How often do customers make repeat purchases?
* What customer segments exist within the marketplace?

### Customer Retention

* How well does Olist retain customers over time?
* What does customer cohort behavior reveal about long-term growth?

---

## 🛠 Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* SQL
* Jupyter Notebook / Kaggle

---

##  Project Workflow

### 1. Data Understanding

* Explored dataset structure
* Identified relationships between tables
* Defined key business metrics

### 2. Data Cleaning & Validation

* Checked missing values
* Removed duplicates
* Validated primary and foreign keys
* Standardized data types

### 3. Feature Engineering

Created business-focused metrics such as:

* Revenue
* Revenue per Order
* Revenue per Item
* Delivery Days
* Delivery Status
* RFM Metrics
* Cohort Index

### 4. Exploratory Data Analysis

Conducted analyses across:

* Sales Performance
* Product Performance
* Customer Satisfaction
* Seller Performance
* Customer Analysis

### 5. Customer Segmentation

Applied:

* RFM Analysis
* K-Means Clustering

to identify distinct customer groups based on purchasing behavior.

### 6. Cohort Analysis

Measured customer retention across acquisition cohorts to evaluate repeat purchasing behavior over time.

---

##  Key Findings

### Revenue Concentration

* The top 10 sellers generated approximately **12.8%** of total marketplace revenue.
* The top 20 sellers accounted for approximately **20.9%** of revenue.
* Revenue is moderately concentrated but not dominated by a few sellers.

### Customer Satisfaction

* Orders delivered on time achieved an average rating of **4.29/5**.
* Delayed orders received only **2.57/5**.
* Delivery reliability is one of the strongest drivers of customer satisfaction.

### Customer Purchase Behavior

* Approximately **96.9%** of customers made only one purchase.
* Repeat Purchase Rate was only **3.12%**.
* The marketplace relies heavily on acquiring new customers rather than retaining existing ones.

### Customer Retention

* Cohort analysis showed extremely low retention rates across all cohorts.
* Most customers do not return after their first purchase.
* Customer retention represents the largest growth opportunity for the business.

### Customer Segmentation

Four major customer groups were identified:

* Champions
* Loyal Customers
* Potential Loyalists
* At Risk Customers

These segments can support targeted marketing and retention strategies.

---

## Business Recommendations

### Improve Delivery Reliability

* Reduce late deliveries.
* Strengthen logistics partnerships.
* Improve delivery tracking transparency.

### Increase Customer Retention

* Launch loyalty programs.
* Implement personalized promotions.
* Create re-engagement campaigns for inactive customers.

### Support High-Performing Sellers

* Identify top-performing sellers.
* Provide incentives and visibility to successful sellers.
* Share best practices with lower-performing sellers.

### Focus on High-Value Customer Segments

* Prioritize Champions and Loyal Customers.
* Develop retention-focused marketing strategies.

---

## 📈 Project Outcome

This project demonstrates an end-to-end data analytics workflow, transforming raw transactional data into actionable business insights.

The analysis provides recommendations that can help improve:

* Revenue growth
* Customer satisfaction
* Customer retention
* Seller performance
* Overall marketplace efficiency

---

##  Dataset

**Dataset:** Olist Brazilian E-Commerce Public Dataset

Source: Kaggle

---

##  Author

**Hoàng Phú**

Data Analyst Portfolio Project
