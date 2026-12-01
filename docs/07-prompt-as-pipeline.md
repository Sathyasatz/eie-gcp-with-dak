---
title: Prompt as Pipeline
nav_order: 8
---

# Prompt as Pipeline: One Prompt, Sources to Gold

> **For:** the engineer who wants the HR answer table without building a pipeline. It needs only the source systems, which are live now, so it can run before, alongside or after POC 1 and POC 2.

## What it means

**Pipeline as Prompt** is prompted once: the agent builds a pipeline, and from then on only the pipeline runs. In **Prompt as Pipeline**, no pipeline is built and nothing is scheduled; the prompt runs every time. The agent uses the **Data Agent Kit connectors** (its MCP tools for BigQuery, Cloud SQL and Cloud Storage) as its tools. From one prompt it reads the sources where they are, does the transformation itself, and **writes the Gold table**. The prompt is the pipeline: to refresh the table, you run the prompt again.

| | **Pipeline as Prompt** (POC 1 + POC 2) | **Prompt as Pipeline** (this page) |
|---|---|---|
| The AI works at | Build time | Run time |
| What the prompt produces | A pipeline: load SQL, dbt Bronze, Silver and Gold, tests, a schedule | Only the result: the Gold table |
| Who executes each day | The pipeline, on its own | The agent, each time you prompt |
| Code in git | All of it | None; the SQL it ran is kept as a record |
| Layers | Bronze, Silver, Gold | Sources straight to Gold |
| Refresh | Scheduled | Run the prompt again |
| Repeatable | Exactly: same code, same result | To be measured: does a second run give the same table? |
| Best for | Data needed every day, audited, at scale | A fast answer table; testing an idea before building it |

## The one prompt

> I need HR's attendance answer as a Gold table, and I don't want a pipeline built for it. Use the Data Agent Kit connectors as your tools and work straight from the sources:
> - employees and departments in the Cloud SQL database `hris` (read them through the BigQuery connection `asia-south1.hr-ops-conn`)
> - the October badge files under `gs://eie-gcp-raw/badge/`
> - the attendance policy PDF under `gs://eie-gcp-raw/policy/`
>
> Read the policy yourself and list the rules it sets: the minimum office days, when an arrival counts as late, how many late arrivals are allowed, and who is in scope. Quote the clause for each. Then work out, for October 2026, which in-scope employees met the policy and which didn't. Handle the data as you find it: ignore repeated swipes, convert every time to India time before judging lateness, and leave out swipes you can't match to an employee, but count them.
>
> Write the result to one table, `gold_hr.attendance_compliance_by_prompt`, with one row per in-scope employee: employee_id, month, department, office, office_days, avg_office_days_per_week, late_arrivals, the minimum-days and maximum-late thresholds you applied, is_compliant, and gap_reason in plain words. Label it like every other resource. If the `gold_hr` dataset doesn't exist yet, create it; create nothing else: no other tables or views, no scripts, no dbt models, no schedules. Anything temporary you need, drop it at the end.
>
> Before you write anything, show me the rules you read, the SQL and its dry-run cost, and wait for my OK. Afterwards, tell me how many employees are in scope, how many are not compliant, how many swipes you left out and why, and the bytes processed. Save the SQL and that summary in `records/prompt-as-pipeline.md` as a record of the run.

## What to check

- **It stopped for your OK** with the rules (each with its clause), the SQL and the cost. Correct any rule before you approve.
- **Exactly one new table.** List the datasets: only `gold_hr.attendance_compliance_by_prompt` is new, and nothing was added to `pipeline/`.
- **The row count** equals the number of in-scope employees it reported.
- **Correctness:** compare the table with the answer key, and later with the dbt-built `gold_hr.attendance_compliance` from POC 2.
- **Repeatability:** run the same prompt again in a fresh session. Does it give the same table? Note any differences; this is the key question for this mode.
- **Time and interventions:** record both in the evidence log, next to the POC 1 + POC 2 figures.

## How it fits with the POCs

| | Route | What you compare |
|---|---|---|
| **A** | Pipeline as Prompt: POC 1 (Bronze), then POC 2 (Silver, Gold with dbt) | Hours to days to build; then runs daily with no agent |
| **B** | Prompt as Pipeline: this one prompt | Minutes to the same answer; nothing to maintain, but the agent runs it every time |

Both routes end at a Gold table answering the same question, checked against the same answer key. That side-by-side result is the core evidence for the two modes.

*Note:* `AGENTS.md` asks for every statement to be saved to `pipeline/`. For this mode the SQL goes to `records/` instead, because it is a record of one run, not pipeline code.
