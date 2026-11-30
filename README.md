<!--
===========================================================
DATA ENGINEERING JOURNEY
Personal learning roadmap + practical projects + portfolio
===========================================================
-->

<div align="center">

<img src="assets/data-engineering-banner.png" alt="Data Engineering Journey banner" width="100%">

# Data Engineering: From Zero to Advanced

**Learn • Practice • Build • Test • Deploy • Document**

A structured, hands-on journey through Data Engineering—from core programming and SQL to scalable pipelines, cloud platforms, orchestration, streaming, data quality, and production-style end-to-end projects.

</div>

---

## About This Repository

This repository documents my **Data Engineering learning journey**. The goal is not just to study concepts, but to understand how data systems work and build practical solutions that resemble real-world engineering workflows.

I will use this repository to:

- Learn Data Engineering concepts in a structured order.
- Practice each topic with exercises and mini-projects.
- Build end-to-end data pipelines from source to analytics.
- Document architecture, decisions, failures, and lessons learned.
- Track progress from beginner foundations to advanced topics.
- Develop a portfolio of reproducible projects.

> **Learning philosophy:** Learn the concept → practice it → build something → test it → document it → improve it.

---

## Data Engineering at a Glance

Data Engineering is the discipline of designing, building, operating, and maintaining systems that collect, move, transform, store, validate, and deliver data reliably and efficiently.

A data engineer helps make data **available, trustworthy, accessible, scalable, and useful** for analytics, reporting, applications, and machine learning.

### Typical end-to-end workflow

![Pipeline overview](assets/pipeline-overview.png)

```mermaid
flowchart LR
    A[Data Sources] --> B[Ingestion]
    B --> C[Raw Storage]
    C --> D[Transformation]
    D --> E[Data Quality & Validation]
    E --> F[Warehouse / Lakehouse]
    F --> G[Analytics & BI]
    F --> H[ML / Applications]
    I[Orchestration & Monitoring] -.-> B
    I -.-> D
    I -.-> E
    I -.-> F
```

---

## Roadmap

![Learning roadmap](assets/roadmap-sequence.png)

The roadmap is divided into phases. The sequence is flexible: revisit topics as projects reveal gaps.

<details>
<summary><strong>Phase 00 — Computer & Data Fundamentals</strong></summary>

- [ ] How computers work: CPU, RAM, storage, processes
- [ ] Files, folders, paths, file formats
- [ ] Data types: strings, numbers, dates, booleans
- [ ] Structured, semi-structured, and unstructured data
- [ ] CSV, JSON, XML, Parquet
- [ ] Encoding, delimiters, compression
- [ ] Client/server basics
- [ ] Networking basics: IP, ports, DNS, HTTP/HTTPS
- [ ] APIs: requests, responses, status codes
- [ ] Data lifecycle and data terminology

**Practice:** inspect real CSV/JSON datasets; identify schema, nulls, types, and data issues.
</details>

<details>
<summary><strong>Phase 01 — Python for Data Engineering</strong></summary>

- [ ] Python syntax, variables, data types
- [ ] Strings, lists, tuples, sets, dictionaries
- [ ] Conditions and loops
- [ ] Functions and scope
- [ ] Modules and packages
- [ ] Exceptions and error handling
- [ ] File handling
- [ ] CSV, JSON, Excel, text files
- [ ] Dates and time zones
- [ ] Virtual environments and package management
- [ ] `pip`, requirements files
- [ ] Logging
- [ ] Type hints
- [ ] OOP fundamentals
- [ ] Iterators and generators
- [ ] Decorators (understand and use where appropriate)
- [ ] `requests` / HTTP clients
- [ ] Environment variables and configuration
- [ ] Unit testing with `pytest`
- [ ] Python code structure and reusable modules

**Practice projects:** CSV cleaner, JSON normalizer, API collector, log parser, file automation.
</details>

<details>
<summary><strong>Phase 02 — SQL & Relational Databases</strong></summary>

- [ ] Relational concepts: tables, rows, columns, keys
- [ ] SQL syntax and filtering
- [ ] `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`
- [ ] Aggregations: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
- [ ] `GROUP BY` and `HAVING`
- [ ] Joins: inner, left, right, full, cross
- [ ] Subqueries and CTEs
- [ ] Window functions
- [ ] CASE statements
- [ ] NULL handling
- [ ] Date/time SQL
- [ ] Insert, update, delete
- [ ] Constraints and indexes
- [ ] Transactions and ACID
- [ ] Views and materialized views
- [ ] Query plans and `EXPLAIN`
- [ ] Normalization and denormalization
- [ ] Data modeling: facts, dimensions, grain
- [ ] Slowly Changing Dimensions (SCD)
- [ ] Star and snowflake schemas
- [ ] SQL optimization and performance basics

**Practice:** solve SQL exercises regularly and explain your solutions in your own words.
</details>

<details>
<summary><strong>Phase 03 — Linux, Command Line, Git & Developer Workflow</strong></summary>

- [ ] Linux filesystem and directory structure
- [ ] `pwd`, `ls`, `cd`, `mkdir`, `cp`, `mv`, `rm`
- [ ] File permissions and ownership
- [ ] Processes and signals
- [ ] Pipes and redirection
- [ ] `grep`, `find`, `awk`, `sed`
- [ ] Shell scripting fundamentals
- [ ] Bash variables, loops, functions
- [ ] Cron and scheduled tasks
- [ ] Git: init, clone, add, commit, push, pull
- [ ] Branches and merge
- [ ] Conflict resolution
- [ ] GitHub repositories, README, issues
- [ ] `.gitignore`
- [ ] Pull requests and code reviews
- [ ] Basic CI/CD concepts

**Practice:** write shell scripts to validate, move, archive, and process data files.
</details>

<details>
<summary><strong>Phase 04 — Database Systems & Storage</strong></summary>

- [ ] PostgreSQL installation and configuration
- [ ] Database, schema, table, and role concepts
- [ ] Data types and constraints
- [ ] Indexes and query performance
- [ ] Transactions and isolation levels
- [ ] Connection management
- [ ] Database backup and restore
- [ ] Database migrations
- [ ] SQLite for lightweight projects
- [ ] MySQL concepts and differences
- [ ] NoSQL overview
- [ ] Document databases (e.g., MongoDB)
- [ ] Key-value stores
- [ ] Object storage concepts
- [ ] Data lake fundamentals
- [ ] File formats: CSV, JSON, Avro, Parquet, ORC
- [ ] Partitioning and compression
- [ ] Schema evolution

**Practice:** build a database, design a schema, load data, query it, back it up, and restore it.
</details>

<details>
<summary><strong>Phase 05 — Data Ingestion & ETL / ELT</strong></summary>

- [ ] ETL vs ELT
- [ ] Batch ingestion
- [ ] Incremental ingestion
- [ ] Full refresh vs incremental load
- [ ] API ingestion and pagination
- [ ] Authentication: API keys, OAuth basics
- [ ] Rate limits and retries
- [ ] Backoff strategies
- [ ] Webhooks overview
- [ ] CDC (Change Data Capture) concepts
- [ ] File ingestion
- [ ] Database ingestion
- [ ] Data extraction patterns
- [ ] Transformations
- [ ] Loading strategies
- [ ] Idempotency
- [ ] Deduplication
- [ ] Watermarks
- [ ] Late-arriving data
- [ ] Reprocessing and backfills
- [ ] Error handling and dead-letter patterns
- [ ] Schema validation

**Practice:** ingest a public API, save raw responses, transform them, and load them into a relational database.
</details>

<details>
<summary><strong>Phase 06 — Data Modeling & Analytics Engineering</strong></summary>

- [ ] Business requirements → data requirements
- [ ] Entity relationships and ER diagrams
- [ ] Data grain
- [ ] Facts and dimensions
- [ ] Star schema
- [ ] Snowflake schema
- [ ] OLTP vs OLAP
- [ ] Data marts
- [ ] Dimensional modeling
- [ ] Slowly Changing Dimensions (Type 0, 1, 2)
- [ ] Surrogate and natural keys
- [ ] Data vault overview
- [ ] dbt fundamentals
- [ ] dbt models, sources, seeds
- [ ] Tests and documentation
- [ ] Snapshots
- [ ] Model dependencies
- [ ] Analytics-ready datasets

**Practice:** convert raw transactional data into a dimensional model and analytics tables.
</details>

<details>
<summary><strong>Phase 07 — Data Warehousing & Lakehouse</strong></summary>

- [ ] Data warehouse concepts
- [ ] Data lake concepts
- [ ] Lakehouse architecture
- [ ] OLAP concepts
- [ ] Columnar storage
- [ ] Partitioning strategies
- [ ] Clustering / sorting
- [ ] Query engines
- [ ] Warehouse compute/storage separation
- [ ] Data catalog and metadata
- [ ] Table formats: Apache Iceberg, Delta Lake, Hudi (conceptual comparison)
- [ ] Warehouse platforms overview: BigQuery, Snowflake, Redshift
- [ ] Cost and performance optimization
- [ ] Governance and access control

**Practice:** build a small warehouse with raw, staging, and marts layers.
</details>

<details>
<summary><strong>Phase 08 — Apache Spark & Distributed Processing</strong></summary>

- [ ] Why distributed computing?
- [ ] Parallelism and partitioning
- [ ] Spark architecture
- [ ] Driver and executors
- [ ] Spark DataFrames
- [ ] Spark SQL
- [ ] Transformations and actions
- [ ] Lazy evaluation
- [ ] Shuffle
- [ ] Joins
- [ ] Aggregations
- [ ] Partition management
- [ ] Caching and persistence
- [ ] Broadcast joins
- [ ] Performance tuning
- [ ] PySpark
- [ ] Structured Streaming overview
- [ ] Spark on local vs cluster

**Practice:** process a dataset larger than memory conceptually and compare Pandas vs PySpark approaches.
</details>

<details>
<summary><strong>Phase 09 — Workflow Orchestration</strong></summary>

- [ ] Why orchestration?
- [ ] DAGs
- [ ] Tasks and dependencies
- [ ] Scheduling
- [ ] Retries and timeouts
- [ ] Failure handling
- [ ] Backfills
- [ ] Parameters and configuration
- [ ] Task logging
- [ ] Monitoring
- [ ] Airflow fundamentals
- [ ] DAGs, operators, sensors
- [ ] Airflow connections and variables
- [ ] TaskFlow API
- [ ] Docker-based Airflow setup
- [ ] Dagster overview (compare concepts)
- [ ] Prefect overview (compare concepts)

**Practice:** schedule an ingestion → transformation → validation → load workflow.
</details>

<details>
<summary><strong>Phase 10 — Streaming & Real-Time Data</strong></summary>

- [ ] Batch vs streaming
- [ ] Event-driven architecture
- [ ] Event time vs processing time
- [ ] Windowing
- [ ] Stateful processing
- [ ] Message brokers
- [ ] Kafka fundamentals
- [ ] Topics, partitions, offsets
- [ ] Producers and consumers
- [ ] Consumer groups
- [ ] Delivery semantics
- [ ] At-most-once, at-least-once, exactly-once concepts
- [ ] Schema registry concepts
- [ ] Kafka Connect overview
- [ ] Stream processing with Spark Structured Streaming
- [ ] Late events and watermarks

**Practice:** create a producer/consumer pipeline and store processed events.
</details>

<details>
<summary><strong>Phase 11 — Cloud Data Engineering</strong></summary>

Understand concepts first, then implement them on one cloud provider before expanding.

- [ ] Cloud fundamentals: regions, zones, IAM
- [ ] Compute and networking basics
- [ ] Object storage
- [ ] Cloud databases
- [ ] Secrets management
- [ ] Monitoring and logging
- [ ] Cost management
- [ ] AWS overview: S3, IAM, Glue, Athena, Redshift, Lambda
- [ ] Azure overview: ADLS, Data Factory, Synapse, Databricks
- [ ] GCP overview: GCS, BigQuery, Pub/Sub, Dataflow
- [ ] Cloud ETL / ELT services
- [ ] Serverless data processing
- [ ] Cloud architecture patterns
- [ ] Infrastructure as Code overview (Terraform)

**Practice:** deploy a small cloud pipeline and document its architecture, security, and cost considerations.
</details>

<details>
<summary><strong>Phase 12 — Docker, Infrastructure & Deployment</strong></summary>

- [ ] Docker concepts
- [ ] Images and containers
- [ ] Dockerfile
- [ ] Volumes and networks
- [ ] Docker Compose
- [ ] Containerizing Python applications
- [ ] Running databases and services in containers
- [ ] Environment variables and secrets
- [ ] Container logs
- [ ] Container health checks
- [ ] CI/CD concepts
- [ ] GitHub Actions basics
- [ ] Terraform fundamentals
- [ ] Infrastructure deployment and teardown

**Practice:** run your pipeline, database, and orchestration tool using Docker Compose.
</details>

<details>
<summary><strong>Phase 13 — Data Quality, Observability, Security & Governance</strong></summary>

- [ ] Data quality dimensions
- [ ] Completeness, validity, accuracy, consistency, uniqueness, timeliness
- [ ] Data contracts
- [ ] Schema checks
- [ ] Freshness checks
- [ ] Referential integrity
- [ ] Great Expectations / Soda overview
- [ ] Unit, integration, and end-to-end tests
- [ ] Logging
- [ ] Metrics
- [ ] Alerting
- [ ] Pipeline observability
- [ ] Lineage
- [ ] Metadata management
- [ ] Data catalogs
- [ ] PII awareness
- [ ] Least privilege
- [ ] Secrets management
- [ ] Encryption in transit and at rest
- [ ] Governance and retention

**Practice:** intentionally introduce bad data and verify that your pipeline detects, reports, and handles it.
</details>

<details>
<summary><strong>Phase 14 — Advanced / Production Engineering</strong></summary>

- [ ] Advanced SQL optimization
- [ ] Distributed system fundamentals
- [ ] Reliability and fault tolerance
- [ ] Scalability patterns
- [ ] Backpressure
- [ ] Data skew
- [ ] Pipeline design trade-offs
- [ ] Cost optimization
- [ ] Multi-environment deployment
- [ ] CI/CD for data
- [ ] Infrastructure as Code
- [ ] Disaster recovery
- [ ] SLAs and SLOs
- [ ] Incident response
- [ ] Runbooks
- [ ] Data product thinking
- [ ] Medallion architecture (Bronze / Silver / Gold)
- [ ] Feature pipelines and ML data foundations
- [ ] Responsible data handling
- [ ] Architecture decision records (ADRs)

**Practice:** design and document a pipeline with reliability, observability, security, cost, and recovery requirements.
</details>

---

## Suggested Technology Stack

Learn tools by category; avoid trying to master every tool simultaneously.

| Area | Start With | Explore Later |
|---|---|---|
| Programming | Python | Scala (optional) |
| Querying | SQL | Advanced SQL dialects |
| Database | PostgreSQL | MySQL, SQL Server |
| Version control | Git + GitHub | Advanced branching workflows |
| OS / CLI | Linux, Bash | Advanced shell tooling |
| Data processing | Pandas | PySpark |
| Transformation | SQL | dbt |
| Orchestration | Airflow | Dagster, Prefect |
| Streaming | Kafka | Flink |
| Containers | Docker, Compose | Kubernetes |
| Storage | Local files, Parquet | Object storage, lakehouse |
| Cloud | Choose one: AWS / Azure / GCP | Multi-cloud |
| Testing | pytest | Data-focused testing frameworks |
| Data quality | SQL checks | Great Expectations, Soda |
| BI | Power BI | Looker, Tableau |
| Infrastructure | Docker Compose | Terraform, Kubernetes |

---

## Pipeline Architecture Patterns

### 1. Beginner: Local Batch Pipeline

```mermaid
flowchart LR
    A[CSV / API] --> B[Python Ingestion]
    B --> C[Raw Files]
    C --> D[Cleaning & Validation]
    D --> E[PostgreSQL]
    E --> F[SQL Analysis]
```

### 2. Intermediate: Warehouse Pipeline

```mermaid
flowchart LR
    A[API / OLTP DB] --> B[Ingestion]
    B --> C[(Raw Layer)]
    C --> D[Staging]
    D --> E[Transform with SQL / dbt]
    E --> F[(Warehouse)]
    F --> G[BI Dashboard]
    H[Airflow] -. scheduling .-> B
    H -. scheduling .-> D
    H -. scheduling .-> E
```

### 3. Advanced: Cloud Lakehouse

```mermaid
flowchart TB
    A[Sources: APIs, DBs, Events] --> B[Ingestion Layer]
    B --> C[(Object Storage - Bronze)]
    C --> D[Spark / SQL Processing]
    D --> E[(Silver: Clean & Conformed)]
    E --> F[Gold: Business Data Products]
    F --> G[Warehouse / BI / ML]
    H[Orchestrator] -.-> B
    H -.-> D
    I[Catalog + Lineage] --- C
    I --- E
    I --- F
    J[Monitoring + Quality + Security] -.-> B
    J -.-> D
    J -.-> F
```

---

## Project Ladder: Build as You Learn

Each project should include a README, architecture diagram, setup instructions, sample data or data-generation method, tests, screenshots, and lessons learned.

| Level | Project | Core Skills |
|---|---|---|
| 01 — Beginner | CSV Data Cleaning Pipeline | Python, Pandas, file handling |
| 02 — Beginner | Public API to PostgreSQL | APIs, requests, SQL, ingestion |
| 03 — Beginner+ | Automated Multi-File ETL | schemas, validation, logging |
| 04 — Intermediate | Incremental Database Pipeline | SQL, watermarks, upserts |
| 05 — Intermediate | Analytics Warehouse | modeling, fact/dim tables |
| 06 — Intermediate | dbt Analytics Project | transformations, tests, docs |
| 07 — Intermediate | Airflow ETL DAG | scheduling, retries, dependencies |
| 08 — Intermediate+ | Dockerized Data Stack | Docker, Compose, services |
| 09 — Advanced | Spark Batch Processing | distributed processing |
| 10 — Advanced | Kafka Streaming Pipeline | events, producers, consumers |
| 11 — Advanced | Cloud Data Lake | object storage, cloud IAM |
| 12 — Advanced | Lakehouse Pipeline | Delta/Iceberg/Hudi concepts |
| 13 — Advanced | End-to-End Production Pipeline | quality, observability, deployment |
| 14 — Portfolio Capstone | Real-time + Batch Data Platform | architecture, integration, trade-offs |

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
├── logs/                 # Usually gitignored
├── notebooks/             # Exploration only
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

---

## End-to-End Project Definition

A project is considered **end-to-end** when it addresses the whole workflow—not only a notebook or a single script.

```mermaid
flowchart TD
    A[Define Business Problem] --> B[Identify Data Sources]
    B --> C[Design Architecture]
    C --> D[Ingest Data]
    D --> E[Store Raw Data]
    E --> F[Clean & Transform]
    F --> G[Validate Data]
    G --> H[Load Analytics Layer]
    H --> I[Build SQL / BI Output]
    I --> J[Automate Workflow]
    J --> K[Monitor & Alert]
    K --> L[Document & Deploy]
```

### Minimum project checklist

- [ ] Clear problem statement and use case
- [ ] Source data documented
- [ ] Architecture diagram
- [ ] Reproducible setup instructions
- [ ] Configurations separated from code
- [ ] Secrets not committed to Git
- [ ] Raw data preserved where appropriate
- [ ] Transformation logic documented
- [ ] Data quality checks
- [ ] Error handling and logging
- [ ] Tests
- [ ] Orchestration or automation
- [ ] Output tables or dashboard
- [ ] Deployment / execution instructions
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
├── 04-databases/
├── 05-ingestion-etl-elt/
├── 06-data-modeling-dbt/
├── 07-warehousing-lakehouse/
├── 08-spark/
├── 09-orchestration/
├── 10-streaming-kafka/
├── 11-cloud/
├── 12-docker-deployment/
├── 13-quality-observability-security/
├── 14-advanced-engineering/
├── projects/
│   ├── 01-csv-cleaning/
│   ├── 02-api-to-postgres/
│   ├── 03-incremental-etl/
│   ├── 04-analytics-warehouse/
│   ├── 05-dbt-warehouse/
│   ├── 06-airflow-pipeline/
│   ├── 07-spark-processing/
│   ├── 08-kafka-streaming/
│   ├── 09-cloud-lake/
│   └── 10-capstone/
└── notes/
    ├── concepts/
    ├── troubleshooting/
    └── interview-prep/
```

---

## How I Will Study Each Topic

For each concept, I will use the following learning cycle:

1. **Understand** — learn what it is and why it exists.
2. **Explain** — write the concept in simple words.
3. **Practice** — complete small exercises.
4. **Build** — apply it in a mini-project.
5. **Debug** — deliberately troubleshoot problems.
6. **Test** — verify correctness and edge cases.
7. **Document** — write notes and diagrams.
8. **Review** — revisit and improve.

### Topic notes template

```markdown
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

## 6. Common mistakes
What can go wrong?

## 7. Practice
Exercises completed.

## 8. Interview questions
Questions and answers.

## 9. Summary
What I learned.
```

---

## Progress Tracking

Update this section as I complete modules and projects. Use progress honestly—mark a topic complete only after practicing it.

### Learning phases

| Phase | Status | Notes / Evidence |
|---|---|---|
| 00 — Fundamentals | ⬜ Not Started | |
| 01 — Python | ⬜ Not Started | |
| 02 — SQL | ⬜ Not Started | |
| 03 — Linux, Git & CLI | ⬜ Not Started | |
| 04 — Databases & Storage | ⬜ Not Started | |
| 05 — Ingestion & ETL/ELT | ⬜ Not Started | |
| 06 — Data Modeling & dbt | ⬜ Not Started | |
| 07 — Warehousing & Lakehouse | ⬜ Not Started | |
| 08 — Spark | ⬜ Not Started | |
| 09 — Orchestration | ⬜ Not Started | |
| 10 — Streaming & Kafka | ⬜ Not Started | |
| 11 — Cloud | ⬜ Not Started | |
| 12 — Docker & Deployment | ⬜ Not Started | |
| 13 — Quality & Observability | ⬜ Not Started | |
| 14 — Advanced Engineering | ⬜ Not Started | |
| Capstone | ⬜ Not Started | |

**Status legend:** ⬜ Not Started · 🟡 In Progress · ✅ Completed · 🔁 Revisiting

### Project tracker

| Project | Status | Repository / Demo |
|---|---|---|
| CSV Cleaning Pipeline | ⬜ | |
| API to PostgreSQL | ⬜ | |
| Multi-file ETL | ⬜ | |
| Incremental Pipeline | ⬜ | |
| Analytics Warehouse | ⬜ | |
| dbt Project | ⬜ | |
| Airflow Pipeline | ⬜ | |
| Dockerized Data Stack | ⬜ | |
| Spark Project | ⬜ | |
| Kafka Streaming | ⬜ | |
| Cloud Data Lake | ⬜ | |
| Capstone | ⬜ | |

---

## Recommended Daily Practice

A flexible study session:

- **Concept learning:** 30–45 minutes
- **Hands-on practice:** 45–90 minutes
- **Project work:** 60–120 minutes
- **Notes / review:** 15–30 minutes

Consistency matters more than rushing through a list. Adjust the schedule based on the topic and project.

---

## Useful Resources

### Official documentation

- [Python Documentation](https://docs.python.org/3/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Git Documentation](https://git-scm.com/doc)
- [Linux Documentation](https://www.kernel.org/doc/)
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)
- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Docker Documentation](https://docs.docker.com/)
- [dbt Documentation](https://docs.getdbt.com/)
- [Apache Iceberg](https://iceberg.apache.org/)
- [Delta Lake](https://docs.delta.io/)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [Azure Documentation](https://learn.microsoft.com/azure/)
- [Google Cloud Documentation](https://cloud.google.com/docs)

### Practice platforms

- [SQLBolt](https://sqlbolt.com/)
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
- Log useful context; don't silently fail.
- Design for retries and partial failures.
- Make dependencies explicit.
- Use Git commits that explain changes.
- Document assumptions and trade-offs.
- Monitor data freshness and pipeline health.
- Avoid overengineering small projects.
- Never commit credentials, tokens, private datasets, or sensitive information.

---

## Capstone Vision

My final goal is to build a production-style data platform that demonstrates the full Data Engineering lifecycle.

```mermaid
flowchart LR
    A[Public APIs / Files / Database] --> B[Ingestion]
    B --> C[Landing / Bronze]
    C --> D[Validation]
    D --> E[Transform / Silver]
    E --> F[Business Models / Gold]
    F --> G[Warehouse / Lakehouse]
    G --> H[BI Dashboard]
    G --> I[Analytics / ML-ready Data]
    J[Airflow] --> B
    J --> E
    J --> F
    K[Docker / Cloud] --- B
    K --- G
    L[Logs / Metrics / Alerts] -.-> B
    L -.-> E
    L -.-> G
```

### Capstone acceptance criteria

- [ ] Multiple data sources
- [ ] Batch ingestion
- [ ] Incremental processing
- [ ] Raw / staging / curated layers
- [ ] SQL transformations
- [ ] Data quality tests
- [ ] Orchestrated workflows
- [ ] Retry and failure handling
- [ ] Logging and monitoring
- [ ] Containerized local setup
- [ ] Cloud deployment (where practical)
- [ ] Documentation and architecture diagram
- [ ] Analytics dashboard
- [ ] Clear cost/security considerations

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
