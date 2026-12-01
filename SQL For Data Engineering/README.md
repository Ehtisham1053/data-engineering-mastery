# SQL for Data Engineering

A practical, hands-on guide to using SQL the way data engineers do: building pipelines, modeling data, optimizing queries, and keeping data trustworthy at scale.

> **Status:** Work in progress. New modules and exercises are added regularly.

---

## Overview

SQL is the backbone of data engineering. Beyond writing simple `SELECT` statements, data engineers use SQL to extract, transform, and load data, design warehouse schemas, validate data quality, and tune performance on large datasets.

This repository walks through those skills step by step, with examples, exercises, and mini projects you can run on your own machine.

## Who This Is For

- Beginners moving from basic SQL toward data engineering
- Data analysts who want to build and maintain pipelines
- Software engineers transitioning into data roles
- Anyone preparing for data engineering interviews

## Prerequisites

- Basic computer skills and comfort with the command line
- Curiosity about data (no prior SQL experience strictly required)
- Optional: basic Python knowledge for the pipeline modules

## What You Will Learn

| Module | Topic | Key Concepts |
|--------|-------|--------------|
| 01 | SQL Foundations | `SELECT`, filtering, sorting, aggregation, `GROUP BY` |
| 02 | Joins and Relationships | Inner/outer/cross joins, self joins, keys |
| 03 | Advanced Querying | CTEs, subqueries, window functions, `CASE` |
| 04 | Data Modeling | Normalization, star and snowflake schemas, fact and dimension tables |
| 05 | ETL / ELT with SQL | Staging tables, incremental loads, upserts (`MERGE`), idempotency |
| 06 | Data Quality | Constraints, deduplication, null handling, validation checks |
| 07 | Performance Tuning | Indexes, execution plans (`EXPLAIN`), partitioning, query optimization |
| 08 | Warehouses and Modern Tools | Columnar storage, BigQuery/Snowflake/Redshift concepts, dbt basics |
| 09 | Orchestration and Automation | Scheduling SQL with Airflow, version control for SQL |
| 10 | Capstone Project | End-to-end pipeline from raw data to analytics-ready tables |

## Repository Structure

```
sql-for-data-engineering/
├── README.md
├── 01-sql-foundations/
├── 02-joins-and-relationships/
├── 03-advanced-querying/
├── 04-data-modeling/
├── 05-etl-elt/
├── 06-data-quality/
├── 07-performance-tuning/
├── 08-warehouses-and-tools/
├── 09-orchestration/
├── 10-capstone-project/
├── datasets/            # Sample CSV files and seed scripts
├── docker/              # Docker setup for local database
└── resources/           # Cheat sheets and further reading
```

Each module folder contains:

- `README.md`: the lesson notes
- `examples.sql`: annotated example queries
- `exercises.sql`: practice problems
- `solutions.sql`: worked answers (try the exercises first!)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/sql-for-data-engineering.git
cd sql-for-data-engineering
```

### 2. Start a local database

The examples use **PostgreSQL**, and most queries work on other engines with minor changes.

```bash
docker compose -f docker/docker-compose.yml up -d
```

Or install PostgreSQL directly from [postgresql.org](https://www.postgresql.org/download/).

### 3. Load the sample data

```bash
psql -h localhost -U postgres -f datasets/seed.sql
```

### 4. Start learning

Open `01-sql-foundations/README.md` and work through the modules in order.

## Tools Used

- **PostgreSQL**: primary database
- **Docker**: reproducible local environment
- **DBeaver / pgAdmin / VS Code**: SQL clients
- **dbt** and **Apache Airflow**: later modules

## How to Use This Repository

1. Read the lesson notes in each module.
2. Run the examples and experiment by changing them.
3. Attempt the exercises before checking the solutions.
4. Complete the capstone to tie everything together.

## Contributing

Contributions are welcome. You can:

- Report errors or unclear explanations by opening an issue
- Suggest new topics or exercises
- Submit a pull request with improvements

Please keep SQL formatting consistent (uppercase keywords, lowercase identifiers, one clause per line).

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Author

**Your Name**
[GitHub](https://github.com/<your-username>) · [LinkedIn](https://linkedin.com/in/<your-profile>)

---

If you find this repository helpful, consider giving it a star.