---
title: POC Plan
nav_order: 4
---

# POC Plan: One Prompt, One Complete Pipeline

> **Goal:** show how fast an engineer can go from scattered sources to **governed, business-ready (Gold) data on GCP**. **One prompt** has Data Agent Kit build **one complete, standard pipeline, once**, with the engineer deciding and approving. After that the pipeline runs **day by day with no AI**. The plan follows the standard data engineering lifecycle and keeps costs as low as possible.

| | |
|---|---|
| **Pipeline as Prompt** (now) | One prompt ([`poc/pipeline-as-prompt/PROMPT.md`](06-pipeline-as-prompt.md)) builds the whole pipeline in two stages: **POC 1** sources → Bronze, then **POC 2** Bronze → Silver → Gold. It leaves tests, docs and one command, `./run.sh` |
| **Prompt as Pipeline** (later) | One HR prompt goes from Bronze → Gold with nothing built. It is scored against the pipeline's Gold ([page](07-prompt-as-pipeline.md)) |
| **Tooling** | A coding agent (Claude Code or Antigravity) with the **Data Agent Kit** plugin. No hand-written code. |
| **Data** | **Synthetic only.** No real personal data. |
| **Budget** | **Under $5** in GCP usage |
| **Order of work** | [Implementation Plan](08-implementation-plan.md) |

---

## 1. The scenario

**Domain: HR / workforce attendance.** It's easy to explain, it touches all three sources, and the Gold output is a real business question.

> **Business question:** *"Which employees are not meeting the company's attendance policy this month, and by how much?"*

| Source | Kind of data | Where it lives | What's in it |
|---|---|---|---|
| **HR database** | Structured (tables) | **Cloud SQL** (PostgreSQL) | `employees`, `departments` |
| **Badge system exports** | Semi-structured (JSON) | **Cloud Storage**: one file per day | Badge swipe events: in, out, time, office |
| **Policy document** | Unstructured (PDF) | **Cloud Storage** | Attendance and leave policy: minimum office days, late-arrival rules |

**Gold output:** `gold_hr.attendance_compliance`, one row per employee per month with office days, late arrivals, the policy's thresholds, and **compliant yes or no**.

The sample data is in `eie-gcp-poc/sample-data/`: a Cloud SQL schema and rows, 30 days of badge JSON files for October 2026, the policy PDF, and a small set of changes for the day-by-day test. See its README (`sample-data/README.md` in the POC repository). An **answer key** with the expected counts and the expected Gold result is kept outside the project folder (`../eie-gcp-answer-key/`), so the agent can't see it until you score the POC.

---

## 2. Why these services (cost-first)

| Need | Choice | Why | Approximate cost |
|---|---|---|---|
| Relational source | **Cloud SQL for PostgreSQL**, smallest shared-core instance | A real operational database, like a client's | **About $0.30 a day**; stop it when you're not working |
| File source | **Cloud Storage** (Standard, single region) | The landing zone used in almost every real project | Cents |
| Warehouse (Bronze, Silver, Gold) | **BigQuery** | Free tier: 1 TiB of queries and 10 GiB of storage a month | **$0** at this size |
| PDF extraction | **BigQuery AI with Gemini** over an object table; **pypdf** on the runner while the billing account is a free trial | Stays in SQL, no extra service. Gemini is blocked on the free trial, so POC 1 read the PDF's text layer locally, behind a switch | Cents for a few pages; $0 with pypdf |
| Transform | **dbt Core** | Free, the industry standard, works on every warehouse | $0 |
| Orchestration | **One command, `./run.sh`; no scheduler yet** | Composer is always on and costs hundreds a month; a scheduler can call the same command later | $0 |

**Left out on purpose:** Bigtable (bills per node-hour), Composer (always on), Datastream (continuous CDC). They're named under "Next stage" at the end.

---

## 3. Architecture: the pipeline the prompt builds

```
                 ┌──────────────────────── GCP sandbox project (asia-south1) ────────────────────────┐
                 │                                                                                    │
 SOURCES         │   INGEST (POC 1)                  BRONZE            SILVER / GOLD (POC 2)          │
                 │                                                                                    │
 Cloud SQL  ─────┼─► federated query (EXTERNAL_QUERY) ─► bronze_hr.        dbt project hr_attendance   │
 employees,      │   incremental by updated_at          hris__employees    silver_hr.stg_employees     │
 departments     │                                      hris__departments  silver_hr.stg_departments   │
                 │                                                         silver_hr.stg_badge_events  │
 GCS badge/ ─────┼─► BigQuery load job (new files only) ─► bronze_hr.       silver_hr.policy_rules      │
 *.jsonl         │                                       badge__events         (human-approved seed)   │
                 │                                                                │                    │
 GCS policy/ ────┼─► object table + AI.GENERATE ─────────► bronze_hr.              ▼                    │
 *.pdf           │   (or pypdf; new versions only)        policy__documents  gold_hr.dim_employee      │
                 │                                                         gold_hr.fct_daily_attendance│
                 │   ops_hr: watermarks, file manifest,                    gold_hr.attendance_compliance│
                 │           pipeline_runs (run log)                                                  │
                 │                                                                                    │
                 │   ./run.sh  →  ingest  →  dbt source freshness  →  dbt build (models + tests)       │
                 └────────────────────────────────────────────────────────────────────────────────────┘
```

Silver also has `int_attendance_events` (badge events matched to employees) and `quarantine_badge_events` (unknown badges, kept rather than dropped). The fact table holds no policy rules: only `attendance_compliance` applies them, so a policy change never rebuilds the facts.

**What the agent leaves in `poc/pipeline-as-prompt/`:**

```
PROMPT.md   the prompt (the only thing we wrote)
README.md   what it does, how to run it day by day, how to recover from a failure
run.sh      the one command: ./run.sh [--full-refresh]
config/     pipeline.env: project, region, datasets (no secrets)
ingest/     00_setup.sh (once), one re-runnable load SQL per source
dbt/        hr_attendance: staging, intermediate, marts, seeds, tests, docs
docs/       source_inventory.md, design.md, reconciliation.md, summary.md
```

---

## 4. The standard lifecycle, and who does each part

| # | Standard phase | Stage | Who |
|---|---|---|---|
| 0 | Environment setup | Step 0 | You, once |
| 1 | Requirements | The prompt | **You** wrote it |
| 2 | Source discovery and profiling | POC 1 | Agent |
| 3 | Design (layers, naming, contracts) | POC 1, checkpoint 1 | Agent drafts; **you approve** |
| 4 | Ingestion → Bronze, incremental, idempotent | POC 1 | Agent |
| 5 | Reconciliation | POC 1, checkpoint 2 | Agent; **you verify** |
| 6 | Business rules from the policy | POC 2, checkpoint 3 | Agent proposes; **you and HR approve** |
| 7 | Silver (clean, conform, match) | POC 2 | Agent, with dbt |
| 8 | Gold (dimensional model) | POC 2 | Agent, with dbt |
| 9 | Quality tests, docs, lineage, PII | POC 2 | Agent, with dbt |
| 10 | Run command and day-by-day test | POC 2, checkpoint 4 | Agent builds; **you verify** |
| 11 | Operate | After the build | `./run.sh`, by a person; a scheduler later |

---

## Step 0: Sandbox setup (once)

Done on 29 Nov 2026: project `eie-gcp`, APIs, the `dak-pipeline` service account, Cloud SQL `hr-ops` with the sample data, and bucket `eie-gcp-raw`. Done on 2 Dec 2026, during POC 1: the two BigQuery connections and their grants, created once by you (they need admin rights `dak-pipeline` doesn't have). The commands are in the [Setup Runbook](04-setup-runbook.md). Before POC 2, also install dbt: `pip install dbt-bigquery`.

---

## The build: one prompt, two stages

Open Claude Code in `eie-gcp-poc/` and paste [`poc/pipeline-as-prompt/PROMPT.md`](06-pipeline-as-prompt.md). The agent works through two stages and stops at four checkpoints. What to check at each is on the [Pipeline as Prompt](06-pipeline-as-prompt.md) page.

### POC 1: Consolidation, sources → Bronze (target 2–3 hours) · ✅ done 2 Dec 2026

The agent checks the environment, profiles the sources, designs Bronze (**checkpoint 1**), then builds and runs the loads and reconciles them (**checkpoint 2**).

**POC 1 is done when:**
- [x] All three sources are queryable in `bronze_hr`, unchanged, with audit columns
- [x] Row counts match the sources exactly: 8 departments, 200 employees, 5,820 badge lines from 30 files, 1 policy PDF
- [x] Re-running every load adds zero rows
- [x] The policy text has been extracted and checked by you (with pypdf: Gemini is blocked on the free trial)
- [x] `docs/source_inventory.md`, `docs/design.md` and `docs/reconciliation.md` exist, and all load code is in `ingest/`

**Result:** 12 data-quality issues found in profiling; every reconciliation check matched; the final second run added 0 rows; about 12 MB of BigQuery processing, inside the free tier. The build is kept on the branch `poc1-reference`; `run_ingest.sh` runs the four loads and logs each step to `ops_hr.pipeline_runs`. Details: [Pipeline as Prompt](06-pipeline-as-prompt.md#poc-1-result-2-dec-2026).

### POC 2: Transformation, Bronze → Silver → Gold (target 3–4 hours)

The agent proposes the policy rules (**checkpoint 3**), builds the dbt project, then writes `run.sh` and proves the pipeline works day by day (**checkpoint 4**). Finally, it answers the question from Gold.

> **Why the rules are a reviewed seed file:** the AI *proposes* the rules, a person *approves* them, and dbt *applies* them the same way every time. Gold never depends on a model's answer at run time. This is the governance story for the architects.

**POC 2 is done when:**
- [ ] `dbt build` passes with no failures
- [ ] `gold_hr.attendance_compliance` uses data from **all three sources**, and every threshold comes from the approved seed
- [ ] Every data-quality issue found in profiling is handled in Silver or quarantined; nothing is silently lost
- [ ] Docs, lineage and PII tags are in place
- [ ] `./run.sh` takes the sources to Gold in one command; a second run changes nothing; the day-by-day test brings in exactly the changes; `--full-refresh` gives the same Gold
- [ ] Gold matches the answer key (you score it, outside the agent's session)
- [ ] Someone new can run the pipeline from `README.md`

---

## Later: Prompt as Pipeline

Once the build is signed off, an HR lead runs [`poc/prompt-as-pipeline/PROMPT.md`](07-prompt-as-pipeline.md): one plain-language prompt from Bronze to `gold_hr.attendance_compliance_by_prompt`, with no Silver, no code and no infrastructure. It runs twice, and both runs are compared with the pipeline's Gold and the answer key.

---

## 5. Pause, then teardown

Until Prompt as Pipeline has run, **pause instead of tearing down**: `gcloud sql instances patch hr-ops --activation-policy=NEVER`. BigQuery and Cloud Storage cost cents a month at this size. When everything is done:

```text
Tear down the POC: delete the Cloud SQL instance, the BigQuery connections, the datasets
bronze_hr, silver_hr, gold_hr and ops_hr, and the GCS bucket. List everything with label
project=eie-poc first and confirm nothing is left after deletion.
```
> Keep `poc/` and `records/` in git. The pipeline can be rebuilt from them at any time; they are the deliverables.

---

## 6. Evidence log: the proof for the architects

Fill in one row per checkpoint in `records/evidence-log.md` in the POC repository. **This log is the result of the POC.**

| Step | Time taken | What the agent did | Times you stepped in (and why) | Rework needed | GCP cost |
|---|---|---|---|---|---|
| POC 1 · checkpoint 1: profile and design | | | | | |
| POC 1 · checkpoint 2: Bronze built and reconciled | | | | | |
| POC 2 · checkpoint 3: policy rules | | | | | |
| POC 2 · checkpoint 4: dbt, `run.sh`, day-by-day test | | | | | |
| Later · Prompt as Pipeline, runs 1 and 2 | | | | | |
| **Total** | | | | | |

**Compare it with the traditional estimate.** For the same scope done by hand, a typical engineer estimate is about 3–5 days. The POC target is **under one day**, from one prompt.

---

## 7. What this POC proves, and what it doesn't

| Proven | Not covered yet (next stage) |
|---|---|
| One prompt produces a complete, standard pipeline: structured, semi-structured and unstructured sources consolidated and transformed to Gold | **Continuous CDC** (Datastream) instead of watermark loads |
| Medallion layers to standard practice: immutable Bronze, audit columns, idempotent and incremental loads, a run log | **Infrastructure as code** (Terraform) and dev/test/prod separation |
| dbt Silver and Gold with tests, docs, lineage and PII controls | **CI/CD** (PR → tests → deploy) |
| After the build, the pipeline runs day by day with one command and no AI | **Scheduling** the same command (Cloud Scheduler with Cloud Run, or Composer) |
| An AI-extracted policy, approved by a person, drives deterministic Gold logic | Monitoring and alerting in production |
| Engineers decide and approve at checkpoints; the agent builds | *Later:* a business user's one prompt, compared with the pipeline (Prompt as Pipeline) |

---

*Previous: [GCP Data Services, Explained Simply](02-gcp-data-services.md) · Next: [Setup Runbook](04-setup-runbook.md)*
