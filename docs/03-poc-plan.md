---
title: POC Plan
nav_order: 4
---

# POC Plan: Consolidate and Transform with Data Agent Kit

> **Goal:** show how fast an engineer can go from scattered sources to **governed, business-ready (Gold) data on GCP**, with **Data Agent Kit doing the build work** and the engineer deciding and approving. The plan follows the standard data engineering lifecycle and keeps costs as low as possible.

| | |
|---|---|
| **POC 1: Consolidation** | Three different kinds of source → copied into **one place** (BigQuery Bronze) · *Pipeline as Prompt* |
| **POC 2a: Transformation as a pipeline (now)** | Bronze → Silver → **Gold** with dbt, tested and documented, then **run on command** with one script · *Pipeline as Prompt* |
| **POC 2b: Transformation as a prompt (later)** | Bronze → **Gold** from one HR prompt; no Silver, no code, no infrastructure · *Prompt as Pipeline* |
| **Order of work** | [Implementation Plan](08-implementation-plan.md) |
| **Tooling** | A coding agent (Claude Code or Antigravity) with the **Data Agent Kit** plugin. Every step is a prompt; no hand-written code. |
| **Data** | **Synthetic only.** No real personal data. |
| **Budget** | **Under $5** in GCP usage if you tear down on the same day |

---

## 1. The scenario

**Domain: HR / workforce attendance.** It's easy to explain, it touches all three sources, and the Gold output is a real business question.

> **Business question:** *"Which employees are not meeting the company's attendance policy this month, and by how much?"*

| Source | Kind of data | Where it lives | What's in it |
|---|---|---|---|
| **HR database** | Structured (tables) | **Cloud SQL** (PostgreSQL) | `employees`, `departments` |
| **Badge system exports** | Semi-structured (JSON) | **Cloud Storage**: one file per day | Badge swipe events: in, out, time, office |
| **Policy document** | Unstructured (PDF) | **Cloud Storage** | Attendance and leave policy: minimum office days, late-arrival rules |

**Gold output:** `gold.attendance_compliance`, one row per employee per month with office days, late arrivals, the policy's thresholds, and **compliant yes or no**.

> Swap the domain if you need to (retail: customers, clickstream and a refund policy). The steps stay the same.

---

## 2. Why these services (cost-first)

| Need | Choice | Why | Approximate cost |
|---|---|---|---|
| Relational source | **Cloud SQL for PostgreSQL**, smallest shared-core instance | A real operational database, like a client's | **About $0.30 a day**; stop it when you're not working |
| File source | **Cloud Storage** (Standard, single region) | The landing zone used in almost every real project | Cents |
| Warehouse (Bronze, Silver, Gold) | **BigQuery** | Free tier: 1 TiB of queries and 10 GiB of storage a month | **$0** at this size |
| PDF extraction | **BigQuery AI with Gemini** over an object table | Stays in SQL, no extra service | Cents for a few pages |
| Transform | **dbt Core**, run by the agent | Free, works on every warehouse | $0 |
| Orchestration | **None for the POC:** run on command with `pipeline/run.sh` | Composer is always on and costs hundreds a month; a scheduler can call the same script later | $0 |

**Left out on purpose:** Bigtable (bills per node-hour), Composer (always on), Datastream (continuous CDC). They're named under "Next stage" at the end.

---

## 3. Architecture

```
                 ┌──────────────────────── GCP sandbox project (asia-south1) ────────────────────────┐
                 │                                                                                    │
 SOURCES         │   INGEST (POC 1)                  BRONZE            SILVER / GOLD (POC 2a)          │
                 │                                                                                    │
 Cloud SQL  ─────┼─► federated query (EXTERNAL_QUERY) ─► bronze_hr.        dbt (run by the agent)        │
 employees,      │   full load, then incremental        hris__employees    silver_hr.stg_employees     │
 departments     │   by updated_at                      hris__departments  silver_hr.stg_departments   │
                 │                                                         silver_hr.stg_badge_events  │
 GCS badge/ ─────┼─► BigQuery load job (new files only) ─► bronze_hr.       silver_hr.policy_rules      │
 *.jsonl         │                                       badge__events         (human-approved seed)   │
                 │                                                                │                    │
 GCS policy/ ────┼─► object table + AI.GENERATE ─────────► bronze_hr.              ▼                    │
 *.pdf           │   (text extraction)                    policy__documents  gold_hr.dim_employee      │
                 │                                                         gold_hr.fct_daily_attendance│
                 │                                                         gold_hr.attendance_compliance│
                 │                                                                                    │
                 │   Data Agent Kit: skills + MCP tools + gcloud/bq, running as a service account      │
                 └────────────────────────────────────────────────────────────────────────────────────┘
```

Silver also has `int_attendance_events` (badge events matched to employees) and `quarantine_badge_events` (unknown badges, kept rather than dropped). The fact table holds no policy rules: only `attendance_compliance` applies them, so a policy change never rebuilds the facts. **Interactive version of this flow:** [poc-flow.html](poc-flow.html).

**POC 2b (later) skips Silver:** an HR lead's one prompt reads `bronze_hr` through the BigQuery connector and writes `gold_hr.attendance_compliance_by_prompt` directly, with no dbt and nothing else created. It is then compared with POC 2a's `gold_hr.attendance_compliance`.

---

## 4. The standard lifecycle and where each step happens

| # | Standard phase | Where | Who |
|---|---|---|---|
| 0 | Environment setup | Step 0 | Agent with `gcloud`; you approve |
| 1 | Requirements | Step 1.1 | **You** |
| 2 | Source discovery and profiling | Step 1.3 | Agent |
| 3 | Design (layers, naming, contracts) | Step 1.4 | **You decide**; the agent drafts |
| 5 | Ingestion → Bronze (full, then incremental) | Steps 1.5–1.7 | Agent |
| 8 | Reconciliation and idempotency | Step 1.8 | Agent; you verify |
| 6 | Silver (clean, conform, match) | Step 2a.2 | Agent with dbt |
| 7 | Gold (dimensional model) | Step 2a.3 | Agent with dbt |
| 8 | Quality tests | Step 2a.4 | Agent with dbt |
| 10 | Docs, lineage, PII tagging | Step 2a.5 | Agent |
| 9 | Run on command (one script, no schedule) | Step 2a.6 | Agent writes it; you prove it |
| 6–7 | Bronze straight to Gold, from one business prompt | Step 2b.1 (*later*) | **HR lead** prompts; DAK skills and connectors do the work |
| 9 | Schedule, CI/CD | *Next stage* | — |

---

## Step 0: Sandbox setup (once, about 30 minutes)

**Do by hand (needs your account):**
1. Create a **new GCP project**, e.g. `eie-gcp`, and link billing.
2. Create a **budget of $10 with alerts** at 50%, 90% and 100%.
3. Install the gcloud CLI, then run `gcloud auth login` and `gcloud auth application-default login`.
4. Install Data Agent Kit in Claude Code:
   ```bash
   claude plugin marketplace add https://github.com/GoogleCloudPlatform/data-agent-kit-plugin
   claude plugin install dak@dak-marketplace
   ```
5. In Claude Code, run `/dak:dak-setup`. Choose project `eie-gcp`, region `asia-south1`, and the services **BigQuery, Cloud SQL, Cloud Storage, Knowledge Catalog**. Then restart Claude Code.

**Prompt the agent:**
```text
Set up this sandbox project for a data engineering POC in asia-south1:
- enable the APIs for BigQuery, BigQuery Connection, Cloud SQL Admin, Cloud Storage,
  Vertex AI and Dataplex
- create a service account "dak-pipeline" with only the roles needed for: reading
  Cloud SQL through a BigQuery connection, reading/writing GCS bucket objects, and
  creating/querying BigQuery datasets and jobs; give me the mcp.toolUser role
- label every resource you create with project=eie-poc, owner=pitcrew, env=sandbox
Show me the plan and the exact commands before running anything.
```
**Done when:** APIs enabled, service account created, labels applied.

---

## POC 1: Consolidation (target 2–3 hours)

> The refined, ready-to-paste prompts for POC 1, with an environment check, split steps and nudges for when the agent gets stuck, are in [POC 1 Prompts](06-poc1-prompts.md).

### 1.1 Requirements: a short note, written by you
Write down: the business question, the consumers (HR leads, the Decision Copilot), freshness (daily), and that the data is **synthetic only**.

### 1.2 Create the sample sources (simulating the client)
> This step stands in for the client's systems. It is **not** part of the pipeline.

The sample data is already prepared in `eie-gcp-poc/sample-data/`: a Cloud SQL schema and rows, 30 days of badge JSON files for October 2026, and the policy PDF. See its README (`sample-data/README.md` in the POC repository). The data is synthetic and generated with a fixed seed. An **answer key** with the expected counts and the expected Gold result is kept outside the project folder (`../eie-gcp-answer-key/`), so the agent can't see it until you score the POC. The commands behind every setup step are in the [Setup Runbook](04-setup-runbook.md), and the naming and layer rules are in [Standards](05-standards.md).

```text
Create the sample sources for an HR attendance POC from the prepared files in
sample-data/base. Keep everything small and cheap.

1. Cloud SQL: smallest shared-core PostgreSQL 16 instance "hr-ops" (Enterprise edition,
   10 GB HDD, public IP, no HA, no backups needed). Create database "hris", run
   cloudsql/schema.sql, then load departments.csv and employees.csv by CSV import
   from GCS (departments first).
2. GCS bucket "<project>-raw" in asia-south1: upload gcs/badge/ and gcs/policy/
   keeping the same paths.

Use the files exactly as they are: do not change, clean or regenerate any data.
Do not open anything in the answer-key folder.
Plan first, then wait for my approval.
```
**Done when:** the instance is running, the tables hold 8 departments and 200 employees, there are 30 JSONL files under `badge/`, and the PDF is under `policy/`.

### 1.3 Discovery and profiling
```text
Profile all three sources without copying any data yet. For each table/file give:
row count, columns and types, primary key candidates, null %, duplicate %, value
ranges, date formats, and likely PII columns. Check how the badge events join to
employees. Save the result as docs/source_inventory.md.
```
**Done when:** `source_inventory.md` exists, with PII flagged (names and emails).

### 1.4 Design: you decide, the agent drafts
Agree on these standards before any copying:

| Standard | Decision |
|---|---|
| Layers | BigQuery datasets `bronze_hr`, `silver_hr`, `gold_hr` |
| Bronze table names | `<source>__<entity>`, e.g. `hris__employees`, `badge__events` |
| Bronze rules | **Immutable and unchanged**: no cleaning in Bronze |
| Audit columns on every Bronze row | `_source`, `_source_file` (files only), `_loaded_at`, `_batch_id` |
| Loads | **Full load once, then incremental** (Cloud SQL by `updated_at`; GCS by new file paths) |
| Idempotency | Re-running a load must never create duplicates |

```text
Draft docs/design.md for the consolidation: datasets, table naming, audit columns,
load method per source (full + incremental), idempotency approach, and a data
contract per source (expected columns, types, keys, freshness). Use the standards
I listed. Don't create anything yet.
```

### 1.5 Ingest Cloud SQL → Bronze
```text
Create datasets bronze_hr, silver_hr, gold_hr in asia-south1. Create a BigQuery
connection to the Cloud SQL instance using the read-only database user bq_reader.
Load hris.employees and hris.departments into
bronze_hr.hris__employees and bronze_hr.hris__departments using EXTERNAL_QUERY, with
the audit columns. Make it a full load now, and write the incremental version
(watermark on updated_at, no duplicates on re-run) as a saved script.
Dry-run each query first and tell me the bytes processed.
```

### 1.6 Ingest badge files → Bronze
```text
Load all gs://<project>-raw/badge/dt=*/events.jsonl files into bronze_hr.badge__events,
keeping every field as delivered plus _source_file, _loaded_at, _batch_id. Track which
files are already loaded so a re-run only loads new files. Do not clean or dedupe.
```

### 1.7 Ingest the policy PDF → Bronze
```text
Create an object table over gs://<project>-raw/policy/ and use BigQuery AI with a Gemini
model to extract the full text of each PDF into bronze_hr.policy__documents
(uri, file_name, updated, extracted_text, _loaded_at, model_name). Show me the
extracted text so I can check it against the PDF.
```
> If Gemini extraction over the object table fails, fall back to Document AI (`ML.PROCESS_DOCUMENT`) and record it in the evidence log.

### 1.8 Reconcile and prove idempotency
```text
Reconcile: compare row counts source vs bronze for every table and file. Then re-run
every load and prove no duplicates were created. Then insert 3 new employees in Cloud SQL
and add one new day of badge files, run the incremental loads, and show only the new
rows arrived. Write docs/reconciliation.md with the results.
```

### POC 1 is done when

- [ ] All three sources are queryable in `bronze_hr`
- [ ] Row counts match the sources exactly
- [ ] Re-running causes no duplicates, and incremental loads bring in only new rows
- [ ] The policy text has been extracted and checked by you
- [ ] `source_inventory.md`, `design.md` and `reconciliation.md` exist

---

## POC 2: Transformation, done both ways

POC 2 turns Bronze into HR's answer in both modes, one after the other, so the two can be compared on the same job:
- **POC 2a (Pipeline as Prompt), now.** A data engineer's prompts build a dbt pipeline for Silver and Gold, kept in `pipeline/dbt/hr_attendance/`. Then one command, `bash pipeline/run.sh`, refreshes Bronze, Silver and Gold whenever it's run. There is no schedule; a scheduler can call the same command later.
- **POC 2b (Prompt as Pipeline), later,** once 2a is signed off. An HR lead's one prompt goes from Bronze straight to a Gold table. There is no Silver, no code and no infrastructure; its prompt and run records are ready in `prompt-as-pipeline/`.

The order of work, with who does what, is in the [Implementation Plan](08-implementation-plan.md).

## POC 2a: Silver and Gold as a pipeline, run on command (Pipeline as Prompt, target 3–4 hours)

### 2a.1 Set up the dbt project
```text
Create a dbt project "hr_attendance" in pipeline/dbt/ for BigQuery (OAuth that
impersonates the dak-pipeline service account, no key file; location asia-south1). Folders: models/staging (→ silver_hr), models/marts (→ gold_hr), seeds,
tests. Declare bronze_hr tables in sources.yml with freshness checks on _loaded_at.
Follow the dbt-bigquery skill's conventions.
```

### 2a.2 Silver: clean, conform, match
```text
Build silver models:
- stg_departments, stg_employees: trim/case-normalise (lowercase email), standard types,
  latest record per employee_id, flag rows with NULL department_id.
- stg_badge_events: parse both timestamp formats to UTC TIMESTAMP, dedupe on event_id.
  One source only, no joins.
- int_attendance_events: join stg_badge_events to stg_employees on badge_id; add local
  date and time.
- quarantine_badge_events: events whose badge_id matches no employee, kept with a
  reason instead of dropped.
Keep all business logic out of silver. Show the plan, then build.
```

**Policy rules: the AI-plus-human pattern**
```text
From bronze_hr.policy__documents, extract the measurable attendance rules into a table
(rule_id, rule_name, metric, operator, threshold, unit, effective_from, source_text).
Write them to seeds/policy_rules.csv and show me the file. I will review and approve it
before it is used.
```
> **Why a reviewed seed file:** the AI *proposes* the rules, a person *approves* them, and dbt *applies* them the same way every time. Gold never depends on a model's answer at run time. This is the governance story for the architects.

### 2a.3 Gold: the business answer
```text
Build gold models:
- dim_employee (employee + department, current state)
- fct_daily_attendance (employee_id, date, office, first_in_local, last_out_local,
  is_office_day); no policy rules in the fact table
- attendance_compliance (employee_id, month, office_days, avg_office_days_per_week,
  late_arrivals, min_days_rule, max_late_rule, is_compliant, gap_reason), applying
  every rule from policy_rules, including the late-arrival cutoff
Read every threshold from the policy_rules seed; no hard-coded numbers.
```

### 2a.4 Tests: quality at every layer
```text
Add tests: unique + not_null keys on every model, relationships (events → employees,
employees → departments), accepted_values on event_type, source freshness, a test that
quarantine row count equals the number of unknown badge_ids we injected, and a custom
test that compliance is recalculated correctly for 3 hand-picked employees.
Run dbt build and show me the results. Fix anything that fails and explain the fix.
```

### 2a.5 Docs, lineage and PII
```text
Generate dbt docs with descriptions for every model and column. Tag PII columns
(first_name, last_name, email) in dbt, and apply a BigQuery policy tag so only an
"hr_pii_readers" group can read them in silver and gold. Show me the lineage from each
bronze source to gold_hr.attendance_compliance.
```

### 2a.6 Run on command
```text
Make the whole pipeline runnable on command, with no prompt and no schedule. Write
pipeline/run.sh (bash, stop at the first error) that, as the dak-pipeline service account,
runs the Bronze loads in pipeline/ingest/ (departments, employees, badge events, policy
documents), then dbt source freshness, then dbt build. Print the rows each Bronze table
gained, the dbt result and the compliant / non-compliant counts, and append them as one
line to records/pipeline-runs.md. Use only code already in pipeline/. Show me the script
before running it.
```
Then prove it: run it twice (the second run adds nothing and Gold is unchanged), drop the Silver and Gold tables, and run it again (Gold comes back row for row the same). Details: [Implementation Plan, phase 3](08-implementation-plan.md#6-phase-3-run-on-command).

> **Why a command and not a schedule:** the AI's work ends when the pipeline is built. From here on, a person or later a scheduler runs saved code, and the result is the same every time.

### 2a.7 Answer the business question
```text
Using only gold_hr, answer: which employees were not compliant last month, by department,
and why? Give a short summary a HR lead could read.
```

### POC 2a is done when

- [ ] `dbt build` passes with no failures
- [ ] `bash pipeline/run.sh` refreshes Bronze, Silver and Gold in one go; a second run changes nothing; a rebuild gives the same Gold
- [ ] `gold_hr.attendance_compliance` uses data from **all three sources** (Cloud SQL, files, PDF rules)
- [ ] Every injected data-quality issue is handled: deduped, normalised or quarantined, with nothing silently lost
- [ ] Policy thresholds come from the human-approved seed, not hard-coded
- [ ] Docs, lineage and PII tags are in place
- [ ] The business question is answered from Gold

## POC 2b, later: Gold from one business prompt (Prompt as Pipeline, target under 1 hour)

> **Later:** starts after POC 2a is signed off, because 2b is scored against 2a's Gold table. The entry checklist is in the [Implementation Plan](08-implementation-plan.md#9-later-poc-2b-prompt-as-pipeline).

An HR lead, not a data engineer, asks for the answer in plain words. The agent figures out the steps and runs them with **no Silver, no pipeline and no infrastructure**: DAK's skills supply the data engineering know-how, and the BigQuery connector reads Bronze and writes only the Gold table. Full instructions and checks: [POC 2b · Prompt as Pipeline](07-prompt-as-pipeline.md).

### 2b.1 The HR prompt
The HR lead pastes `prompt-as-pipeline/prompts/attendance-compliance.md` into a fresh session, confirms the policy rules the agent shows, and lets it write `gold_hr.attendance_compliance_by_prompt`. The agent saves a run record in `prompt-as-pipeline/runs/`.

### 2b.2 Run it again
Same prompt, fresh session. Compare the two tables: any difference is evidence about repeatability.

### POC 2b is done when

- [ ] HR confirmed the policy rules before anything was written
- [ ] `gold_hr.attendance_compliance_by_prompt` is the only new object: no Silver, nothing in `pipeline/`
- [ ] The skills handled every injected data-quality issue without being told, or the misses are recorded
- [ ] The table is compared with the answer key and with POC 2a's `gold_hr.attendance_compliance`
- [ ] A second run is compared with the first
- [ ] Time and interventions are in the run records and the evidence log

---

## 5. Teardown (after POC 2b)

Until POC 2b has run, **pause instead**: stop Cloud SQL with `gcloud sql instances patch hr-ops --activation-policy=NEVER`. BigQuery and Cloud Storage at this size cost cents a month, and 2b needs Bronze and 2a's Gold. When everything is done:

```text
Tear down the POC: delete the Cloud SQL instance, the BigQuery connection, the datasets
bronze_hr/silver_hr/gold_hr, and the GCS bucket. List everything with label
project=eie-poc first and confirm nothing is left after deletion.
```
> Keep the **dbt project, the docs and the evidence log** in git. Those are the deliverables.

---

## 6. Evidence log: the proof for the architects

Fill in one row per step. **This log is the result of the POC.**

| Step | Prompt(s) used | Time taken | What the agent did | Times you stepped in (and why) | Rework needed | GCP cost |
|---|---|---|---|---|---|---|
| 0 Setup | | | | | | |
| 1.2 Sample sources | | | | | | |
| 1.3 Profiling | | | | | | |
| 1.5 Cloud SQL → Bronze | | | | | | |
| 1.6 Files → Bronze | | | | | | |
| 1.7 PDF → Bronze | | | | | | |
| 1.8 Reconcile | | | | | | |
| 2a.1–2a.3 dbt Silver and Gold | | | | | | |
| 2a.4 Tests | | | | | | |
| 2a.5 Docs and PII | | | | | | |
| 2a.6 Run on command | | | | | | |
| 2a.7 Answer | | | | | | |
| 2b.1 HR prompt, Bronze → Gold (later) | | | | | | |
| 2b.2 Second run, repeatability (later) | | | | | | |
| **Total** | | | | | | |

**Compare it with the traditional estimate.** For the same scope done by hand, a typical engineer estimate is about 3–5 days. The POC target is **under one day**.

---

## 7. What this POC proves, and what it doesn't

| Proven | Not covered yet (next stage) |
|---|---|
| Data Agent Kit can consolidate structured, semi-structured and unstructured sources into one governed place | **Continuous CDC** (Datastream) instead of watermark loads |
| Medallion layers with standard practice: immutable Bronze, audit columns, idempotent and incremental loads | **Infrastructure as code** (Terraform) and dev/test/prod separation |
| dbt Silver and Gold with tests, docs, lineage and PII controls, refreshed end to end by one command (POC 2a) | **CI/CD** (PR → tests → deploy) and **scheduling** the same command (Cloud Scheduler with Cloud Run, or Composer) |
| An AI-extracted policy, approved by a person, drives deterministic Gold logic | Monitoring and alerting in production |
| Engineers decide and approve; the agent builds |
| *Later:* a business user gets a Gold table from one prompt, with no pipeline, and how close it comes to the dbt result (POC 2b) | Business users running prompts on production data, with access controls | Scale and performance on real volumes |

---

*Previous: [GCP Data Services, Explained Simply](02-gcp-data-services.md) · Next: [Setup Runbook](04-setup-runbook.md) · [Interactive flow](poc-flow.html)*
