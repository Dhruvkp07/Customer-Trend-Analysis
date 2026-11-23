# Customer Shopping Behavior Analysis

A retail analytics project that explores customer purchases through Python data preparation, SQL queries, and a Power BI dashboard. The analysis asks how spending, discounts, subscriptions, products, and age groups relate to shopping behavior.

**Tools:** Python · pandas · PostgreSQL · SQLAlchemy · Power BI · Jupyter

## Dashboard

![Customer behavior dashboard](https://github.com/user-attachments/assets/451795cc-2ca2-45fa-a9f8-d24eb083343c)

## Workflow

1. **Prepare the data:** inspect the CSV, fill missing review ratings using the median within each product category, standardize column names, and derive age groups and purchase-frequency fields.
2. **Analyze with SQL:** query revenue by gender and age group, subscriber spending, discount rates, customer segments, and popular products by category.
3. **Communicate findings:** explore the Power BI dashboard and the included report and presentation.

## Repository contents

| File | Purpose |
| --- | --- |
| [customer_shopping_behavior.csv](customer_shopping_behavior.csv) | Source dataset; the notebook shows 3,900 records. |
| [Customer_Shopping_Behavior_Analysis.ipynb](Customer_Shopping_Behavior_Analysis.ipynb) | Data preparation and database loading. |
| [customer_behavior_sql_queries.sql](customer_behavior_sql_queries.sql) | Business questions and PostgreSQL queries. |
| [customer_behavior_dashboard.pbix](customer_behavior_dashboard.pbix) | Power BI dashboard. |
| [Business Problem Document](Business%20Problem%20%20Document.pdf) · [Analysis report](Customer%20Shopping%20Behavior%20Analysis.pdf) · [Presentation](Customer-Shopping-Behavior-Analysis.pptx) | Project context and results. |

## Explore locally

- Open the notebook in Jupyter after installing `pandas`, `sqlalchemy`, and `psycopg2-binary`. Run it from the repository directory so it can find the CSV.
- For the PostgreSQL section, create a database, replace the connection details locally, and load the prepared data into the `customer` table before running the SQL file. The notebook uses `if_exists="replace"`, which replaces that table.
- Open the `.pbix` file in Power BI Desktop. You may need to update its data source connections.

The notebook also contains example connection cells for MySQL and SQL Server; the supplied SQL file uses PostgreSQL-specific syntax. Do not commit real database credentials.

## Interpretation

These are descriptive comparisons in the supplied dataset; they do not establish why customers behaved a certain way. Check the dataset's origin and collection context before generalizing the findings.
