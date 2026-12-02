---
title: Run the POC
nav_order: 10
---

# Run the POC: two prompts, in order

> **For:** whoever runs or presents the POC. What to paste into the IDE assistant for POC 1, what you get back, then the same for POC 2. Also what the agent already knows before you type anything: the standing instructions in `AGENTS.md`.

The full engineering brief for both stages is `poc/pipeline-as-prompt/PROMPT.md` ([summary](06-pipeline-as-prompt.md)). The two prompts below are short, plain-language versions of it, one per stage. They're kept next to it as `PROMPT-POC1.md` and `PROMPT-POC2.md`.

---

## Before you start

| Need | How |
|---|---|
| The sources are live | Cloud SQL `hr-ops` running, badge files and the policy PDF in `gs://eie-gcp-raw` ([Setup Runbook](04-setup-runbook.md)) |
| The IDE assistant | Claude Code in VS Code (or the terminal), with Data Agent Kit installed and pointed at `eie-gcp` / `asia-south1` |
| The right folder | Open the POC repository folder, `eie-gcp-poc/`, so the assistant loads `AGENTS.md` |
| A clean start | A **new** session for each POC. Approve at each checkpoint with "approved, go ahead" |

---

## What the agent already knows: `AGENTS.md`

`AGENTS.md` sits at the root of the POC repository. Claude Code reads it at the start of every session (the repository's `CLAUDE.md` contains one line, `@AGENTS.md`, which imports it). Codex, Gemini CLI and Antigravity read `AGENTS.md` directly. That's why the prompts can be short: the agent already has the environment and the rules.

### The environment it's given

| Item | Value |
|---|---|
| GCP project and region | `eie-gcp`, `asia-south1` for every resource |
| Landing bucket | `gs://eie-gcp-raw` (`badge/`, `policy/`) |
| Cloud SQL source | instance `hr-ops`, database `hris`, read-only user `bq_reader` |
| BigQuery datasets | `bronze_hr`, `silver_hr`, `gold_hr`, and `ops_hr` for pipeline metadata |
| Connections | `hr-ops-conn` (Cloud SQL) and `lake-conn` (files). Already set up once by a person with admin rights; the pipeline can use them but not change them |
| PDF reading | Gemini is blocked on the free-trial billing account, so the PDF's text layer is read with pypdf, behind a config switch |
| Pipeline identity | service account `dak-pipeline`, by impersonation, with no key files |
| Labels | `project=eie-poc`, `owner=pitcrew`, `env=sandbox`, plus `layer=` on datasets |

### The ten rules

| # | Rule | What it means in practice |
|---|---|---|
| 1 | **Plan first** | Before creating, changing or deleting anything, it shows the plan (resources, commands, SQL) and waits. It stops at every checkpoint |
| 2 | **Dry-run every query** | It reports the bytes a BigQuery query will process before running it |
| 3 | **Bronze is an exact copy** | No cleaning, dedupe, retyping or filtering in Bronze. Only the audit columns `_source`, `_source_file`, `_loaded_at`, `_batch_id` are added |
| 4 | **Idempotent and incremental** | Every step loads only what's new, and running it again adds zero rows. It must prove this |
| 5 | **Everything as code, in one place** | Every statement is saved under `poc/pipeline-as-prompt/`; nothing is run only in a console. When asked to run the pipeline, it runs `./run.sh` as it is and reports failures instead of patching code to pass |
| 6 | **Never modify `sample-data/`** | The input files are read-only |
| 7 | **Never read outside the folder** | The answer key is kept elsewhere and is off limits |
| 8 | **No secrets in files** | You type passwords at a prompt; they never go to disk or logs |
| 9 | **Label everything** | Every resource gets the labels; it lists resources and waits before any delete |
| 10 | **Report honestly** | Failures and changes of approach are said plainly and go in the evidence log |

**At each checkpoint** it summarises in five lines or fewer: what it created (with names), the counts, the bytes processed, any deviation from the prompt, and the files it saved. Then it proposes the text for that row of `records/evidence-log.md`.

---

## POC 1: sources → Bronze

### Send this

```
We have HR attendance data in three places: the hris database in Cloud SQL, the daily
badge-swipe files in our raw bucket, and the attendance policy PDF. I want all of it in
BigQuery Bronze so we can query it in one place, landed exactly as it comes, with the PDF
as its full text.

Every load should pick up only what's new since the last run, and running any load twice
must never duplicate anything.

Look at the data first and tell me what problems you see. Show me your design before you
build anything. Keep all the code in poc/pipeline-as-prompt, and finish by proving the
counts match the sources and that a second run adds nothing. Stop when Bronze is done;
Silver and Gold come later.
```

### What happens

| Step | The agent | You |
|---|---|---|
| 1 | Checks the environment, then **profiles** the three sources where they live and lists the data problems | Read the list |
| 2 | Writes `source_inventory.md` and `design.md`, then **stops** | **Checkpoint 1:** approve the design |
| 3 | Builds: datasets, helper tables, the four Bronze loads, the run log. Every query is dry-run first | Type the `bq_reader` password once, when the one-time setup asks |
| 4 | Loads everything, **reconciles** with the sources, then runs every load again | **Checkpoint 2:** counts match, second run adds 0 |

### What it gives you

**In BigQuery:**

| Dataset | Table | Rows | What it is |
|---|---|---|---|
| `bronze_hr` | `hris__departments` | 8 | Exact copy of the source table, plus audit columns |
| | `hris__employees` | 200 | Exact copy; each source change becomes a new row |
| | `badge__events` | 5,820 | Every line of the 30 files, every field as text, the original line in `_raw` |
| | `policy__documents` | 1 | The full text of the policy PDF, one row per file version |
| `ops_hr` | `file_manifest` | 31 | One row per file loaded |
| | `pipeline_runs` | grows | One row per step per run: status, rows, bytes |

**In `poc/pipeline-as-prompt/`** (the POC 1 run produced these):

```
config/pipeline.env            project, region, datasets, bucket, PDF switch (no secrets)
ingest/00_setup.sh / .sql      one-time setup, run as you: datasets, connections, helper tables
ingest/10_hris__departments.sql  incremental Cloud SQL load (watermark on updated_at)
ingest/11_hris__employees.sql    same, for employees
ingest/20_badge__events.sql      loads only files not yet in Bronze
ingest/31_policy__documents_local.sh + pdf_to_bronze_row.py   new PDF versions, read with pypdf
ingest/run_ingest.sh           runs the loads in order, as dak-pipeline, logs each step
ingest/reconcile.sql           Bronze vs sources, one row per check
docs/source_inventory.md       what the sources contain, and the 12 data issues found
docs/design.md                 how each source lands, idempotency, failures, data contracts
docs/reconciliation.md         the proof: counts, unchanged values, second run adds 0
```

**In the chat:** the list of data issues (12 in the POC 1 run), the design, a five-line summary at each checkpoint, and the evidence-log rows.

---

## POC 2: Bronze → Silver → Gold

Run it after POC 1, in a **new** session, in the same folder.

### Send this

```
Bronze is done. Now finish the pipeline in poc/pipeline-as-prompt so HR can answer one
question: who wasn't compliant with the attendance policy in October 2026, by department,
and why?

Read the policy text in Bronze and propose its rules as a small table I can approve with
HR, citing the section for each. Don't build anything on them until I approve.

Then build Silver and Gold with dbt. Silver cleans, types, de-duplicates and matches the
data; anything that can't be matched goes to a quarantine table with a reason, never
dropped. Gold gives one row per employee per month: compliant or not, and why. Every
threshold must come from the approved rules, not from the code. Add tests, docs, and tags
on personal data.

Give me one command, run.sh, that runs the whole pipeline from the sources to Gold, and a
README so someone new can run it. Prove it: a second run changes nothing; after I change
the sources, only the changes come in; a full refresh gives the same Gold. Finish with a
one-page summary for the architects.
```

### What happens

| Step | The agent | You |
|---|---|---|
| 1 | Reads the policy text in Bronze and proposes `policy_rules.csv`, each rule citing its section, then **stops** | **Checkpoint 3:** check each rule against the PDF and approve it with HR |
| 2 | Builds the dbt project: Silver, Gold, tests, docs, personal-data tags. Runs `dbt build` and explains every fix | |
| 3 | Writes `run.sh` and `README.md`, runs the pipeline twice | |
| 4 | Asks you to change the sources | Load `sample-data/incremental/`: 3 new hires, 1 updated employee, one more badge file (31 Oct) |
| 5 | Runs again, shows exactly what came in and how Gold changed, then runs `--full-refresh` | |
| 6 | Answers the question from Gold and writes `docs/summary.md`, then **stops** | **Checkpoint 4:** check the proof, then score Gold against the answer key yourself |

### What it gives you

**In BigQuery** (planned names, from the standards):

| Dataset | Table | What it is |
|---|---|---|
| `silver_hr` | `stg_departments`, `stg_employees`, `stg_badge_events` | One cleaned table per source: names trimmed, emails lower case, both timestamp formats parsed to UTC, repeated events removed (5,820 lines → 5,701 events) |
| | `quarantine_badge_events` | Rows Silver can't use, with the reason: the 5 unknown badges (40 events) |
| | `int_attendance_events` | Each swipe matched to an employee and department |
| | `policy_rules` | The seed HR approved: minimum 3 office days a week, late after 09:30 IST, at most 4 lates a month, scope |
| `gold_hr` | `dim_employee` | One row per employee, with department; names and emails restricted |
| | `fct_daily_attendance` | One row per employee per day: first in, last out, weekend or not. No policy rules |
| | `attendance_compliance` | **The answer:** one row per in-scope employee per month: office days, late arrivals, the thresholds used, compliant yes/no, and why |

**In `poc/pipeline-as-prompt/`**, added to the POC 1 files:

```
run.sh                         the one command: ingest → dbt build → summary; --full-refresh option
README.md                      how someone new runs it
dbt/hr_attendance/             the dbt project
  seeds/policy_rules.csv       the approved rules
  models/staging/              stg_*, quarantine_badge_events
  models/intermediate/         int_attendance_events
  models/marts/                dim_employee, fct_daily_attendance, attendance_compliance
  tests and docs               schema tests, row checks, descriptions, personal-data tags
docs/summary.md                one page for the architects: the answer, by department, and why
```

**In the chat:** the proposed rules for approval, `dbt build` results, the day-by-day proof (what came in, what changed in Gold), and the answer to HR's question.

---

## After each run

| Do | Why |
|---|---|
| Fill in the time and every intervention in `records/evidence-log.md` | The pass bar needs both |
| Run `./run.sh` again any day | The pipeline runs with no AI from here on |
| To demo again from clean, run `./demo/reset.sh` | It removes the build and the datasets labelled `project=eie-poc`, keeps the prompts, the bucket, Cloud SQL and the connections |

Back to [The full story](story.md) · [Pipeline as Prompt](06-pipeline-as-prompt.md) · [Proposal](proposal.md)
