# SQL & Data Engineering

A practical SQL learning track built around the **AdventureWorks Cycles** business scenario and the **AdventureWorksDW2022** sample database.

This folder contains the core SQL and data engineering learning materials, a guided sales analysis project with its solution, and a unit on data warehousing and dimensional modeling.

---

## Learning Path

Follow the materials in this order:

1. **Database Fundamentals & SQL for Data Engineering** — understand relational databases, explore SQL Server, write analytical T-SQL queries, validate data, and prepare extracts.
2. **SQL Project — AdventureWorks Cycles: Sales Performance Analysis** — apply SQL skills to business questions, moving from basic retrieval to advanced analytics.
3. **Data Warehousing & Dimensional Modeling** — understand analytical workloads, warehouse architecture, fact and dimension tables, dimensional schemas, and historical dimension changes.

---

## Repository Contents

| File | Description |
|---|---|
| `AdventureWorksDW2022.zip` | Compressed AdventureWorksDW2022 database resource used by the SQL learning materials. |
| `Database_and_SQL_for_Data_Engineering.ipynb` | Core SQL and database engineering learning notebook. |
| `SQL_Project.ipynb` | Guided, multi-level SQL project for learners. |
| `SQL_Project_Solution.ipynb` | Worked solution for the SQL project. |
| `Warehousing_and_Dimensional_Modeling.ipynb` | Data warehousing and dimensional modeling learning notebook. |

---

## 1. Database Fundamentals & SQL for Data Engineering

**Notebook:** `Database_and_SQL_for_Data_Engineering.ipynb`

### Business context

You are working with the AdventureWorks business data. Your role is to explore the source database, retrieve sales information, combine it with descriptive dimensions, validate the quality of query results, and prepare structured extracts for downstream data engineering workflows.

### Learning outcomes

By the end of this unit, you should be able to:

- Explain databases, DBMS, RDBMS, and the relational model.
- Identify schemas, tables, views, columns, data types, primary keys, and foreign keys.
- Connect to SQL Server from Visual Studio Code using the SQL Server (mssql) extension.
- Explore database metadata, row counts, columns, and foreign key relationships.
- Write T-SQL queries to retrieve, filter, sort, and transform data.
- Handle `NULL` values and understand SQL three-valued logic.
- Use SQL functions for numeric, string, date, conversion, and `NULL`-handling operations.
- Summarize data with aggregate functions, `GROUP BY`, and `HAVING`.
- Join fact and dimension tables while checking join cardinality.
- Organize queries using subqueries and Common Table Expressions (CTEs).
- Apply set operators and window functions.
- Implement business logic with `CASE` and conditional aggregation.
- Validate row counts, missing values, duplicate candidates, referential integrity, and reconciled totals.
- Prepare documented CSV extracts for downstream processing.

### Notebook roadmap

| Section | Topic | Main concepts |
|---|---|---|
| 1 | Database Fundamentals | Database, relational model, keys, relationships, data types, database objects |
| 2 | SQL Server Environment and Database Exploration | VS Code connection, database selection, metadata, tables, columns, foreign keys |
| 3 | Retrieving Data with `SELECT` | Selected columns, `TOP`, `DISTINCT`, aliases, calculated columns |
| 4 | Filtering, Sorting, and `NULL` Handling | `WHERE`, operators, `IN`, `BETWEEN`, `LIKE`, `ORDER BY`, three-valued logic |
| 5 | SQL Expressions and Functions | Numeric, string, date, conversion, and `NULL`-handling functions |
| 6 | Aggregations and Grouped Analysis | Aggregate functions, `GROUP BY`, `HAVING`, distinct counts |
| 7 | Joining Fact and Dimension Tables | `INNER JOIN`, `LEFT JOIN`, multiple dimensions, hierarchies, role-playing dimensions, cardinality |
| 8 | Subqueries, CTEs, and Set Operators | Subqueries, CTEs, `UNION`, `UNION ALL` |
| 9 | Window Functions | `OVER`, `PARTITION BY`, `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, running totals |
| 10 | Business Logic with `CASE` | Simple and searched `CASE`, conditional aggregation |
| 11 | Data Quality and SQL Validation | Row counts, `NULL` profiling, duplicate candidates, referential integrity, reconciliation |
| 12 | Data Extraction for Data Engineering | Extraction contracts, sales/customer/product/territory extracts, CSV export |
| 13 | Integrated Practical Challenge | Adventure Works Sales Intelligence |
| 14 | Unit Review | Key takeaways and readiness check |

### Practical work

The unit includes 12 practical activities and exercises, including:

- Classify database objects and build a source inventory.
- Write an initial sales query and filter a sales population.
- Create business-friendly fields using SQL functions.
- Build grouped sales performance summaries.
- Join sales facts to customer, product, and territory dimensions.
- Create reusable analytical queries using CTEs and subqueries.
- Rank and compare performance using window functions.
- Create business categories using conditional logic.
- Build a data quality report.
- Prepare and validate a source extract package.

### Integrated challenge — Adventure Works Sales Intelligence

Prepare a reliable analytical dataset for understanding sales across customers, products, dates, and territories.

The challenge asks you to:

1. Explore the source database and identify relevant tables and relationships.
2. Profile sales records, orders, customers, products, sales values, and missing ship dates.
3. Build a joined sales dataset using the appropriate dimensions.
4. Analyze sales by territory, product category, and month.
5. Rank products and compare monthly sales with previous periods.
6. Validate row counts, candidate identifiers, unmatched keys, and sales totals.
7. Prepare and document the source extracts.

The expected extract package includes:

- `sales_order_lines.csv`
- `customers.csv`
- `products.csv`
- `territories.csv`

Document the source query or table, row count, columns, filters, extraction date, and header-row status for each file.

---

## 2. SQL Project — AdventureWorks Cycles: Sales Performance Analysis

**Learner notebook:** `SQL_Project.ipynb`  
**Worked solution:** `SQL_Project_Solution.ipynb`

### Business scenario

AdventureWorks Cycles is a global manufacturer and retailer of bicycles and bicycle parts. Management wants to understand sales performance, customer behavior, product popularity, and regional trends to improve future sales, optimize inventory, and refine marketing strategies.

Learners use the AdventureWorks snowflake schema to answer business questions through SQL.

### Project objectives

- Navigate and query a snowflake-schema database.
- Translate business questions into SQL queries.
- Retrieve, filter, and sort relevant records.
- Summarize business data using aggregate functions.
- Join related fact and dimension tables.
- Apply SQL functions and conditional logic.
- Use subqueries, CTEs, and window functions for advanced analysis.
- Interpret query results in a business context.

### Project levels

| Level | Difficulty | Skills | Example business questions |
|---|---|---|---|
| 1 | Foundations (Easy) | `SELECT`, `WHERE`, `ORDER BY`, `DISTINCT`, `TOP` | Explore products, find customers in selected regions, retrieve recent sales, identify product colors, find premium products |
| 2 | Aggregations (Intermediate) | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` | Sales quantity by category, customers per territory, categories exceeding a revenue threshold |
| 3 | Joining the Dots (Advanced Intermediate) | Multi-table joins and snowflake navigation | Revenue by product subcategory, top customers by sales |
| 4 | Functions & Logic (Advanced) | String/date functions and `CASE` | Sales by quarter and year, product price categories |
| 5 | Advanced Analytics (Challenging) | Subqueries, CTEs, window functions | Top-selling product within each product category |

### How to use the project files

1. Start with `SQL_Project.ipynb`.
2. Read each business explanation and attempt the question before using the hint.
3. Write and execute your query in SQL Server.
4. Review the output and explain what it means for the business.
5. Use `SQL_Project_Solution.ipynb` to compare your approach after attempting the tasks.
6. If your result differs, check join keys, filters, grouping columns, and aggregation logic.

**Important:** The solution notebook is intended for review and learning. Try to solve each question independently before consulting it.

---

## 3. Data Warehousing & Dimensional Modeling

**Notebook:** `Warehousing_and_Dimensional_Modeling.ipynb`

This unit builds on the SQL and database concepts from DE 01. It moves from querying source data to understanding how data is structured for analytical workloads.

### Learning outcomes

By the end of this unit, you should be able to:

- Explain the purpose of a data warehouse.
- Distinguish OLTP and OLAP workloads.
- Describe the logical layers of a data warehouse architecture.
- Apply the four-step dimensional design process.
- Define fact table grain and classify fact table types.
- Distinguish additive, semi-additive, and non-additive measures.
- Explain dimension keys, surrogate keys, and referential integrity.
- Compare star and snowflake schemas.
- Understand role-playing and conformed dimensions.
- Explain Date dimensions and calendar/fiscal attributes.
- Describe Slowly Changing Dimensions Type 1 and Type 2.
- Explore and validate an existing dimensional model.
- Design a supplementary analytical returns model.

### Notebook roadmap

| Section | Topic | Main concepts |
|---|---|---|
| 1 | From Relational Databases to Data Warehousing | Operational vs analytical data |
| 2 | OLTP and OLAP Workloads | Transaction processing vs analytical processing |
| 3 | Data Warehouse Architecture | Source, ingestion, landing, staging, integration, curated warehouse, consumption |
| 4 | Dimensional Modeling | Business process, grain, dimensions, facts |
| 5 | Fact Tables, Grain, and Measures | Transaction, periodic snapshot, accumulating snapshot, measure additivity, factless facts |
| 6 | Dimension Tables and Keys | Descriptive attributes, natural keys, surrogate keys, special members |
| 7 | Star Schema and Snowflake Schema | Dimension normalization and product hierarchy |
| 8 | Date Dimensions and Role-Playing Dimensions | Date attributes and multiple date relationships |
| 9 | Slowly Changing Dimensions | SCD Type 1 and Type 2 |
| 10 | Explore the AdventureWorksDW2022 Model | Existing sales fact and dimension tables |
| 11 | Query and Validate the Existing Dimensional Model | Grain, keys, relationships, and analytical reporting |
| 12 | Applied Workshop — Design an Analytical Returns Model | Supplementary returns data, dimensions, measures, and validation |
| 13 | Unit Review and Practical Challenge | Model review and applied tasks |

### Applied workshop — Analytical Returns Model

The workshop uses a small supplementary sample to design a returns model because the supplied AdventureWorksDW2022 inventory does not include a dedicated returns fact table. Learners define the grain, identify dimensions and measures, resolve dimension keys, and validate the resulting analytical model.

---

## 4. Database and Tools

### Database

**AdventureWorksDW2022** is the common database resource for the SQL learning materials.

The notebooks explore tables such as:

- `dbo.FactInternetSales`
- `dbo.DimCustomer`
- `dbo.DimProduct`
- `dbo.DimProductSubcategory`
- `dbo.DimProductCategory`
- `dbo.DimDate`
- `dbo.DimSalesTerritory`

The exact tables and relationships used by an exercise should be confirmed in the restored database.

### Required tools

- Microsoft SQL Server (local instance).
- Visual Studio Code.
- Microsoft **SQL Server (mssql)** extension for VS Code.
- The AdventureWorksDW2022 database restored and accessible from SQL Server.
- Jupyter Notebook or Google Colab to read the learning notebooks.

### Setup steps

1. Download or extract `AdventureWorksDW2022.zip`.
2. Restore the database resource using the appropriate SQL Server restore process for the supplied file.
3. Open Visual Studio Code.
4. Install the SQL Server (mssql) extension.
5. Connect to your local SQL Server instance.
6. Select `AdventureWorksDW2022` as the working database.
7. Verify the connection by querying the database name and inspecting the expected tables.
8. Run the SQL examples in the SQL query editor.

**Execution note:** The notebooks are learning guides. T-SQL statements must be executed by SQL Server; they are not Python code cells.

---

## 5. Recommended Study Method

For each notebook:

1. Read the business context and learning outcomes.
2. Understand the database tables and relationships before writing queries.
3. Run the examples and inspect the result sets.
4. Complete the practical tasks independently.
5. Explain the business meaning of each result.
6. Validate row counts, joins, data types, and aggregation logic.
7. Complete the integrated challenge or project questions.
8. Review the solution only after attempting the work.

A good SQL solution is not only syntactically correct. It must also return the intended records, preserve the expected grain, and produce results that make sense for the business question.

---

## 6. Readiness Checklist

- [ ] Explain DBMS, RDBMS, and relational database concepts.
- [ ] Identify schemas, tables, columns, keys, and relationships.
- [ ] Connect to SQL Server through VS Code.
- [ ] Inspect database metadata and source tables.
- [ ] Write queries using `SELECT`, `WHERE`, `ORDER BY`, and `DISTINCT`.
- [ ] Handle `NULL` values correctly.
- [ ] Use SQL functions and data type conversions.
- [ ] Summarize data with `GROUP BY` and `HAVING`.
- [ ] Join fact and dimension tables without unintended row multiplication.
- [ ] Use subqueries, CTEs, and set operators.
- [ ] Apply window functions and conditional logic.
- [ ] Validate data quality and reconcile totals.
- [ ] Complete the AdventureWorks sales analysis project.
- [ ] Explain OLTP, OLAP, and warehouse architecture.
- [ ] Define fact table grain and identify dimensions and measures.
- [ ] Compare star and snowflake schemas.
- [ ] Explain SCD Type 1 and Type 2.

---

## 7. Key Takeaways

- SQL is a core skill for retrieving, transforming, validating, and analyzing relational data.
- Understanding database structure and relationships comes before writing complex joins.
- Join cardinality and grain must be considered to avoid incorrect totals.
- Aggregations summarize groups, while window functions allow analysis across related rows without collapsing the detail.
- Data quality checks and reconciliation are essential parts of reliable data extraction.
- Data warehousing organizes data for analytical workloads through facts, dimensions, and defined business grain.
- A strong data engineer understands both how to query data and how the analytical model is designed.

---

## Technical References

- [Microsoft Learn — SELECT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql?view=sql-server-ver17)
- [Microsoft Learn — GROUP BY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql?view=sql-server-ver17)
- [Microsoft Learn — MSSQL extension for Visual Studio Code](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code-extensions/mssql/mssql-extension-visual-studio-code)
- [Microsoft Learn — AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure)

---

**Folder:** `SQL/`  
**Program:** Data Science & AI — Stage 3: Data Engineering & Big Data
