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
| **The approach** | Prompts, not hand-written pipelines: *Pipeline as Prompt* and *Prompt as Pipeline* |
| **Where it runs** | GCP project `eie-gcp`, region `asia-south1` (Mumbai) |
| **Status** | Source systems live (29 Nov 2026). POC 1 next, then POC 2a. POC 2b later. |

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

| | **Pipeline as Prompt** | **Prompt as Pipeline** |
|---|---|---|
| In one line | The prompt **builds** a pipeline | The prompt **is** the pipeline |
| Who prompts | A data engineer | A business user, such as HR; DAK's skills and connectors do the data engineering |
| The AI works at | Build time | Run time |
| You give | A requirement, over a few prompts | The business question, in plain words, as one prompt |
| You get | Bronze, Silver and Gold, with load SQL and dbt models in git, refreshed by one command | Only the Gold table: the coding agent reads through the DAK connectors and transforms itself; no pipeline, no infra |
| Your role | Approve the plan and design; check the tests | Approve the rules and the method; check the table |
| Refresh | Run one command (`bash pipeline/run.sh`); a scheduler can call it later | Run the prompt again |
| Repeatable | Exactly: same code, same result | To be measured: the agent may work it out differently next time |
| Example | "Consolidate the HR sources in BigQuery, incrementally and safely re-runnable" | "I'm from HR. Who didn't follow our attendance policy in October, and why? Save it as a table we can use." |
| In this project | **Now:** POC 1 (Bronze) and POC 2a (dbt Silver and Gold, run on command) | **Later:** POC 2b, one HR prompt from Bronze to `gold_hr.attendance_compliance_by_prompt` ([the prompt](07-prompt-as-pipeline.md)) |

**How the POCs use them:** POC 1 and POC 2a are Pipeline as Prompt and come first; POC 2b is Prompt as Pipeline and comes later. POC 2a and 2b produce the same Gold answer two ways, checked against the same answer key. Rule of thumb: needed every day, audited and at scale? Build the pipeline. Need the answer table now, or want to test an idea first? Let the prompt be the pipeline.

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
| **Linking a swipe to a person** | POC 2 matches swipes to employees by badge ID: in 2a, rows that don't match go to a *quarantine* table with a reason; in 2b, the agent reports them. |
| **Real-world data quality** | POC 1 profiles the sources and counts each issue; POC 2a handles them in Silver, POC 2b with DAK's skills. |
| **Rules written as prose** | POC 2: the agent reads the thresholds from the PDF and HR approves them; in 2a they are stored as data. |
| **Two time zones** | POC 2 converts swipes (IST) and HR records (UTC) to one standard, the same way every time. |
| **Changes every day** | POC 1 loads incrementally: only what's new, and re-running adds nothing. |
| **Traceability** | Every Bronze row carries its source and batch; dbt adds tests and lineage in POC 2a; POC 2b keeps a record of each run. |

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

Two POCs, run as plain-language prompts. **Now:** POC 1 and POC 2a are **Pipeline as Prompt**: a data engineer's prompts build a pipeline, and from then on one command refreshes it. **Later:** POC 2b is **Prompt as Pipeline**: an HR lead's one prompt produces the Gold table, with nothing built.

```
  SOURCES          POC 1 · Pipeline as Prompt     POC 2a · Pipeline as Prompt (now)      USE
  ─────────        ──────────────────────────     ─────────────────────────────────      ─────
  HR database ─┐                                  dbt: SILVER → GOLD
               │   BRONZE (bronze_hr)        ┌──► attendance_compliance        ──┐
  Badge files ─┼─► exact copy, incremental  ─┤    refreshed by one command       ├──► HR leads,
               │                             │    bash pipeline/run.sh           │    Decision Copilot
  Policy PDF  ─┘                             └┄┄► one HR prompt → GOLD         ┄┄┘
                                                  attendance_compliance_by_prompt
                                                  POC 2b · Prompt as Pipeline (later)
```

### POC 1: Consolidation (sources → Bronze)

**Goal:** get all three sources into BigQuery, **untouched**, so they can be queried together.

| Source | How it lands in Bronze | How it stays incremental and safe to re-run |
|---|---|---|
| HR database | BigQuery reads Cloud SQL directly (a *federated query*) | Picks up only rows whose `updated_at` is newer than what Bronze already has |
| Badge files | Every field kept as text, plus the original line | Loads only files not loaded before |
| Policy PDF | Gemini, called from SQL, extracts the full text | Loads only a version of the PDF not seen before |

**What it proves:** counts match the sources exactly; **running any load twice adds nothing**; after the sources change, only the changes arrive.

### POC 2: Transformation, Pipeline as Prompt now, Prompt as Pipeline later (Bronze → Gold)

| | **POC 2a · Pipeline as Prompt** (now) | **POC 2b · Prompt as Pipeline** (later) |
|---|---|---|
| Who prompts | A data engineer, over several prompts | An HR lead, in one prompt ([the prompt](07-prompt-as-pipeline.md)) |
| How | dbt builds **Silver** (clean, typed, matched; rejects kept with a reason), policy rules approved by HR, then **Gold**, with tests, docs and lineage | The agent reads Bronze and figures it out itself; DAK's skills handle repeated swipes, time zones and matching; HR confirms the rules |
| Runs | **On command:** `bash pipeline/run.sh` refreshes Bronze, Silver and Gold. No schedule | Each time the prompt is run |
| Leaves behind | A pipeline in `pipeline/`, reusable; a scheduler can call the same command later | Only the Gold table; the prompt and run records in `prompt-as-pipeline/` |
| Output | `gold_hr.attendance_compliance` | `gold_hr.attendance_compliance_by_prompt` |
| Starts | After POC 1 | After POC 2a is signed off: its Gold is the benchmark |

**What it proves:** POC 2a's Gold is checked against an **answer key** prepared in advance and kept out of the agent's reach, and the command is proven safe to repeat. Later, POC 2b's Gold is checked against the same key and against 2a's, and runs twice to test repeatability. The order of work is in the [Implementation Plan](08-implementation-plan.md).

### Who does what

| The engineer | The agent (Claude Code + Data Agent Kit) |
|---|---|
| States the requirement | Profiles the sources and counts the data-quality issues |
| Approves or corrects every plan and the design | Creates datasets, connections and tables |
| Approves the policy rules (with HR) | Writes and runs the load SQL and dbt models (POC 1, 2a) |
| Checks both Gold tables against the answer key | Dry-runs every query; reconciles counts; runs tests |
| Runs the pipeline on command | Writes `pipeline/run.sh` once; never changes the code when asked to run it |
| Later: watches the HR lead's run in POC 2b | Later: answers the HR lead's prompt in POC 2b, writing only Gold |
| Records time, prompts and interventions | Writes the records and summaries |

### Guardrails the agent works under

Plan before changing anything. Dry-run every query and report its cost. Bronze is an exact copy. Every load is safe to re-run. All code is saved in git. No secrets in files. Every resource is labelled. Failures are reported honestly. These live in the POC repository's `AGENTS.md`, which the agent reads automatically.

### What we'll measure

| Measure | Why it matters |
|---|---|
| Time from first prompt to Gold | How fast GCP data engineering can go with DAK |
| Prompts and interventions | How much the engineer still has to step in |
| Match with the answer key | Whether the result is correct, not just fast |
| GCP cost | The POC targets a few dollars; DAK itself is free |

---

## Where we are

| Stage | Status |
|---|---|
| Source systems: Cloud SQL `hr-ops`, bucket `eie-gcp-raw`, `dak-pipeline` identity | ✅ Done, 29 Nov 2026 |
| POC 1: Consolidation | Next |
| POC 2a: Silver and Gold as a dbt pipeline, run on command (Pipeline as Prompt) | After POC 1 |
| POC 2b: Gold from one HR prompt (Prompt as Pipeline) | Later, after POC 2a is signed off |
| Next stage: scheduling the command, change data capture, Terraform, CI/CD | Later |

---

## Read more

| # | Page | What you'll get from it |
|---|---|---|
| 1 | [Data Agent Kit](01-data-agent-kit.md) | What it is, what it costs, how to use it, how good it is |
| 2 | [GCP Data Services, Explained Simply](02-gcp-data-services.md) | What each GCP data service does and where it fits |
| 3 | [POC Plan](03-poc-plan.md) | Both POCs step by step |
| 4 | [Setup Runbook](04-setup-runbook.md) | Every command to configure GCP and load the sample data |
| 5 | [Standards](05-standards.md) | Folder layout, naming, layer rules, security, cost, ways of working |
| 6 | [POC 1 Prompts](06-poc1-prompts.md) | The prompts for sources → Bronze |
| 7 | [POC 2b · Prompt as Pipeline](07-prompt-as-pipeline.md) | Later: one HR prompt from Bronze straight to a Gold table |
| 8 | [Implementation Plan](08-implementation-plan.md) | The order of work: phases, owners, the run command, checks and deliverables |
| ▶ | [Interactive POC flow](poc-flow.html) | Click through each step, each table, and one record from source to Gold |

*Next: [Data Agent Kit](01-data-agent-kit.md)*
