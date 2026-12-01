---
title: POC 2b · Prompt as Pipeline
nav_order: 8
---

# POC 2b: Prompt as Pipeline, Bronze to Gold in One Business Prompt

> **For:** a business user, here an HR lead, who needs a trusted answer table without waiting for data engineering. Also for the Pitcrew engineer who watches the run and checks the result.

> **Status: later.** POC 2 is delivered first as Pipeline as Prompt (POC 2a), run on command. POC 2b starts once 2a is signed off, because it is scored against 2a's Gold table. Everything it needs is ready: the prompt, the folders and the checks below. Entry checklist: [Implementation Plan](08-implementation-plan.md#9-later-poc-2b-prompt-as-pipeline).

## Where it fits

POC 2 is done in both modes, one after the other, so they can be compared on the same job:

| | **POC 2a · Pipeline as Prompt** (now) | **POC 2b · Prompt as Pipeline** (this page, later) |
|---|---|---|
| Who prompts | A data engineer, over several prompts | A business user, in one prompt |
| What it makes | A dbt pipeline: Silver, Gold, tests, docs, kept in `pipeline/dbt/` | Only the Gold table; no code |
| Layers | Bronze → Silver → Gold | Bronze → Gold; no Silver |
| Infrastructure | Datasets, seed, models | None, apart from the Gold table |
| Who does the data engineering | The engineer, with the agent building | DAK's skills and connectors, at run time |
| Refresh | On command: `bash pipeline/run.sh`; schedulable later | Run the prompt again |
| Output | `gold_hr.attendance_compliance` | `gold_hr.attendance_compliance_by_prompt` |
| Kept in | `pipeline/dbt/hr_attendance/` | `prompt-as-pipeline/prompts/` and `runs/` |

POC 2a comes first: it leaves a pipeline that can be reused later, and its Gold table is the benchmark for 2b.

## What Prompt as Pipeline means

The business user describes the answer they need in plain words. **Data Agent Kit's skills and connectors do the work**:
- **Skills** supply the data engineering know-how: repeated records, time zones, matching records across systems.
- **The BigQuery connector** reads Bronze and writes the result.

The agent figures out the steps itself and runs them without a Silver layer and without creating anything except the Gold table. It may query Bronze as it works, but it saves no code, views, staging tables or schedules. The prompt is the pipeline: to refresh, run it again.

## One-time setup by the Pitcrew

This is not a pipeline. It only gives the business user's agent access to the data:
- POC 1 done, so Bronze is in BigQuery.
- Data Agent Kit installed with its BigQuery connector (check with `/mcp`).
- Read access to `bronze_hr`; write access to `gold_hr` only.
- The project's `AGENTS.md` in place, so the agent knows the project and datasets without the business user having to say.

## The one prompt (as the business user writes it)

Kept in `prompt-as-pipeline/prompts/attendance-compliance.md` in the POC repository:

> I'm from HR. Using our HR data in BigQuery (employees, departments, the daily badge swipes and the attendance policy), tell me who didn't follow the policy in October 2026, and why. Don't build anything for it, no pipeline and no new tables apart from the result; just work it out and save it.
>
> First, tell me in plain words the rules you found in the policy, and where in the document each one comes from, so I can confirm them. Then save a table in our Gold area called `attendance_compliance_by_prompt`: one row for each employee the policy applies to, with their department and office, how many days they came in, how many times they were late, whether they followed the policy, and the reason if they didn't.
>
> Finally, tell me how many people are covered, how many didn't follow the policy, and anything in the data you weren't sure about. Save a short record of this run in `prompt-as-pipeline/runs/`.

**On purpose, the prompt says nothing about data engineering:** repeated swipes, time zones, badges that match no one, who is in scope. A business user wouldn't know to ask. Whether the agent handles them unprompted, using DAK's skills, is the main thing this run tests.

## What the Pitcrew checks

- **Plain language both ways.** Could an HR person follow the conversation? Count any technical questions the agent asked them.
- **Rules confirmed by HR.** It stopped to show the rules, each with its source in the policy, before writing anything.
- **Data engineering done unprompted.** Did it handle repeated swipes, convert times to India time before judging lateness, set aside unmatched badges, and apply the scope rule? Note each one it missed.
- **No infrastructure.** The only new object is `gold_hr.attendance_compliance_by_prompt`. Nothing was added to `pipeline/`, and there is no Silver.
- **Correctness.** Compare with the answer key and with POC 2a's `gold_hr.attendance_compliance`.
- **Repeatability.** Run the same prompt again in a fresh session. Does it give the same table?
- **Time and interventions.** Record both in the run record and the evidence log, next to POC 2a's figures.

## What the comparison shows

| Question | POC 2a | POC 2b |
|---|---|---|
| How long to the Gold table? | Hours | Minutes |
| Who was needed? | A data engineer | A business user |
| Does it match the answer key? | | |
| Same result on a second run? | Yes, by design | To be measured |
| What's left to maintain? | A dbt project | Nothing but a prompt |

That side-by-side is the core evidence: how close a business user with DAK gets to what data engineering delivers, and where the pipeline is still needed.

---

*Previous: [POC 1 Prompts](06-poc1-prompts.md) · Next: [Implementation Plan](08-implementation-plan.md)*
