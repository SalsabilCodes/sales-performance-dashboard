# Sales Performance Dashboard

This project presents a Sales Performance Dashboard designed in Tableau that provides key insights into sales, profits, customer behavior, and product performance over the years 2021 and 2022.

---

## Project Overview

The dashboard visualizes sales data segmented by product sub-categories, customers, and time (months and years). It aims to answer business-critical questions such as identifying top-performing products, loyal customers, and peak sales periods.

---

## Dashboard Link

https://public.tableau.com/views/Book1_17268658298250/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link
---

## Questions and Answers

### Question 1:
**Which sub-category has the highest profit range?**  
**Answer:** Copiers have the highest profit range of 17,500.  
**Design Explanation:**  
I added the Sub-Category field to the columns and Profit to the rows to visualize profits by each sub-category. This clearly showed that Copiers lead with the highest profit.

---

### Question 2:
**How many customers ordered in June 2021?**  
**Answer:** 199 customers ordered in June 2021.  
**Design Explanation:**  
Created a calculated field named 'Count of Customers' that counts distinct customers based on order date. Added this field to rows, and expanded Order Date in columns to display data by month, focusing on June 2021.

---

### Question 3:
**How many products are in the top 20 for both years 2021 and 2022?**  
**Answer:**  
- 41 products for 2021  
- 51 products for 2022  
- 92 products in total for both years combined.  
**Design Explanation:**  
Selected the top 20 products by sales for each year. Created a calculated field 'Number of Products' counting these products. Added Order Date (filtered for 2021 and 2022) to columns, and ‘Number of Products’ along with sales to rows.

---

### Question 4:
**Who among the most loyal customers bought the most (i.e., has the highest sales)?**  
**Answer:** Sean Miller is the most loyal customer with the highest sales.  
**Design Explanation:**  
Filtered to display top 10 customers by sales. Added Customer Names to rows and Sales to columns to highlight the top buyer.

---

### Question 5:
**Which year and month was the best for Technology sales? (Best = highest sales amount)**  
**Answer:** November 2022  
**Design Explanation:**  
Filtered the Category to include only 'Technology'. Added Category and Sales to rows, and Order Date to columns to visualize monthly sales trends, identifying November 2022 as the peak.

---

## How to Use This Repository

1. Open the Tableau dashboard file.  
2. Explore the different worksheets that answer the above questions with interactive filters and visuals.  
3. Use the calculated fields and filters to customize insights based on your interests.

---

## Conclusion

This dashboard offers a clear overview of sales performance by sub-category, time period, and customer segments. It supports data-driven decision making by answering key business questions effectively.

---


