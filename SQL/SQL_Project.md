# AdventureWorks Cycles — SQL Sales Performance Analysis

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Zh4dAaUi0toToNCV1p_N1h5qn6Offf8-?usp=sharing)

**SQL Practical Project | Data Analysis & Data Engineering — Q4 2026**

---

## Project Overview

In this project, you will work as a **Junior Data Analyst at AdventureWorks Cycles**, a global manufacturer and retailer of bicycles and bicycle parts.

AdventureWorks management wants a clearer understanding of sales performance, customer behavior, product popularity, and regional trends. Your task is to explore the company's sales data and answer business questions using SQL.

The project is designed to help you move from basic SQL queries to more advanced analytical techniques. You will work with a **Snowflake Schema** database and translate query results into business insights that can support decisions about sales, inventory, and marketing.

## Business Goal

Understand sales performance, customer behavior, product performance, and regional trends to help AdventureWorks:

- Improve future sales.
- Optimize inventory.
- Understand customer and product performance.
- Refine marketing strategies.
- Support regional business decisions.

## Learning Objectives

By completing this project, you will practice how to:

- Navigate and query a Snowflake Schema database.
- Answer business questions using SQL, from basic selection to advanced aggregation and window functions.
- Perform data quality checks to support data reliability.
- Translate SQL query results into actionable business insights.

---

## Database Understanding

The project uses the AdventureWorks dimensional database. Its analytical structure includes a central sales fact table connected to descriptive dimensions. Some dimensions are further normalized into related tables, forming a Snowflake Schema.

### Main tables

| Table | Role | Description |
|---|---|---|
| `FactInternetSales` | Fact table | Transaction-level sales data, including order quantity, sales amount, and foreign keys to dimensions. Each row represents one sales line item. |
| `DimCustomer` | Dimension | Customer details, including names, demographics, geography, and contact information. |
| `DimProduct` | Dimension | Product attributes such as product name, color, size, and standard cost. Links to product subcategory. |
| `DimProductSubcategory` | Dimension | Product subcategory descriptions, such as Mountain Bikes and Road Bikes. Links to product category. |
| `DimProductCategory` | Dimension | High-level product categories, such as Bikes, Components, and Clothing. |
| `DimDate` | Dimension | Calendar attributes used for time-based analysis, including year, month, and day. |
| `DimSalesTerritory` | Dimension | Sales territory information, including region, country, and group. |

### Conceptual relationship path

```text
                         DimProductCategory
                                  |
                         DimProductSubcategory
                                  |
DimCustomer             DimProduct
      |                      |
      |                      |
      +------- FactInternetSales ------- DimDate
                         |
                  DimSalesTerritory
```

Use the actual key relationships in the restored database when writing joins. The diagram is a conceptual guide to the tables used in the project.

---

## Project Structure

The notebook contains five levels of SQL challenges, increasing in difficulty.

| Level | Difficulty | Main SQL Skills | Questions |
|---|---|---|---|
| 1 | Foundations | `SELECT`, `WHERE`, `OR`, `IN`, `ORDER BY`, `TOP`, `DISTINCT` | 1–5 |
| 2 | Aggregations | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` | 6–8 |
| 3 | Joining the Dots | Multi-table joins and Snowflake Schema navigation | 9–10 |
| 4 | Functions & Logic | Date functions and `CASE` expressions | 11–12 |
| 5 | Advanced Analytics | Subqueries/CTEs and window functions such as `RANK()` | 13 |

## Business Questions

### Level 1 — Foundations (Easy)

Focus: basic retrieval, filtering, sorting, and distinct values.

| Question | Business task | Main concept |
|---|---|---|
| 1. Explore All Products | Display the product catalog and its attributes. | `SELECT` |
| 2. Find Customers in Specific Regions | Find customers in Australia or Canada for a targeted campaign. | `WHERE`, `OR`, `IN` |
| 3. Top 10 Latest Sales Transactions | Retrieve the ten most recent sales transactions. | `ORDER BY`, `TOP` |
| 4. Unique Product Colors Available | Identify all distinct product colors. | `DISTINCT` |
| 5. Products Priced Above a Certain Threshold | Find products with a list price greater than $1,000. | `WHERE`, comparison operator |

### Level 2 — Aggregations (Intermediate)

Focus: summarizing records and identifying meaningful groups.

| Question | Business task | Main concept |
|---|---|---|
| 6. Total Sales Quantity by Product Category | Compare the number of units sold across product categories. | Joins, `SUM`, `GROUP BY` |
| 7. Number of Customers per Sales Territory | Count unique customers in each sales territory. | Joins, `COUNT(DISTINCT ...)`, `GROUP BY` |
| 8. Categories with Total Sales Revenue Exceeding a Threshold | Find product categories with total sales above $500,000. | `SUM`, `GROUP BY`, `HAVING` |

### Level 3 — Joining the Dots (Advanced Intermediate)

Focus: navigating related dimensions and combining data for analysis.

| Question | Business task | Main concept |
|---|---|---|
| 9. Total Revenue by Product Subcategory | Calculate revenue generated by each product subcategory. | Multi-table joins, `SUM`, `GROUP BY` |
| 10. Top 5 Customers by Total Sales Amount | Identify the five customers with the highest total purchase value. | Joins, aggregation, `TOP`, `ORDER BY` |

### Level 4 — Functions & Logic (Advanced)

Focus: time-based analysis and business classifications.

| Question | Business task | Main concept |
|---|---|---|
| 11. Sales Performance by Quarter and Year | Summarize sales for each calendar year and quarter. | Date functions, date dimension, aggregation |
| 12. Product Price Categories | Classify products as Economy, Standard, or Premium using defined price ranges. | `CASE` |

### Level 5 — Advanced Analytics (Challenging)

Focus: ranking within groups.

| Question | Business task | Main concept |
|---|---|---|
| 13. Top Selling Product in Each Category | Find the best-selling product by quantity within every product category. | Subquery/CTE, `RANK()`, `PARTITION BY` |

---

## Recommended Workflow

For every question:

1. Read the business explanation carefully.
2. Identify the required output columns and the relevant source tables.
3. Review the database relationships before writing joins.
4. Write the SQL query in SQL Server.
5. Run the query and inspect the returned rows.
6. Compare the result with the expected output described in the notebook.
7. Explain what the result means for the business.

Do not focus only on producing a query that runs. Check whether the result answers the business question correctly.

## How to Approach the Advanced Questions

### Multi-table joins

When a question requires product category or subcategory information, follow the relationship path from the sales fact table through the product dimensions. Check that the join keys match the database relationships.

### Aggregations

Before using `SUM` or `COUNT`, identify the level of detail required in the result. The grouping columns determine the grain of the summary.

### Top customers

Aggregate sales at the customer level first, then sort the totals in descending order and return the top five customers.

### Sales by quarter and year

Use the date dimension attributes or derive the quarter from the year and month. Keep the selected calendar attributes aligned with the grouping logic.

### Top product within each category

Calculate total quantity sold for each product, associate each product with its category, and then rank products within each category using:

```sql
RANK() OVER (
    PARTITION BY ProductCategoryName
    ORDER BY TotalQuantitySold DESC
)
```

The project hint recommends a subquery or CTE to calculate product-level quantities before applying the ranking function.

---

## Environment and Requirements

### Required database

- **AdventureWorksDW2022**
- The project expects the tables listed in the Database Understanding section to be available.

### Recommended tools

- Microsoft SQL Server.
- Visual Studio Code with the **SQL Server (mssql)** extension, or SQL Server Management Studio (SSMS).
- Google Colab or Jupyter Notebook to read the project instructions.

### Setup

1. Download or extract the `AdventureWorksDW2022` database resource provided in the main SQL folder.
2. Restore the database in your SQL Server environment.
3. Connect to the correct SQL Server instance.
4. Select `AdventureWorksDW2022` as the active database.
5. Confirm that the required fact and dimension tables exist.
6. Open the project notebook and execute the SQL statements in your SQL query editor.

**Important:** The uploaded project notebook is a guided exercise document. Its SQL tasks are presented in Markdown code sections; execute the SQL statements in SQL Server rather than a Python notebook kernel.

---

## Expected Deliverables

For each of the 13 questions, prepare:

- The SQL query.
- The query result.
- A short explanation of what the result shows.
- A business insight or recommendation supported by the result.

For advanced questions, also document the logic used to join tables, define aggregation levels, and rank records.

The notebook describes expected output columns and business insights for each question. Use those descriptions to validate your work.

## Completion Checklist

- [ ] I can navigate the AdventureWorks Snowflake Schema.
- [ ] I can identify the fact table and the dimensions required for each question.
- [ ] I completed Questions 1–5 using filtering and sorting.
- [ ] I completed Questions 6–8 using aggregations and `HAVING`.
- [ ] I completed Questions 9–10 using multi-table joins.
- [ ] I completed Questions 11–12 using date functions and `CASE`.
- [ ] I completed Question 13 using a subquery or CTE and `RANK()`.
- [ ] I checked the correctness and grain of my query results.
- [ ] I can explain the business meaning of my findings.

## Key Takeaways

- Business questions should guide the design of SQL queries.
- Understanding the Snowflake Schema helps identify the correct join paths.
- Aggregations reveal patterns that are not visible in individual transaction rows.
- Multi-table joins require attention to keys and row cardinality.
- Date functions and conditional logic help translate raw records into business categories.
- Window functions support ranking within groups without losing the analytical context.
- A useful analyst communicates both the query result and its business meaning.

---

**Project:** AdventureWorks Cycles — Sales Performance Analysis  
**Track:** SQL & Data Analysis  
**Notebook:** `SQL_Project.ipynb`
