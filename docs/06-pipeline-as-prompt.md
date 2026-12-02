---
title: Pipeline as Prompt
nav_order: 7
---

# Pipeline as Prompt: One Prompt, One Complete Pipeline

> **For:** the engineer running the POC, once setup is done (Data Agent Kit installed, gcloud signed in, sources live). This page has the prompt, what to check at each checkpoint, and what to say if the agent gets stuck.

## The idea

You write **one prompt**, the way a senior data engineer would brief a team: the business need, the sources, the architecture, the standards and what "done" means. The agent builds **one complete, standard pipeline, once**. After that the pipeline does the work, day by day, whenever it's needed, with **no prompt and no AI**.

```
  ONCE: the AI builds                            DAY BY DAY: the pipeline runs, no AI
  ───────────────────                            ────────────────────────────────────
  PROMPT.md ──► Claude Code + Data Agent Kit     ./run.sh
                 │ profiles, designs, builds,       ├─ ingest:  sources → Bronze      (POC 1)
                 │ tests; you approve at each       ├─ dbt:     Bronze → Silver → Gold (POC 2)
                 ▼ checkpoint                       ├─ tests:   every layer
  poc/pipeline-as-prompt/                           └─ run log: ops_hr.pipeline_runs
    README.md · run.sh · config/ · ingest/ · dbt/ · docs/
```

**What you provide:** only `poc/pipeline-as-prompt/PROMPT.md`. It holds two plain-language prompts, run one after the other: **Prompt 1** (POC 1, sources → Bronze) and **Prompt 2** (POC 2, Bronze → Silver → Gold), followed by the brief both of them follow. The folder starts with nothing else in it. Everything the agent builds lands next to the prompt.

---

## The prompt

Kept in `poc/pipeline-as-prompt/PROMPT.md` in the POC repository. It has three parts: **Prompt 1** (POC 1) and **Prompt 2** (POC 2), each a few plain-language paragraphs with its checkpoints, then **the brief** that both prompts tell the agent to follow. The brief's sections:

| Section | What it gives the agent |
|---|---|
| The business need | The question, who uses the answer, freshness, personal data |
| The sources | The HR database, the daily badge files, the policy PDF |
| Architecture (decided) | Medallion layers in BigQuery plus `ops_hr` for metadata; how each source lands in Bronze; dbt for Silver and Gold; a star schema in Gold; policy thresholds from an approved seed; one run command; impersonation |
| Engineering standards | Idempotent and incremental, full refresh, data-quality tests, time zones, configuration in one place, no secrets, cost, governance, run log |
| What to build | The folder layout: `README.md`, `run.sh`, `config/`, `ingest/`, `dbt/`, `docs/` |
| The steps behind the checkpoints | The work in each stage and the four checkpoints where the agent stops for you |
| Done means | One command from the sources to Gold, re-runs change nothing, counts reconcile, tests pass, a stranger can run it |

<details markdown="1">
<summary><b>Read the full prompt</b></summary>

#### Prompt 1 · POC 1: sources → Bronze

```
We have HR attendance data in three places: the hris database in Cloud SQL, the daily
badge-swipe files in our raw bucket, and the attendance policy PDF. I want all of it in
BigQuery Bronze so we can query it in one place, landed exactly as it comes, with the PDF
as its full text.

Every load should pick up only what's new since the last run, and running any load twice
must never duplicate anything.

Look at the data first and tell me what problems you see. Show me your design before you
build anything. Keep all the code in poc/pipeline-as-prompt, follow the brief at the end of
poc/pipeline-as-prompt/PROMPT.md, and finish by proving the counts match the sources and
that a second run adds nothing. Stop when Bronze is done; Silver and Gold come next.
```

| # | The agent stops at | You check |
|---|---|---|
| 1 | Profile and design | The data problems it found, and the design: how each source lands in Bronze, how a load finds new data, why a re-run never duplicates. Approve with "approved, go ahead" |
| 2 | Bronze reconciled | Counts match the sources (8 / 200 / 5,820 lines from 30 files / 1 PDF) and a second run adds 0 |

---

#### Prompt 2 · POC 2: Bronze → Silver → Gold

```
Bronze is done. Now finish the pipeline in poc/pipeline-as-prompt, following the brief at
the end of poc/pipeline-as-prompt/PROMPT.md, so HR can answer one question: who wasn't
compliant with the attendance policy in October 2026, by department, and why?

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

| # | The agent stops at | You check |
|---|---|---|
| 3 | Policy rules proposed | Each rule against the PDF section it cites. Approve them with HR before anything is built on them |
| 4 | Finished pipeline | `dbt build` passes; `./run.sh` twice changes nothing; after the source changes only they come in; `--full-refresh` gives the same Gold; Gold answers the question |

**Changing the sources for the day-by-day test:** when the agent asks, load `sample-data/incremental/` yourself: `cloudsql/incremental.sql` (3 new hires, 1 updated employee) and `gcs/badge/dt=2026-10-31/events.jsonl`. Steps are in `docs/04-setup-runbook.md`. Don't tell the agent what changed. Score Gold against the answer key outside the agent's session.

---

#### The brief (for the agent, both prompts)

You are the data engineer on this project. Build **one complete, production-standard data pipeline** for HR attendance on GCP, once, so that from then on it runs day by day with a single command and no AI. Work the way a senior data engineer would: profile before you design, design before you build, test everything, and leave a pipeline that someone else can run and maintain. Follow `AGENTS.md` and `docs/05-standards.md` for every name, label and layer rule.

##### The business need

HR wants to know which employees didn't meet the attendance policy in a month, and why. They need one row per in-scope employee per month, with office days, late arrivals, whether the employee was compliant and, if not, the reason. HR leads read it monthly and the Decision Copilot queries it at any time. The data must be fresh daily. All the data is synthetic, but treat names and emails as personal data.

##### The sources (already live)

1. **Cloud SQL** PostgreSQL database `hris`, with tables `employees` and `departments`. Every change stamps `updated_at`.
2. **Cloud Storage** `badge/dt=YYYY-MM-DD/events.jsonl`: one file of badge swipes per day.
3. **Cloud Storage** `policy/`: the attendance policy as a PDF. Its rules are written as prose.

##### Architecture (decided)

- **Layers:** BigQuery datasets `bronze_hr`, `silver_hr` and `gold_hr`, plus `ops_hr` for pipeline metadata (watermarks, the file manifest and the run log), all in `asia-south1`.
- **Ingest to Bronze:** Bronze is an exact, append-only copy of each source with audit columns.
  - Cloud SQL through a federated query, incremental on `updated_at`.
  - Badge files through a BigQuery load of new files only.
  - Policy text extracted with Gemini in BigQuery from an object table, new PDF versions only. While Gemini is unavailable (see `AGENTS.md`), read the PDF's text layer locally instead, into the same table, chosen by a switch in `config/pipeline.env`.
- **Transform to Silver and Gold:** a dbt Core project (dbt-bigquery), with staging, intermediate and marts layers.
  - **Silver** cleans, types, deduplicates and matches the data. Rows that can't be matched go to a quarantine model with a reason, never dropped.
  - **Gold** is a star schema: `dim_employee`, `fct_daily_attendance` and `attendance_compliance`.
  - Every policy threshold comes from a seed, `policy_rules.csv`, that you propose from the PDF and I approve. No hard-coded numbers.
- **Run:** one entry point, `run.sh`, runs the whole pipeline in order. There is no scheduler for now, but it must be possible to schedule it later without changing it.
- **Identity:** everything runs as the `dak-pipeline` service account by impersonation, and dbt uses OAuth with impersonation. No key files. The two BigQuery connections already exist; one-time setup that needs admin rights runs as me, once.

##### Engineering standards

- **Idempotent and incremental.** Every step can be re-run, and a second run adds nothing. `./run.sh --full-refresh` rebuilds everything from the sources.
- **Data quality:**
  - dbt tests on every model: keys unique and not null, relationships, accepted values.
  - Source freshness checks.
  - Reconciliation of Bronze counts against the sources.
  - A test that recomputes compliance by hand for three employees.
- **Time:** store moments in UTC. Judge lateness in office local time (IST).
- **Configuration:** in one place, `config/pipeline.env` (project, region, datasets). There are no secrets in any file: ask me for passwords at the prompt.
- **Cost:** dry-run every query and report the bytes it will process. Partition and cluster tables where it helps.
- **Governance:**
  - Describe every model and column.
  - Tag PII, and apply policy tags so only `hr_pii_readers` can read names and emails.
  - Show the lineage from each source to Gold.
- **Observability:** every run writes one row per step to `ops_hr.pipeline_runs` (start, end, status, rows) and prints a short summary. A failed step stops the run with a non-zero exit code.

##### What to build, in this folder (`poc/pipeline-as-prompt/`)

```
README.md   what the pipeline does, how to run it day by day, how to recover from a failure
run.sh      the one command: ./run.sh [--full-refresh]
config/     pipeline.env
ingest/     00_setup.sh (run once), then one re-runnable load SQL per source
dbt/        the dbt project hr_attendance: Silver, Gold, seed, tests, docs
docs/       source_inventory.md, design.md (with data contracts), reconciliation.md, summary.md
```

##### The steps behind the checkpoints

**POC 1 (Prompt 1)**
1. Check the environment: the project, the identity you are acting as, the Data Agent Kit tools you can reach, and the sources. Change nothing.
2. Profile the three sources without copying anything: volumes, columns and types, candidate keys; nulls, duplicates and formats; personal data; how well badges match employees. List every data-quality issue with a count, in `docs/source_inventory.md`.
3. Design `docs/design.md`. For each source, cover the Bronze table and columns, the load method, how it stays idempotent and the data contract. Also cover failures and late data. **Checkpoint 1: stop for my approval.**
4. Build the setup and the loads, then run them. Reconcile the counts with the sources, then run everything again to prove nothing new arrives. Write it up in `docs/reconciliation.md`. **Checkpoint 2: show me the results and wait.**

**POC 2 (Prompt 2)**

5. Propose the policy rules from the extracted text as `policy_rules.csv`, citing the policy section for each. **Checkpoint 3: I approve them with HR.**
6. Build the dbt project: Silver, Gold, tests, docs and PII tags. Run `dbt build` and fix anything that fails, explaining each fix.
7. Write `run.sh` and `README.md`, then prove the pipeline works day by day:
   - Run it twice: the second run adds nothing, and Gold is unchanged.
   - I will then change the sources. Run it again, and show exactly what came in and how Gold changed.
   - Run `--full-refresh`: Gold comes back the same, row for row.
8. Using only Gold, answer the question: who wasn't compliant in October 2026, by department, and why? **Checkpoint 4: a one-page summary for the architects in `docs/summary.md`.**

At every checkpoint, summarise in five lines or fewer: what you built (with names), the counts, the bytes processed, any deviation from this brief, and the files you saved.

##### Done means

- `./run.sh` takes the sources all the way to Gold in one command, and running it again changes nothing.
- Bronze counts match the sources exactly. Every data-quality issue you found is handled in Silver or quarantined.
- `dbt build` passes, and Gold reads every threshold from the approved seed.
- Someone who has never seen this project can run it from `README.md`.

**Out of scope for now:** a scheduler, streaming change capture, Terraform and CI/CD. Build so that each can be added later without rework.

</details>

**Why one file:** a data engineer would hand over one clear brief, not dictate every step. The two short prompts say *what* the business wants; the brief says *how* it must be built, so running both gives the full pipeline. The checkpoints keep you in control of the decisions that matter: the design, the POC 1 result, the policy rules and the final result.

---

## Checkpoints: what to check

| # | Stage | The agent stops after | What to check |
|---|---|---|---|
| 1 | POC 1 | **Design** (`docs/design.md`), after profiling (`docs/source_inventory.md`) | It found the sources: 8 departments, 200 employees, 30 badge files, 1 PDF. Count the data-quality issues it listed and note the number. Push back on any design that changes source values in Bronze, lets BigQuery guess the file types, or can't prove a re-run adds nothing. |
| 2 | POC 1 | **Bronze built and reconciled** (`docs/reconciliation.md`) | 8 departments, 200 employees, 5,820 badge rows from 30 files, and the policy text with sections 2.1–2.5 intact (open the PDF next to it). Every re-run adds 0. All load code is in `ingest/`. On the free trial the PDF is read with pypdf, not Gemini. |
| 3 | POC 2 | **Policy rules proposed** (`policy_rules.csv`) | Each rule cites its policy section. Approve with HR, or correct. |
| 4 | POC 2 | **Pipeline finished** (`run.sh`, `README.md`, `docs/summary.md`) | `dbt build` passes. The second run adds nothing. The day-by-day test (below) brings in exactly the changes. `--full-refresh` gives the same Gold. Score Gold against the answer key yourself. |

### The day-by-day test (checkpoint 4)

When the agent asks you to change the sources, do it as yourself, with impersonation off:

```bash
gcloud config unset auth/impersonate_service_account
gcloud storage cp eie-gcp-poc/sample-data/incremental/cloudsql/incremental.sql gs://eie-gcp-raw/_setup/cloudsql/
gcloud sql import sql hr-ops gs://eie-gcp-raw/_setup/cloudsql/incremental.sql --database=hris --user=postgres --quiet
gcloud storage cp -r eie-gcp-poc/sample-data/incremental/gcs/badge/dt=2026-10-31 gs://eie-gcp-raw/badge/
gcloud config set auth/impersonate_service_account dak-pipeline@eie-gcp.iam.gserviceaccount.com
```

Don't tell the agent what changed. After `./run.sh`, it should find on its own 4 employee rows (3 new hires and a new version of E1043), 13 badge rows from 31 October, and nothing else. Gold should change only for the people affected.

---

## POC 1 result (2 Dec 2026)

POC 1 was built from the prompt and verified on `eie-gcp`. The build is kept in git history (commit `ec0cfe4`); `main` starts again from `PROMPT.md` alone.

| Check | Result |
|---|---|
| Profiling | 12 data-quality issues found, each with a count (see the note below) |
| Reconciliation | All checks match: 8 departments, 200 employees, 30 files and 5,820 lines, 1 policy version |
| Exact copy | Every `_raw` equals its file line; repeats, both timestamp formats, spaces and `D'Souza` kept as delivered |
| Re-run | The final second run added 0 rows to every table |
| Cost | About 12 MB processed, inside the free tier |

**What the agent built:** a one-time `00_setup.sh` (run as you: datasets, connections, grants, helper tables), four re-runnable loads, `run_ingest.sh` (dry-run, run as `dak-pipeline`, log every step to `ops_hr.pipeline_runs`, stop on failure) and `reconcile.sql`, with all names in `config/pipeline.env`.

**What didn't go to plan, and how it was handled:**
- **Gemini is blocked on the free-trial billing account.** You chose the fallback: the PDF's text layer is read locally with pypdf, into the same table with the same "new versions only" rule, chosen by `POLICY_EXTRACTOR` in the config. The Gemini load is built and ready for a paid account.
- **Three bugs were found and fixed during the build:** the run log's row count, quoting in the Cloud SQL watermark filter, and an MD5 check comparing hex with base64. The failed batches are left in the run log, and the reconciliation explains each.
- **Not a blind test of profiling:** the session had seen part of the sample-data generator before profiling. Every count was measured from the live sources, but the "found it on its own" score should be read with that in mind.

### Showing POC 1 to an audience

`demo/README.md` has a short, spoken-style POC 1 prompt, what to point out at each moment, and the steps before and after. `demo/reset.sh` removes what the demo built (the datasets labelled `project=eie-poc`, and everything in `poc/pipeline-as-prompt/` except `PROMPT.md`), so it can be run again from clean. It keeps the bucket, Cloud SQL, `dak-pipeline` and the connections.

---

## After the build: day by day

```bash
cd eie-gcp-poc/poc/pipeline-as-prompt
./run.sh                    # new data only, Bronze → Silver → Gold, with tests
./run.sh --full-refresh     # rebuild everything from the sources
```

No prompt and no agent: it is plain code in git. A person runs it whenever the data is needed. A scheduler can run the same command later, without changes.

---

## If the agent gets stuck

Say it the way you'd help a colleague:

| What's happening | What to say |
|---|---|
| It can't get the "since last time" filter into the Cloud SQL query | "Build the inner query as text with the latest `updated_at` from Bronze, then run it with EXECUTE IMMEDIATE." |
| Loading the badge files fails on the timestamps | "Don't let BigQuery guess the types. Read every field as text; Silver will parse them." |
| It hits permission errors on the PDF or Gemini | "Check that the files-and-Gemini connection's service account can read the bucket and use Vertex AI." |
| Gemini says "Access requires an eligible paid billing account" | "We're on a free trial. Read the PDF's text layer locally with pypdf into the same table, behind a config switch, and keep the Gemini load ready." |
| It tries to create the connections as `dak-pipeline` | "Connections need admin rights. Put them in a one-time setup script I run as myself." |
| The Cloud SQL connection won't connect | "Check the connection uses `bq_reader` and that its service account has the Cloud SQL Client role." |
| It starts cleaning data in Bronze | "Let's not. Bronze stays an exact copy; cleaning belongs in Silver." |
| It hard-codes a threshold in Gold | "Read it from the approved `policy_rules` seed." |
| It runs SQL in the console but doesn't save it | "Save it under `poc/pipeline-as-prompt/`. If it isn't in `run.sh`'s path, the pipeline doesn't do it." |

Each of these counts as one **intervention** in the evidence log. Write down which one you used and why.

---

*Previous: [Standards](05-standards.md) · Next: [Prompt as Pipeline](07-prompt-as-pipeline.md)*
