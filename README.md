# Olist E-Commerce — Geolocation and Regional Analysis

## Project Overview

This project explores regional revenue distribution and geographical factors affecting delivery performance using the Olist Brazilian E-Commerce dataset. The analysis focuses on identifying states with the highest revenue, comparing revenue contributions between São Paulo (SP) and Rio de Janeiro (RJ) with other states, and examining the relationship between seller-customer distance and delivery time.

Through this analysis, I aim to understand regional revenue patterns and evaluate how geographical distance relates to delivery performance.

## Business Objectives

This project covers three business cases to evaluate regional revenue distribution and geographical factors affecting delivery performance.

### Business Case 1: Revenue Distribution by Customer State

**Objective:** Identify the states generating the highest revenue based on customer location to understand regional revenue distribution.

### Business Case 2: Revenue Comparison Between SP & RJ and Other States

**Objective:** Compare revenue contributions from customers in São Paulo (SP) and Rio de Janeiro (RJ) with customers in other states to understand the distribution of revenue across regions.

### Business Case 3: Seller-Customer Distance vs. Delivery Time

**Objective:** Examine the correlation between the geographical distance between sellers and customers and delivery time to understand whether longer distances are associated with longer delivery periods.

## Dataset

This project uses the Olist Brazilian E-Commerce Public Dataset from Kaggle.

**Main Tables Used:**

- `orders_dataset`
- `customers_dataset`
- `order_items_dataset`
- `sellers_dataset`
- `geolocation_dataset`

**Data Scope:**

- The analysis uses orders with `order_status = 'delivered'` because the business cases focus on regional revenue and the relationship between geographical distance and delivery time.
- Revenue by customer state is calculated using product prices from order item data.
- The comparison between SP & RJ and other states is based on their respective contributions to total revenue.
- Seller and customer geographical coordinates are prepared using geolocation data grouped by zip code prefix, city, and state.
- The distance analysis examines the relationship between estimated seller-customer geographical distance and actual delivery time.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Matplotlib Ticker
- Jupyter Notebook
- Tableau

## Analysis Workflow

1. **Import Libraries** — Import Python libraries required for data analysis and visualization.
2. **Data Gathering** — Load the orders, customers, order items, sellers, and geolocation datasets.
3. **Data Understanding** — Explore dataset structures, dimensions, column names, data types, and relationships between tables.
4. **Data Quality Assessment & Cleaning** — Check missing values, duplicates, and data inconsistencies, then handle relevant issues for each business case.
5. **Data Preparation** — Filter delivered orders, merge relevant datasets, aggregate geographical coordinates, and calculate seller-customer distances and delivery times.
6. **Exploratory Data Analysis (EDA)** — Analyze revenue distribution by customer state, compare revenue contributions between SP & RJ and other states, and examine the correlation between geographical distance and delivery time.
7. **Key Insights** — Highlight the main findings related to regional revenue distribution and geographical distance.
8. **Business Implications** — Discuss potential considerations for regional business performance, distribution planning, and delivery operations.

## Key Findings

### Business Case 1: Revenue Distribution by Customer State

- State `SP` generated the highest revenue, reaching **R$5,067,633.16**.
- State `RJ` ranked second, with total revenue of **R$1,759,651.13**.
- SP contributed **38.3287%** of total revenue, while RJ contributed **13.3090%**.

### Business Case 2: Revenue Comparison Between SP & RJ and Other States

- Customers from SP and RJ contributed **51.6378%** of total revenue, equivalent to **R$6,827,284.29**.
- Customers from other states contributed **48.3622%**, equivalent to **R$6,394,213.82**.
- The revenue contributions were relatively balanced, although SP and RJ together generated a slightly higher share.

### Business Case 3: Seller-Customer Distance vs. Delivery Time

- The correlation between seller-customer distance and delivery time was **0.393434**, indicating a weak positive correlation based on the interpretation scale used in the notebook.
- This suggests that longer geographical distances tended to be associated with longer delivery times.
- However, the correlation does not establish a causal relationship, as delivery performance may also be influenced by other operational factors.

## Dashboard Preview

The dashboard brings together the main findings from this analysis, covering revenue distribution by customer state, revenue contribution from SP & RJ compared with other states, and the relationship between seller-customer distance and delivery time.

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/DashboardGeolocationandRegionalAnalysis/DashboardGeolocationandRegionalAnalysis)**

### Dashboard Screenshot

![Geolocation and Regional Analysis Dashboard](Dashboard/Dashboard_Geolocation_and_Regional_Analysis.png)

## Business Implications

- **Monitor revenue performance in major states:** SP and RJ contributed 51.6378% of total revenue, slightly higher than other states combined. Sales performance, product availability, and service quality in these states should be monitored to maintain their revenue contribution.
- **Consider regional distribution planning:** The relatively balanced revenue contributions between SP & RJ and other states indicate that business activity is also distributed across other regions. Distribution planning, fulfillment capacity, and seller placement should consider the needs of both regional groups.
- **Monitor geographical distance in delivery performance:** The positive correlation between seller-customer distance and delivery time suggests that distance is one of the factors worth considering when monitoring delivery performance. However, other factors such as sellers, carriers, fulfillment processes, and operational conditions should also be evaluated.
- **Evaluate deliveries over longer distances:** Orders involving longer estimated geographical distances can be monitored to identify delivery time patterns compared with orders involving shorter distances. This may help identify areas requiring further operational evaluation.

## Repository Structure

```text
Geolocation-and-Regional-Analysis-Olist-Datset/
├── README.md
├── Geolocation and Regional Analysis.ipynb
└── Dashboard/
    └── Dashboard_Geolocation_and_Regional_Analysis.png
```

## Conclusion

This analysis provides an overview of regional revenue distribution and examines the relationship between seller-customer geographical distance and delivery time.

The findings show that SP generated the highest revenue, followed by RJ. Together, both states contributed slightly more than half of total revenue. The analysis also identified a weak positive correlation between geographical distance and delivery time.

These findings provide a starting point for monitoring regional business performance, evaluating distribution planning, and identifying potential areas for improving delivery operations.

## Project Category

**Data Analysis | E-Commerce | Geolocation & Regional Analysis**

**Dataset:** Olist Brazilian E-Commerce Public Dataset
