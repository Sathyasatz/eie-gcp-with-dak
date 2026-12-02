---
title: The full story
nav_order: 1
---

# HR Attendance on GCP, Built by Prompt

How the EIE Pitcrew takes scattered HR data to a trusted business answer on Google Cloud, with **Google's Data Agent Kit** doing the build work and an engineer deciding and approving.

| | |
|---|---|
| **The question** | Which employees didn't meet the attendance policy last month, and why? |
| **The data** | An HR database, daily badge files and a policy PDF (all synthetic) |
| **The approach** | One prompt builds one complete pipeline, once (*Pipeline as Prompt*); the pipeline then runs day by day with no AI |
| **Where it runs** | GCP project `eie-gcp`, region `asia-south1` (Mumbai) |
| **Status** | POC 1 done (2 Dec 2026): all three sources in Bronze, counts reconciled, re-runs add nothing. POC 2 next. Prompt as Pipeline later. |

---

## 1. GCP and Data Agent Kit, in brief

### Google Cloud for data engineering

Google Cloud has a service for each stage of a data pipeline. This project uses five of them:

| Service | Role in this project | If you know AWS |
|---|---|---|
| **Cloud SQL** | The HR system's database (PostgreSQL) | RDS |
| **Cloud Storage** | The landing zone where badge files and the policy PDF arrive | S3 |
| **BigQuery** | The warehouse: one place where all the data is queried together | Redshift |
| **Vertex AI (Gemini)**, called from BigQuery | Reads the policy PDF and turns it into text | Bedrock |
| **dbt** | Turns raw data into clean, tested, business-ready tables | dbt |

The full map of GCP data services, explained simply, is on [GCP Data Services](02-gcp-data-services.md).

### Data Agent Kit (DAK)

Data Agent Kit is a **free plugin from Google** for AI coding agents such as Claude Code, Antigravity, Codex and Gemini CLI. It has been generally available since 1 October 2026. It gives the agent two things:

```
   You (the engineer)
        │  a prompt: "bring the HR database into BigQuery, safely re-runnable"
        ▼
   AI coding agent (Claude Code)
        │
        ├── DAK skills (41) ........ the know-how: Google's best practice for
        │                            BigQuery, dbt, Dataform, Spark, Airflow, …
        │
        └── DAK MCP tools (13 remote servers) ... the hands: list tables, dry-run
                                     and run queries, create resources, read logs
        ▼
   Your GCP project: real resources, real data
```

The kit costs nothing. You pay only for the GCP services the agent uses, and this project keeps those small.

**Two ways to use it:**

| | **Pipeline as Prompt** (now) | **Prompt as Pipeline** (later) |
|---|---|---|
| In one line | One prompt **builds one complete pipeline, once**; then the pipeline does the work | The prompt **is** the pipeline: it does the work every time |
| Who prompts | A data engineer, with one expert brief | A business user, such as HR, with one plain question |
| The AI works | **Once**, at build time | **Every time**, at run time |
| What gets built | A standard pipeline: sources → Bronze → Silver → Gold, tests, docs, one run command, all in git | Nothing; only the Gold table is written |
| Day by day | `./run.sh` whenever the data is needed: **no AI** (a scheduler can call it later) | Run the prompt again |
| Your role | Approve the design, the policy rules and the results at checkpoints | Confirm the rules; check the table |
| Repeatable | Exactly: same code, same result | To be measured: the agent may work it out differently |
| In this project | **POC 1** (sources → Bronze) and **POC 2** (Bronze → Silver → Gold): the two stages of one build, from [one prompt](06-pipeline-as-prompt.md) | One HR prompt from Bronze to `gold_hr.attendance_compliance_by_prompt` ([the prompt](07-prompt-as-pipeline.md)), scored against the pipeline |

**Rule of thumb:** needed every day, audited and at scale? Build the pipeline, once. Need an answer table now, or testing an idea? Let the prompt be the pipeline.

More on cost, setup and strengths and limits: [Data Agent Kit](01-data-agent-kit.md).

---

## 2. The story

**Example Corp** is a mid-sized company with **200 employees in 8 departments** across **three offices: Chennai, Bengaluru and Coimbatore**. All of it is synthetic: the people, names and emails are made up.

Since 1 January 2026 the company has run a **hybrid work policy** (*Attendance and Leave Policy*, HR-POL-007, version 3). In short: come to the office **at least three days a week**, and **don't arrive late too often**.

It's early November 2026. HR leadership asks a simple question about October:

> **"Who didn't follow the attendance policy last month, and why?"**

The company's **Decision Copilot**, an AI assistant for managers, needs to answer the same question on demand.

Simple to ask. Answering it means bringing together facts from three different systems.

---

## 3. HR operations today: three systems

```
   HR SYSTEM (HRIS)              DOOR / BADGE SYSTEM               POLICY
   ┌────────────────────┐        ┌────────────────────────┐        ┌──────────────────────┐
   │ Cloud SQL: hris    │        │ Cloud Storage: badge/  │        │ Cloud Storage:       │
   │  departments    8  │        │  one JSON file per day │        │  policy/             │
   │  employees    200  │        │  30 files in October   │        │  attendance_policy   │
   │                    │        │  5,820 swipes          │        │  _v3.pdf (2 pages)   │
   └────────────────────┘        └────────────────────────┘        └──────────────────────┘
   who works here, in which      who came in, when, at which       what the rules are,
   department and office         office (local time, IST)          written as prose
```

| System | Kind of data | What it holds | How it changes |
|---|---|---|---|
| **HR system** (Cloud SQL `hris`) | Structured tables | Employees: ID, badge, name, email, department, hire date, status. Departments: name, office. | People join, move department or leave; each change stamps `updated_at` |
| **Badge system** (Cloud Storage `badge/`) | Semi-structured JSON, one line per swipe | Badge ID, IN or OUT, time, office | A new file lands every day under `badge/dt=YYYY-MM-DD/` |
| **Policy** (Cloud Storage `policy/`) | Unstructured PDF | Office-day minimum, the late-arrival rule, who is in scope, leave rules | Rarely; a new version replaces the PDF |

In this project the three systems are **stand-ins for a client's real systems**, built in our sandbox project `eie-gcp`. How they were set up is recorded in the (private) POC repository, `records/data-setup.md`.

---

## 4. The use case

Today this question is answered by hand: someone exports all three systems into a spreadsheet and works it out, once a month. That makes it a good case for the POC. It covers all three kinds of data, and it needs every step a real pipeline has.

| What the case involves | How the POCs handle it |
|---|---|
| **Three places, three formats** | POC 1 copies the table, the JSON files and the PDF, untouched, into one BigQuery dataset. |
| **Linking a swipe to a person** | POC 2 matches swipes to employees by badge ID; rows that don't match go to a *quarantine* table with a reason. |
| **Real-world data quality** | POC 1 profiles the sources and counts each issue; POC 2 handles every one in Silver. |
| **Rules written as prose** | POC 2: the agent reads the thresholds from the PDF, HR approves them, and they are stored as data. |
| **Two time zones** | POC 2 converts swipes (IST) and HR records (UTC) to one standard, the same way every time. |
| **Changes every day** | POC 1 loads incrementally: only what's new, and re-running adds nothing. |
| **Traceability** | Every Bronze row carries its source and batch; every run is logged; dbt adds tests and lineage. |

The goal: a fast, repeatable, traceable answer that HR can trust and the Decision Copilot can use.

---

## 5. What HR needs

**One table, refreshed daily, that answers the question and shows its working:** one row per employee per month.

*Illustrative example, not a real result:*

| Employee | Department | Office days | Late arrivals | Compliant | Why |
|---|---|---|---|---|---|
| E1xxx | Sales | 9 | 6 | **No** | Below 3 office days a week; more than 4 late arrivals |
| E1yyy | Engineering | 15 | 1 | **Yes** | |

| Need | What it means |
|---|---|
| **The answer** | Compliant yes or no, with the reason, per employee per month |
| **For two audiences** | HR leads, once a month; the Decision Copilot, any time |
| **Fresh** | Only new data each time; in the POC a person runs one command, and a schedule can run it daily later |
| **Trustworthy** | Every number traces back to a source row; counts reconcile with the source |
| **Fair** | Only people the policy applies to: active, and employed for the whole month |
| **Rules as data** | Thresholds come from the policy, approved by HR, and change without rewriting code |
| **Private** | Names and emails treated as personal data; the pipeline reads with least privilege |
| **Cheap and repeatable** | Runs again tomorrow and gives the same result for the same data |

---

## 6. How we do it with Data Agent Kit

**One prompt, one complete pipeline, built once.** The engineer writes one brief, the way a senior data engineer would ([the prompt](06-pipeline-as-prompt.md)). The agent builds the whole pipeline in two stages, POC 1 and POC 2, and stops at checkpoints for approval. After that, the pipeline runs day by day with one command and no AI.

```
  ONCE: one prompt, the AI builds              DAY BY DAY: ./run.sh, no AI
  ───────────────────────────────              ────────────────────────────────────────────────
                    POC 1                          POC 2
  HR database ─┐    INGEST          BRONZE         dbt: SILVER ──► GOLD                    USE
               │    incremental,    bronze_hr      clean, typed,   dim_employee
  Badge files ─┼──► safe to     ──► exact copy ──► matched;    ──► fct_daily_attendance ──► HR leads,
               │    re-run          + audit        rejects kept    attendance_compliance    Decision Copilot
  Policy PDF  ─┘                    columns        with a reason   (rules approved by HR)
                                       tests at every layer · run log in ops_hr
```

### POC 1: Consolidation (sources → Bronze)

**Goal:** get all three sources into BigQuery, **untouched**, so they can be queried together.

| Source | How it lands in Bronze | How it stays incremental and safe to re-run |
|---|---|---|
| HR database | BigQuery reads Cloud SQL directly (a *federated query*) | Picks up only rows whose `updated_at` is newer than what Bronze already has |
| Badge files | Every field kept as text, plus the original line | Loads only files not loaded before |
| Policy PDF | Gemini, called from SQL, extracts the full text (on the free trial, where Gemini is blocked, pypdf reads the text layer instead) | Loads only a version of the PDF not seen before |

**What it proves:** counts match the sources exactly, and **running any load twice adds nothing**.

**Result (2 Dec 2026):** ✅ 8 departments, 200 employees, 5,820 badge lines from 30 files and 1 policy PDF, all matching the sources; the second run added 0 rows; 12 data-quality issues found in profiling; about 12 MB of BigQuery processing.

### POC 2: Transformation (Bronze → Silver → Gold)

**Goal:** turn Bronze into HR's answer with a standard dbt project, and finish the pipeline with one run command.

| Layer | What the pipeline does |
|---|---|
| **Silver** | Cleans, types and deduplicates; converts every time to one standard; matches swipes to employees; keeps rejects with a reason |
| **Policy rules** | Proposed from the PDF by the agent, approved by HR, stored as a seed file |
| **Gold** | `dim_employee`, `fct_daily_attendance`, `attendance_compliance`, with tests, docs, lineage and PII tags |
| **Run** | `./run.sh`: Bronze loads, then `dbt build`, then a line in the run log |

**What it proves:** Gold matches an **answer key** prepared in advance and kept out of the agent's reach. A second run changes nothing. After the sources change, only the changes arrive, and Gold updates.

### Later: Prompt as Pipeline

An HR lead's one plain-language prompt goes from Bronze to a Gold table, with nothing built ([details](07-prompt-as-pipeline.md)). It is scored against the pipeline's Gold.

### Who does what

| The engineer | The agent (Claude Code + Data Agent Kit) |
|---|---|
| Writes the one prompt | Profiles the sources and counts the data-quality issues |
| Approves the design at checkpoint 1 | Creates datasets, connections and tables |
| Approves the policy rules (with HR) | Writes and runs the load SQL and the dbt project |
| Checks Gold against the answer key | Dry-runs every query; reconciles counts; runs tests |
| Runs `./run.sh` day by day | Writes `run.sh` once; after that, isn't needed |
| Records time, prompts and interventions | Writes the records and summaries |

### Guardrails the agent works under

Plan before changing anything. Dry-run every query and report its cost. Bronze is an exact copy. Every load is safe to re-run. All code is saved in git. No secrets in files. Every resource is labelled. Failures are reported honestly. These live in the POC repository's `AGENTS.md`, which the agent reads automatically.

### What we'll measure

| Measure | Why it matters |
|---|---|
| Time from the prompt to a finished pipeline | How fast GCP data engineering can go with DAK |
| Prompts and interventions | How much the engineer still has to step in |
| Match with the answer key | Whether the result is correct, not just fast |
| GCP cost | The POC targets a few dollars; DAK itself is free |

---

## Where we are

| Stage | Status |
|---|---|
| Source systems: Cloud SQL `hr-ops`, bucket `eie-gcp-raw`, `dak-pipeline` identity | ✅ Done, 29 Nov 2026 |
| The build, POC 1: sources → Bronze | ✅ Done, 2 Dec 2026 |
| The build, POC 2: Bronze → Silver → Gold, and `./run.sh` | Next |
| Prompt as Pipeline: one HR prompt, scored against the pipeline | Later |
| Next stage: scheduling `./run.sh`, change data capture, Terraform, CI/CD | Later |

---

## Read more

| # | Page | What you'll get from it |
|---|---|---|
| 1 | [Data Agent Kit](01-data-agent-kit.md) | What it is, what it costs, how to use it, how good it is |
| 2 | [GCP Data Services, Explained Simply](02-gcp-data-services.md) | What each GCP data service does and where it fits |
| 3 | [POC Plan](03-poc-plan.md) | The pipeline the prompt builds, POC 1 and POC 2 |
| 4 | [Setup Runbook](04-setup-runbook.md) | Every command to configure GCP and load the sample data |
| 5 | [Standards](05-standards.md) | Folder layout, naming, layer rules, security, cost, ways of working |
| 6 | [Pipeline as Prompt](06-pipeline-as-prompt.md) | The one prompt, the checkpoints, and what to check |
| 7 | [Prompt as Pipeline](07-prompt-as-pipeline.md) | Later: one HR prompt from Bronze straight to a Gold table |
| 8 | [Implementation Plan](08-implementation-plan.md) | The order of work: phases, owners, checkpoints, deliverables |
| ▶ | [Interactive POC flow](poc-flow.html) | Click through each step, each table, and one record from source to Gold |

*Next: [Data Agent Kit](01-data-agent-kit.md)*
