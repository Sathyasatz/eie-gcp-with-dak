---
title: Prompt as Pipeline (later)
nav_order: 8
---

# Prompt as Pipeline: Bronze to Gold in One Business Prompt (later)

> **For:** a business user, here an HR lead, who needs a trusted answer table without waiting for data engineering. Also for the Pitcrew engineer who watches the run and checks the result.
>
> **Status: later.** It starts once the Pipeline as Prompt build (POC 1 and POC 2) is signed off, because it is scored against that pipeline's Gold table. The prompt is ready in `poc/prompt-as-pipeline/PROMPT.md`.

> **This page is the POC run sheet.** The full picture, with how a run works, the guardrails and when to use which, is on its own page: [Prompt as Pipeline](prompt-as-pipeline.html).

## How it differs from Pipeline as Prompt

| | **Pipeline as Prompt** (now) | **Prompt as Pipeline** (this page, later) |
|---|---|---|
| Who prompts | A data engineer, with one expert brief | A business user, with one plain-language question |
| The AI works | **Once**, at build time | **Every time**, at run time |
| What it makes | One complete pipeline: Bronze, Silver, Gold, tests, docs, `run.sh` | Only the Gold table; no code |
| Layers | Sources → Bronze → Silver → Gold | Bronze → Gold; no Silver |
| Day by day | `./run.sh`, no AI | Run the prompt again |
| Output | `gold_hr.attendance_compliance` | `gold_hr.attendance_compliance_by_prompt` |
| Folder | `poc/pipeline-as-prompt/`: the prompt, plus the pipeline the agent built | `poc/prompt-as-pipeline/`: only the prompt |

## What it means

The business user describes the answer they need in plain words. **Data Agent Kit's skills and connectors do the data engineering**:
- **Skills** supply the know-how: repeated records, time zones, matching records across systems.
- **The BigQuery connector** reads Bronze and writes the result.

The agent works out the steps and runs them in the session. It may query Bronze as it works, but it saves no code, views, staging tables or schedules. The prompt is the pipeline.

## One-time setup by the Pitcrew

This is not a pipeline. It only gives the business user's agent access to the data:
- Bronze exists (built by the Pipeline as Prompt build).
- Data Agent Kit is installed with its BigQuery connector (check with `/mcp`).
- The HR lead's account can read `bronze_hr`, write `gold_hr` only, and run BigQuery jobs.
- `AGENTS.md` is in place, so the agent knows the project and datasets without the business user having to say.

## The prompt (as the business user writes it)

Kept in `poc/prompt-as-pipeline/PROMPT.md` in the POC repository:

> I'm from HR. Using our HR data in BigQuery (employees, departments, the daily badge swipes and the attendance policy), tell me who didn't follow the policy in October 2026, and why. Don't build anything for it, no pipeline and no new tables apart from the result; just work it out and save it.
>
> First, tell me in plain words the rules you found in the policy, and where in the document each one comes from, so I can confirm them. Then save a table in our Gold area called `attendance_compliance_by_prompt`: one row for each employee the policy applies to, with their department and office, how many days they came in, how many times they were late, whether they followed the policy, and the reason if they didn't.
>
> Finally, tell me how many people are covered, how many didn't follow the policy, and anything in the data you weren't sure about.

**On purpose, the prompt says nothing about data engineering:** repeated swipes, time zones, badges that match no one, who is in scope. A business user wouldn't know to ask. Whether the agent handles them unprompted is the main thing this run tests.

## What the Pitcrew checks

- **Plain language both ways.** Could an HR person follow the conversation? Count any technical questions the agent asked them.
- **Rules confirmed by HR.** It showed the rules, each with its source in the policy, before writing anything.
- **Data engineering done unprompted.** Did it handle repeated swipes, convert times to India time before judging lateness, set aside unmatched badges, and apply the scope rule? Note each one it missed.
- **Nothing built.** The only new object is `gold_hr.attendance_compliance_by_prompt`, and no files were written.
- **Correctness.** Compare with the answer key and with the pipeline's `gold_hr.attendance_compliance`.
- **Repeatability.** Run the same prompt again in a fresh session. Does it give the same table?
- **Time and interventions.** Record both in the evidence log.

## What the comparison shows

| Question | Pipeline as Prompt | Prompt as Pipeline |
|---|---|---|
| How long to the Gold table? | Hours, once | Minutes, every time |
| Who was needed? | A data engineer | A business user |
| Does it match the answer key? | | |
| Same result on a second run? | Yes, by design | To be measured |
| What's left to maintain? | A pipeline in git | Nothing but a prompt |

---

*Previous: [Pipeline as Prompt](06-pipeline-as-prompt.md) · Next: [Implementation Plan](08-implementation-plan.md)*
