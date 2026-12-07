# Customer Churn Dashboard 📉

## Introduction
In this project, I worked with a customer churn dataset containing information about customer subscriptions, billing, support tickets, and churn status.
The main purpose of this analysis is to explore customer attrition patterns, and try to answer two main questions:
1. How do different internet service types affect customer distribution and churn rates?
2. Which payment methods are associated with the highest customer churn?

## Dataset
The dataset (`02 Customer Churn-Dataset.xlsx`) contains records for 7,000 customers, including:
- Customer subscription details (Internet service type, Streaming TV, and Streaming Movies).
- Billing and support metrics (Yearly charges, payment method, and admin tickets).
- Churn status.

## Tools Used
- Microsoft Power BI
- DAX (Data Analysis Expressions)

## DAX & Dashboard Design
I loaded the dataset into Power BI, created DAX measures to calculate key business and retention metrics, and designed the visual layout of the dashboard.
The main KPIs and DAX calculations shown in the dashboard include:
- **Total Customers:** 7K
- **Total Admin Tickets:** 4K
- **Yearly Charges:** 16.06M
- **Churn Rate:** 26.54%
- **Streaming TV Rate:** 38.44%
- **Streaming Movie Rate:** 38.79%

## Dashboard Overview & Analysis
### 1. Customer Distribution & Churn Rate by Internet Service
To answer the first question, I used a pie chart and a horizontal bar chart to compare customer counts and churn rates across internet service categories.
- **Result:** **Fiber optic** represents the largest customer segment at **43.96%** (**3.1K** customers), followed by **DSL** at **34.37%** (**2.42K**), and **No Internet** at **21.67%** (**1.53K**). However, **Fiber optic** users also have the highest churn rate (over **40%**), compared to roughly **19%** for DSL and under **8%** for customers with no internet service.

### 2. Churn Rate by Payment Method
For the second question, I used a horizontal bar chart to compare churn rates across the four payment methods.
- **Observation:** Customers paying via **Electronic check** have by far the highest churn rate (around **45%**), whereas automatic payment methods—**Bank transfer (automatic)** and **Credit card (automatic)**—show the lowest churn rates (around **15%–17%**).

## Conclusion
From this dashboard, I found that the overall churn rate is 26.54% across 7K customers, generating 16.06M in yearly charges. Fiber optic subscribers and Electronic check users are the two segments with the highest churn rates and need targeted retention efforts.

## Future Work
Some ideas that could make this dashboard better:
- Add contract type and customer tenure filters to see how long-term vs. monthly plans affect churn.
- Analyze the relationship between the 4K admin tickets and customer churn rates.
- Add a drill-through page to inspect high-risk customer segments in more detail.

