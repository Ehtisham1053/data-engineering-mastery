<!--
===========================================================
DATA ENGINEERING JOURNEY
Learning roadmap + practical projects + portfolio
===========================================================
-->

<div align="center">

<img src="assets/data-engineering-banner.png" alt="Data Engineering Journey banner" width="100%">

# Data Engineering: From Zero to Advanced

**Learn • Practice • Build • Test • Deploy • Document**

A structured, hands-on journey through Data Engineering: from core programming and SQL to scalable pipelines, lakehouses, orchestration, streaming, cloud platforms, data quality, and production-grade end-to-end projects.

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Focus](https://img.shields.io/badge/focus-data%20engineering-blue)
![Approach](https://img.shields.io/badge/approach-learn%20by%20building-brightgreen)

</div>

---

## Table of Contents

- [About This Repository](#about-this-repository)
- [Data Engineering at a Glance](#data-engineering-at-a-glance)
- [Roadmap](#roadmap)
- [Suggested Technology Stack](#suggested-technology-stack)
- [Pipeline Architecture Patterns](#pipeline-architecture-patterns)
- [Project Ladder](#project-ladder-build-as-you-learn)
- [End-to-End Project Definition](#end-to-end-project-definition)
- [Repository Structure](#repository-structure)
- [How I Will Study Each Topic](#how-i-will-study-each-topic)
- [Progress Tracking](#progress-tracking)
- [Recommended Study Rhythm](#recommended-study-rhythm)
- [Useful Resources](#useful-resources)
- [Engineering Principles](#engineering-principles-i-want-to-practice)
- [Capstone Vision](#capstone-vision)
- [Notes, Mistakes & Lessons Learned](#notes-mistakes--lessons-learned)

---

## About This Repository

This repository documents my **Data Engineering learning journey**. The goal is not just to study concepts, but to understand how data systems work and to build practical solutions that resemble real-world engineering workflows.

I will use this repository to:

- Learn Data Engineering concepts in a structured order.
- Practice each topic with exercises and mini-projects.
- Build end-to-end data pipelines from source to analytics.
- Document architecture, decisions, failures, and lessons learned.
- Track progress from beginner foundations to advanced topics.
- Build a portfolio of reproducible projects.

> **Learning philosophy:** Learn the concept → practice it → build something → test it → document it → improve it.

> **Honesty rule:** A topic is only marked complete after I have practiced it in code and can explain it in my own words.

---

## Data Engineering at a Glance

Data Engineering is the discipline of designing, building, operating, and maintaining systems that collect, move, transform, store, validate, and deliver data reliably and efficiently.

A data engineer makes data **available, trustworthy, accessible, scalable, and useful** for analytics, reporting, applications, and machine learning.

### Typical end-to-end workflow

![Pipeline overview](assets/pipeline-overview.png)

```mermaid
flowchart LR
    A["Data Sources"] --> B["Ingestion"]
    B --> C["Raw Storage"]
    C --> D["Transformation"]
    D --> E["Data Quality and Validation"]
    E --> F["Warehouse / Lakehouse"]
    F --> G["Analytics and BI"]
    F --> H["ML / AI / Applications"]
    I["Orchestration and Monitoring"] -.-> B
    I -.-> D
    I -.-> E
    I -.-> F
```

### Core concepts to keep in mind throughout

| Concept | Why it matters |
|---|---|
| **Idempotency** | Re-running a job produces the same result, which makes retries and backfills safe. |
| **Data contracts** | Producers and consumers agree on schema, semantics, and quality guarantees. |
| **Lineage** | You can trace where every dataset came from and what depends on it. |
| **Observability** | You detect freshness, volume, schema, and quality problems before consumers do. |
| **Cost awareness** | Compute, storage, and data movement have a price; design with it in mind. |
| **Security by default** | Least privilege, encryption, and PII handling are part of the design, not an afterthought. |

---

## Roadmap

![Learning roadmap](assets/roadmap-sequence.png)

The roadmap has four stages and sixteen phases. The sequence is flexible: revisit topics as projects reveal gaps. Every phase ends with a **Practice** task and a **Done when** check, so progress is measured by what I can build and explain, not by what I have read.

<details>
<summary><strong>Phase 00 — Computer & Data Fundamentals</strong></summary>

- [ ] How computers work: CPU, memory, storage, processes
- [ ] Files, folders, paths, and file formats
- [ ] Data types: strings, numbers, dates, booleans, nulls
- [ ] Structured, semi-structured, and unstructured data
- [ ] CSV, JSON, JSON Lines, XML, Parquet
- [ ] Text encoding (UTF-8), delimiters, compression
- [ ] Row-oriented vs column-oriented storage (conceptual)
- [ ] Client/server basics
- [ ] Networking basics: IP, ports, DNS, HTTP/HTTPS, TLS
- [ ] APIs: REST, requests, responses, status codes, pagination
- [ ] Data lifecycle and core terminology

**Practice:** Inspect real CSV/JSON datasets; identify schema, nulls, types, duplicates, and data issues.

**Done when:** I can profile an unfamiliar file and describe its structure and problems without running a tool first.
</details>

<details>
<summary><strong>Phase 01 — Python for Data Engineering</strong></summary>

- [ ] Syntax, variables, and data types
- [ ] Strings, lists, tuples, sets, dictionaries
- [ ] Conditions and loops; comprehensions
- [ ] Functions, scope, and arguments
- [ ] Modules and packages
- [ ] Exceptions and error handling
- [ ] File handling; CSV, JSON, Excel, text
- [ ] Dates, times, and time zones
- [ ] Virtual environments and dependency management (`venv`, `pip`, `uv`)
- [ ] Project configuration with `pyproject.toml`
- [ ] Logging
- [ ] Type hints and static checking (`mypy` / `pyright`)
- [ ] Linting and formatting (`ruff`)
- [ ] OOP fundamentals and dataclasses
- [ ] Iterators and generators
- [ ] Decorators and context managers
- [ ] HTTP clients (`requests` / `httpx`)
- [ ] Environment variables and configuration
- [ ] Unit testing with `pytest`
- [ ] Pandas fundamentals; awareness of Polars and DuckDB
- [ ] Basic concurrency: threads vs processes vs `asyncio`

**Practice projects:** CSV cleaner, JSON normalizer, API collector, log parser, file-automation script.

**Done when:** I can write a tested, typed, installable Python package that reads messy input and writes clean output.
</details>

<details>
<summary><strong>Phase 02 — SQL & Relational Foundations</strong></summary>

- [ ] Relational concepts: tables, rows, columns, primary and foreign keys
- [ ] `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`
- [ ] Aggregations: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
- [ ] `GROUP BY` and `HAVING`
- [ ] Joins: inner, left, right, full, cross, self
- [ ] Set operations: `UNION`, `INTERSECT`, `EXCEPT`
- [ ] Subqueries and CTEs (including recursive CTEs)
- [ ] Window functions: ranking, running totals, `LAG`/`LEAD`, frames
- [ ] `CASE` expressions
- [ ] `NULL` semantics and three-valued logic
- [ ] Date/time functions and time zones in SQL
- [ ] `INSERT`, `UPDATE`, `DELETE`, `MERGE` / upsert
- [ ] Constraints and indexes
- [ ] Transactions and ACID
- [ ] Views and materialized views
- [ ] Query plans and `EXPLAIN` / `EXPLAIN ANALYZE`
- [ ] Normalization (1NF–3NF) and when to denormalize
- [ ] SQL performance basics: sargability, join order, indexing

**Practice:** Solve SQL exercises regularly and explain each solution in my own words.

**Done when:** I can read a query plan, spot the bottleneck, and fix it.
</details>

<details>
<summary><strong>Phase 03 — Linux, Command Line, Git & Developer Workflow</strong></summary>

- [ ] Linux filesystem layout
- [ ] `pwd`, `ls`, `cd`, `mkdir`, `cp`, `mv`, `rm`
- [ ] File permissions and ownership
- [ ] Processes and signals
- [ ] Pipes and redirection
- [ ] `grep`, `find`, `awk`, `sed`, `jq`, `curl`
- [ ] Shell scripting fundamentals: variables, loops, functions, exit codes
- [ ] Cron and scheduled tasks
- [ ] SSH basics and key-based authentication
- [ ] Git: init, clone, add, commit, push, pull
- [ ] Branching, merging, rebasing
- [ ] Conflict resolution
- [ ] GitHub: repositories, issues, pull requests, code review
- [ ] `.gitignore` and keeping secrets out of history
- [ ] Pre-commit hooks
- [ ] Basic CI/CD concepts
- [ ] `Makefile` / task-runner basics

**Practice:** Write shell scripts to validate, move, archive, and process data files; open a PR on my own repo and review it.

**Done when:** I can set up a new project repo with linting, tests, and CI from memory.
</details>

<details>
<summary><strong>Phase 04 — Database Systems, Storage & File Formats</strong></summary>

- [ ] PostgreSQL installation and configuration
- [ ] Databases, schemas, tables, roles, and privileges
- [ ] Data types and constraints
- [ ] Indexes (B-tree, hash, GIN/GiST overview) and query performance
- [ ] Transactions, isolation levels, and locking
- [ ] Connection management and pooling
- [ ] Backup and restore
- [ ] Database migrations (e.g., Alembic, Flyway)
- [ ] SQLite and DuckDB for lightweight and analytical local work
- [ ] MySQL concepts and differences from PostgreSQL
- [ ] NoSQL overview: document, key-value, wide-column, graph
- [ ] Object storage concepts
- [ ] Data lake fundamentals
- [ ] File formats: CSV, JSON, Avro, Parquet, ORC
- [ ] Apache Arrow as an in-memory columnar format
- [ ] Partitioning, compression, and file sizing
- [ ] Schema evolution

**Practice:** Build a database, design a schema, load data, query it, back it up, and restore it. Convert the same dataset to CSV, Parquet, and Avro and compare size and read speed.

**Done when:** I can justify a storage engine and file format choice for a given workload.
</details>

<details>
<summary><strong>Phase 05 — Data Ingestion & ETL / ELT</strong></summary>

- [ ] ETL vs ELT and when each fits
- [ ] Batch ingestion
- [ ] Full refresh vs incremental loads
- [ ] API ingestion, pagination, and authentication (API keys, OAuth basics)
- [ ] Rate limits, retries, and exponential backoff with jitter
- [ ] Webhooks overview
- [ ] Change Data Capture (CDC) concepts, including log-based CDC (e.g., Debezium)
- [ ] File and database ingestion
- [ ] Extraction patterns and loading strategies
- [ ] Idempotency and exactly-once *effects* via idempotent writes
- [ ] Deduplication and upserts / `MERGE`
- [ ] Watermarks and high-water marks
- [ ] Late-arriving and out-of-order data
- [ ] Reprocessing and backfills
- [ ] Error handling and dead-letter patterns
- [ ] Schema validation and drift handling
- [ ] Managed ingestion tools overview (e.g., Airbyte, Fivetran) and build-vs-buy trade-offs

**Practice:** Ingest a public API, save raw responses, transform them, and load them into a relational database. Re-run the job twice and prove the result is identical.

**Done when:** My pipeline can be killed mid-run, restarted, and still produce correct data.
</details>

<details>
<summary><strong>Phase 06 — Data Modeling & Analytics Engineering</strong></summary>

- [ ] Business requirements → data requirements
- [ ] Entity relationships and ER diagrams
- [ ] Declaring grain
- [ ] Facts and dimensions; fact table types (transaction, periodic snapshot, accumulating snapshot)
- [ ] Star and snowflake schemas
- [ ] OLTP vs OLAP
- [ ] Data marts
- [ ] Dimensional modeling (Kimball) vs normalized warehouse (Inmon) vs Data Vault (overview)
- [ ] Slowly Changing Dimensions: Type 0, 1, 2, and 3 (overview of 4 and 6)
- [ ] Surrogate vs natural keys
- [ ] dbt fundamentals: models, sources, seeds, macros
- [ ] Materializations: view, table, incremental, ephemeral
- [ ] Tests, documentation, and exposures
- [ ] Snapshots
- [ ] Model dependencies and the DAG
- [ ] Semantic layer and metrics concepts
- [ ] Analytics-ready datasets

**Practice:** Convert raw transactional data into a dimensional model and analytics tables with dbt.

**Done when:** I can state the grain of every table I build and show tests that enforce it.
</details>

<details>
<summary><strong>Phase 07 — Data Warehousing & Lakehouse</strong></summary>

- [ ] Data warehouse, data lake, and lakehouse concepts
- [ ] OLAP concepts
- [ ] Columnar storage and vectorized execution
- [ ] Partitioning, clustering, and sort order
- [ ] Query engines (e.g., Trino, Spark SQL, DuckDB)
- [ ] Compute/storage separation
- [ ] Open table formats: Apache Iceberg, Delta Lake, Apache Hudi (ACID on object storage, snapshots, time travel, schema evolution, compaction)
- [ ] Data catalogs and metadata
- [ ] Warehouse platforms overview: BigQuery, Snowflake, Redshift, Databricks
- [ ] Medallion architecture (Bronze / Silver / Gold) as a layering pattern
- [ ] Cost and performance optimization
- [ ] Governance and access control

**Practice:** Build a small warehouse with raw, staging, and marts layers; then rebuild the same layers on an open table format.

**Done when:** I can explain what a table format adds on top of Parquet files and why.
</details>

<details>
<summary><strong>Phase 08 — Distributed Processing & Apache Spark</strong></summary>

- [ ] Why distributed computing; when single-node tools are enough
- [ ] Parallelism and partitioning
- [ ] Spark architecture: driver, executors, cluster managers
- [ ] DataFrames and Spark SQL
- [ ] Transformations vs actions; lazy evaluation; the DAG and query plan
- [ ] Narrow vs wide transformations and shuffles
- [ ] Joins: shuffle-hash, sort-merge, broadcast
- [ ] Aggregations and window functions at scale
- [ ] Partition management (`repartition`, `coalesce`) and file sizing
- [ ] Caching and persistence
- [ ] Data skew and mitigation
- [ ] Adaptive Query Execution (AQE)
- [ ] Reading the Spark UI
- [ ] PySpark
- [ ] Structured Streaming overview
- [ ] Local vs cluster execution

**Practice:** Process a dataset that does not fit comfortably in memory and compare Pandas, Polars/DuckDB, and PySpark approaches on time, memory, and complexity.

**Done when:** I can explain from the Spark UI why a job is slow and what to change.
</details>

<details>
<summary><strong>Phase 09 — Workflow Orchestration</strong></summary>

- [ ] Why orchestration; orchestration vs scheduling
- [ ] DAGs, tasks, and dependencies
- [ ] Scheduling, data intervals, and catch-up
- [ ] Retries, timeouts, and failure handling
- [ ] Backfills and reruns
- [ ] Parameters and configuration
- [ ] Task logging and monitoring
- [ ] Apache Airflow fundamentals: operators, sensors, hooks
- [ ] Connections and variables; secrets backends
- [ ] TaskFlow API and dynamic task mapping
- [ ] Data-aware scheduling (assets / datasets)
- [ ] SLAs and alerting
- [ ] Docker-based Airflow setup
- [ ] Dagster and Prefect overview (compare the asset-centric and task-centric models)

**Practice:** Schedule an ingestion → transformation → validation → load workflow with retries and alerts.

**Done when:** I can backfill a month of data safely with a single command.
</details>

<details>
<summary><strong>Phase 10 — Streaming & Real-Time Data</strong></summary>

- [ ] Batch vs streaming; micro-batch vs true streaming
- [ ] Event-driven architecture
- [ ] Event time vs processing time
- [ ] Windowing: tumbling, sliding, session
- [ ] Stateful processing and checkpoints
- [ ] Message brokers and logs
- [ ] Apache Kafka fundamentals: topics, partitions, offsets, retention, log compaction
- [ ] Producers, consumers, and consumer groups
- [ ] Delivery semantics: at-most-once, at-least-once, and exactly-once (and what the guarantee really covers)
- [ ] Schema registry, Avro/Protobuf, and compatibility rules
- [ ] Kafka Connect overview and CDC into Kafka
- [ ] Stream processing with Spark Structured Streaming; Flink overview
- [ ] Late events, allowed lateness, and watermarks
- [ ] Backpressure and consumer lag
- [ ] Streaming into a lakehouse table

**Practice:** Build a producer/consumer pipeline, process events with windowed aggregation, and store results.

**Done when:** I can reason about what happens to my results when events arrive late, duplicated, or out of order.
</details>

<details>
<summary><strong>Phase 11 — Cloud Data Engineering</strong></summary>

Understand concepts first, then implement them on one cloud provider before expanding.

- [ ] Cloud fundamentals: regions, availability zones, shared responsibility
- [ ] Identity and access management (IAM), roles, and least privilege
- [ ] Compute and networking basics: VPCs, subnets, private endpoints
- [ ] Object storage and lifecycle policies
- [ ] Managed databases and warehouses
- [ ] Secrets management and key management
- [ ] Monitoring and logging
- [ ] Cost management and FinOps basics
- [ ] AWS overview: S3, IAM, Glue, Athena, Redshift, Lambda, Kinesis/MSK
- [ ] Azure overview: ADLS Gen2, Data Factory, Synapse / Fabric, Databricks
- [ ] GCP overview: Cloud Storage, BigQuery, Pub/Sub, Dataflow
- [ ] Managed ETL / ELT services
- [ ] Serverless data processing
- [ ] Cloud architecture patterns
- [ ] Infrastructure as Code overview

**Practice:** Deploy a small cloud pipeline and document its architecture, security model, and cost.

**Done when:** I can deploy and tear down my pipeline in a fresh cloud account, and I know what it costs per month.
</details>

<details>
<summary><strong>Phase 12 — Docker, Infrastructure & Deployment</strong></summary>

- [ ] Docker concepts: images, containers, layers
- [ ] Writing efficient Dockerfiles (multi-stage builds, caching, non-root users)
- [ ] Volumes and networks
- [ ] Docker Compose
- [ ] Containerizing Python applications
- [ ] Running databases and services in containers
- [ ] Environment variables and secrets
- [ ] Container logs and health checks
- [ ] CI/CD concepts and GitHub Actions
- [ ] Terraform fundamentals: state, plans, modules
- [ ] Environments: dev, staging, production
- [ ] Kubernetes overview (concepts only at this stage)
- [ ] Infrastructure deployment and teardown

**Practice:** Run my pipeline, database, and orchestration tool with Docker Compose; add a CI workflow that lints, tests, and builds the image.

**Done when:** A new contributor can run the whole stack with one command.
</details>

<details>
<summary><strong>Phase 13 — Data Quality, Observability, Security & Governance</strong></summary>

- [ ] Data quality dimensions: completeness, validity, accuracy, consistency, uniqueness, timeliness
- [ ] Data contracts and schema checks
- [ ] Freshness, volume, and distribution checks
- [ ] Referential integrity
- [ ] Great Expectations / Soda / dbt tests overview
- [ ] Unit, integration, and end-to-end tests for pipelines
- [ ] Structured logging, metrics, and alerting
- [ ] Pipeline observability and incident signals
- [ ] Lineage (e.g., OpenLineage) and metadata management
- [ ] Data catalogs
- [ ] PII identification, masking, and tokenization
- [ ] Least privilege, row- and column-level security
- [ ] Secrets management
- [ ] Encryption in transit and at rest
- [ ] Governance, retention, and regulatory awareness (e.g., GDPR concepts)

**Practice:** Intentionally inject bad data and verify that the pipeline detects, reports, and handles it.

**Done when:** A bad upstream change fails loudly in my pipeline before it reaches a dashboard.
</details>

<details>
<summary><strong>Phase 14 — Advanced / Production Engineering</strong></summary>

- [ ] Advanced SQL optimization
- [ ] Distributed systems fundamentals: consistency, partitioning, replication, CAP trade-offs
- [ ] Reliability and fault tolerance
- [ ] Scalability patterns
- [ ] Backpressure
- [ ] Data skew
- [ ] Pipeline design trade-offs
- [ ] Cost optimization
- [ ] Multi-environment deployment
- [ ] CI/CD for data (testing transformations, slim CI, blue/green data releases)
- [ ] Infrastructure as Code in practice
- [ ] Disaster recovery: RPO and RTO
- [ ] SLAs, SLOs, and SLIs for data products
- [ ] Incident response and post-incident reviews
- [ ] Runbooks
- [ ] Data product thinking; data mesh concepts (overview)
- [ ] Responsible data handling
- [ ] Architecture Decision Records (ADRs)

**Practice:** Design and document a pipeline with explicit reliability, observability, security, cost, and recovery requirements.

**Done when:** I can defend each architectural choice in writing, including the alternatives I rejected.
</details>

<details>
<summary><strong>Phase 15 — Data Foundations for ML & AI</strong></summary>

- [ ] How ML teams consume data: training sets, features, labels
- [ ] Feature pipelines; offline vs online features; training/serving skew
- [ ] Point-in-time correctness and avoiding label leakage
- [ ] Dataset versioning and reproducibility
- [ ] Feature stores (overview)
- [ ] Unstructured data pipelines: documents, text, images
- [ ] Embeddings and vector search (overview of vector databases and vector indexes)
- [ ] Retrieval-augmented generation (RAG) ingestion: parsing, chunking, metadata, refresh and deletion
- [ ] Data quality, evaluation datasets, and drift monitoring for ML/AI systems
- [ ] Privacy, consent, and licensing of training and retrieval data

**Practice:** Build a feature pipeline with point-in-time joins, and a small document-ingestion pipeline that keeps a vector index in sync with source data.

**Done when:** I can explain how a data pipeline failure would silently degrade a downstream model or AI application.
</details>

---

## Suggested Technology Stack

Learn tools by category; avoid trying to master every tool simultaneously. Tools change quickly, so favor understanding the concept each tool implements.

| Area | Start With | Explore Later |
|---|---|---|
| Programming | Python | Scala or Java (optional) |
| Querying | SQL (PostgreSQL dialect) | Warehouse dialects (BigQuery, Snowflake, Spark SQL) |
| Databases | PostgreSQL, SQLite | MySQL, SQL Server, MongoDB, Redis |
| Local analytics | DuckDB, Pandas | Polars |
| Version control | Git + GitHub | Advanced branching workflows |
| OS / CLI | Linux, Bash | Advanced shell tooling |
| Python tooling | `venv` / `uv`, `pytest`, `ruff` | `mypy` / `pyright`, `pre-commit` |
| File formats | CSV, JSON, Parquet | Avro, ORC, Arrow |
| Transformation | SQL, dbt | SQLMesh, Spark |
| Distributed processing | Pandas → PySpark | Flink, Trino |
| Table formats | Parquet files | Apache Iceberg, Delta Lake, Apache Hudi |
| Orchestration | Apache Airflow | Dagster, Prefect |
| Streaming | Apache Kafka | Flink, Redpanda, Kafka Connect, Debezium |
| Containers | Docker, Compose | Kubernetes |
| Cloud | Choose one: AWS / Azure / GCP | Multi-cloud |
| Infrastructure | Docker Compose | Terraform, Kubernetes |
| Testing | `pytest`, SQL checks, dbt tests | Great Expectations, Soda |
| Lineage / metadata | dbt docs | OpenLineage, DataHub, OpenMetadata |
| BI | Power BI or Metabase | Looker, Tableau, Superset |
| CI/CD | GitHub Actions | Environment promotion workflows |

---

## Pipeline Architecture Patterns

### 1. Beginner: Local Batch Pipeline

```mermaid
flowchart LR
    A["CSV / API"] --> B["Python Ingestion"]
    B --> C["Raw Files"]
    C --> D["Cleaning and Validation"]
    D --> E[("PostgreSQL")]
    E --> F["SQL Analysis"]
```

### 2. Intermediate: Warehouse Pipeline

```mermaid
flowchart LR
    A["API / OLTP DB"] --> B["Ingestion"]
    B --> C[("Raw Layer")]
    C --> D["Staging"]
    D --> E["Transform with SQL / dbt"]
    E --> F[("Warehouse")]
    F --> G["BI Dashboard"]
    H["Airflow"] -. scheduling .-> B
    H -. scheduling .-> D
    H -. scheduling .-> E
```

### 3. Advanced: Cloud Lakehouse

```mermaid
flowchart TB
    A["Sources: APIs, DBs, Events"] --> B["Ingestion Layer"]
    B --> C[("Object Storage: Bronze")]
    C --> D["Spark / SQL Processing"]
    D --> E[("Silver: Clean and Conformed")]
    E --> F[("Gold: Business Data Products")]
    F --> G["Warehouse / BI / ML"]
    H["Orchestrator"] -.-> B
    H -.-> D
    I["Catalog and Lineage"] --- C
    I --- E
    I --- F
    J["Monitoring, Quality, Security"] -.-> B
    J -.-> D
    J -.-> F
```

---

## Project Ladder: Build as You Learn

Each project should include a README, architecture diagram, setup instructions, sample data or a data-generation method, tests, screenshots, and lessons learned.

| Level | Project | Core Skills |
|---|---|---|
| 01 — Beginner | CSV Data Cleaning Pipeline | Python, Pandas, file handling |
| 02 — Beginner | Public API to PostgreSQL | APIs, `requests`, SQL, ingestion |
| 03 — Beginner+ | Automated Multi-File ETL | Schemas, validation, logging |
| 04 — Intermediate | Incremental Database Pipeline | SQL, watermarks, upserts, idempotency |
| 05 — Intermediate | Analytics Warehouse | Dimensional modeling, fact/dimension tables |
| 06 — Intermediate | dbt Analytics Project | Transformations, tests, docs |
| 07 — Intermediate | Airflow ETL DAG | Scheduling, retries, dependencies, backfills |
| 08 — Intermediate+ | Dockerized Data Stack | Docker, Compose, services, CI |
| 09 — Advanced | Spark Batch Processing | Distributed processing, tuning |
| 10 — Advanced | Kafka Streaming Pipeline | Events, producers, consumers, windows |
| 11 — Advanced | Cloud Data Lake | Object storage, IAM, IaC |
| 12 — Advanced | Lakehouse Pipeline | Iceberg / Delta / Hudi, medallion layers |
| 13 — Advanced | End-to-End Production Pipeline | Quality, observability, deployment |
| 14 — Advanced | ML Feature + RAG Ingestion Pipeline | Point-in-time joins, embeddings, index sync |
| 15 — Capstone | Real-time + Batch Data Platform | Architecture, integration, trade-offs |

### Project folder template

```text
project-name/
├── README.md
├── architecture/
│   └── architecture.png
├── data/
│   ├── sample/
│   └── README.md
├── src/
│   ├── ingestion/
│   ├── transformations/
│   └── utils/
├── sql/
├── tests/
├── configs/
├── logs/                  # Usually gitignored
├── notebooks/             # Exploration only
├── .env.example           # Never commit real secrets
├── .gitignore
├── pyproject.toml         # or requirements.txt
├── Makefile
├── Dockerfile
├── docker-compose.yml
└── .github/
    └── workflows/
        └── ci.yml
```

---

## End-to-End Project Definition

A project is considered **end-to-end** when it addresses the whole workflow, not only a notebook or a single script.

```mermaid
flowchart TD
    A["Define Business Problem"] --> B["Identify Data Sources"]
    B --> C["Design Architecture"]
    C --> D["Ingest Data"]
    D --> E["Store Raw Data"]
    E --> F["Clean and Transform"]
    F --> G["Validate Data"]
    G --> H["Load Analytics Layer"]
    H --> I["Build SQL / BI Output"]
    I --> J["Automate Workflow"]
    J --> K["Monitor and Alert"]
    K --> L["Document and Deploy"]
```

### Minimum project checklist

- [ ] Clear problem statement and use case
- [ ] Source data documented (origin, schema, license, refresh cadence)
- [ ] Architecture diagram
- [ ] Reproducible setup instructions
- [ ] Configuration separated from code
- [ ] Secrets not committed to Git
- [ ] Raw data preserved where appropriate
- [ ] Transformation logic documented
- [ ] Data quality checks
- [ ] Idempotent, re-runnable jobs
- [ ] Error handling and logging
- [ ] Automated tests
- [ ] Orchestration or automation
- [ ] Output tables or dashboard
- [ ] Deployment / execution instructions
- [ ] Cost and security considerations noted
- [ ] Known limitations and next improvements

---

## Repository Structure

This repository will grow over time. A suggested layout:

```text
data-engineering-journey/
├── README.md
├── assets/
│   ├── data-engineering-banner.png
│   ├── pipeline-overview.png
│   └── roadmap-sequence.png
├── 00-fundamentals/
├── 01-python/
├── 02-sql/
├── 03-linux-git/
├── 04-databases-storage/
├── 05-ingestion-etl-elt/
├── 06-data-modeling-dbt/
├── 07-warehousing-lakehouse/
├── 08-spark/
├── 09-orchestration/
├── 10-streaming-kafka/
├── 11-cloud/
├── 12-docker-iac-cicd/
├── 13-quality-observability-security/
├── 14-production-engineering/
├── 15-ml-ai-data-foundations/
├── projects/
│   ├── 01-csv-cleaning/
│   ├── 02-api-to-postgres/
│   ├── 03-multi-file-etl/
│   ├── 04-incremental-pipeline/
│   ├── 05-analytics-warehouse/
│   ├── 06-dbt-project/
│   ├── 07-airflow-pipeline/
│   ├── 08-dockerized-stack/
│   ├── 09-spark-processing/
│   ├── 10-kafka-streaming/
│   ├── 11-cloud-lake/
│   ├── 12-lakehouse/
│   ├── 13-production-pipeline/
│   ├── 14-feature-and-rag-pipeline/
│   └── 15-capstone/
└── notes/
    ├── concepts/
    ├── troubleshooting/
    ├── decisions/          # ADRs
    └── interview-prep/
```

---

## How I Will Study Each Topic

For each concept I will follow this learning cycle:

1. **Understand** — learn what it is and why it exists.
2. **Explain** — write the concept in simple words.
3. **Practice** — complete small exercises.
4. **Build** — apply it in a mini-project.
5. **Debug** — deliberately break it and troubleshoot.
6. **Test** — verify correctness and edge cases.
7. **Document** — write notes and diagrams.
8. **Review** — revisit and improve using spaced repetition.

### Topic notes template

````markdown
# Topic Name

## 1. What is it?
Explain in simple words.

## 2. Why is it needed?
What problem does it solve?

## 3. How does it work?
Step-by-step explanation.

## 4. Key terminology
- Term:
- Meaning:

## 5. Example
Practical example or code.

## 6. Trade-offs and alternatives
When should I use it, and when should I not?

## 7. Common mistakes
What can go wrong?

## 8. Practice
Exercises completed.

## 9. Interview questions
Questions and answers.

## 10. Summary
What I learned.
````

---

## Progress Tracking

Update this section as I complete modules and projects. Mark a topic complete only after practicing it.

### Learning phases

| Phase | Status | Notes / Evidence |
|---|---|---|
| 00 — Fundamentals | ⬜ Not Started | |
| 01 — Python | ⬜ Not Started | |
| 02 — SQL | ⬜ Not Started | |
| 03 — Linux, Git & CLI | ⬜ Not Started | |
| 04 — Databases, Storage & Formats | ⬜ Not Started | |
| 05 — Ingestion & ETL/ELT | ⬜ Not Started | |
| 06 — Data Modeling & dbt | ⬜ Not Started | |
| 07 — Warehousing & Lakehouse | ⬜ Not Started | |
| 08 — Spark & Distributed Processing | ⬜ Not Started | |
| 09 — Orchestration | ⬜ Not Started | |
| 10 — Streaming & Kafka | ⬜ Not Started | |
| 11 — Cloud | ⬜ Not Started | |
| 12 — Docker, IaC & CI/CD | ⬜ Not Started | |
| 13 — Quality, Observability, Security & Governance | ⬜ Not Started | |
| 14 — Production Engineering | ⬜ Not Started | |
| 15 — Data for ML & AI | ⬜ Not Started | |
| Capstone | ⬜ Not Started | |

**Status legend:** ⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔁 Revisiting

### Project tracker

| Project | Status | Repository / Demo |
|---|---|---|
| 01 — CSV Cleaning Pipeline | ⬜ | |
| 02 — API to PostgreSQL | ⬜ | |
| 03 — Multi-file ETL | ⬜ | |
| 04 — Incremental Pipeline | ⬜ | |
| 05 — Analytics Warehouse | ⬜ | |
| 06 — dbt Project | ⬜ | |
| 07 — Airflow Pipeline | ⬜ | |
| 08 — Dockerized Data Stack | ⬜ | |
| 09 — Spark Project | ⬜ | |
| 10 — Kafka Streaming | ⬜ | |
| 11 — Cloud Data Lake | ⬜ | |
| 12 — Lakehouse Pipeline | ⬜ | |
| 13 — Production Pipeline | ⬜ | |
| 14 — Feature + RAG Pipeline | ⬜ | |
| 15 — Capstone | ⬜ | |

---

## Recommended Study Rhythm

A flexible session (about 3–5 hours on a full day; scale down as needed):

| Activity | Time |
|---|---|
| Concept learning | 30–45 min |
| Hands-on practice | 45–90 min |
| Project work | 60–120 min |
| Notes and review | 15–30 min |

Consistency matters more than speed. Adjust the schedule to the topic, and prefer shipping a small working project over finishing a long reading list.

---

## Useful Resources

### Official documentation

- [Python](https://docs.python.org/3/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Git](https://git-scm.com/doc)
- [DuckDB](https://duckdb.org/docs/)
- [Polars](https://docs.pola.rs/)
- [pytest](https://docs.pytest.org/)
- [Apache Parquet](https://parquet.apache.org/docs/)
- [Apache Arrow](https://arrow.apache.org/docs/)
- [dbt](https://docs.getdbt.com/)
- [Apache Spark](https://spark.apache.org/docs/latest/)
- [Apache Airflow](https://airflow.apache.org/docs/)
- [Apache Kafka](https://kafka.apache.org/documentation/)
- [Apache Iceberg](https://iceberg.apache.org/docs/latest/)
- [Delta Lake](https://docs.delta.io/)
- [Apache Hudi](https://hudi.apache.org/docs/overview)
- [Docker](https://docs.docker.com/)
- [Terraform](https://developer.hashicorp.com/terraform/docs)
- [Kubernetes](https://kubernetes.io/docs/)
- [OpenLineage](https://openlineage.io/docs/)
- [Great Expectations](https://docs.greatexpectations.io/)
- [Soda](https://docs.soda.io/)
- [AWS](https://docs.aws.amazon.com/) · [Azure](https://learn.microsoft.com/azure/) · [Google Cloud](https://cloud.google.com/docs)

### Books

- *Fundamentals of Data Engineering* — Joe Reis and Matt Housley
- *Designing Data-Intensive Applications* — Martin Kleppmann
- *The Data Warehouse Toolkit* — Ralph Kimball and Margy Ross
- *Streaming Systems* — Tyler Akidau, Slava Chernyak, and Reuven Lax

### Free courses

- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) — DataTalksClub

### Practice platforms

- [SQLBolt](https://sqlbolt.com/)
- [PostgreSQL Exercises](https://pgexercises.com/)
- [LeetCode SQL](https://leetcode.com/problemset/database/)
- [HackerRank SQL](https://www.hackerrank.com/domains/sql)
- [GitHub Skills](https://skills.github.com/)
- [Kaggle](https://www.kaggle.com/)

---

## Engineering Principles I Want to Practice

- Build for correctness before optimization.
- Prefer readable, maintainable code.
- Make pipelines idempotent wherever possible.
- Separate configuration, code, and secrets.
- Keep raw data when appropriate for traceability and reprocessing.
- Validate data at important boundaries.
- Log useful context; never fail silently.
- Design for retries and partial failures.
- Make dependencies explicit.
- Write Git commits that explain *why* a change was made.
- Document assumptions and trade-offs (use ADRs).
- Monitor data freshness and pipeline health.
- Avoid overengineering small projects.
- Treat data as a product with owners, contracts, and consumers.
- Never commit credentials, tokens, private datasets, or sensitive information.

---

## Capstone Vision

My final goal is to build a production-style data platform that demonstrates the full Data Engineering lifecycle.

```mermaid
flowchart LR
    A["Public APIs / Files / Database"] --> B["Ingestion"]
    B --> C[("Landing / Bronze")]
    C --> D["Validation"]
    D --> E[("Transform / Silver")]
    E --> F[("Business Models / Gold")]
    F --> G["Warehouse / Lakehouse"]
    G --> H["BI Dashboard"]
    G --> I["Analytics / ML-ready Data"]
    J["Airflow"] --> B
    J --> E
    J --> F
    K["Docker / Cloud"] --- B
    K --- G
    L["Logs / Metrics / Alerts"] -.-> B
    L -.-> E
    L -.-> G
```

### Capstone acceptance criteria

- [ ] Multiple data sources (at least one API, one database, one file or event source)
- [ ] Batch ingestion
- [ ] Streaming or CDC ingestion for at least one source
- [ ] Incremental, idempotent processing
- [ ] Raw / staging / curated layers
- [ ] SQL transformations (dbt or equivalent)
- [ ] Data quality tests and data contracts
- [ ] Orchestrated workflows
- [ ] Retry and failure handling
- [ ] Logging, metrics, and alerting
- [ ] Lineage or documented dependencies
- [ ] Containerized local setup
- [ ] CI pipeline (lint, test, build)
- [ ] Infrastructure as Code
- [ ] Cloud deployment (where practical)
- [ ] Documentation, architecture diagram, and ADRs
- [ ] Analytics dashboard
- [ ] Clear cost, security, and recovery considerations

---

## Notes, Mistakes & Lessons Learned

I will use this section to record important discoveries, bugs, and lessons from implementation.

| Date | Topic / Issue | What I Learned |
|---|---|---|
| | | |

---

## Connect & Follow the Journey

This repository is a living document. Topics, projects, architecture diagrams, and progress will evolve as I continue learning and building.

If you find an issue, have a suggestion, or want to discuss a Data Engineering concept, feel free to open an issue or start a discussion.

<div align="center">

**Keep learning. Keep building. Make data reliable.**

</div>
