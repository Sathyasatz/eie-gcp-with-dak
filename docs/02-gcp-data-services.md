---
title: GCP Data Services
nav_order: 3
---

# GCP Data Services, Explained Simply

> **Who this is for:** anyone new to Google Cloud who wants to know *what each data service is, what it's for, and where it fits* in a data pipeline. No prior GCP knowledge needed. Where it helps, the closest AWS or Snowflake service is named.

---

## The one picture to remember: a data kitchen

Raw ingredients arrive, get stored, get prepared in stages, and leave as finished dishes. Every GCP data service has one station in this kitchen.

| Kitchen | Data world | GCP services |
|---|---|---|
| The farms | **Sources**: where the data lives today | SAP, Salesforce, Cloud SQL, AlloyDB, files, APIs … |
| The delivery truck | **Ingest**: bring the data in | Data Transfer Service, Datastream, Cloud Storage, federated queries |
| The store room | **Store**: keep it in one place | BigQuery, Cloud Storage |
| The cooks | **Transform**: make it useful | dbt, Dataform |
| Extra cooks for big jobs | **Heavy processing** | Apache Spark |
| The fast-food counter | **Real-time processing** | Dataflow (with Pub/Sub) |
| The head chef with the clock | **Orchestrate**: run steps in order, on time | Airflow (Cloud Composer) |
| The kitchen manager's ledger | **Govern**: know what you have, whether it's good, who can see it | Knowledge Catalog |
| The tasting spoon | **Explore** | Notebooks |

```
 SOURCES            INGEST              STORE              TRANSFORM            SERVE
 (where it lives)   (bring it in)       (keep it)          (make it useful)     (use it)

 SAP, Salesforce ─┐  Transfer Service ─┐  Cloud Storage     dbt / Dataform       BI, Copilot,
 Cloud SQL        ├► Datastream (CDC)  ├► (raw files)   ─► Bronze → Silver   ─► ML, agents
 AlloyDB, files  ─┘  Pub/Sub+Dataflow ─┘  BigQuery          → Gold
                                          (tables)          Spark (heavy work)

          ▲─────────── Airflow / Composer: "run this, then that, every day" ───────────▲
          ▲─────────── Knowledge Catalog: "what do we have, is it good, who owns it" ──▲
```

---

## Step 0: the foundation

Every GCP service sits on these five ideas. Learn them first.

| Concept | What it is | AWS equivalent |
|---|---|---|
| **Organization → Folder → Project** | A **project** is the box that holds everything: services, data, permissions and the bill. One client or demo usually gets one project. | Account |
| **Region** | Where the data physically sits, e.g. `us-central1` or `europe-west1`. Keep a pipeline in one region. | Region |
| **IAM** | Who can do what, given as roles such as *BigQuery Data Viewer*. | IAM |
| **Service account** | A robot identity for jobs and AI agents. Pipelines should run as one of these, not as a person. | IAM role for a service |
| **APIs** | Each service is switched off until you enable its API in the project. | (no equivalent; on by default) |

---

## 1. Sources: where the data comes from

A **source** is anything that holds the client's data *before* it reaches the data platform.

| Type of source | Examples |
|---|---|
| Business applications | **SAP**, Oracle ERP, **Salesforce (SFDC)**, Workday, ServiceNow, Shopify |
| App databases | Cloud SQL, AlloyDB, Spanner, Oracle DB, SQL Server, MySQL, MongoDB |
| Files | Excel, CSV, PDF, JSON, dropped in Cloud Storage or SharePoint |
| APIs | Any REST API (HR system, payments, weather …) |
| Events and streams | Website clicks, IoT sensors, app logs |
| Other warehouses | Snowflake, Redshift, an S3 data lake (common in migrations) |

**SAP** and **Salesforce** are not Google services. They're business software the client uses: SAP is an **ERP** (finance, inventory, purchasing) and Salesforce is a **CRM** (customers, leads, deals). For us they are **sources**.

### Operational databases: OLTP versus OLAP

Many sources are **operational databases**, the ones that *run* the business.

- **OLTP** (operational): many small, fast reads and writes, such as "place this order". Apps run on these.
- **OLAP** (analytical): a few huge queries, such as "revenue by region for 5 years". That's **BigQuery**.

We mostly **read from** OLTP databases. We don't build pipelines on them.

| GCP service | What it is | Typical use | Similar to |
|---|---|---|---|
| **Cloud SQL** | A normal database (MySQL, PostgreSQL or SQL Server) run by Google | Ordinary app databases | AWS RDS |
| **AlloyDB** | Google's **faster PostgreSQL** | Heavy Postgres apps that also need some analytics | AWS Aurora PostgreSQL |
| **Spanner** | A **huge, global SQL database**: one database across many countries | Banking, global inventory at massive scale | Aurora DSQL (roughly) |
| **Bigtable** | **NoSQL** for millions of reads and writes per second | IoT, time series, telemetry | DynamoDB / HBase |
| **Firestore** | **NoSQL JSON-document** database for web and mobile apps | User profiles, shopping carts | DynamoDB / MongoDB |

> **Common mix-up:** AlloyDB is *not* like DynamoDB. AlloyDB is relational (PostgreSQL). The NoSQL services like DynamoDB are **Bigtable** and **Firestore**.

---

## 2. Ingest: bring it all into one place

| Service | What it does | Example | Similar to |
|---|---|---|---|
| **Cloud Storage (GCS)** | Object storage for files of any kind: the **landing zone** | Client drops Excel files → `gs://client-raw/sales/2027-01-15/` | AWS **S3** |
| **BigQuery Data Transfer Service** | Managed, scheduled loads into BigQuery. You configure it; there's no code. | Salesforce, Google Ads, **S3 → BigQuery**, Redshift and Teradata migrations | AWS AppFlow (roughly) |
| **Federated queries** | BigQuery **reads a live database in place**, without copying | `SELECT * FROM EXTERNAL_QUERY('cloudsql-conn', 'SELECT * FROM customers')` | Athena Federated Query |
| **Datastream** | **CDC (change data capture)**: streams every insert, update and delete from Oracle, MySQL, PostgreSQL or SQL Server into BigQuery | Keep an ERP database mirrored in near real time | AWS DMS |
| **Pub/Sub** | A message queue for **events** arriving all the time | App clicks or IoT readings → Pub/Sub → BigQuery | Kinesis / SQS / Kafka |

---

## 3. Store: BigQuery and Cloud Storage

### BigQuery: the warehouse

**BigQuery is where the data lives for analysis.** About 70% of GCP data engineering happens here.

- A **serverless data warehouse**. You write SQL and it runs over terabytes. There are no servers, clusters or sizing.
- Storage and compute are separate. On the on-demand model you pay for the amount of data each query **scans**.
- **Similar to:** Snowflake, AWS Redshift, Databricks SQL.

BigQuery has add-ons built in:

| Add-on | In plain words | Example |
|---|---|---|
| **BigQuery ML** | Train ML models **with SQL** | `CREATE MODEL churn OPTIONS(model_type='logistic_reg') AS SELECT …` |
| **BigQuery AI** | Call Gemini or a forecasting model from SQL | `AI.FORECAST(...)` for next quarter's sales; `AI.GENERATE` to summarise text |
| **BigFrames** | **pandas-style Python** that runs inside BigQuery | `df = bpd.read_gbq("orders"); df.groupby("region").sum()` |
| **BigQuery Graph** | Treat tables as **nodes and edges** and query relationships | Customer –BOUGHT→ Product –SUPPLIED_BY→ Vendor |

### Cloud Storage: the file store

Holds raw **files** (CSV, Excel, PDF, JSON, Parquet). It's usually the first stop for file-based sources.

### Lakehouse (BigLake and Apache Iceberg)

Data stays as **open-format files** in Cloud Storage, and BigQuery and Spark can both query it as tables. **Catalog federation** lets BigQuery query tables registered in **AWS Glue** or **Databricks Unity Catalog** without copying them.

---

## 4. Transform: Bronze → Silver → Gold

This is the **Medallion** pattern. Each layer is usually a set of **BigQuery tables**, for example in the datasets `bronze_sales`, `silver_sales` and `gold_sales`.

```
BRONZE  = raw, exactly as it came    orders from SAP, with duplicates and messy dates
   ↓
SILVER  = clean + standardised       remove duplicates, fix dates, rename columns,
          + matched                  match "customer_id" in SAP with "account_id" in Salesforce
   ↓                                 → one clean customer list
GOLD    = business answer            "revenue by region by month", "top 10 customers at risk"
          ready to use               → what dashboards, the Copilot and leaders read
```

**A simple test:** Silver answers *"is the data correct?"* and Gold answers *"what does the business want to know?"*

> **Joins:** "take a column from table 1 and match it with table 2" is a **join**. The result is a **table** in BigQuery, not a file. Export a file only if someone needs one.

### The tools that do the transforming: dbt and Dataform

Both do the same job. You write `SELECT` statements, and the tool builds the tables in the right order, with tests and documentation.

| | **dbt** | **Dataform** |
|---|---|---|
| Made by | dbt Labs, independent and open source (dbt Core is free) | **Google**, built into BigQuery, free |
| Works on | BigQuery, Snowflake, Databricks, Redshift, Fabric … | **BigQuery only** |
| Files | `.sql` + `.yml` | `.sqlx` |
| Key ideas | `ref('stg_orders')` sets the build order; tests (`unique`, `not_null`); docs; lineage | Same ideas: `ref()`, assertions, docs |

**Rule of thumb:** use **dbt** when you work across platforms, because the same skills apply on Snowflake and Databricks. Use **Dataform** when a client is entirely on Google.

```
models/
  bronze/  sources.yml       → points at the raw tables
  silver/  stg_orders.sql    → cleaned, typed, deduplicated
  gold/    fct_sales.sql     → revenue by region by month
```

---

## 5. Heavy processing: Apache Spark

**Spark processes very large or messy data by splitting the work across many machines at once.**

- BigQuery SQL is enough for **tables**, which covers most work.
- Spark is for what SQL can't do well:
  - **PDFs, documents and images**
  - complex **Python** logic
  - ML feature engineering
  - huge files that need custom code
- In GCP it's **Managed Service for Apache Spark** (formerly Dataproc). In **serverless** mode you submit your Python code, Google provides the machines, runs the job and shuts them down.
- **Similar to:** AWS EMR, AWS Glue jobs, Databricks.

> **Analogy:** if one cook needs 10 hours to chop 1,000 onions, Spark hires 100 cooks for 6 minutes.

---

## 6. Real-time processing: Dataflow

**Dataflow processes data that keeps arriving, within seconds.**

- **Batch** (normal): once a day, take yesterday's data.
- **Stream** (Dataflow): handle each event as it happens.

```
Website click / IoT sensor / payment
        ↓  (every second)
     Pub/Sub   (message queue: holds incoming events)
        ↓
     Dataflow  (clean / enrich each event live)
        ↓
     BigQuery  (dashboard updates in seconds)
```

Use it when the business needs **"now"**: fraud alerts, live stock levels, live operations. Dataflow can also do batch, but for batch, BigQuery with dbt is usually simpler.
**Similar to:** AWS Kinesis Data Analytics, Glue Streaming.

---

## 7. Orchestration: Airflow (Cloud Composer)

**Orchestration means running steps in the right order, at the right time, and dealing with failures.**

Without it, someone would come in every morning and do this by hand:

1. Load yesterday's SAP data
2. Run dbt silver
3. Run dbt gold
4. Check quality
5. Email the team if something broke

An **orchestrator** does it automatically, every day. If step 2 fails, it retries or alerts someone, and it doesn't run step 3 on bad data.

```
06:00  load_sap ──► dbt_silver ──► dbt_gold ──► quality_check ──► notify
                                                     │ fail
                                                     └──► alert team, stop
```

- **Apache Airflow** is the most popular open-source orchestrator. The steps go in a Python file called a **DAG** (the steps and their order).
- **Cloud Composer** (now *Managed Service for Apache Airflow*) is Google running Airflow for you. It's **always on**, so it costs money even when idle.
- **Similar to:** AWS MWAA.
- **Lighter options** for simple schedules such as "run dbt daily": Dataform schedules, BigQuery scheduled queries, or Cloud Scheduler with Cloud Run.

> **Analogy:** dbt is the **cook** and does the work. Airflow is the **head chef with the clock**: it says who cooks what, and when.

---

## 8. Govern and discover: Knowledge Catalog

**Knowledge Catalog** (formerly **Dataplex**) is the ledger for all your data:

- **Search:** "where is customer data?"
- **Business glossary:** "Active Customer means …"
- **Lineage:** which Gold table came from which source.
- **Data quality and profiling:** "this column is 12% empty".
- **Policy tags:** mark a column as PII so only permitted roles can see it.

**Similar to:** AWS Glue Data Catalog plus DataZone, Databricks Unity Catalog, Microsoft Purview.

---

## 9. Explore: notebooks

**Jupyter notebooks** are for exploring, prototyping and checking data interactively. In GCP they run locally or in **Colab Enterprise inside BigQuery Studio**.
**Similar to:** SageMaker notebooks, Databricks notebooks.

---

## Putting it together: one example

A client wants *"sales performance by region, ready for the decision copilot"*:

```
1. Foundation   project + region + service account
2. Ingest       SAP database ──Datastream──► BigQuery bronze_erp      (CDC)
                Salesforce   ──Transfer────► BigQuery bronze_crm      (SaaS)
                Excel files  ──► GCS ──load─► BigQuery bronze_files   (files)
3. Transform    dbt: bronze → silver (clean, dedupe, match customers) → gold (fct_sales)
4. Govern       dbt tests + Knowledge Catalog quality scan + PII policy tags
5. Orchestrate  daily at 06:00 (Dataform schedule, or Composer if complex)
6. Serve        gold.fct_sales → copilot / dashboards / BigQuery ML forecast
```

---

## Cheat sheet

| Service | One-line job | Similar to |
|---|---|---|
| **BigQuery** | The warehouse: store and query everything with SQL | Snowflake, Redshift |
| **Cloud Storage** | File storage and landing zone | S3 |
| **Data Transfer Service** | No-code scheduled loads into BigQuery | AppFlow |
| **Datastream** | Copy database changes live (CDC) | DMS |
| **Pub/Sub** | Queue for real-time events | Kinesis, Kafka |
| **dbt** | SQL transforms with tests; works on any warehouse | dbt |
| **Dataform** | Google's own dbt-style tool; BigQuery only | dbt |
| **Apache Spark** (managed) | Heavy or unstructured processing | EMR, Databricks |
| **Dataflow** | Real-time (and batch) processing | Kinesis Data Analytics |
| **Airflow / Composer** | Run steps in order, on schedule, handle failures | MWAA |
| **Knowledge Catalog** | Catalog, lineage, quality, access tags | Glue Catalog, Unity Catalog |
| **Cloud SQL** | Managed MySQL/PostgreSQL/SQL Server (usually a source) | RDS |
| **AlloyDB** | Fast PostgreSQL (usually a source) | Aurora |
| **Spanner** | Global-scale SQL database (usually a source) | Aurora DSQL |
| **Bigtable** | High-speed NoSQL (usually a source) | DynamoDB, HBase |
| **Firestore** | Document NoSQL for apps (usually a source) | DynamoDB, MongoDB |

## Suggested learning order

1. **Project, IAM and service accounts**: half a day
2. **Cloud Storage and BigQuery**: load a CSV, query it, look at the bytes scanned (1–2 days)
3. **dbt on BigQuery**: Bronze → Silver → Gold with tests (2 days)
4. **Scheduling**: a BigQuery scheduled query, then a dbt or Dataform schedule (half a day)
5. **Knowledge Catalog**: lineage, a quality scan, a policy tag (1 day)
6. **Datastream and Data Transfer Service**: real ingestion (1 day)
7. **Spark, Dataflow and Composer**: when a use case needs them

---

*Previous: [Data Agent Kit](01-data-agent-kit.md) · Next: [POC Plan](03-poc-plan.md)*
