---
title: Data Agent Kit
nav_order: 2
---

# Google Cloud Data Agent Kit

> **In one line:** a free plugin that gives your AI coding agent (Claude Code, Antigravity, Codex, Gemini CLI, or a VS Code-based IDE) Google-written *skills* and live *MCP tools* for 15+ Google Data Cloud services, so it can build, run and fix data pipelines in your real GCP project.

*Status checked 24 Nov 2026: generally available since 1 Oct 2026; plugin version 1.3.0 (11 Nov 2026).*

---

## 1. What it is

Data Agent Kit (DAK) doesn't come with its own AI. It connects the coding agent you already use to Google Cloud. It adds two things:

| Part | What it gives the agent | Example |
|---|---|---|
| **Skills** (41 today) | Google's own guidance on *how* to do a data task properly: patterns, checks, best practices | "build a dbt pipeline on BigQuery", "optimise this query", "write an Airflow DAG" |
| **MCP servers** (13 remote, 2 local) | Live tools for *doing* things in your project: read schemas, run queries, read job logs, manage resources | list tables, run a dry-run, create a Bigtable table, check a failed Spark job |

The agent works **as you**, or as a service account you impersonate. Your IAM permissions, row-level security and column-level security still apply to everything it does.

```
  You (prompt)
      │
      ▼
  Coding agent  ──  Claude Code / Antigravity / Codex / Gemini CLI / VS Code, Cursor
      │
      ├── DAK skills ........ how to do it well (dbt, BigQuery, Airflow, Spark, GCS …)
      └── DAK MCP tools ..... doing it in your GCP project, with your IAM
                                   │
                                   ▼
          BigQuery · Dataform · Composer (Airflow) · Spark · Dataflow · GCS
          Knowledge Catalog · AlloyDB · Cloud SQL · Spanner · Bigtable · Firestore
```

### Services it covers

| Area | Services |
|---|---|
| Warehouse and lakehouse | BigQuery (including BigQuery ML/AI, BigFrames, BigQuery Graph), Lakehouse catalog federation with AWS Glue and Databricks Unity Catalog |
| Transform | **dbt** on BigQuery, **Dataform** |
| Orchestrate | Managed Service for Apache Airflow (Cloud Composer) |
| Process | Managed Service for Apache Spark (serverless, formerly Dataproc), Dataflow |
| Ingest | BigQuery Data Transfer Service, Cloud Storage, federated queries to Cloud SQL and AlloyDB |
| Operational databases | AlloyDB, Cloud SQL, Spanner, Bigtable, Firestore |
| Govern and discover | Knowledge Catalog (formerly Dataplex): asset discovery, context curation |
| Notebooks | Jupyter (local Python or Spark kernels) |

### The 41 skills, grouped

These are grouped by skill name. Google doesn't yet publish a one-line description for each skill.

| Group | Skills |
|---|---|
| **Pipelines and transformation** | `dbt-bigquery`, `dataform-bigquery`, `gcp-data-pipelines`, `gcp-pipeline-orchestration`, `gcp-pipeline-resource-provisioning`, `schema-mapping`, `data-autocleaning` |
| **BigQuery** | `bigquery-optimization`, `bigquery-troubleshooting`, `bigquery-observability`, `bigquery-ai-ml`, `bigquery-bigframes`, `bigquery-data-transfer-service`, `bigquery-graph-author`, `bigquery-graph-query` |
| **Airflow (Composer)** | `gcp-managed-airflow-dag-authoring`, `gcp-managed-airflow-migrations`, `gcp-managed-airflow-recommendations`, `gcp-composer-troubleshooting` |
| **Spark and Dataflow** | `gcp-spark`, `gcp-spark-observability`, `gcp-spark-troubleshooting`, `gcp-managed-spark-upgrades`, `gcp-dataflow` |
| **Storage** | `google-cloud-storage-basics`, `google-cloud-storage-bucket-architect`, `google-cloud-storage-fuse`, `gcs-security-assessment` |
| **Databases** | `cloud-databases-onboarding`, `bigtable-basics` |
| **Catalog and context** | `discover-assets`, `curate-context`, `federate-lakehouse-catalog` |
| **Safety and cost** | `accidental-data-loss-prevention`, `enforcing-resource-attribution` |
| **Apps, ML, notebooks** | `building-data-apps`, `ml-best-practices`, `notebook-guidance`, `managing-python-dependencies` |
| **Setup** | `dak-setup`, `resolving-mcp-region-configs` |

### MCP servers

| Server | Endpoint |
|---|---|
| BigQuery | `https://bigquery.googleapis.com/mcp` |
| Dataform | `https://dataform.<region>.rep.googleapis.com/mcp` |
| Composer (Airflow) | `https://composer.<region>.rep.googleapis.com/mcp` |
| Spark | `https://dataproc.googleapis.com/mcp` |
| Dataflow | `https://dataflow.<region>.rep.googleapis.com/mcp` |
| Cloud Storage | `https://storage.googleapis.com/storage/mcp` |
| Knowledge Catalog | `https://dataplex.googleapis.com/mcp` |
| AlloyDB | `https://alloydb.googleapis.com/mcp` |
| Cloud SQL | `https://sqladmin.googleapis.com/mcp` |
| Spanner | `https://spanner.googleapis.com/mcp` |
| Bigtable (data and admin) | `https://bigtable.googleapis.com/mcp`, `https://bigtableadmin.googleapis.com/mcp` |
| Firestore | `https://firestore.googleapis.com/mcp` |
| Local: notebooks and the DAK core | run on your machine with Node.js |

Each remote server switches on when its Google Cloud API is enabled in the project.

---

## 2. What it costs

### Short answer

**Data Agent Kit itself is free.** Google says: "included at no additional cost; you pay standard pricing only for the Google Cloud services your agent uses."

You still pay for two things:

| # | Cost | Who bills you | Notes |
|---|---|---|---|
| 1 | **The coding agent's model** | Your AI vendor, for example a Claude subscription or API usage for Claude Code | DAK doesn't include a model. Prompts, tool results and generated code all use model tokens. |
| 2 | **The GCP services the agent uses** | Google Cloud billing on your project | Every query, job, bucket and environment the agent runs or creates is billed at normal rates. |

The project must have billing enabled.

### How the GCP part is charged (indicative list prices, US regions)

| Service | How it is charged | Indicative rate | Watch out for |
|---|---|---|---|
| **BigQuery: queries (on-demand)** | Per data scanned | **$6.25 per TiB**; the first **1 TiB per month is free** | `SELECT *` on large tables. Agents explore a lot. |
| **BigQuery: queries (editions)** | Per slot-hour (capacity) | Standard about $0.04 per slot-hour; Enterprise and Enterprise Plus cost more | Better once workloads are steady |
| **BigQuery: storage** | Per GiB-month | Active about $0.02–0.023 per GiB; long-term (90+ days unchanged) about half; first 10 GiB free | Leftover test datasets |
| **Dataform** | **Free** | n/a | It runs its SQL on BigQuery, which is billed |
| **dbt Core** | **Free** (open source) | n/a | It runs its SQL on BigQuery, which is billed |
| **Composer 3 (Airflow)** | Per DCU-hour plus database storage, **always on** | $0.06 per DCU-hour | The biggest fixed cost: an environment bills 24×7 even when idle, usually hundreds of USD a month |
| **Serverless Spark** | Per DCU-hour, billed per second, 1-minute minimum | Standard $0.06, Premium $0.089 per DCU-hour; minimum of 12 DCUs per workload | Interactive sessions bill at Premium |
| **Cloud Storage** | Per GB-month | About $0.02 (regional) to $0.026 (US multi-region) for the Standard class | Raw landing zones grow quietly |
| **Cloud SQL / AlloyDB** | Per instance-hour | Depends on size | **They bill while idle.** Delete demo instances. |
| **Knowledge Catalog** | Search and metadata are mostly free; data-quality and profiling scans are billed by processing | See its pricing page | Scheduled scans on large tables |

*These are list prices from November 2026. Rates vary by region and discounts. Confirm them in the [Google Cloud Pricing Calculator](https://cloud.google.com/products/calculator) before you quote a client.*

### What a real run costs

- Google's own end-to-end codelab costs **under $5**. It covers exploring data across BigQuery, Cloud SQL and GCS, building a dbt project with tests, and running a forecast.
- A typical **build-and-run-in-BigQuery** proof of concept (dbt plus Dataform plus scheduled queries, no Composer) costs **a few dollars a day**, mainly BigQuery scans.
- **Adding Composer** moves you into **hundreds of dollars a month** of fixed cost. Use it when you really need cross-service orchestration.

### Keep costs down

1. Tell the agent to **dry-run every query** and to set `maximum_bytes_billed`. The BigQuery skills already steer it towards dry runs and partition checks.
2. Use **partitioned and clustered tables**, and select only the columns you need.
3. Put **labels** on everything the agent creates. The `enforcing-resource-attribution` skill helps with this.
4. Set a **billing budget with alerts** and **custom BigQuery quotas** (bytes per day per user) on demo projects.
5. Prefer **serverless** options (BigQuery, Dataform schedules, Serverless Spark) over always-on ones (Composer, Cloud SQL) until you need them.
6. **Tear down** demo resources the same day.

---

## 3. How to use it

### Before you start

- A GCP project with **billing enabled**
- **gcloud CLI** installed, then:
  ```bash
  gcloud init
  gcloud auth login
  gcloud auth application-default login
  gcloud components update
  ```
- **Node.js** (LTS)
- IAM: **`roles/mcp.toolUser`** (MCP Tool User) on the project, plus the normal roles for each service you use, such as BigQuery Data Viewer and BigQuery Job User

### Install

| Agent | Install |
|---|---|
| **Claude Code** | `claude plugin marketplace add https://github.com/GoogleCloudPlatform/data-agent-kit-plugin` then `claude plugin install dak@dak-marketplace` |
| **Antigravity CLI** | `agy plugin install https://github.com/GoogleCloudPlatform/data-agent-kit-plugin` |
| **Antigravity 2.0** | Settings → Customizations → Build with Google Plugins → Google Cloud Data Agent Kit → Download |
| **Codex CLI** | `codex plugin marketplace add GoogleCloudPlatform/data-agent-kit-plugin` then `codex plugin add dak@dak-marketplace` |
| **VS Code / Cursor / Antigravity IDE** | Install the **Google Cloud Data Agent Kit** extension (`GoogleCloudTools.datacloud`) from the Extensions panel, then sign in from the status bar |
| **Cloud Shell / Cloud Workstations** | Already installed |

### Set up (CLI agents)

Run **`/dak:dak-setup`** in Claude Code or Antigravity. In Codex the command is `$dak:dak-setup`, and the sandbox must be off while it runs. Setup does the following:

1. Checks gcloud and your application-default credentials (and logs you in if needed)
2. Asks for your **project ID** and **region**, for example `us-central1`
3. Asks which **services** you use: BigQuery, Knowledge Catalog, AlloyDB, Cloud SQL, Spanner, Bigtable, Firestore, Cloud Storage, Apache Spark, Apache Airflow, Dataflow
4. Saves the configuration and wires up the MCP servers

Then **restart the agent**. The settings don't take effect until you do.

### First prompts to try

```text
What datasets and tables do I have in BigQuery? Summarise each in one line.

Calculate monthly average order value for the last 6 months from the orders
and order_items tables. Dry-run first and tell me the bytes scanned.

Build a dbt project on BigQuery: staging models for orders and order_items,
a mart fct_order_analysis (AOV by channel and month), a uniqueness test on
order_id. Show me the plan before creating files, then run dbt build.

Schedule the dbt project to run daily at 06:00 UTC and alert me on failure.

My last pipeline run failed. Read the job logs, find the cause, propose a fix.
```

### A typical end-to-end flow

This is the flow from Google's codelab.

```
1. Explore     agent lists tables, profiles data across BigQuery, Cloud SQL and GCS
2. Investigate agent answers business questions with SQL (dry-run, then execute)
3. Build       agent writes a dbt project: staging → marts, with tests
4. Plan gate   you review the plan → Proceed → Accept all
5. Run         dbt build; a test fails (join fan-out) → agent finds and fixes it
6. Enrich      agent joins Cloud SQL data through BigQuery federated queries
7. Predict     agent runs AI.FORECAST in BigQuery
8. Summarise   agent writes the executive summary
9. Tear down   delete demo resources
```

### Guardrails

| Control | How |
|---|---|
| **Least privilege** | Run the agent as a **dedicated service account** that you impersonate, not your own admin account |
| **Read-only by default** | Use IAM deny policies on MCP tools that are not marked read-only, at least in production projects |
| **Prompt and response inspection** | Turn on **Model Armor** for Google MCP servers (`INSPECT_AND_BLOCK`). Note that with logging on, it logs the full payload, which can include sensitive data. |
| **Perimeter** | VPC Service Controls and Principal Access Boundary policies |
| **Human approval** | Ask for a plan before any change. Several skills, such as graph authoring, already stop for approval. |
| **Telemetry** | On by default. To turn it off, set `DO_NOT_TRACK=1` or put `"enableTelemetry": false` in `~/.data_agent_kit/config.json`. |
| **No real personal data in demos** | Use synthetic or public datasets until governance is in place |

---

## 4. How good is it?

### Strengths

- **Free and open to any agent.** It isn't tied to Gemini, and it works with Claude Code and Codex as well.
- **Runs in your real project, with your permissions.** It's more than a chatbot: it queries, builds, runs, reads logs and fixes, and IAM and row/column security still apply.
- **Google's own best practices built in.** 41 skills covering dbt, Dataform, BigQuery tuning, Airflow, Spark, GCS security, data-loss prevention and cost attribution.
- **Wide coverage.** 15+ services from one setup, from warehouse and transforms to orchestration, Spark, operational databases and the catalog.
- **dbt *and* Dataform** are both first-class, so it fits teams that already use dbt.
- **Moving fast.** Four releases between 29 Sep and 11 Nov 2026, adding Composer and Dataform MCP servers and catalog skills.
- **Ready for ontologies.** The `schema-mapping` skill is described as "semantic schema mapping for ontology-driven data engineering".

### Limits

- **Young.** GA for under two months. Expect rough edges, and check every release note.
- **Thin per-skill documentation.** You often have to read a skill's `SKILL.md` to see what it actually does.
- **No Terraform or infrastructure-as-code story.** Resources it creates through MCP aren't tracked in IaC unless you add that yourself.
- **Ingestion gaps.** Pub/Sub streaming and Datastream CDC have no named skills or MCP servers yet.
- **Automated deployment of orchestration pipelines works only with GitHub Actions.**
- **AlloyDB supports IAM database authentication only.**
- **Write tools exist.** The agent can create and change resources, so guardrails (above) aren't optional.
- **Quality depends on the agent's model** and on how clear your prompt and context are.

### DAK versus BigQuery's built-in Data Engineering Agent

| | **Data Agent Kit** | **BigQuery Data Engineering Agent** |
|---|---|---|
| Where | Your IDE or CLI (Claude Code, Antigravity, VS Code …) | Inside the BigQuery console (also an A2A API) |
| Transform code | dbt **or** Dataform | Dataform only |
| Runs pipelines? | Yes: runs, schedules and troubleshoots | **No.** It writes code; you run or schedule it. |
| Scope | 15+ services | BigQuery pipelines |
| Best for | Engineers building end to end | Analysts and engineers working inside BigQuery |

### Verdict

For a team that needs to deliver **governed, decision-ready data on GCP quickly**, DAK is the best starting point available today. It is the fastest route from "here is the data" to a tested dbt pipeline running in BigQuery, and it costs nothing beyond what you'd pay for GCP anyway. Treat it as the **toolbelt, not the whole solution**. Add your own conventions (Medallion layers, naming, tests, what "data ready" means), infrastructure-as-code, and approval gates on top.

---

## Sources

- [Data Agent Kit is now GA (Google Cloud blog)](https://cloud.google.com/blog/topics/developers-practitioners/data-agent-kit-is-now-ga-bring-google-data-cloud-to-any-coding-agent)
- [Data Agent Kit product page](https://cloud.google.com/products/data-agent-kit)
- [Data Agent Kit docs](https://docs.cloud.google.com/data-agent-kit) · [Use MCP servers](https://docs.cloud.google.com/data-agent-kit/use-mcp-servers)
- [data-agent-kit-plugin on GitHub](https://github.com/GoogleCloudPlatform/data-agent-kit-plugin) (README, skills, CHANGELOG, mcp.json)
- [Codelab: Analytics with Data Agent Kit and Antigravity IDE](https://codelabs.developers.google.com/dak-analytics-eng-antigravity-ide)
- [Google Cloud MCP supported products](https://docs.cloud.google.com/mcp/supported-products)
- [BigQuery Data Engineering Agent](https://docs.cloud.google.com/bigquery/docs/data-engineering-agent-pipelines)
- Pricing: [BigQuery](https://cloud.google.com/bigquery/pricing) · [Composer](https://cloud.google.com/composer/pricing) · [Serverless Spark](https://cloud.google.com/dataproc-serverless/pricing) · [Dataform](https://cloud.google.com/dataform/pricing) · [Cloud Storage](https://cloud.google.com/storage/pricing)
