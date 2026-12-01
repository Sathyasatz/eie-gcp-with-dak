---
title: Prompt as Pipeline
nav_order: 8
---

# Prompt as Pipeline: One Prompt, Sources to Gold

> **For:** a business user, here someone from HR, who needs a trusted answer table without waiting for data engineering. Also for the Pitcrew engineer who watches the run and checks the result. It needs only the source systems, which are live now.

## What it means

**Pipeline as Prompt** is for data engineers. They prompt once, the agent builds a pipeline, and from then on only the pipeline runs.

**Prompt as Pipeline** is for **business users**, and it replaces the data engineering step. The business user describes the answer they need in plain words. **Data Agent Kit's skills and connectors do the work**:
- **Skills** supply the data engineering know-how: repeated records, time zones, matching records across systems.
- **Connectors** read the sources and write the result.

There is no pipeline and no infrastructure for the transformation: only the coding agent. Every time, the prompt runs, and the agent writes **only the Gold table**. To refresh it, the business user runs the prompt again.

| | **Pipeline as Prompt** (POC 1 + POC 2) | **Prompt as Pipeline** (this page) |
|---|---|---|
| Who writes the prompt | A data engineer | A business user, such as HR |
| Who does the data engineering | The engineer, with the agent building | DAK's skills and connectors, at run time |
| The AI works at | Build time | Run time |
| What the prompt produces | A pipeline: load SQL, dbt Bronze, Silver and Gold, tests, a schedule | Only the result: the Gold table |
| Where the transformation runs | In BigQuery, as pipeline code | In the coding agent, through the connectors |
| Infrastructure created | Datasets, connections, tables, jobs | None, apart from the Gold table |
| Refresh | Scheduled; runs on its own | The business user runs the prompt again |
| Repeatable | Exactly: same code, same result | To be measured: does a second run give the same table? |
| Best for | Data needed every day, audited, at scale | A business answer now, at small to medium scale |

## One-time setup by the Pitcrew

This is not a pipeline. It only gives the business user's agent access to the data:
- Data Agent Kit installed, with connectors for Cloud SQL, Cloud Storage and BigQuery (check with `/mcp`).
- Read-only access to the HR database and the raw bucket; write access to the `gold_hr` dataset only.
- The project's `AGENTS.md` in place, so the agent knows where the data lives (project, bucket, database) without the business user having to say.

## The one prompt (as the business user writes it)

> I'm from HR. I need to know who didn't follow our attendance policy in October 2026, and why.
>
> Everything you need is in our systems: the HR database with employees and departments, the daily badge-swipe files, and the attendance policy document. Please work it out from those directly. Don't build anything for it, no pipeline and no new connections or tables; just read the data, work it out, and save the final result.
>
> First, tell me in plain words the rules you found in the policy, and where in the document each one comes from, so I can confirm them. Then save a table in our Gold area called `attendance_compliance_by_prompt`: one row for each employee the policy applies to, with their department and office, how many days they came in, how many times they were late, whether they followed the policy, and the reason if they didn't.
>
> Finally, tell me how many people are covered, how many didn't follow the policy, and anything in the data you weren't sure about.

**On purpose, the prompt says nothing about data engineering:** repeated swipes, time zones, badges that match no one, who is in scope. A business user wouldn't know to ask. Whether the agent handles them unprompted, using DAK's skills, is the main thing this run tests.

## What the Pitcrew checks

- **Plain language both ways.** Could an HR person follow the conversation? Count any technical questions the agent asked them.
- **Rules confirmed by HR.** It stopped to show the rules, each with its source in the policy, before writing anything.
- **Data engineering done unprompted.** Did it find and handle repeated swipes, convert times to India time before judging lateness, set aside unmatched badges, and apply the scope rule? Note each one it missed.
- **No infrastructure.** List the BigQuery datasets and connections: the only new object is `gold_hr.attendance_compliance_by_prompt` (and `gold_hr` if it had to be created). Nothing was added to `pipeline/`.
- **Correctness.** Compare the table with the answer key, and later with the dbt-built `gold_hr.attendance_compliance` from POC 2.
- **Repeatability.** Run the same prompt again in a fresh session. Does it give the same table?
- **Time and interventions.** Record both in the evidence log, next to the POC 1 + POC 2 figures.

## How it fits with the POCs

| | Route | Who | What you compare |
|---|---|---|---|
| **A** | Pipeline as Prompt: POC 1 (Bronze), then POC 2 (Silver, Gold with dbt) | Data engineer | Hours to days to build; then runs daily with no agent |
| **B** | Prompt as Pipeline: this one prompt | Business user | Minutes to the same answer; no data engineering, no infrastructure |

Both routes end at a Gold table answering the same question, checked against the same answer key. That side-by-side result is the core evidence: how close a business user with DAK gets to what data engineering delivers.

**Scale:** here the agent itself holds and transforms the data: 200 employees and about 5,800 swipes. That fits comfortably in one session. At millions of rows it would not, which is where Pipeline as Prompt takes over. Record where the limit shows up.

*Note:* `AGENTS.md` asks for every statement to be saved to `pipeline/`. For this mode, the agent's summary goes to `records/prompt-as-pipeline.md` instead, because there is no pipeline code.
