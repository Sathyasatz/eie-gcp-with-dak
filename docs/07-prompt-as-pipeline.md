---
title: Prompt as Pipeline
nav_order: 8
---

# Prompt as Pipeline: One Prompt, Sources to Gold

> **For:** the engineer who wants the HR answer table without building a pipeline. It needs only the source systems, which are live now, so it can run before, alongside or after POC 1 and POC 2.

## What it means

**Pipeline as Prompt** is prompted once: the agent builds a pipeline, and from then on only the pipeline runs.

**Prompt as Pipeline** is the opposite: **only the coding agent, no infrastructure for the transformation.** There is no pipeline, no connection or external table, no Bronze or Silver, no dbt, no schedule. Every time, the prompt runs:
1. The agent reads the sources through the **Data Agent Kit connectors** (its MCP tools for Cloud SQL, Cloud Storage and BigQuery).
2. It does the transformation itself, in the session.
3. It writes **only the Gold table**.

To refresh the table, you run the prompt again.

| | **Pipeline as Prompt** (POC 1 + POC 2) | **Prompt as Pipeline** (this page) |
|---|---|---|
| The AI works at | Build time | Run time |
| What the prompt produces | A pipeline: load SQL, dbt Bronze, Silver and Gold, tests, a schedule | Only the result: the Gold table |
| Where the transformation runs | In BigQuery, as pipeline code | In the coding agent, through the connectors |
| Infrastructure created | Datasets, connections, tables, jobs | None, apart from the Gold table |
| Who executes each day | The pipeline, on its own | The agent, each time you prompt |
| Code in git | All of it | None; the method is kept as a record |
| Refresh | Scheduled | Run the prompt again |
| Repeatable | Exactly: same code, same result | To be measured: does a second run give the same table? |
| Best for | Data needed every day, audited, at scale | A fast answer table at small scale; testing an idea before building it |

## The one prompt

> I need HR's attendance answer for October 2026 as a Gold table, made by you alone. Don't build a pipeline and don't create any infrastructure for the transformation: no connections, external tables, staging tables, views, scripts, dbt models, jobs or schedules. Use the Data Agent Kit connectors as your only tools:
> - read `employees` and `departments` from the Cloud SQL database `hris` with the Cloud SQL connector, read-only
> - read the October badge files under `gs://eie-gcp-raw/badge/` with the Cloud Storage connector
> - read the attendance policy PDF under `gs://eie-gcp-raw/policy/` yourself
>
> From the policy, list the rules it sets: the minimum office days, when an arrival counts as late, how many late arrivals are allowed, and who is in scope. Quote the clause for each. Then do the transformation yourself: ignore repeated swipes, convert every time to India time before judging lateness, match swipes to employees by badge, leave out swipes you can't match but count them, and work out who met the policy and who didn't.
>
> The only thing you write is one table, `gold_hr.attendance_compliance_by_prompt`, through the BigQuery connector. It has one row per in-scope employee: employee_id, month, department, office, office_days, avg_office_days_per_week, late_arrivals, the minimum-days and maximum-late thresholds you applied, is_compliant, and gap_reason in plain words. Label it like every other resource. If the `gold_hr` dataset doesn't exist yet, create it with its labels.
>
> Before you write anything, show me the rules you read, how you worked it out, and the first ten rows, and wait for my OK. Afterwards, tell me how many employees are in scope, how many are not compliant, and how many swipes you left out and why. Save that summary and your method in `records/prompt-as-pipeline.md` as a record of the run.

## What to check

- **Before you start:** run `/mcp` in Claude Code and confirm the session has connectors for Cloud SQL, Cloud Storage and BigQuery. If one is missing, the agent will reach for infrastructure instead; stop it and fix the connector.
- **It stopped for your OK** with the rules (each with its clause), its method and a preview. Correct any rule before you approve.
- **No infrastructure.** List the BigQuery datasets and connections: the only new object is `gold_hr.attendance_compliance_by_prompt` (and `gold_hr` if it had to be created). Nothing was added to `pipeline/`.
- **The row count** equals the number of in-scope employees it reported.
- **Correctness:** compare the table with the answer key, and later with the dbt-built `gold_hr.attendance_compliance` from POC 2.
- **Repeatability:** run the same prompt again in a fresh session. Does it give the same table? Note any differences; this is the key question for this mode.
- **Time and interventions:** record both in the evidence log, next to the POC 1 + POC 2 figures.

## How it fits with the POCs

| | Route | What you compare |
|---|---|---|
| **A** | Pipeline as Prompt: POC 1 (Bronze), then POC 2 (Silver, Gold with dbt) | Hours to days to build; then runs daily with no agent |
| **B** | Prompt as Pipeline: this one prompt | Minutes to the same answer; no infrastructure, but the agent does the work every time |

Both routes end at a Gold table answering the same question, checked against the same answer key. That side-by-side result is the core evidence for the two modes.

**Scale:** here the agent itself holds and transforms the data: 200 employees and about 5,800 swipes. That fits comfortably in one session. At millions of rows it would not, which is where Pipeline as Prompt takes over. Record where the limit shows up.

*Note:* `AGENTS.md` asks for every statement to be saved to `pipeline/`. For this mode the record goes to `records/` instead, because there is no pipeline code.
