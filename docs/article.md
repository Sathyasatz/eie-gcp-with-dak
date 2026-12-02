---
title: "Article: One Prompt, One Pipeline"
nav_order: 11
---

# One Prompt, One Data Pipeline: Building a Standard GCP Pipeline with an AI Agent, Then Running It with No AI

*A complete walkthrough of "Pipeline as Prompt": the idea, the use case, the architecture, the exact prompt, what the agent built, what went wrong, and how we will judge it. Built with Claude Code and Google Cloud's Data Agent Kit on BigQuery.*

---

Most talk about AI in data engineering ends in one of two places. Either an AI writes a query every time someone asks a question, or it suggests code while a person does the real work. I wanted to test a third option, one that a data platform team could actually adopt:

**One well-written prompt makes an AI agent build a complete, production-standard data pipeline. The agent builds it once. After that, the pipeline runs day by day as plain code, with no AI involved at all.**

We call this **Pipeline as Prompt**. This article walks through all of it: why we framed it this way, the use case and data, the tools, the architecture, the prompt itself (in full), what the agent built in the first stage, the proof, what went wrong, how the pipeline runs, why it can be trusted, what it costs, and how we will decide whether it works.

The project is split into two stages of one build:

- **POC 1** takes three different kinds of source into a raw, exact-copy layer (Bronze). **It is done and verified.**
- **POC 2** takes Bronze to clean data (Silver) and the business answer (Gold), and adds a single run command. **It is next.**

All data in the project is synthetic.

---

## Part 1. Two ways to use an AI agent for data engineering

![Two ways to use it: build the pipeline once, or prompt every time](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/two-modes.png)

Google's Data Agent Kit plugs into AI coding agents. Once it is installed, there are two quite different ways to use it. The difference is **when the AI works** and **what is left behind**.

### Mode 1: Pipeline as Prompt (what this project proves)

- **The prompt builds a pipeline.** A data engineer writes one brief. The agent profiles the data, designs, builds, tests and documents a complete pipeline.
- **The AI works once, at build time.** The engineer approves the important decisions at checkpoints along the way.
- **What is left behind is code in git:** ingest SQL, a dbt project, tests, documentation and a run command.
- **Day by day, the pipeline runs with no AI.** One command, `./run.sh`, whenever the data is needed. A scheduler can call the same command later.
- **It is exactly repeatable:** same code, same result.
- **Best for** data that is needed every day, must be audited, and is kept with history.

### Mode 2: Prompt as Pipeline (tested later)

- **The prompt is the pipeline.** A business user, such as an HR lead, asks a question in plain words.
- **The AI works every time, at run time.** The agent reads the data through Data Agent Kit's connectors and works out the answer in the session.
- **Nothing is built.** Only a result table is written.
- **To refresh, run the prompt again.**
- **Repeatability is the open question:** the agent may work it out differently next time.
- **Best for** a business answer needed now, on small to medium data.

### Why Pipeline as Prompt for this use case

HR needs this answer every month, the Decision Copilot (an AI assistant for managers) needs it at any time, it must be auditable, and it depends on history. Those are pipeline properties. So POC 1 and POC 2 are the two halves of **one** Pipeline as Prompt build. Prompt as Pipeline comes later, as a comparison against the pipeline's result.

![One prompt. One complete pipeline. Then no AI.](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/one-prompt-one-pipeline.png)

---

## Part 2. The use case

The use case is deliberately ordinary, because ordinary is where pipelines spend their lives.

### The business question

> **Which employees did not meet the attendance policy last month, and why?**

The company (synthetic) has **200 employees in 8 departments** across three offices: **Chennai, Bengaluru and Coimbatore**. Its hybrid policy, *Attendance and Leave Policy HR-POL-007 v3*, effective 1 January 2026, says in short:

- come to the office **at least three days a week**
- **don't arrive late too often:** late means the first badge-in after 09:30 IST, and more than four late arrivals in a month is a breach
- both must hold to be compliant, and only people the policy applies to are counted (active, and employed for the whole month)

Today the question is answered by hand: someone exports three systems into a spreadsheet once a month. That makes it a good test, because answering it properly needs every step a real pipeline has.

### What HR needs from the answer

- **The answer itself:** compliant yes or no, with the reason, per employee per month
- **Two audiences:** HR leads once a month, the Decision Copilot at any time
- **Fresh:** only new data each time
- **Trustworthy:** every number traces back to a source row, and counts reconcile with the source
- **Fair:** only people the policy applies to
- **Rules as data:** thresholds come from the policy, approved by HR, and change without rewriting code
- **Private:** names and emails treated as personal data, read with least privilege
- **Repeatable:** the same data gives the same result tomorrow

### The three source systems

1. **The HR database.** Cloud SQL for PostgreSQL 16, instance `hr-ops`, database `hris`. Two tables: `employees` (ID, badge, name, email, department, hire date, status) and `departments` (name, office). 200 and 8 rows. People join, move department or leave, and every change stamps `updated_at` in UTC.
2. **The badge system's exports.** Cloud Storage, one JSON-lines file per day under `badge/dt=YYYY-MM-DD/events.jsonl`. Each line is one swipe: event ID, badge ID, IN or OUT, time, office. 30 files for October 2026, 5,820 lines.
3. **The policy document.** Cloud Storage, `policy/attendance_policy_v3.pdf`: 2 pages, 7 sections. The rules are written as prose, not data.

The data was seeded with the problems real data has, and the agent was not told what they were. Finding them is part of the test. A separate set of changes (3 new hires, 1 employee transfer, 1 new day of badge files) is kept back to test day-by-day loading. An **answer key** with the expected counts and the expected Gold result is kept outside the project folder, where the agent cannot read it.

![What the case involves](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/what-the-case-involves.png)

---

## Part 3. The tools

### Google Cloud's Data Agent Kit

Data Agent Kit (DAK) is a free plugin from Google for AI coding agents such as Claude Code, Antigravity, Codex and Gemini CLI. It has been generally available since 1 October 2026. It gives the agent two things:

- **41 skills, the know-how:** Google's best practice for BigQuery, dbt, Dataform, Spark, Airflow, data transfer, pipeline provisioning and more
- **13 remote MCP tool servers, the hands:** list datasets and tables, dry-run and run queries, query Cloud SQL, create resources, read logs

The kit costs nothing. You pay only for the GCP services the agent uses.

### The services in this project

- **Cloud SQL** (like AWS RDS): the HR system's database, the structured source
- **Cloud Storage** (like S3): the landing zone for the badge files and the policy PDF
- **BigQuery** (like Redshift): the warehouse. All four datasets, federated queries to Cloud SQL, and external and object tables over Cloud Storage
- **dbt Core** (dbt-bigquery): builds, tests and documents Silver and Gold
- **pypdf** (open source): reads the policy PDF's text layer on the machine that runs the pipeline
- **Claude Code with Data Agent Kit:** builds all of the above, once. It is not needed to run it

Left out on purpose: Cloud Composer (always on, and costs money even when idle), Datastream (continuous change capture), Bigtable and Dataflow. None of them is needed at this size, and the whole POC has a budget of under $5.

Everything runs in one sandbox project, `eie-gcp`, in `asia-south1` (Mumbai).

---

## Part 4. The architecture

![Architecture: three sources flow into Bronze (POC 1), then Silver and Gold with dbt (POC 2); ./run.sh runs it all](https://sathyasatz.github.io/eie-gcp-with-dak/assets/architecture.png)

### Four datasets

**Bronze (`bronze_hr`): an exact copy of each source.**
- Never cleaned, deduplicated, retyped or filtered
- Append-only: each source change becomes a new row, so Bronze builds the history the source lacks
- Files kept as text, plus the original line byte for byte
- Every row carries audit columns: `_source`, `_source_file` (for files), `_loaded_at` (UTC) and `_batch_id` (`b-YYYYMMDD-NN`)
- Partitioned by load date, clustered by key
- Read by engineers

**Silver (`silver_hr`): correct, consistent, matched data.**
- Cleans, types, deduplicates and matches
- Rows that can't be matched go to a quarantine table with a reason; nothing is dropped
- No business rules here
- Rebuilt by dbt; read by engineers and analysts

**Gold (`gold_hr`): the answers to business questions.**
- The only place business rules apply
- Every threshold is read from rules approved by HR, never hard-coded
- Rebuilt by dbt; read by HR, the Decision Copilot and BI tools

**Ops (`ops_hr`): pipeline metadata.**
- Every file loaded, and every step of every run, with start, end, status, rows and bytes
- The audit trail for operations

### The tables

- **Bronze:** `hris__departments` and `hris__employees` (one row per source version), `badge__events` (one row per file line, every field as text plus `_raw`), `policy__documents` (one row per PDF version, with its full text)
- **Silver:** `stg_employees`, `stg_departments` and `stg_badge_events` (one source each, no joins: trimmed, typed, deduplicated, timestamps in UTC); `int_attendance_events` (swipes matched to employees); `quarantine_badge_events` (unknown badges, with a reason); `policy_rules` (a dbt seed of thresholds, proposed by the agent and approved by HR)
- **Gold:** `dim_employee` (employee and department), `fct_daily_attendance` (one row per employee per day, no policy rules), `attendance_compliance` (one row per in-scope employee per month: office days, late arrivals, compliant yes or no, and the reason)
- **Ops:** `file_manifest`, `pipeline_runs`

The fact table holds no policy rules. Only `attendance_compliance` applies them, so a policy change never forces the facts to be rebuilt.

### How each source lands in Bronze

![How each source lands](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/how-sources-land.png)

1. **The HR database.** BigQuery queries Cloud SQL directly with a *federated query* (`EXTERNAL_QUERY`), through a connection that uses the read-only database user `bq_reader`. A run picks up only rows whose `updated_at` is at or after the newest value already in Bronze, and skips any row whose key and `updated_at` are already there.
2. **The badge files.** An external table reads each line of each file as **one text column**, so BigQuery never guesses a type and can't silently change a timestamp. Fields are pulled out of the JSON as text. A file is loaded when its path is not yet in Bronze, so a file that lands late is still picked up.
3. **The policy PDF.** An object table lets BigQuery see the PDF's name, version (generation) and MD5. A run lists the versions not yet in Bronze, downloads each exact version, checks its MD5, and reads the text layer with pypdf. One BigQuery load job adds the rows. If HR uploads a new version, a second row appears and the old one stays.

The watermark is read from Bronze itself, so there is no separate state to drift. Source values are never concatenated into SQL.

---

## Part 5. The prompt

### A brief, not a wish

A prompt like *"build me a pipeline for HR data"* gets you something, but not a pipeline you would trust. So the prompt is written the way a senior data engineer would brief a team:

- **the business need:** who uses the answer, how fresh it must be, which fields are personal data
- **the sources**, and how each one changes
- **the architecture decisions already made:** layers, how each source lands, dbt, a star schema, approved policy rules, one run command, the identity it runs as
- **the engineering standards:** idempotent and incremental, full refresh, data-quality tests, time zones, configuration in one file, no secrets, cost, governance, a run log
- **the folder to build**
- **how we work:** two stages, with four checkpoints where the agent must stop for approval
- **what "done" means**

The project folder for the pipeline starts with **nothing but this prompt**. Everything else in it is built by the agent, so the POC measures the agent, not us.

### The full prompt

This is the prompt pasted once into Claude Code, lightly edited for reading: the Markdown formatting is removed, and the PDF line names only the method the POC uses (pypdf on the text layer), where the original also keeps a Gemini option for paid accounts.

~~~
You are the data engineer on this project. Build one complete,
production-standard data pipeline for HR attendance on GCP. Build it once,
so that from then on it runs day by day with a single command and no AI.
Work the way a senior data engineer would: profile before you design,
design before you build, test everything, and leave a pipeline that someone
else can run and maintain. Follow AGENTS.md and docs/05-standards.md for
every name, label and layer rule.

THE BUSINESS NEED
HR wants to know which employees didn't meet the attendance policy in a
month, and why. They need one row per in-scope employee per month, with
office days, late arrivals, whether the employee was compliant and, if not,
the reason. HR leads read it monthly and the Decision Copilot queries it at
any time. The data must be fresh daily. All the data is synthetic, but treat
names and emails as personal data.

THE SOURCES (already live)
1. Cloud SQL PostgreSQL database hris, with tables employees and
   departments. Every change stamps updated_at.
2. Cloud Storage badge/dt=YYYY-MM-DD/events.jsonl: one file of badge
   swipes per day.
3. Cloud Storage policy/: the attendance policy as a PDF. Its rules are
   written as prose.

ARCHITECTURE (decided)
- Layers: BigQuery datasets bronze_hr, silver_hr and gold_hr, plus ops_hr
  for pipeline metadata (watermarks, the file manifest and the run log),
  all in asia-south1.
- Ingest to Bronze: Bronze is an exact, append-only copy of each source
  with audit columns.
  - Cloud SQL through a federated query, incremental on updated_at.
  - Badge files through a BigQuery load of new files only.
  - Policy text from an object table, new PDF versions only, read from
    the PDF's text layer, into the same table, chosen by a switch in
    config/pipeline.env.
- Transform to Silver and Gold: a dbt Core project (dbt-bigquery), with
  staging, intermediate and marts layers.
  - Silver cleans, types, deduplicates and matches the data. Rows that
    can't be matched go to a quarantine model with a reason, never dropped.
  - Gold is a star schema: dim_employee, fct_daily_attendance and
    attendance_compliance.
  - Every policy threshold comes from a seed, policy_rules.csv, that you
    propose from the PDF and I approve. No hard-coded numbers.
- Run: one entry point, run.sh, runs the whole pipeline in order. There is
  no scheduler for now, but it must be possible to schedule it later
  without changing it.
- Identity: everything runs as the dak-pipeline service account by
  impersonation, and dbt uses OAuth with impersonation. No key files. The
  two BigQuery connections already exist; one-time setup that needs admin
  rights runs as me, once.

ENGINEERING STANDARDS
- Idempotent and incremental. Every step can be re-run, and a second run
  adds nothing. ./run.sh --full-refresh rebuilds everything from the
  sources.
- Data quality: dbt tests on every model (keys unique and not null,
  relationships, accepted values); source freshness checks; reconciliation
  of Bronze counts against the sources; a test that recomputes compliance
  by hand for three employees.
- Time: store moments in UTC. Judge lateness in office local time (IST).
- Configuration: in one place, config/pipeline.env (project, region,
  datasets). There are no secrets in any file: ask me for passwords at the
  prompt.
- Cost: dry-run every query and report the bytes it will process.
  Partition and cluster tables where it helps.
- Governance: describe every model and column; tag PII, and apply policy
  tags so only hr_pii_readers can read names and emails; show the lineage
  from each source to Gold.
- Observability: every run writes one row per step to
  ops_hr.pipeline_runs (start, end, status, rows) and prints a short
  summary. A failed step stops the run with a non-zero exit code.

WHAT TO BUILD, IN THIS FOLDER (poc/pipeline-as-prompt/)
README.md   what the pipeline does, how to run it day by day, how to
            recover from a failure
run.sh      the one command: ./run.sh [--full-refresh]
config/     pipeline.env
ingest/     00_setup.sh (run once), then one re-runnable load SQL per source
dbt/        the dbt project hr_attendance: Silver, Gold, seed, tests, docs
docs/       source_inventory.md, design.md (with data contracts),
            reconciliation.md

HOW WE WORK: TWO STAGES, WITH CHECKPOINTS
Stage 1 - POC 1: sources -> Bronze
1. Check the environment: the project, the identity you are acting as, the
   Data Agent Kit tools you can reach, and the sources. Change nothing.
2. Profile the three sources without copying anything: volumes, columns
   and types, candidate keys; nulls, duplicates and formats; personal data;
   how well badges match employees. List every data-quality issue with a
   count, in docs/source_inventory.md.
3. Design docs/design.md. For each source, cover the Bronze table and
   columns, the load method, how it stays idempotent and the data contract.
   Also cover failures and late data. CHECKPOINT: stop for my approval.
4. Build the setup and the loads, then run them. Reconcile the counts with
   the sources, then run everything again to prove nothing new arrives.
   Write it up in docs/reconciliation.md. CHECKPOINT: show me the POC 1
   results and wait.

Stage 2 - POC 2: Bronze -> Silver -> Gold
5. Propose the policy rules from the extracted text as policy_rules.csv,
   citing the policy section for each. CHECKPOINT: I approve them with HR.
6. Build the dbt project: Silver, Gold, tests, docs and PII tags. Run dbt
   build and fix anything that fails, explaining each fix.
7. Write run.sh and README.md, then prove the pipeline works day by day:
   run it twice (the second run adds nothing, and Gold is unchanged); I will
   then change the sources, run it again, and show exactly what came in and
   how Gold changed; run --full-refresh, and Gold comes back the same, row
   for row.
8. Using only Gold, answer the question: who wasn't compliant in October
   2026, by department, and why? FINAL CHECKPOINT: a one-page summary for
   the architects in docs/summary.md.

At every checkpoint, summarise in five lines or fewer: what you built (with
names), the counts, the bytes processed, any deviation from this brief, and
the files you saved.

DONE MEANS
- ./run.sh takes the sources all the way to Gold in one command, and
  running it again changes nothing.
- Bronze counts match the sources exactly. Every data-quality issue you
  found is handled in Silver or quarantined.
- dbt build passes, and Gold reads every threshold from the approved seed.
- Someone who has never seen this project can run it from README.md.

Out of scope for now: a scheduler, streaming change capture, Terraform and
CI/CD. Build so that each can be added later without rework.
~~~

### The standing rules: AGENTS.md

Next to the prompt sits an `AGENTS.md` file that the agent loads automatically in every session. It holds the environment (project, region, bucket, datasets, connections, identity, labels) and ten rules:

1. **Plan first.** Show the plan (resources, commands, SQL) and wait for approval before creating, changing or deleting anything.
2. **Dry-run every BigQuery query** and report the bytes it will process.
3. **Bronze is an exact copy.** Never clean, dedupe, retype or filter source values; add only the audit columns.
4. **Every step is idempotent and incremental.** Running it again adds zero rows, and you must prove it.
5. **Everything as code, in one place.** Nothing runs only in a console. When asked to run the pipeline, run it as it is; don't change code to make a run pass.
6. **Never modify the sample data.**
7. **Never read files outside the project.** That is where the answer key lives.
8. **No secrets in files.** Passwords are typed at a prompt.
9. **Label every resource**, and list resources before any delete.
10. **Report honestly.** Failures and changes of approach go in the evidence log.

Rules you have to repeat in every prompt eventually get forgotten. A file the agent always reads does not.

### The four checkpoints

The agent stops and waits at four points. These are the decisions a person should own:

1. **The design** (POC 1). Bronze tables, load methods, idempotency, data contracts, failure handling. Approve or correct.
2. **Bronze reconciled** (POC 1). The counts match the sources, and a second run adds nothing. Accept the evidence.
3. **The policy rules** (POC 2). The agent proposes the measurable rules from the PDF, citing each section. HR approves.
4. **The finished pipeline** (POC 2). Tests pass, the day-by-day proof holds, and Gold is scored against the answer key.

![The plan: one pipeline, built in two POCs](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/the-plan.png)

---

## Part 6. POC 1: what the agent did, and the proof

![What the prompt has the agent do in POC 1: five phases](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/five-phases.png)

### It looked before it touched anything

The agent profiled all three sources where they live, through Data Agent Kit's Cloud SQL tools (read-only) and read-only file access, without writing anything to BigQuery. It came back with **twelve data-quality issues, each with a count and a plan for where it is handled:**

1. **Department names not standardised:** `" finance "` and `"customer support"`. 2 rows. *Silver: trim and title-case.*
2. **Employees with no department.** 4 rows. *Silver: flag, keep the employee.*
3. **Emails not in lower case.** 19 rows. *Silver.*
4. **Emails with a trailing space.** 2 rows. *Silver.*
5. **An apostrophe in a surname** (`D'Souza`). 1 row. *Ingest and Silver: never build SQL by string concatenation.*
6. **A second timestamp format,** `dd/mm/yyyy HH:MM:SS` with no time-zone offset. 310 lines. *Silver: parse both, assume IST, store UTC.*
7. **Repeated events:** the same line delivered twice. 119 extra lines. *Silver: deduplicate on `event_id`.*
8. **Unknown badges** that belong to no employee. 5 badges, 40 lines. *Silver: quarantine with a reason.*
9. **Badge-in with no badge-out** that day. 99 badge-days. *Kept: the policy says it doesn't matter.*
10. **Weekend swipes.** 42 badge-days. *Gold: weekends don't count as office days.*
11. **Employment status is a snapshot with no history:** 5 people went on leave in mid-October. *Bronze keeps versions from now on; the scope rule is applied in Gold.*
12. **The policy's rules are prose, not data.** *Bronze holds the text; POC 2 turns it into a reviewed rules seed.*

It also confirmed what was *not* wrong: no invalid JSON, no missing fields, no duplicate keys in the database, no orphan department IDs, and no swipes from people on leave or who had left.

### It designed before it built

The agent wrote a design document covering:

- the Bronze tables and their columns
- how each load finds new data
- why a re-run never duplicates
- what happens when a load fails halfway, a file arrives late, a file is replaced, or a source row is deleted
- a data contract per source

It even argued with my standards. They said to keep the raw JSON line in a JSON column. The agent proposed a plain string instead, because BigQuery's JSON type normalises the text and Bronze must be byte-exact. I approved it. It was right.

### Then it built

What the agent left in the pipeline folder:

- `config/pipeline.env`: project, region, bucket, datasets, connection names and the PDF switch, in one place, with no secrets
- `ingest/00_setup.sh` and `00_setup.sql`: one-time setup, run by the engineer. Creates the datasets, connections, IAM grants, the external and object tables, and the Bronze and ops tables
- four re-runnable loads, one per source: `10_hris__departments.sql`, `11_hris__employees.sql`, `20_badge__events.sql`, and the policy load
- `ingest/run_ingest.sh`: runs the loads in order as the pipeline's service account. Each step is dry-run first (bytes reported), then run, then logged to `ops_hr.pipeline_runs`. A failure stops the run
- `ingest/reconcile.sql`: six checks comparing the sources with Bronze
- `docs/`: the source inventory, the design and the reconciliation report

### The proof

![The proof: right counts, only changes, no duplicates](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/poc1-proof.png)

**Every reconciliation check matched:**
- `hris.departments`: 8 current rows in the source, 8 in Bronze
- `hris.employees`: 200 and 200
- badge files: 30 and 30
- badge lines: 5,820 and 5,820, with 0 files whose line count differs
- policy file versions: 1 and 1

**Nothing was changed on the way in:**
- all 5,820 `_raw` values equal their line in the file, byte for byte
- the 119 repeated lines are still there
- the 310 odd timestamps are kept as text
- the untrimmed names and emails, and the apostrophe, arrived exactly as delivered
- the policy text (2 pages, 3,449 characters, sections 2.1–2.5, 3.1 and 7) was read side by side with the PDF and matches word for word

**Running everything again added zero rows, to every table.** The Cloud SQL re-reads touched only rows at the watermark: 504 and 4,680 bytes, against 336 and 17,025 for the first full reads.

**Cost:** about 12 MB processed across every run. That is inside BigQuery's free tier, so it cost $0.

### What went wrong, because something always does

**The PDF.** The agent's first design read the policy PDF with Gemini inside BigQuery. On a free-trial billing account, every Gemini model answered *"Access requires an eligible paid billing account."* The agent stopped and asked, and I chose its fallback. **pypdf, an open-source library, reads the PDF's text layer exactly, at no cost,** into the same table, under the same "new versions only" rule. This PDF has a real text layer, so no AI is needed. A scanned document would be different.

**Permissions.** Creating BigQuery connections needs admin rights that a pipeline's identity should never have. Instead of quietly over-granting, the design split the work. A one-time setup script is run by the engineer, as a platform team would; the daily loads run as a least-privilege service account.

**Its own bugs.** The agent hit three bugs in its own scripts:

- a row count parsed wrongly in the run log
- a quoting slip in the database's watermark filter
- a checksum check comparing hex with base64

It found and fixed all three. The failed runs are still in the log, as they happened. I would rather show that than a suspiciously clean history.

**My experiment's own flaws.** The build session had seen part of the script that generated the sample data, so "it found all twelve issues on its own" is not a clean blind test. I also didn't record the time taken at each checkpoint. Both will be fixed in POC 2.

---

## Part 7. How the pipeline runs, day by day

After the build, the AI's job is over. A person runs one command whenever the data is needed:

~~~
./run.sh                  # only what's new: sources -> Bronze -> Silver -> Gold, with tests
./run.sh --full-refresh   # rebuild everything from the sources
~~~

`run.sh` (built in POC 2) calls the POC 1 runner, then `dbt source freshness`, then `dbt build`. Every step is logged. There is no scheduler in the POC; a scheduler such as Cloud Scheduler with a Cloud Run job can call the same command later, unchanged.

**What happens when things go wrong:**
- **A step fails:** the run stops with a non-zero exit code, logs `failed`, and leaves later steps for the next run.
- **A load is interrupted:** each load is a single atomic insert, so the next run retries and picks up exactly what is missing.
- **A badge file arrives late:** it is loaded on the next run, because the rule is "path not loaded", not "date after the last one".
- **A file is replaced under the same name:** it is not reloaded. This is a known limit, but the file's version number makes it detectable.
- **A source row is deleted, or updated with an older timestamp:** a watermark load can't see it. This is the known limit of watermark change capture. Reconciliation compares key counts to catch it, and streaming change capture is the long-term fix.

---

## Part 8. Why it can be trusted

**The AI proposes, a person approves, code applies.**
- The engineer approves the design.
- The extracted policy text is compared with the PDF.
- HR approves the policy rules before Gold uses them.
- From then on, saved code applies them the same way every time. Gold never depends on a model's answer at run time.

**Least privilege.**
- The pipeline runs as its own service account by impersonation; no key files exist.
- It reads the database through a SELECT-only user.
- It cannot create connections or grant access.

**No secrets in files.** The database password is typed at a prompt and stored only inside the BigQuery connection.

**Personal data is known and tagged.**
- First name, last name and email are marked as personal data.
- In POC 2, BigQuery policy tags restrict them to an HR group in Silver and Gold.
- Badge IDs are pseudonymous.
- All data in the POC is synthetic.

**Everything is traceable.**
- Every Bronze row records its source, file, load time and batch.
- Every run is logged.
- All code and decisions are in git.
- Every resource is labelled, so teardown finds all of it.

**Standards are written down once.** Naming rules include `<layer>_<domain>` datasets, `<source>__<entity>` Bronze tables, `stg_`, `int_`, `quarantine_`, `dim_` and `fct_` models, and `_ts`/`_at` for UTC moments. Layer rules, audit columns, labels and cost rules sit in one standards page. The agent follows it, so every build looks the same, whoever builds it.

---

## Part 9. What it costs

- **Data Agent Kit:** free
- **BigQuery:** about 12 MB processed for all of POC 1. That is inside the free tier of 1 TiB of queries and 10 GiB of storage a month, so $0
- **Cloud SQL:** the only always-on service, about $0.30 a day on the smallest shared-core instance. It is stopped between sessions
- **Cloud Storage:** cents
- **PDF extraction:** $0 with pypdf
- **The whole POC:** budgeted under $5, with a $10 budget alert

---

## Part 10. Next: POC 2, and how we will judge it

![POC 2: from Bronze to the answer, then one command](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/poc2.png)

POC 2 is stage two of the same prompt. The agent will:

- propose the policy rules for HR to approve
- build the dbt project: Silver (clean, matched, rejects kept), Gold (the star and the compliance answer), tests, docs, lineage and PII tags
- write `run.sh` and its README
- prove the pipeline runs day by day

**The pass bar.** If POC 2 meets every line below, Pipeline as Prompt becomes a standard way for our team to build GCP pipelines:

1. **Complete:** sources → Bronze → Silver → Gold, tests, docs and `./run.sh`, all written by the agent from one prompt.
2. **Correct:** Gold matches an answer key prepared in advance and kept out of the agent's reach.
3. **Tested:** `dbt build` passes, and every data issue found in profiling is handled or quarantined.
4. **Runs day by day with no AI:** a second run changes nothing; after the sources change, only the changes arrive; a full refresh gives the same Gold.
5. **Handed over:** a second engineer runs it from its README without help.
6. **Fast:** under one working day from the prompt to a verified pipeline, against a typical 3–5 day estimate by hand.
7. **Cheap:** under $5 of GCP for the whole POC.
8. **Honest:** every intervention recorded, with its reason.

---

## Part 11. Later: Prompt as Pipeline, the mirror image

![Later: Prompt as Pipeline, one business prompt](https://sathyasatz.github.io/eie-gcp-with-dak/assets/article/prompt-as-pipeline.png)

Once the pipeline passes, we test the other mode. An HR lead types one plain-language question, with no data engineering in it on purpose:

> *I'm from HR. Using our HR data in BigQuery (employees, departments, the daily badge swipes and the attendance policy), tell me who didn't follow the policy in October 2026, and why. Don't build anything for it, no pipeline and no new tables apart from the result; just work it out and save it.*
>
> *First, tell me in plain words the rules you found in the policy, and where in the document each one comes from, so I can confirm them. Then save a table in our Gold area called attendance_compliance_by_prompt: one row for each employee the policy applies to, with their department and office, how many days they came in, how many times they were late, whether they followed the policy, and the reason if they didn't.*
>
> *Finally, tell me how many people are covered, how many didn't follow the policy, and anything in the data you weren't sure about.*

The agent reads Bronze through the BigQuery connector, works the answer out in the session, and writes only that one table: no Silver, no code, nothing else built. We will run it twice, in fresh sessions, and check:

- Could the HR lead follow the conversation unaided?
- Did Data Agent Kit's skills handle repeated swipes, time zones, unmatched badges and the scope rule without being told?
- Was the result table the only object created?
- Does it match the pipeline's Gold and the answer key?
- Does the second run give the same table?

That side-by-side is the real comparison. It shows how close a business user with an AI agent gets to what data engineering delivers, and where the pipeline is still needed.

---

## What I'd tell another engineer

1. **Write the prompt like a brief.** Business need, decisions already made, standards, folder layout, and what "done" means. The quality of the pipeline tracks the quality of the brief.
2. **Put the rules in a file the agent always reads.** Guardrails you have to repeat in every prompt will eventually be forgotten.
3. **Make it stop.** Checkpoints at the design, the first results and any business rule keep a person in charge of the decisions that matter.
4. **Keep the AI at build time.** What runs every day should be code you can read, test and diff. Let the model propose; let deterministic code apply.
5. **Insist on the boring proofs.** Counts reconcile, re-runs add nothing, failures are logged. They are what turn "the AI built it" into "we can trust it".
6. **Expect the platform to push back, and write down what happened.** A blocked model, a permission the pipeline shouldn't have, three bugs. How they were handled is the most useful evidence you will collect.

## What this does not prove yet

- **Scale.** The data is synthetic and small (about 1 MB). Performance on real volumes is untested.
- **A blind result.** POC 1's profiling session had seen part of the data generator.
- **Production operations.** Scheduling, streaming change capture, infrastructure as code, CI/CD and monitoring are deliberately out of scope.
- **Repeatability of the build.** A second build from the same prompt may differ in detail. The standards and checkpoints are there to keep the differences small and visible.

I'll write up POC 2 when it's done.

---

*All data in this project is synthetic. Built with Claude Code and Google Cloud's Data Agent Kit, on BigQuery, Cloud SQL and Cloud Storage.*
