---
title: Standards
nav_order: 6
---

# Standards

> **Applies to:** everything in `eie-gcp-poc`, and the base for later Pitcrew GCP data engineering work. When a prompt, a person or the agent is unsure how to name or place something, this page decides. Change a standard here first, then in the work.

---

## 1. Repository layout

```
eie-gcp-poc/
├── README.md               start here: what this is, where things are
├── docs/                   the published site (github.io), numbered in reading order
│   ├── index.md
│   ├── 01-data-agent-kit.md … 05-standards.md
│   └── poc-flow.html       interactive POC flow
├── sample-data/            INPUT: synthetic source files. Never edited by hand or by the agent.
│   ├── base/               loaded when the sources were set up
│   └── incremental/        loaded for the day-by-day test (POC 2, checkpoint 4)
├── infra/                  setup files that are not data (e.g. read-only DB user grants)
├── poc/
│   ├── pipeline-as-prompt/
│   │   ├── PROMPT.md       INPUT: the one build prompt (the only file we write)
│   │   └── …               OUTPUT, built by the agent: README.md, run.sh, config/,
│   │                       ingest/ (POC 1), dbt/hr_attendance/ (POC 2), docs/
│   └── prompt-as-pipeline/
│       └── PROMPT.md       INPUT: the one business prompt (later); nothing else, ever
├── records/                POC evidence, written by people: evidence log, data setup
└── tools/                  helper scripts (sample data generator)

../eie-gcp-answer-key/      OUTSIDE the project on purpose: used only to score the POC
```

| Rule | Why |
|---|---|
| Input data (`sample-data/`) is read-only | Results must be reproducible and comparable with the answer key |
| Each mode starts from one `PROMPT.md` and nothing else | Whatever exists beyond the prompt was built by the agent |
| Everything the pipeline needs is code under `poc/pipeline-as-prompt/` | One place to review, commit and re-run |
| The pipeline runs through `./run.sh`, which calls only saved code | Day by day it needs no prompt and no AI; a scheduler can call the same command later |
| Prompt as Pipeline leaves no files: `poc/prompt-as-pipeline/` only ever holds its prompt | If it needs code, it is Pipeline as Prompt |
| Pipeline documents (inventory, design, reconciliation) live with the pipeline, in its `docs/`; POC evidence goes in `records/` | Each lives next to what it describes |
| The answer key never lives inside the project | The agent must find the issues itself |
| No secrets in any file | Passwords are typed at prompts; credentials come from gcloud |

---

## 2. GCP resource naming

| Resource | Pattern | POC value |
|---|---|---|
| Project | `eie-<purpose>-<env>` (no env suffix for a sandbox) | `eie-gcp` |
| Region | one region for everything | `asia-south1` |
| Landing bucket | `<project>-raw` | `eie-gcp-raw` |
| Cloud SQL instance (source) | `<system>-ops` | `hr-ops` |
| Service account | `<role>` | `dak-pipeline` |
| BigQuery dataset | `<layer>_<domain>` | `bronze_hr`, `silver_hr`, `gold_hr`, and `ops_hr` for pipeline metadata |
| BigQuery connection | `<target>-conn` | `hr-ops-conn`, `lake-conn` |
| Database users | purpose-based | `bq_reader` (read-only) |

### Labels: on every resource that supports them

| Key | Value |
|---|---|
| `project` | `eie-poc` |
| `owner` | `pitcrew` |
| `env` | `sandbox` |
| `layer` | `bronze` / `silver` / `gold` / `ops` (datasets only) |

Teardown finds resources by `project=eie-poc`. Anything without the label is a bug.

---

## 3. Landing bucket layout

```
gs://eie-gcp-raw/
├── <source>/dt=YYYY-MM-DD/<file>     dated drops, e.g. badge/dt=2026-10-01/events.jsonl
├── <source>/<file>                   undated documents, e.g. policy/attendance_policy_v3.pdf
└── _setup/                           setup files, never read by the pipeline
```

- Files land **unchanged**: same name, same bytes.
- Dated data uses Hive-style `dt=YYYY-MM-DD` folders, so loads can pick out new days.
- A folder starting with `_` is not landing data.

---

## 4. BigQuery naming

### Tables

| Layer | Pattern | Examples |
|---|---|---|
| Bronze | `<source>__<entity>` (double underscore) | `hris__employees`, `badge__events`, `policy__documents` |
| Bronze helpers | `ext_<name>` for external or object tables | `ext_badge_files`, `ext_policy_files` |
| Silver: staging | `stg_<entity>`, **one source each, no joins** | `stg_employees`, `stg_badge_events` |
| Silver: matched | `int_<what it does>` | `int_attendance_events` |
| Silver: rejects | `quarantine_<entity>` | `quarantine_badge_events` |
| Silver: reference | dbt seed, plain name | `policy_rules` |
| Gold: dimension | `dim_<entity>` | `dim_employee` |
| Gold: fact | `fct_<event>` (grain in the description) | `fct_daily_attendance` |
| Gold: mart | business name | `attendance_compliance` |
| Ops: metadata | plain name | `load_watermarks`, `file_manifest`, `pipeline_runs` |

### Columns

| Rule | Example |
|---|---|
| `snake_case`, lower case | `employee_id` |
| Booleans start with `is_` / `has_` | `is_compliant`, `has_missing_department` |
| Moments in time (UTC) end with `_ts` or `_at` | `event_ts_utc`, `updated_at` |
| Local times and dates say so | `first_in_local`, `event_date_local` |
| Audit columns start with `_` | see below |

### Audit columns: on every Bronze row

| Column | Type | Content |
|---|---|---|
| `_source` | STRING | where it came from, e.g. `cloudsql:hris.employees` |
| `_source_file` | STRING | full `gs://` path (file sources only) |
| `_loaded_at` | TIMESTAMP | when the load ran (UTC) |
| `_batch_id` | STRING | `b-YYYYMMDD-NN`, one per load run |

Big Bronze tables are **partitioned by `DATE(_loaded_at)`**.

---

## 5. Layer rules

| | Bronze | Silver | Gold |
|---|---|---|---|
| **Purpose** | Exact copy of the source | Correct, consistent, matched data | Answers to business questions |
| **Changes values?** | **Never** | Cleans, types, deduplicates, matches | Aggregates and applies business rules |
| **Write mode** | Append only | Rebuilt by dbt | Rebuilt by dbt |
| **Types** | Source types; **files as STRING** (plus `_raw JSON` for JSON) | Proper types (DATE, TIMESTAMP, BOOL…) | Proper types |
| **Bad rows** | Kept as they are | Sent to `quarantine_*` with a reason, **never dropped** | — |
| **Business rules** | None | **None** | Only here, and thresholds come from reference data (`policy_rules`), never hard-coded |
| **Built by** | Ingest SQL in `ingest/` | dbt `models/staging`, `models/intermediate` | dbt `models/marts` |
| **Who reads it** | Engineers | Engineers, analysts | Business, Copilot, BI |

### Load rules

1. **Full load first, then incremental.** Databases use an `updated_at` watermark; files use "path not loaded yet".
2. **Idempotent:** running a load twice adds nothing the second time.
3. **Reconcile:** source counts must equal Bronze counts, written to the pipeline's `docs/reconciliation.md`.
4. **Dry-run first:** every BigQuery query is dry-run, and its bytes reported, before it runs.

---

## 6. Data and security

| Rule | How |
|---|---|
| Synthetic data only | `sample-data/` only. Never real personal data. |
| PII is known and tagged | `first_name`, `last_name`, `email`: dbt tag `pii`, BigQuery policy tag where allowed |
| Least privilege | The pipeline runs as `dak-pipeline` with only the roles it needs; the database is read through `bq_reader` (SELECT only) |
| People act as the service account | Impersonation (`auth/impersonate_service_account`), never key files |
| Connections and IAM grants are one-time setup | Created once by a person with admin rights; the pipeline identity only uses them |
| No secrets in files or git | Passwords typed at prompts; `.gitignore` blocks key files and `.env` |
| AI output is checked by a person | Extracted PDF text and the proposed policy rules are approved before use |

---

## 7. Working with the agent

One prompt, with checkpoints. Between checkpoints the agent follows the same loop:

```
1. The prompt states the goal, the inputs, the standards and what "done" means
2. Agent shows a PLAN (resources, commands, SQL) ─── you approve or correct
3. Agent executes; saves all code and documents under poc/pipeline-as-prompt/
4. Agent verifies (counts, tests, dry-run bytes) and reports at the checkpoint
5. You check it and fill one row of records/evidence-log.md
```

| Do | Don't |
|---|---|
| Ask for a plan before anything is created or changed | Let it create resources without a plan |
| Point it to this page: *"Follow docs/05-standards.md"* | Repeat naming rules in every prompt |
| Ask it to dry-run and report bytes | Accept queries that scan more than needed |
| Make it list resources before deleting | Approve a delete you haven't seen listed |
| Keep its generated code under `poc/pipeline-as-prompt/` | Accept one-off SQL run only in the console |
| Record every time you had to step in | Hide corrections. They're the most useful evidence. |

---

## 8. Cost

| Rule | Value |
|---|---|
| Budget alert | $10, alerts at 50%, 90% and 100% |
| Always-on services | Only Cloud SQL `db-f1-micro`. **Stop it between sessions**, delete it at the end. |
| Not used in the POC | Composer, Bigtable, Datastream, Dataflow |
| BigQuery | Dry-run first; select columns, not `*`, outside Bronze loads |
| Teardown | After Prompt as Pipeline; pause (stop Cloud SQL) until then. Find resources by label `project=eie-poc` |

---

## 9. Git and docs

| Rule | Example |
|---|---|
| One commit per checkpoint | `poc1 checkpoint 2: bronze built and reconciled` |
| Commit `poc/`, `records/`, `docs/`; never the answer key | |
| Docs are numbered in reading order, one topic per page | `06-…md` for the next topic |
| Each doc says who it is for in its opening lines | |
| Every doc ends with Previous/Next links | |

---

## 10. Definition of done (every checkpoint)

- [ ] The stage's "done when" checklist in the [POC Plan](03-poc-plan.md) is fully ticked
- [ ] Code and documents saved under `poc/pipeline-as-prompt/`
- [ ] Names and labels follow this page
- [ ] Counts reconciled or tests passing
- [ ] One evidence-log row filled: prompts, time, interventions, cost
- [ ] Committed to git

---

*Previous: [Setup Runbook](04-setup-runbook.md) · Next: [Pipeline as Prompt](06-pipeline-as-prompt.md)*
