# Data Analysis & Data Engineering — Q4 2026

A practical learning repository for building end-to-end data analysis skills, from Python programming and SQL to data preparation, exploratory analysis, visualization, dimensional modeling, and Power BI reporting.

The repository uses a consistent business context based on **AdventureWorks Cycles** and the **AdventureWorksDW2022** sample data warehouse. Learners progressively move from programming fundamentals to preparing, analyzing, and communicating business data.

---

## Repository Overview

The repository is organized into three learning tracks:

| Track | Focus | Main Tools |
|---|---|---|
| **Python** | Programming foundations, data structures, NumPy, Pandas, visualization, data cleaning, and EDA | Python, Jupyter, Google Colab, NumPy, Pandas, Matplotlib, Seaborn |
| **SQL** | Relational database fundamentals, T-SQL, analytical queries, data quality, extraction, and dimensional modeling | SQL Server, T-SQL, VS Code MSSQL extension |
| **Power BI** | Business intelligence, data modeling, DAX, and interactive dashboard development | Power BI Desktop, Power Query, DAX |

## Learning Path

The recommended sequence is:

1. **Python Foundations (Units 01–05)** — learn core programming concepts and build small business-oriented workflows.
2. **Data Analysis with Python (Units 06–09)** — work with arrays and DataFrames, manipulate data, visualize patterns, and complete a structured cleaning and EDA workflow.
3. **SQL and Database Fundamentals (DE 01)** — explore relational databases and write SQL queries to retrieve, combine, transform, validate, and extract data.
4. **Data Warehousing and Dimensional Modeling (DE 02)** — understand analytical data structures, fact and dimension tables, warehouse architecture, and dimensional design.
5. **Power BI and DAX** — transform data into a semantic model, create analytical measures, and build interactive reports.

This sequence is a recommended learning path based on the materials in the repository. The folders can also be used independently as reference material.

---

## 1. Python — Core Foundations & Data Analysis

**Folder:** [`Python/`](./Python/)

| Unit | Notebook | Main Topics |
|---|---|---|
| 01 | `01_Python_Environment_and_Programming_Fundamentals.ipynb` | Colab and Jupyter, variables, data types, operators, type conversion, strings, input/output, debugging |
| 02 | `02_Python_Data_Structures.ipynb` | Lists, tuples, dictionaries, sets, indexing, slicing, mutability, copying, nested structures |
| 03 | `03_Control_Flow_and_Iteration.ipynb` | Boolean conditions, `if`/`elif`/`else`, loops, `range`, `enumerate`, `zip`, `break`, `continue` |
| 04 | `04_Functions_and_Modular_Programming.ipynb` | Functions, parameters, return values, scope, docstrings, validation, modular workflows |
| 05 | `05_Modules_Exceptions_and_File_Handling.ipynb` | Imports, standard-library modules, exceptions, tracebacks, file paths, reading and writing files |
| 06 | `06_NumPy_and_Pandas_Fundamentals.ipynb` | NumPy arrays, vectorization, Pandas DataFrames, inspection, selection, filtering, transformations, missing values, grouping, CSV |
| 07 | `07_Pandas_for_Data_Manipulation.ipynb` | CSV/JSON/Excel, filtering, sorting, type conversion, missing values, duplicates, aggregation, merging, concatenation |
| 08 | `08_Data_Visualization.ipynb` | Chart selection, Matplotlib, line/bar charts, histograms, scatter plots, Seaborn, boxplots, countplots, heatmaps |
| 09 | `09_Data_Cleaning_and_EDA_Workflow.ipynb` | Baseline profiling, missingness, duplicates, inconsistent values, outliers, univariate/bivariate analysis, correlation, cleaning documentation |

### Python learning outcomes

After completing this track, learners should be able to:

- Write readable Python programs using core language features.
- Organize information using built-in data structures.
- Control program execution with conditions and loops.
- Build reusable functions and handle common errors.
- Read and write files safely.
- Analyze structured data using NumPy and Pandas.
- Clean, transform, combine, and summarize datasets.
- Select suitable visualizations and interpret them responsibly.
- Document a repeatable data-cleaning and exploratory analysis workflow.

### Python practical work

The notebooks use AdventureWorks-style business records and progressively introduce practical tasks. Activities include processing order records, building reusable workflows, exporting reports, preparing reporting-ready datasets, exploring sales patterns, and documenting data quality decisions.

---

## 2. SQL — Database Fundamentals & Data Engineering

**Folder:** [`SQL/`](./SQL/)

### DE 01 — Database Fundamentals & SQL for Data Engineering

**Notebook:** [`Database_and_SQL_for_Data_Engineering.ipynb`](./SQL/Database_and_SQL_for_Data_Engineering.ipynb)

This unit introduces relational database concepts and practical T-SQL querying with SQL Server.

**Topics include:**

- Databases, DBMS, RDBMS, schemas, tables, keys, relationships, and data types.
- SQL Server connectivity and database metadata exploration through VS Code.
- `SELECT`, aliases, calculated columns, `DISTINCT`, and `TOP`.
- Filtering, sorting, operators, `NULL`, and three-valued logic.
- Numeric, string, date, conversion, and `NULL`-handling functions.
- Aggregations, `GROUP BY`, and `HAVING`.
- Fact and dimension joins, join cardinality, and row multiplication.
- Subqueries, CTEs, `UNION`, and `UNION ALL`.
- Window functions: `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, and running totals.
- `CASE` expressions and conditional aggregation.
- Data quality checks, reconciliation, and extraction validation.
- Preparing sales, customer, product, and territory CSV extracts.

**Integrated challenge:** Adventure Works Sales Intelligence — explore the source, profile sales, build joined analytical data, analyze performance, validate results, and prepare source extracts.

### SQL Project — AdventureWorks Cycles: Sales Performance Analysis

- [`SQL_Project.ipynb`](./SQL/SQL_Project.ipynb) — student project and exercises.
- [`SQL_Project_Solution.ipynb`](./SQL/SQL_Project_Solution.ipynb) — worked solution.

The project contains progressively challenging business questions:

| Level | Focus | Example Tasks |
|---|---|---|
| 1 — Foundations | Basic retrieval and filtering | Explore products, filter customers, retrieve recent transactions, identify unique values |
| 2 — Aggregations | Grouping and summary metrics | Sales quantity by category, customers by territory, revenue thresholds |
| 3 — Joins | Combining related tables | Revenue by subcategory, top customers by sales |
| 4 — Functions & Logic | Date functions and conditional logic | Quarterly performance, product price categories |
| 5 — Advanced Analytics | Subqueries, CTEs, and window functions | Top-selling product within each category |

### DE 02 — Data Warehousing & Dimensional Modeling

**Notebook:** [`Warehousing_and_Dimensional_Modeling.ipynb`](./SQL/Warehousing_and_Dimensional_Modeling.ipynb)

This unit moves from querying relational data to understanding how analytical data is organized.

**Topics include:**

- Operational and analytical data; OLTP vs. OLAP.
- Logical data warehouse architecture: source, ingestion, landing, staging, integration, curated warehouse, and consumption.
- The four-step dimensional design process: business process, grain, dimensions, and facts.
- Fact table types: transaction, periodic snapshot, and accumulating snapshot.
- Additive, semi-additive, and non-additive measures; factless facts.
- Natural keys, surrogate keys, special dimension members, and referential integrity.
- Star schema, snowflake schema, role-playing dimensions, and conformed dimensions.
- Date dimensions and calendar/fiscal attributes.
- Slowly Changing Dimensions (SCD) Type 1 and Type 2.
- Exploration and validation of the AdventureWorksDW2022 dimensional model.
- Applied workshop: designing and validating an analytical returns model.

---

## 3. Power BI — Business Intelligence & DAX

**Folder:** [`Power BI/`](./Power%20BI/)

### Power BI Fundamentals

**Notebook:** [`Power_BI.ipynb`](./Power%20BI/Power_BI.ipynb)

Introduces the Power BI ecosystem and the workflow for turning source data into interactive business reports.

**Topics include:**

- What Power BI is and how it supports business intelligence.
- Power BI components and the relationship between Desktop and Service.
- Workspaces and report sharing.
- Report, Data, and Model views in Power BI Desktop.
- Import, DirectQuery, and Dual storage modes.
- DAX fundamentals.
- Measures vs. calculated columns.
- The end-to-end Power BI workflow.

### Essential DAX Functions

**Notebook:** [`Essential_DAX_Functions_for_Power_BI.ipynb`](./Power%20BI/Essential_DAX_Functions_for_Power_BI.ipynb)

A study guide organized into eight function groups:

1. Aggregation functions.
2. Iterating functions (X-functions).
3. Logical functions.
4. Text functions.
5. Date and time functions.
6. Filter functions.
7. Table manipulation functions.
8. Time intelligence functions.

Examples include `SUM`, `AVERAGE`, `COUNTROWS`, `DISTINCTCOUNT`, `SUMX`, `IF`, `CALCULATE`, `FILTER`, `ALL`, `ADDCOLUMNS`, `SUMMARIZE`, `TOTALYTD`, `SAMEPERIODLASTYEAR`, and `DATEADD`.

### Power BI Project — AdventureWorksDW Sales Dashboard

**Notebook:** [`Power_BI_Project.ipynb`](./Power%20BI/Power_BI_Project.ipynb)

An instructor-led workshop to build a multi-page sales dashboard.

**Project workflow:**

1. **Data acquisition and transformation:** connect to the source, rename columns, verify data types, and remove unnecessary columns using Power Query.
2. **Data modeling:** design a star schema, establish relationships, create hierarchies, and hide technical columns.
3. **DAX measures:** create sales, customer, order, time intelligence, and dynamic measures.
4. **Executive dashboard:** build KPI cards, monthly trends, category and territory analysis, top products, and interactive elements.
5. **Sales and product analysis:** develop detailed sales breakdowns, trend analysis, and contribution analysis.
6. **Customer and geography analysis:** examine customer profiles, geographical performance, and demographic patterns.
7. **Product drill-through:** create a product detail page for deeper analysis.

---

## 4. Dataset & Supporting Files

The repository includes supporting data and database resources:

| Resource | Location | Purpose |
|---|---|---|
| `orders.txt` | [`Python/orders.txt`](./Python/orders.txt) | Text-file practice for Python file handling |
| `AdventureWorksDW2022.zip` | [`SQL/AdventureWorksDW2022.zip`](./SQL/AdventureWorksDW2022.zip) | Compressed SQL Server sample database resource used in the SQL and warehouse units |

The SQL and Power BI materials use the AdventureWorks business context and AdventureWorksDW2022 analytical database. Restore and connect to the database before running SQL exercises that depend on it.

---

## 5. Getting Started

### Python

1. Clone or download this repository.
2. Open the `Python` folder.
3. Open a notebook in Jupyter or Google Colab.
4. Follow the units in sequence.
5. Run code cells in order and complete the exercises before checking instructor answers where provided.

Recommended environment:
- Python 3.
- Jupyter Notebook or Google Colab.
- NumPy, Pandas, Matplotlib, and Seaborn for the relevant units.

### SQL Server

1. Install a supported Microsoft SQL Server edition locally.
2. Install Visual Studio Code and the **SQL Server (mssql)** extension.
3. Extract and restore the supplied `AdventureWorksDW2022` database backup/resource as required by your SQL Server installation.
4. Connect to the correct server or instance from VS Code.
5. Confirm that the active database is `AdventureWorksDW2022`.
6. Run the SQL statements in the notebooks using the SQL query editor.

**Important:** SQL code cells are T-SQL learning material. Execute them in SQL Server, not in a Python notebook kernel.

### Power BI

1. Install Power BI Desktop on Windows.
2. Open the Power BI learning notebook for the conceptual material.
3. Connect Power BI Desktop to the appropriate AdventureWorksDW2022 source.
4. Complete the modeling, DAX, and dashboard workshop tasks.
5. Validate measures and report interactions against the source data.

---

## 6. Recommended Study Method

For each unit:

1. Read the concept and learning outcomes.
2. Run the demonstrations and inspect their outputs.
3. Complete the practical activities independently.
4. Explain the business meaning of the result, not only the syntax.
5. Validate row counts, data types, assumptions, and calculations.
6. Complete the integrated challenge.
7. Review the readiness checklist before moving to the next unit.

A useful rule throughout the repository is: **understand the data, validate the result, and communicate the business meaning.**

---

## 7. Prerequisites

The repository is designed as a progressive learning path. Basic computer literacy and willingness to practice are sufficient to begin the Python foundations. Later sections require the tools listed in their setup instructions.

Recommended progression:

- Python Units 01–05 before NumPy and Pandas.
- Python Units 06–09 before more advanced analytical workflows.
- DE 01 before DE 02.
- SQL and data modeling fundamentals before building the Power BI project.

---

## 8. Repository Structure

```text
Data-Analysis-Q4-2026/
│
├── Python/
│   ├── 01_Python_Environment_and_Programming_Fundamentals.ipynb
│   ├── 02_Python_Data_Structures.ipynb
│   ├── 03_Control_Flow_and_Iteration.ipynb
│   ├── 04_Functions_and_Modular_Programming.ipynb
│   ├── 05_Modules_Exceptions_and_File_Handling.ipynb
│   ├── 06_NumPy_and_Pandas_Fundamentals.ipynb
│   ├── 07_Pandas_for_Data_Manipulation.ipynb
│   ├── 08_Data_Visualization.ipynb
│   ├── 09_Data_Cleaning_and_EDA_Workflow.ipynb
│   ├── orders.txt
│   └── README.md
│
├── SQL/
│   ├── Database_and_SQL_for_Data_Engineering.ipynb
│   ├── SQL_Project.ipynb
│   ├── SQL_Project_Solution.ipynb
│   ├── Warehousing_and_Dimensional_Modeling.ipynb
│   └── AdventureWorksDW2022.zip
│
└── Power BI/
    ├── Power_BI.ipynb
    ├── Essential_DAX_Functions_for_Power_BI.ipynb
    ├── Power_BI_Project.ipynb
    └── README.md
```

---

## 9. Learning Outcomes Across the Repository

By completing the learning path, learners will have practiced the core stages of a data analytics workflow:

**Program → Retrieve → Prepare → Explore → Model → Visualize → Communicate**

They will be able to write Python programs, query relational databases, manipulate datasets, assess data quality, perform exploratory analysis, understand dimensional models, create DAX calculations, and build interactive Power BI reports.

---

## 10. Notes

- Notebook names and folder names in this README follow the supplied repository archive. If you rename files, update the links in this document.
- The archive includes separate README files inside the Python and Power BI folders. This file is the repository-level guide.
- No individual Google Colab URLs were supplied for the notebooks in this archive. Open the notebooks from GitHub or upload them to Google Colab to run them.
- The SQL Server database must be restored and available locally for SQL exercises that query AdventureWorksDW2022.
